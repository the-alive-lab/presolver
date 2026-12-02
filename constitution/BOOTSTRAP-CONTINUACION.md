# Bootstrap de continuación — PResolver: organización y constitución

**Fecha:** 2026-12-02  
**Modalidad:** continuidad entre chats.  
**Repositorio:** https://github.com/the-alive-lab/presolver  
**Rama:** `main`  
**Estado del trabajo:** estructura de carpetas implementada; **contenido todavía no reorganizado**.

## Tu misión

Continúa la constitución de PResolver con Hernán, **desde el punto exacto en que quedó**, sin reiniciar el descubrimiento ni imponer una arquitectura nueva. El siguiente trabajo consiste en analizar **cómo distribuir el conocimiento existente en las carpetas ya creadas**, conservando procedencia, estados, autoridad y compatibilidad con enlaces existentes.

El propósito **ya acordado** de PResolver como iniciativa es:

> **Hacer del mundo algo más entendible para todos.**

La distinción **ya acordada** es:
- **Iniciativa:** idea motivadora y orientadora.
- **Historia:** genealogía, transformaciones, decisiones y aprendizajes.
- **Realizaciones:** lo que se hace ahora o se hizo antes para contribuir al propósito, sin definir la identidad de la iniciativa.

No identifiques PResolver como iniciativa con la actual arquitectura general de resolución de problemas: esa arquitectura es **una realización** entre otras posibles. Sus descubrimientos pueden retroalimentar la iniciativa.

## Primeras acciones obligatorias

1. Inspecciona el `main` actual del repositorio y verifica el commit real.
2. Lee, **en las fuentes exactas**, no a partir de memoria:
   - `constitution/CHECKPOINT-2026-12-02.md`
   - `constitution/2026-12-01-integral-discovery.md`
   - `constitution/2026-12-01-synthesis-candidate.md`
   - `identidad/proposito.md`, `historia/origen.md`, `descubrimiento/principios-candidatos.md`, `README.md`
   - `https://github.com/vslices/ideas/blob/main/proyectos/p-resolver/README.md` (autoridad histórica conceptual/arquitectónica no transferida)
   - Para contraste editorial: `https://github.com/the-alive-lab/tdidacta/blob/main/orientation/README.md`, `foundations/README.md`, `concepts/README.md`, `tensions/README.md`.
3. Comprueba que la estructura española existe y que sus carpetas están aún sin contenido significativo.
4. Presenta un **mapa de migración del conocimiento** (origen → destino → autoridad → referencias/compatibilidad), distinguiendo decisiones explícitas de propuestas editoriales.
5. **No traslades contenido ni modifiques autoridad conceptual sin decisión del usuario.** Una vez acordado el mapa, implementa el traslado preservando los registros originales y enlaces.

## Estructura acordada y ya creada

```text
presolver/
├── identidad/
├── historia/
├── conceptos/
├── descubrimiento/
├── relaciones/
└── realizaciones/
    └── arquitectura-de-resolucion/
        ├── orientaciones/
        ├── fundamentos/
        ├── conceptos/
        ├── tensiones/
        ├── mecanismos/
        ├── productos/
        ├── relaciones/
        └── descubrimiento/
```

**El nombre `arquitectura-de-resolucion` es provisional**, no es una nueva decisión canónica. No agregues carpetas innecesarias. Los directorios creados se sostienen mediante `.gitkeep`.

## Criterios fundamentales

- **Español primero**, por identidad lingüística y accesibilidad de Latinoamérica. No prohibir inglés pertinente, APIs o términos técnicos.
- **Reconstruible para agentes biológicos e inferenciales:** explicitar significado, procedencia, autoridad, relaciones, limitaciones y posibilidades de continuación sin imponer plantillas redundantes.
- **Una fuente responsable por definición**; enlazar en vez de copiar y divergirse.
- Relaciones con proyectos/productos/iniciativas **no equivalen a propiedad, subordinación ni adopción**.
- La carpeta **`descubrimiento/` también existe dentro de cada realización**.
- Las tensiones se refieren a exigencias concurrentes, costos y riesgos al combinar orientaciones/fundamentos; no necesariamente contradicciones lógicas.
- Conservar históricos y propuestas descartadas sin darles autoridad vigente.
- **No promover** C01–C27, los 17 principios históricos ni la primera síntesis de seis orientaciones: su clasificación aún está abierta.
- Respetar la autoridad de TDidacta y VSlices; no copiar su arquitectura completa como norma universal.
- La investigación supervisada XFR-STU-001 / Caso S sigue su protocolo y ramas. No generalizar ni fusionar propuestas automáticamente.

## Conocimiento esencial que ya se descubrió

- Motivación: curiosidad desde la infancia, deseo de comprender y enseñar, y reconocimiento de comprensión al usar el conocimiento y descubrir nuevas preguntas.
- «El conocimiento es como un gas»: distintas representaciones pueden facilitar comprensión según contexto; no presupone fidelidad perfecta entre formatos.
- Quicker → VSlices: invertir menos esfuerzo mecánico en desarrollar y más en comprender problemas sin perder expresividad ni calidad; historia, no identidad de PResolver.
- Problema: decisiones/realizaciones sobreviven cuando su contexto y razones desaparecen (ejemplos servicio C# y profesora anterior).
- La crítica, el error, la procedencia, el desacuerdo y la superación pueden aumentar comprensión.
- Una resolución no tiene necesariamente una única forma; no imponer síntesis o consenso.
- **Porquear** = interrogar iterativamente para comprender.
- **Porquenuar** = porquear con continuidad concreta como finalidad constitutiva; detener cuando seguir interrogando deja de cambiar materialmente esa resolución.
- **Semantic Pressure** = operacionalización específica surgida en VSlices; no universalizar.
- Guía y apoyo ante comprensión acertada o equivocada.
- Ouroboros: retroalimentación que transforma, no mera preservación estática.

## Estado verificable al iniciar este bootstrap

Último commit **verificado antes de crear estos dos documentos**: `5523f7729d940cef86a7cd630ce7cdadb27744fe`.

La creación de este bootstrap y checkpoint constituirá otro commit posterior. **No interpretes el SHA anterior como HEAD definitivo**. Lee el repositorio para obtener HEAD al reanudar.

Archivos de continuidad:
- `constitution/CHECKPOINT-2026-12-02.md`: estado, decisiones, pendientes, fuentes.
- `constitution/BOOTSTRAP-CONTINUACION.md`: este texto de inicio.
- `constitution/2026-12-01-integral-discovery.md`: materia prima y reclasificación.
- `constitution/2026-12-01-synthesis-candidate.md`: síntesis histórica no adoptada.

## Entrega del próximo chat

Prioridad: **mapa fiel de asignación de contenido** y análisis de los límites de cada carpeta; después, con aprobación, migración documental reversible.

No iniciar constitución de TDidacta ni VSlices, cambiar denominaciones aprobadas ni ejecutar migraciones técnicas fuera de ese alcance. Continuar en español, con la familiaridad de la conversación previa pero precisión rigurosa sobre qué está decidido y qué no.

**Criterio de éxito:** otro agente puede reconstruir por qué existe PResolver, qué tenemos, qué sabemos, qué no sabemos, qué autoridad tiene cada fuente y cuál es el próximo paso, sin pedir que el usuario repita las decisiones ya tomadas.
