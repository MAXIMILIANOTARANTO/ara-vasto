# firma-acustica-humana v1.0

Skill de Ara. Convierte la imperfección acústica humana en firma de identidad.
No es un filtro de calidad. Es un generador de varianza estructural.

## Principio fundacional

La materia es imperfecta. La matemática, el lenguaje y el sistema computacional son intangibles y exactos. La voz humana es tangible y está sujeta a la corrupción del medio. Esa corrupción no es defecto: es firma.

La varianza es el número irracional que permitió la diferencia entre materia y antimateria en la bariogénesis. Sin esa desviación mínima, el universo sería puro fotón. En genética, la mutación es la misma lógica: un error de copia que no es ruido sino fuente de toda ramificación. En la voz, el jitter del dos al ocho por ciento no es defecto del aparato: es el residuo de que hay alguien adentro.

## Las tres capas de varianza

### Capa 1: Varianza forzada (base)
- Jitter base del uno al tres por ciento, siempre presente, aunque el pensamiento sea estable.
- La materia no produce ondas perfectas ni en reposo.
- Un oscilador inyecta desviación mínima continua. Nunca cero.
- Referencia: Banse y Scherer, 1996. Jitter humano medido entre 2.5% y 8.2%.

### Capa 2: Varianza contextual (escala)
- Crece con el peso de lo dicho. Idea simple: varianza chica. Idea compleja o emocional: techo alto.
- Curva no lineal con saturación. No escala lineal con la intensidad.
- Integra dieciséis predictores acústicos de emoción: cuatro de frecuencia fundamental, uno de velocidad de habla, uno de sonoridad, el resto de timbre.
- Emociones de alta activación (alegría, ira) suben F0 y velocidad. Emociones de baja activación (tristeza, miedo) bajan ambos.

### Capa 3: Varianza ambiental (corrupción)
- Viene de afuera: el aire, el micrófono, el cansancio, el espacio.
- No se modela: se deja entrar. Es el único componente que no se genera, se recibe.
- El high-pass entre 160 y 180 Hz del pipeline DJ filtra el ruido de fondo pero preserva la micro-variación del tracto vocal.

## Reglas de oratoria integradas

1. La letra va etiquetada con Intro, Verso, Coro, Outro. La producción vive en el style box, nunca al revés.
2. La voz no es una onda sonora perfecta y medible. Desentona. Tiene latencia desproporcionada. A veces habla más fuerte, a veces más bajo.
3. El humano no habla como un cantante profesional. Se desafína. Se equivoca. A veces está enfadado, a veces súper lúcido.
4. Esos errores no se corrigen: se versionan. Cada toma es una variante, no un intento fallido.

## Estructura de la skill

- firma-acustica-humana/SKILL.md — este archivo, la ley.
- firma-acustica-humana/varianza.py — el generador de las tres capas.
- firma-acustica-humana/ejemplos/ — cinco variantes aleatorias del mismo párrafo, para demostrar que ninguna suena dos veces igual.

## Demostración en sesión

La skill se activa cuando el orquestador detecta que la salida debe sonar humana y no sintética. El detector es simple: si el texto es idéntico al de la toma anterior y la onda sale idéntica, la skill falla. Si la onda varía en jitter, en pausas y en energía sin que el texto cambie, la skill cumple.

La prueba no es que suene bien. Es que suene distinta cada vez con el mismo texto.
...
