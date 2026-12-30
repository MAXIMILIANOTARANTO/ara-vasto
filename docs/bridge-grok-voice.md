# bridge-grok-voice.md

Extensión del whatsapp-bridge-v2.js con capa de voz usando Grok Voice 3.0.

## Flujo

1. Baileys recibe `audioMessage` entrante.
2. Descarga el buffer Opus de la nota de voz.
3. Eagle filtra el voiceprint antes de que cualquier audio toque la API.
4. Si pasa, el buffer se envía por WebSocket al endpoint realtime de xAI.
5. El campo `instructions` recibe la descripción de voz de firma-acustica-humana.
6. `audio.output.speed` se varía entre 0.85 y 1.15, nunca fijo.
7. La respuesta llega en G.711 y se reenvía como nota de voz Opus al mismo chat.

## Variables de entorno

- `XAI_API_KEY` — clave de xAI, nunca hardcodeada.
- `ALEPH_AUTH_DIR` — ruta local de la sesión Baileys.
- `EAGLE_ACCESS_KEY` — filtro de voiceprint previo a la API.

## Reglas

- Eagle filtra antes. Sin match, el audio muere en silencio.
- El speed nunca es constante entre respuestas.
- Las instructions se inyectan por sesión, no globales.
- Ninguna credencial viaja al repo. Todo vive en el entorno local.

## Origen

Gramática de producción heredada de dj-productor: style box, HPF 160-180 Hz,
ducking 2-4 dB, una sola voz en el final. Adaptada de cabina a bridge.

...