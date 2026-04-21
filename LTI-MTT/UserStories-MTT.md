# Product Backlog: Nexus ATS (Next-Gen Recruitment Ecosystem)

Este documento contiene las User Stories definidas para el MVP de Nexus ATS, estructuradas bajo los criterios **INVEST** y estimadas según impacto, urgencia y complejidad.

---

## US-01: Configuración Inteligente de Vacante
**Título:** Generación Asistida de Ofertas con IA Inclusiva

### Historia de Usuario
**Como** Hiring Manager,  
**quiero** utilizar el asistente de IA para generar la descripción de una vacante a partir de un título y benchmark de mercado,  
**para** reducir el tiempo de redacción y asegurar que la oferta sea competitiva e inclusiva.

### Criterios de Aceptación (BDD)
* **Escenario 1: Generación de contenido.**
  * **Dado que** estoy en el formulario de "Nueva Vacante" y he ingresado el título "Senior Backend Engineer".
  * **Cuando** solicito la asistencia de la IA.
  * **Entonces** el sistema debe sugerir un rango salarial basado en el mercado y generar una descripción optimizada para SEO y libre de sesgos.
* **Escenario 2: Validación financiera.**
  * **Dado que** la IA ha sugerido un rango salarial.
  * **Cuando** intento proceder a la validación.
  * **Entonces** el sistema debe consultar vía API con el departamento financiero y marcar el presupuesto como "Aprobado" o "Pendiente".
* **Escenario 3: Publicación externa.**
  * **Dado que** la descripción está aprobada.
  * **Cuando** hago clic en "Publicar".
  * **Entonces** la vacante debe enviarse automáticamente a LinkedIn y otros portales configurados.

**Estimación de Complejidad:** `L (Large)`  
**Evaluación INVEST:** Cumple. Es **Valiosa** y **Testeable**, aunque su tamaño (Small) requiere una integración robusta con APIs externas.

---

## US-02: Cribado y Evaluación Automatizada
**Título:** Clasificación de Candidatos mediante Fit Score Semántico

### Historia de Usuario
**Como** Sistema de Reclutamiento (Nexus ATS),  
**quiero** calcular un "Fit Score" vectorial para cada CV recibido y disparar acciones automáticas,  
**para** filtrar instantáneamente a los candidatos más calificados sin intervención manual inicial.

### Criterios de Aceptación (BDD)
* **Escenario 1: Análisis vectorial del CV.**
  * **Dado que** un candidato ha subido su CV en formato PDF.
  * **Cuando** el motor de IA genera el embedding vectorial.
  * **Entonces** el sistema debe asignar un `ai_fit_score` del 0 al 100 en el perfil de la aplicación.
* **Escenario 2: Automatización de test técnico.**
  * **Dado que** un candidato ha obtenido un `ai_fit_score` > 80%.
  * **Cuando** se guarda el score.
  * **Entonces** el sistema debe enviar automáticamente una invitación por email al test técnico.
* **Escenario 3: Gestión del Talent Pool.**
  * **Dado que** el score es < 80%.
  * **Cuando** se procesa el resultado.
  * **Entonces** el sistema debe mover al candidato al "Talent Pool" y programar un feedback diferido.

**Estimación de Complejidad:** `M (Medium)`  
**Evaluación INVEST:** Cumple. Es **Independiente** y el núcleo **Valioso** del producto.

---

## US-03: Decisión Colaborativa
**Título:** Hub de Decisión Colaborativa en Tiempo Real

### Historia de Usuario
**Como** Reclutador y Hiring Manager,  
**quiero** visualizar un resumen de IA y votar síncronamente sobre los finalistas,  
**para** tomar una decisión de contratación consensuada basada en datos objetivos.

### Criterios de Aceptación (BDD)
* **Escenario 1: Resumen de puntos clave.**
  * **Dado que** accedo al perfil de un finalista.
  * **Cuando** la IA procesa las entrevistas y tests.
  * **Entonces** el sistema debe mostrar un resumen ejecutivo con "Pros" y "Contras".
