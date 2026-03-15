# API Contract

## GET /api/health

### Response

```json
{
  "status": "ok"
}

```json

### POST /api/planner/parse

{
  "weekText": "Lunes reunión con Carlos de 8 a 9 am. Martes estudiar de 7 a 8 pm.",
  "timeZone": "America/Costa_Rica",
  "referenceDate": "2026-03-14"
}

#### Response

```json
{
  "events": [
    {
      "localId": "evt-1",
      "title": "Reunión con Carlos",
      "date": "2026-03-16",
      "startTime": "08:00",
      "endTime": "09:00",
      "description": "",
      "location": "",
      "isDeleted": false
    }
  ],
  "warnings": []
}

```json

#### Request

'''json
{
  "timeZone": "America/Costa_Rica",
  "events": [
    {
      "localId": "evt-1",
      "title": "Reunión con Carlos",
      "date": "2026-03-16",
      "startTime": "08:00",
      "endTime": "09:00",
      "description": "",
      "location": "",
      "isDeleted": false
    }
  ]
}


### Response
{
  "createdCount": 1,
  "createdEvents": [
    {
      "localId": "evt-1",
      "googleEventId": "abc123",
      "htmlLink": "https://calendar.google.com/..."
    }
  ],
  "errors": []
}


## `docs/006-frontend-structure.md`

```md
# Frontend Structure

## Stack

- React
- TypeScript
- Vite

## Estructura propuesta

```text
frontend/
  src/
    components/
    pages/
    services/
    types/
    App.tsx
    main.tsx