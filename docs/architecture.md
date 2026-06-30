# Diseño del sistema (alto nivel)

> Documento de vitrina. Describe **decisiones de diseño**, no la implementación. Sin prompts, credenciales ni configuración propietaria.

## Principio rector

Un sistema comercial sirve solo si es **medible y confiable**. El orden de prioridad que guía todo el diseño es:

> medición → captura de leads → seguimiento → CRM → reportes → campañas → escalar

No se escala nada con la medición rota o con leads que no llegan bien al CRM.

## Flujo de una conversación

1. **Ingesta omnicanal.** Cada canal (WhatsApp, Instagram, formulario web, Meta Lead Ads) entra por un *router* que normaliza el mensaje a un **"envelope" único**, con un identificador externo para garantizar **idempotencia** (un mismo mensaje nunca se procesa dos veces). El audio se transcribe a texto antes de continuar.
2. **Guardrail.** Un filtro de seguridad clasifica el mensaje y decide si procede, registra eventos sensibles y lleva una cuenta de *strikes*.
3. **Cerebro.** Un agente LLM con **memoria por contacto** (no por cuenta — cada persona tiene su hilo) y **RAG** sobre una base de conocimiento decide la próxima acción y, si corresponde, llama a una *tool*.
4. **Tools.** Cotizar, agendar, programar recordatorios y consultar la fuente de verdad. El *handoff* a un humano se gatilla por la decisión del cerebro, no como una tool más.
5. **Salida.** La "boca" responde **espejando el canal**: texto, nota de voz o DM. La voz se usa solo cuando el cliente escribe en audio y la ventana de mensajería está abierta.

## Modelo de datos (conceptual)

La base se organiza en dominios separados:

- **Núcleo / multi-tenant:** contactos e identidades por canal, configuración central (clave/valor), y un **bus de eventos** que registra cada acción del sistema (incluido un latido periódico de salud).
- **Comercial:** negocios (*deals*), conversaciones, mensajes, cotizaciones, citas, pagos, catálogo de objeciones y tareas de seguimiento.
- **Conocimiento (RAG):** documentos con *embeddings* para que el cerebro responda con información real de la empresa.
- **Contenido:** pipeline de cada pieza con su máquina de estados (tema → estructura → imágenes → auditoría → aprobado → publicado).

## Por qué "envía → luego confirma" en el seguimiento

Un error común es marcar un toque de seguimiento como *enviado* antes de confirmar que la API lo aceptó: si el envío falla, el lead se pierde en silencio. Aquí el motor **lee** las tareas vencidas (función de solo lectura), **envía**, y solo entonces **confirma** el estado y agenda el siguiente toque. Un fallo de envío se marca y dispara una alerta humana — nunca se da por hecho.

Además respeta las reglas del canal: fuera de la ventana de 24 h de WhatsApp solo se usan **plantillas aprobadas**, y todo se agenda dentro del **horario hábil**.

## Robustez

Toda automatización sigue el mismo estándar: **logs, reintentos, *fallback* y alerta humana**. Nada frágil. Los *health-checks* periódicos y un *error handler* global permiten detectar problemas en minutos en vez de enterarse por un cliente molesto.

## Seguridad

- Tokens y secretos viven en un **vault**, nunca en el código ni en el repositorio.
- Las acciones con efecto (publicar, enviar, cambiar configuración) requieren confirmación.
- Datos personales y de clientes se mantienen fuera de cualquier artefacto público.
