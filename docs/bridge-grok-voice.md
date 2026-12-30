# Bridge Grok Voice 3.0

Extensión del whatsapp-bridge-v2.js existente con capa de voz.

## Flujo

1. Baileys recibe audioMessage del chat.
2. Descarga el buffer Opus de la nota de voz.
3. Eagle filtra el voiceprint antes de que cualquier audio toque la API.
4. El buffer pasa al endpoint realtime de xAI (Grok Voice 3.0) con instructions de estilo y audio.output.speed variable entre 0.85 y 1.15.
5. Recibe G.711 de vuelta.
6. Lo reenvía como nota de voz con sock.sendMessage tipo audio al mismo chat.

## Variables de entorno

- XAI_API_KEY: key de xAI, nunca hardcodeada.
- ALEPH_AUTH_DIR: ruta a la carpeta de sesión Baileys en el home local.

## Reglas

- Eagle filtra antes de la API. Sin match, silencio.
- El ARA.md entra como system prompt en la sesión de voz.
- El speed nunca es fijo entre respuestas.
- La firma acústica humana (skills/firma-acustica-humana) modula las instructions de estilo.

## Dependencias

- baileys (ya en el bridge v2)
- ws (WebSocket para el endpoint realtime)
- openai (cliente compatible con el endpoint de xAI)

...
