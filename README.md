# ONE | Agente de IA conectado a Telegram
Proyecto realizado por Angelica Flores como parte de la formación ONE | Inmersión Agentes de IA.

Proyecto desarrollado durante el curso **ONE | Inmersión Agentes de IA**, donde se construyó un agente de inteligencia artificial utilizando flujos automatizados, conexión con Telegram, memoria por usuario, base de datos, RAG, embeddings y pruebas de seguridad mediante prompts.

## 📌 Descripción

Este proyecto consiste en la creación de un agente de IA capaz de interactuar con usuarios a través de Telegram, procesar mensajes, consultar información, utilizar memoria por sesión y responder de manera contextualizada.

Durante la inmersión se trabajó paso a paso en la construcción del flujo, integrando herramientas de automatización y servicios de inteligencia artificial para comprender cómo se estructura un agente funcional en un entorno práctico.

## 🚀 Tecnologías utilizadas

- **n8n** para la creación y automatización de flujos.
- **Telegram Bot API** para la interacción con usuarios.
- **Cohere** para el uso de modelos de inteligencia artificial.
- **RAG** para trabajar con información contextual.
- **Embeddings** para representar y buscar información de forma semántica.
- **Base de datos** para almacenar información y memoria por usuario.
- **Railway** para despliegue o servicios relacionados.
- **Guardrails** para mejorar la seguridad y control de respuestas.

## 🧠 Conceptos trabajados

Durante el curso se abordaron temas como:

- Creación de agentes de IA.
- Automatización de flujos con n8n.
- Conexión entre IA y Telegram.
- Uso de memoria por usuario.
- Diferencia entre datos estructurados y no estructurados.
- Implementación de RAG.
- Uso de embeddings para búsqueda semántica.
- Consultas a base de datos.
- Aplicación de filtros y guardrails.
- Pruebas con prompts para detectar posibles vulnerabilidades.

## 🛠️ Funcionamiento general

El flujo principal permite que un usuario envíe un mensaje desde Telegram.  
Ese mensaje es recibido por el bot y procesado mediante un flujo automatizado en n8n.

Después, el sistema puede:

1. Identificar al usuario.
2. Consultar memoria o información previa.
3. Procesar el mensaje con un modelo de IA.
4. Aplicar reglas de seguridad o validación.
5. Generar una respuesta contextualizada.
6. Enviar la respuesta nuevamente al usuario en Telegram.

## 🔐 Pruebas de seguridad

Como parte del aprendizaje, se realizaron pruebas con distintos prompts para identificar posibles vulnerabilidades en el comportamiento del agente.

Estas pruebas permitieron observar cómo el agente respondía ante instrucciones ambiguas, intentos de evasión o solicitudes fuera del comportamiento esperado.

El objetivo fue mejorar la seguridad del flujo mediante el uso de filtros, validaciones y guardrails.

## 📷 Evidencias del proyecto

En este repositorio se pueden incluir capturas de los flujos realizados durante las clases, así como resúmenes del avance por día.

Ejemplos de evidencias:

- Flujo de conexión con Telegram.
- Flujo de procesamiento del mensaje.
- Flujo con memoria por usuario.
- Flujo con base de datos.
- Flujo con RAG y embeddings.
- Pruebas de prompts para detectar vulnerabilidades.

## 📚 Aprendizajes obtenidos

Este proyecto me permitió comprender mejor cómo funcionan los agentes de IA en un entorno práctico.

Algunos de los principales aprendizajes fueron:

- Cómo conectar un agente de IA con una aplicación externa como Telegram.
- Cómo estructurar flujos automatizados con n8n.
- Cómo utilizar memoria para personalizar respuestas.
- Cómo aplicar RAG para mejorar el contexto de las respuestas.
- Cómo trabajar con embeddings.
- Cómo usar bases de datos dentro de un flujo de IA.
- Cómo realizar pruebas para detectar vulnerabilidades en prompts.
- Cómo aplicar medidas básicas de seguridad en agentes inteligentes.

## 🙌 Agradecimientos

Agradezco especialmente a:

- **Christian Paul Velasco Algaranaz**
- **Eric Monné Fraga de Oliveira**
- **Giovani Polonio Ticianelli**

Por guiarnos paso a paso durante la inmersión y enseñarnos todo lo necesario para construir, comprender y mejorar agentes de inteligencia artificial aplicados a casos reales.

También agradezco a **Alura Latam**, **Oracle Next Education** y a la comunidad que acompañó este proceso de aprendizaje.
