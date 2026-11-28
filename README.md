# HealthCore: respuesta a RFPs con un sistema multiagente

Proyecto final del Programa Superior en AI Engineering de 4Geeks Academy (abril a noviembre de 2026).

HealthCore es una empresa ficticia: una red de 12 clínicas en EE. UU. y Reino Unido. Cuando un cliente le manda una RFP (una petición de propuesta), alguien tiene que leer el PDF, repartir las preguntas entre los departamentos, redactar cada parte, revisarla y montar la propuesta final. Este sistema hace ese recorrido completo, desde el PDF hasta la propuesta aprobada, y deja las decisiones importantes en manos de personas.

## Cómo funciona

```
PDF de la RFP
  │
  ▼
1. Recepción (LangGraph)
   PDF → Markdown → filtro de datos de pacientes (PHI) → ¿es una RFP? (LLM) → reparto por departamento
  │
  ▼
2. Redacción y evaluación (LangGraph, un subgrafo por departamento en paralelo)
   redactar → 3 evaluadores (legibilidad, relevancia, cumplimiento) → juez → reintentar o aprobar
  │
  ▼
3. Aprobación humana (LangGraph + checkpointer en PostgreSQL)
   cada responsable aprueba, pide cambios o rechaza su sección; pausar a uno no bloquea a los demás
  │
  ▼
Propuesta final, generada sola cuando aprueban todos
```

Las tareas largas corren en segundo plano con Celery y Redis. El backoffice en Next.js muestra el progreso de cada ticket en vivo.

## Decisiones de diseño

- **Los datos de pacientes nunca llegan a un modelo.** Si el PDF contiene PHI, el filtro (código, no prompt) lo detecta antes de cualquier llamada al LLM y el ticket se descarta.
- **El cumplimiento va en código determinista.** Las reglas de BAA y DPA (HIPAA y UK GDPR) se comprueban con reglas fijas, no pidiéndoselo al modelo.
- **Cada sección se evalúa antes de que la vea una persona.** Tres evaluadores con salidas validadas en Pydantic (uno de reglas, uno con LLM como juez y uno de legibilidad) deciden si el borrador pasa o se reescribe con su feedback.
- **Human-in-the-loop por departamento.** Cada rama del grafo se pausa con `interrupt()` y su estado se guarda en PostgreSQL, así que el proceso aguanta reinicios y cada responsable decide a su ritmo.

## Otras piezas del proyecto

- **Agente conversacional** con LangGraph: herramientas, memoria, guardrails y chat por WebSocket.
- **Servidor MCP** propio que expone incidencias e inventario, protegido con OAuth 2.1.
- **RAG** sobre la base de conocimiento de la empresa con Qdrant.
- **API REST** con FastAPI: autenticación con JWT, roles y permisos, telemetría, caché y rate limiting.
- **Endurecimiento del servidor** siguiendo prácticas de seguridad de NIST.

## Stack

Python · LangGraph · LangChain · FastAPI · Pydantic · Celery / Redis · PostgreSQL (Supabase) · Qdrant · MCP · Next.js · TypeScript · Docker Compose · pytest

## Cómo ejecutarlo

```bash
cp .env.example .env     # rellenar las claves (base de datos y proveedor de LLM)
docker compose up --build
```

- API: http://localhost:8000
- Web corporativa: http://localhost:3000
- Backoffice: http://localhost:3001

Redis, el worker de Celery y Qdrant se levantan aparte por nombre: `docker compose up redis worker qdrant`.

## Estructura

```
services/   backend: API, agente, pipelines de RFP, tareas Celery
data/       pipelines de negocio y RAG
mcps/       servidor MCP
uis/        web corporativa y backoffice (Next.js)
tests/      tests con pytest
docs/       diseño de cada módulo (empieza por docs/rfp-intake.md)
```

## Nota

HealthCore y todos sus datos son ficticios. Los pacientes son sintéticos (`P-0001`, etc.) y ninguna prueba usa datos reales.

Autor: Pedro Luis Sánchez Pacheco · [LinkedIn](https://www.linkedin.com/in/pedro-luis-sanchez99)
