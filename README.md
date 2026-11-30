#  Asistente Virtual Multifuente (RAG con Agente ReAct)

**Alumno**: Sancho Almenar, Mariano  
**Legajo**: S-5778/9  
**Tecnicatura Universitaria en Inteligencia Artificial | FCEIA - UNR**

---

## Introducción y Propósito del Proyecto

Este proyecto implementa un Asistente Virtual Inteligente capaz de responder preguntas complejas sobre una base de datos heterogénea de productos (reseñas, tickets de soporte, ventas e inventario). El sistema evoluciona de un **Pipeline RAG de tres vías** (Vectorial, Tabular y Grafo) a un **Agente Autónomo** basado en el paradigma ReAct, capaz de razonar y seleccionar la herramienta adecuada para cada consulta.

---

## Entorno de Ejecución e Inicialización

### Requisitos de Infraestructura

El trabajo fue diseñado y optimizado para ejecutarse en el entorno de **Google Colab** con la configuración de **GPU T4**. Esto es esencial para agilizar el proceso de *embedding* masivo de documentos y garantizar una baja latencia en el razonamiento del Agente LLM.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1p3I6xoyyvJFqWY0z67SzGdo6bV_Vakkh?usp=sharing)



### Configuración de APIs 

Las credenciales **no** están incluidas en el código. El notebook las obtiene, en este orden, de:

1. **Secrets de Google Colab** (ícono de la llave 🔑 en el panel izquierdo, habilitando "Acceso al notebook").
2. **Variables de entorno** o un archivo `.env` local.
3. Si no se encuentran, se solicitan de forma interactiva (las contraseñas se ingresan ocultas con `getpass`).

| Nombre | Descripción |
|---|---|
| `GOOGLE_API_KEY` | API Key de Google Gemini |
| `NEO4J_ID` | ID de la instancia de Neo4j AuraDB (ej. `abcd1234`) |
| `NEO4J_USER` | Usuario de AuraDB (por defecto `neo4j`) |
| `NEO4J_PASSWORD` | Contraseña de AuraDB |



### Interfaz Gráfica

Se utilizó Gradio para la interacción con el Agente, sin embargo, en consola se muetra un debug del procesamiento interno del modelo a la hora de generar las respuestas.
