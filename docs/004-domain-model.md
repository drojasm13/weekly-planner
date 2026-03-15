# Domain Model

## Entidades principales

### DraftEvent

Representa un evento en estado borrador antes de ser creado en Google Calendar.

Campos propuestos:

- `localId`
- `title`
- `date`
- `startTime`
- `endTime`
- `description`
- `location`
- `isDeleted`

### ParseWeekRequest

Entrada para analizar la semana.

Campos propuestos:

- `weekText`
- `timeZone`
- `referenceDate`

### ParseWeekResponse

Resultado del parseo.

Campos propuestos:

- `events`
- `warnings`

### CreateCalendarEventsRequest

Entrada para crear eventos en Google Calendar.

Campos propuestos:

- `timeZone`
- `events`

### CreateCalendarEventsResponse

Resultado de la creación en Calendar.

Campos propuestos:

- `createdCount`
- `createdEvents`
- `errors`