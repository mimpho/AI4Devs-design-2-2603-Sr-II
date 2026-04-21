# Prompts

## Prompt #0
Actúa como un Product Owner senior con experiencia en metodologías ágiles.

A partir de la siguiente documentación de proyecto, genera 3 User Stories, una por cada caso de uso especificados en el punto 2, que cumplan los criterios INVEST. Para cada una incluye:
- Título descriptivo
- Historia en formato "Como [rol], quiero [acción], para [beneficio]"
- 3 criterios de aceptación en formato BDD (Dado que/Cuando/Entonces)
- Estimación de complejidad (S/M/L)
- Evaluación breve contra INVEST

[Documentación del proyecto](LTI-MTT.md)

### Iteración Prompt #0
Genera un markdown con las 3 user stories en formato markdown real, para poder guardarlo en un archivo .md

## Prompt #1
Considera el backlog de producto creado anteriormente para nuestro proyecto Nexus ATS.
Estima por cada item en el backlog (genera una tabla markdown):
- Impacto en el usuario y valor del negocio.
- Urgencia basada en tendencias del mercado y feedback de usuarios.
- Complejidad y esfuerzo estimado de implementación.
- Riesgos y dependencias entre tareas.

### Iteración Prompt #1
Genera el markdown listo para copiar y pegar en un archivo .md de la "Matriz de Priorización y Estimación: Nexus ATS"

## Prompt #2
A partir de la user story "US-02: Cribado Automático", genera los tickets de trabajo con criterios de aceptación, estimación en story points basándote en el método de Fibonacci y sugiere prioridad basándote en la matriz de priorización generada anteriormente