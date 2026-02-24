
# Desarrollo de Aplicaciones con LLM y LangChain

Repositorio oficial del curso práctico **Desarrollo de Aplicaciones con Large Language Models (LLMs)** utilizando **LangChain** y herramientas modernas del ecosistema de Generative AI.

Este proyecto contiene documentación estructurada, ejemplos aplicados y arquitecturas reproducibles para construir aplicaciones reales basadas en LLMs.

🔗 Sitio desplegado:
https://jcamilomacias.github.io/-llm-langchain_APPS/

---

## 🎯 Objetivos

Este repositorio demuestra cómo diseñar, implementar y desplegar aplicaciones modernas con LLMs, incluyendo:

- Arquitecturas RAG (Retrieval-Augmented Generation)
- Integración con bases de datos vectoriales
- Construcción de agentes con herramientas
- Manejo de embeddings y pipelines LLM
- Diseño reproducible de proyectos GenAI
- Buenas prácticas de documentación técnica

Enfoque práctico y orientado a ingeniería.

---

## 🧠 Contenidos Principales

- Introducción a LLMs y LangChain
- Arquitecturas RAG paso a paso
- Embeddings y recuperación semántica
- Agentes con herramientas externas
- Ejemplos de aplicaciones ejecutables
- Flujo de desarrollo con Conda + MkDocs
- Deploy automatizado con GitHub Actions

---

## 🏗 Arquitectura General

### RAG Pipeline

User Query
    ↓
Retriever (Vector Store)
    ↓
Context Augmentation
    ↓
LLM (LangChain Pipeline)
    ↓
Response

### Agent Workflow

User Input
    ↓
LLM Agent
    ↓
Tool Selection
    ↓
External Tool Execution
    ↓
Final Response

---

## ⚙️ Stack Tecnológico

- Python
- LangChain
- OpenAI / LLM APIs
- Embeddings
- Vector Databases
- MkDocs
- GitHub Actions (CI/CD)
- Conda

---

## 🚀 Instalación Local

git clone https://github.com/jcamilomacias/-llm-langchain_APPS.git
cd -llm-langchain_APPS

conda env create -f environment.yml
conda activate llm-langchain-apps

mkdocs serve

---

## 🌍 Despliegue

El sitio se despliega automáticamente mediante GitHub Actions hacia GitHub Pages.

---

## 🎓 Público Objetivo

- Estudiantes de M.Sc en Data Science / AI
- Desarrolladores interesados en GenAI
- Ingenieros que desean implementar RAG y agentes
- Profesores que buscan material estructurado

---

## 📌 Características Diferenciales

✔ Arquitecturas explicadas con claridad  
✔ Ejemplos prácticos reproducibles  
✔ Documentación profesional  
✔ Integración moderna del ecosistema LLM  
✔ Enfoque aplicado  

---

## 📄 Licencia

MIT License

---

## 🤝 Contribuciones

Contribuciones bienvenidas mediante Issues o Pull Requests.