* **Escenario 2: Feedback en tiempo real.**
  * **Dado que** dos usuarios visualizan el mismo perfil.
  * **Cuando** uno de ellos añade un comentario o calificación.
  * **Entonces** el otro debe ver la actualización instantáneamente vía WebSockets.
* **Escenario 3: Generación de oferta.**
  * **Dado que** hay consenso positivo (votos favorables).
  * **Cuando** se cierra la votación.
  * **Entonces** el sistema debe habilitar la creación de la oferta digital automática.

**Estimación de Complejidad:** `M (Medium)`  
**Evaluación INVEST:** Cumple. Es **Negociable** en cuanto a diseño y altamente **Testeable**.

---


# Matriz de Priorización y Estimación: Nexus ATS

Este documento detalla la evaluación estratégica de las funcionalidades clave del MVP, analizando su valor, urgencia, complejidad y factores de riesgo asociados.

---

## 📊 Matriz de Priorización

| User Story | Impacto & Valor de Negocio | Urgencia (Mercado) | Complejidad / Esfuerzo | Riesgos y Dependencias |
| :--- | :--- | :--- | :--- | :--- |
| **US-01: Configuración Inteligente** | **Alto:** Reduce el *Time-to-Market* de la vacante. Posiciona el producto como IA-First. | **Media:** Valor diferencial alto, pero el usuario puede operar manualmente en fases iniciales. | **Alta (L):** Requiere afinamiento de prompts (LLMs) e integraciones con APIs externas. | **Dependencia:** Estructura de `MainDB` (Company/Job) y acceso a APIs de Finanzas. |
| **US-02: Cribado Automático** | **Crítico:** Es el núcleo de la propuesta. Ahorra hasta un 70% del tiempo operativo del reclutador. | **Muy Alta:** Un ATS sin cribado semántico en 2026 carece de competitividad real. | **Media (M):** Uso de *vector embeddings* y procesamiento asíncrono (Event-Driven). | **Riesgo:** Sesgos algorítmicos o alucinaciones. **Dependencia:** AI Engine y Vector DB. |
| **US-03: Decisión Colaborativa** | **Medio/Alto:** Optimiza la comunicación interna y reduce la pérdida de talento por lentitud. | **Alta:** La fricción Reclutador-Manager es el principal "pain point" detectado. | **Media (M):** Implementación de WebSockets (Collaboration Service) y UI reactiva. | **Riesgo:** Latencia en actualizaciones. **Dependencia:** Flujo de estados derivado de la US-02. |

---

## ⚠️ Análisis de Riesgos y Dependencias Críticas

### 1. Fiabilidad del "Fit Score" (US-02)
* **Riesgo:** El motor de IA podría descartar candidatos aptos debido a formatos de CV no estándar o interpretaciones erróneas (falsos negativos).
* **Mitigación:** Implementar un **"Shadow Mode"** inicial donde la IA sugiere el descarte pero el humano confirma, permitiendo recalibrar el modelo de embeddings.

### 2. Integración Financiera (US-01)
* **Riesgo:** La validación de presupuesto depende de sistemas externos (ERPs) que suelen tener APIs cerradas o complejas.
* **Mitigación:** Desarrollar un módulo de validación manual/interno para el **Tier Startup** y dejar la integración API como una funcionalidad exclusiva del **Tier Enterprise**.

### 3. Rendimiento y Concurrencia (US-03)
* **Riesgo:** La edición colaborativa en tiempo real puede generar conflictos de sobrescritura en las notas de los candidatos.
* **Mitigación:** Utilizar el **Collaboration Service** basado en eventos y WebSockets para asegurar la integridad de los datos mediante bloqueos optimistas.

---

## 🚀 Recomendación del Product Owner

Para el **Sprint 1**, el equipo debe priorizar el desarrollo de la **US-02 (Cribado Automático)**. 

**Justificación:** Es la funcionalidad que resuelve el mayor dolor del usuario y la que presenta la mayor densidad tecnológica (Vector DB + Event Bus). Validar el motor de IA temprano reduce la incertidumbre técnica y permite asegurar la ventaja competitiva de Nexus ATS desde el primer lanzamiento.

---

# Tickets de Trabajo: US-02 Cribado y Evaluación Automatizada

