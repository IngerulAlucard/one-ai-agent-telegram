# Resumen de clases

## ONE | Inmersión Agentes de IA

Este documento contiene un resumen de los temas trabajados durante las clases de la inmersión **ONE | Inmersión Agentes de IA**.

---

## Clase 1 - Resumen

Durante la primera clase se trabajó con los conceptos base para construir un agente de inteligencia artificial utilizando información contextual.

### Temas vistos

- Usamos **RAG** en la práctica.
- Transformamos documentos usando **embeddings**.
- Creamos un flujo de ingestión de datos llamado **Load Data Flow**.
- Estructuramos un agente con **n8n**.
- Permitimos que la IA respondiera con base en un contexto real.

### Aprendizaje principal

En esta clase comprendimos cómo un agente de IA puede utilizar documentos como fuente de información para generar respuestas más precisas y contextualizadas. También se revisó cómo los embeddings permiten representar la información para que pueda ser buscada y utilizada por el modelo.

---

## Clase 2 - Resumen

En la segunda clase se trabajó con la integración de datos estructurados y no estructurados dentro del agente de IA.

### Temas vistos

- Vimos la diferencia entre datos estructurados, como **SQL**, y datos no estructurados, como los usados en **RAG**.
- Integramos el agente con una base de datos, en este caso **MySQL**.
- Personalizamos respuestas con datos reales del usuario.
- Usamos IA para completar parámetros dinámicamente con **$fromAI**.
- Combinamos **RAG + SQL** para tomar decisiones más inteligentes.

### Nota

Como alternativa también se mencionó el uso de **PostgreSQL** con **Neon Tech** o **Supabase**.

### Aprendizaje principal

En esta clase aprendimos cómo conectar un agente de IA con una base de datos para consultar información real del usuario. También vimos cómo combinar respuestas basadas en documentos con consultas SQL, logrando que el agente tome decisiones más útiles y personalizadas.

---

## Clase 3 - Resumen

En la tercera clase se llevó el agente a un entorno más práctico mediante la conexión con Telegram.

### Temas vistos

- Conectamos nuestro agente a **Telegram**.
- Estructuramos un flujo con **Webhook** y mensajes.
- Implementamos **guardrails**, es decir, filtros inteligentes.
- Gestionamos memoria por usuario usando **session ID**.
- Llevamos nuestro agente al mundo real.

### Aprendizaje principal

En esta clase aprendimos a conectar el agente con Telegram para que pudiera recibir y responder mensajes desde una aplicación real. También se trabajó con memoria por usuario y filtros inteligentes para mejorar la seguridad, el control y la calidad de las respuestas generadas.

---

## Pruebas con prompts

Durante el curso también realizamos pruebas con diferentes prompts para detectar posibles vulnerabilidades en el comportamiento del agente.

Estas pruebas ayudaron a identificar cómo podía reaccionar el agente ante instrucciones ambiguas, intentos de manipulación o solicitudes fuera del comportamiento esperado.

El objetivo fue mejorar la seguridad del agente mediante el uso de **guardrails**, validaciones y filtros inteligentes.

---

## Conclusión

La inmersión permitió comprender de forma práctica cómo se construye un agente de inteligencia artificial conectado a herramientas reales.

A lo largo de las clases se trabajó con automatización, RAG, embeddings, bases de datos, memoria por usuario, conexión con Telegram y pruebas de seguridad mediante prompts.

Este proyecto ayudó a reforzar conocimientos sobre inteligencia artificial aplicada y automatización de flujos con herramientas como **n8n**, **Cohere**, **Telegram** y bases de datos.