<div align="center">

# 🤖 Vale — Sistema Comercial con IA + Automatización

**Agente omnicanal que capta, califica, cotiza, agenda y da seguimiento a leads. 24/7, integrado a CRM y midiéndose solo.**

![n8n](https://img.shields.io/badge/n8n-EA4B71?logo=n8n&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?logo=supabase&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?logo=openai&logoColor=white)
![WhatsApp](https://img.shields.io/badge/WhatsApp%20Cloud%20API-25D366?logo=whatsapp&logoColor=white)
![Meta](https://img.shields.io/badge/Meta-0866FF?logo=meta&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)

</div>

---

![Arquitectura del sistema](assets/architecture.svg)

## Qué es

**Vale** es el sistema comercial con IA que [**Intelify**](https://intelify.cl) construyó para convertir conversaciones en clientes sin intervención manual. No es un chatbot de respuestas enlatadas: es un agente que **entiende la intención**, consulta su base de conocimiento, ejecuta acciones reales (cotizar, agendar, dar seguimiento) y deja todo registrado y medible.

Este repositorio es una **vitrina técnica** del diseño del sistema. El código de producción, los prompts y la configuración son privados.

## Qué hace

- **Atiende WhatsApp e Instagram** en texto, **audio** (transcripción automática) e imágenes.
- **Califica leads por intención de compra**, no por tamaño de empresa.
- **Cotiza solo:** arma la propuesta y la envía por correo con identidad de marca.
- **Agenda reuniones** contra Google Calendar (crea, revisa y cancela).
- **Da seguimiento** con plantillas aprobadas y cadencia inteligente, sin que se caiga ningún lead.
- **Sincroniza el CRM** (HubSpot) y reporta conversiones (Meta CAPI).
- **Genera contenido** automático (carruseles para IG/LinkedIn + blog SEO) como motor aparte.
- **Se observa a sí mismo:** dashboard de métricas en vivo, health-checks y manejo de errores con alerta humana.

## Arquitectura

Entrada omnicanal → un **router** normaliza cualquier canal a un formato único y transcribe el audio → un **guardrail** de seguridad filtra → el **Cerebro** (LLM con memoria por contacto y RAG sobre la base de conocimiento) decide la próxima acción → ejecuta **tools** (cotizar, agendar, recordar, seguir, consultar) → la **boca** de salida responde espejando el canal (si te hablan en audio, responde en audio). Todo persiste en Postgres y se integra con el CRM y las APIs externas.

## Motor de seguimiento

![Motor de seguimiento](assets/followup-engine.svg)

El seguimiento es donde se pierde la mayoría de las ventas. Vale lo resuelve con un motor que **envía primero y confirma después** (nunca marca un toque como hecho sin verificar el envío), usa **plantillas de WhatsApp aprobadas** cuando está fuera de la ventana de 24 h, **respeta el horario hábil** (L–V 9–18) y **se detiene apenas el lead responde** o el negocio se cierra. Cada toque queda registrado, con reintentos y alerta humana ante fallos.

## Motor de contenido

![Motor de contenido](assets/content-engine.svg)

Un pipeline orgánico que va **de la tendencia a la publicación, solo**: detecta temas relevantes, elige el ganador con un ángulo propio, arma el carrusel (estructura + copy + imágenes de IA), lo **audita con visión** (texto legible, on-brand), se **auto-regenera** si algo falla, pasa por una aprobación humana de un click y publica en Instagram, LinkedIn y el blog — Lun / Mié / Vie.

## Stack

| Capa | Tecnologías |
|---|---|
| Orquestación | **n8n** (self-hosted) |
| Datos | **Supabase** — Postgres, Storage, Vault, Edge Functions |
| IA | **OpenAI** (GPT, Whisper, generación de imágenes) · RAG con embeddings |
| Mensajería | **WhatsApp Cloud API**, **Instagram** Messaging |
| Marketing / CRM | **HubSpot**, **Meta CAPI**, **Buffer**, **WordPress** |
| Productividad | **Google Calendar**, **Trello**, **ElevenLabs** (voz) |

## Principios de ingeniería

- **Seguridad primero:** los tokens viven en un *vault*, nunca en código; las acciones con efecto se confirman; cero secretos expuestos.
- **Robustez, no fragilidad:** toda automatización lleva logs, reintentos, *fallback* y alerta humana.
- **Idempotencia y respeto de reglas del canal:** ventana de 24 h de WhatsApp, horario hábil, deduplicación de eventos.
- **Medible por diseño:** un bus de eventos central registra cada acción; si la base o el bus se caen, se detecta en minutos.

## Sobre Intelify

[**Intelify**](https://intelify.cl) es una agencia de IA, automatización y *performance marketing*. Construimos sistemas comerciales que captan, atienden y convierten — medibles de punta a punta.

¿Quieres algo así para tu negocio? → **[intelify.cl](https://intelify.cl)**

---

<div align="center">
<sub>Repositorio de demostración · arquitectura de alto nivel · el código de producción es privado.</sub>
</div>