Este documento desglosa la US-02 en tareas accionables para el equipo de desarrollo, siguiendo la metodología ágil.

---

## TICKET-02.1: Pipeline de Ingesta y Vectorización de CVs
**Prioridad:** P1 (Bloqueante)  
**Estimación (Fibonacci):** 5 Story Points  

### Descripción
Implementar el flujo asíncrono para procesar el archivo PDF/Docx del candidato, extraer el texto y generar el embedding vectorial utilizando el motor de IA.

### Criterios de Aceptación
1. **Dado que** un archivo es cargado en S3, **cuando** el `Application Service` publique el evento `CV_UPLOADED`, **entonces** el `AI Engine` debe consumir el mensaje.
2. **Dado que** el texto es extraído con éxito, **cuando** se llame al modelo de embeddings, **entonces** el resultado debe persistirse en la **Vector DB (Pinecone/Weaviate)**.
3. **Dado que** ocurre un error en el parseo, **cuando** el sistema falla, **entonces** debe reintentar 3 veces antes de marcar la aplicación con estado `MANUAL_REVIEW_REQUIRED`.

---

## TICKET-02.2: Algoritmo de Scoring y Matching Semántico
**Prioridad:** P1 (Crítico)  
**Estimación (Fibonacci):** 3 Story Points  

### Descripción
Desarrollar la lógica que compara el embedding del candidato contra los requerimientos vectorizados de la vacante (`JobPosition`) para generar el **Fit Score**.

### Criterios de Aceptación
1. **Dado que** existe un embedding de candidato y uno de vacante, **cuando** se ejecute la búsqueda por similitud de coseno, **entonces** el sistema debe retornar un valor normalizado de 0 a 100.
2. **Dado que** el score es calculado, **cuando** finaliza el proceso, **entonces** se debe actualizar el campo `ai_fit_score` en la tabla `APPLICATION` de PostgreSQL.
3. **Dado que** el candidato ya tiene un score previo para la misma empresa, **cuando** aplica a una nueva vacante, **entonces** el sistema debe recalcular el score basado específicamente en el nuevo JD.

---

## TICKET-02.3: Motor de Reglas y Disparadores Automáticos
**Prioridad:** P2 (Importante)  
**Estimación (Fibonacci):** 2 Story Points  

### Descripción
Configurar el `Workflow Engine` para ejecutar acciones automáticas basadas en los umbrales de puntuación definidos.

### Criterios de Aceptación
1. **Dado que** el `ai_fit_score` es > 80, **cuando** el estado cambie a `SCREENED`, **entonces** el sistema debe disparar un evento para el envío de invitación al test técnico.
2. **Dado que** el score es < 80, **cuando** se procese el descarte, **entonces** se debe mover la postulación a la fase `TALENT_POOL`.
3. **Dado que** un Reclutador cambia manualmente el umbral de una vacante, **cuando** se guarda el cambio, **entonces** el sistema debe re-evaluar solo a los candidatos en estado "Pendiente".

---

## TICKET-02.4: Notificaciones Automatizadas y Diferidas
**Prioridad:** P3 (Experiencia de Usuario)  
**Estimación (Fibonacci):** 1 Story Point  

### Descripción
Implementar el servicio de mensajería para comunicar los resultados a los candidatos, incluyendo el retraso de cortesía para rechazos.

### Criterios de Aceptación
1. **Dado que** un candidato es seleccionado para test, **cuando** el trigger se activa, **entonces** se debe enviar un email con el link único del test en menos de 5 minutos.
2. **Dado que** un candidato es rechazado por score bajo, **cuando** el trigger se activa, **entonces** el email de notificación debe encolarse para ser enviado exactamente 48 horas después.
3. **Dado que** el candidato responde al email, **cuando** llega el mensaje, **entonces** este debe quedar registrado como una `INTERACTION` en el perfil del candidato.

---

## Resumen de Carga del Sprint (US-02)
* **Total Story Points:** 11 pts.
* **Foco Principal:** Backend e Infraestructura de IA.
* **Dependencias:** Requiere que el `Event Bus` y la `Vector DB` estén aprovisionados en el entorno de Staging.