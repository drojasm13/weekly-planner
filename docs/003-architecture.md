# Architecture

## Visión general

La solución se compone de:

- Frontend web en React + TypeScript
- Backend API en FastAPI
- Integración con Google OAuth 2.0
- Integración con Google Calendar API
- Hosting del frontend en Firebase Hosting
- Hosting del backend en Google Cloud Run

## Responsabilidades

### Frontend

- Entrada de texto libre
- Visualización del borrador semanal
- Edición manual de eventos
- Confirmación de creación

### Backend

- Parseo del texto semanal
- Validación del modelo de eventos
- Integración con Google Calendar
- Orquestación del flujo de creación

## Diagramas relacionados

- [System Context](./diagrams/system-context.mmd)
- [Container Diagram](./diagrams/container-diagram.mmd)