# Daily Control Tower

**A one-page command center for a lawyer's day: live Google Calendar agenda, checklists parsed from calendar events, tasks in an Eisenhower matrix or Kanban, a hub of AI projects with copyable master prompts, and a searchable prompt library.**

*Torre de Control: tablero diario para la práctica legal. Resumen en español al final.*

![Panel](captura-panel.png)

Open [`index.html`](index.html) in any browser. Outside claude.ai it runs in **demo mode** with fictitious tasks, projects and calendar events; tasks you add are saved in your browser.

## What it does

| Area | Detail |
| --- | --- |
| KPIs | Pending tasks and minutes queued, active projects, completion rate, and a self-reported focus level |
| Agenda | Today's events from Google Calendar through the MCP connector, with free gaps of 30+ minutes and the current event highlighted; refreshes every 5 minutes |
| Checklists from the calendar | Lines written as `- [ ]` in an event description become pending items of the day, merged with the board's own tasks |
| Tasks | Eisenhower matrix (urgent × important) or Kanban (to do, in progress, blocked, done) with drag and drop; filter by context: legal, teaching, operations |
| AI project hub | Each project shows its phase, last prompt, files and linked tasks, and copies its master prompt with one click |
| Prompt library | Reusable prompts for contract review, alternative clauses, case-law summaries, client replies and class cases, with search |
| Connector errors | A specific message for each connector state (re-authentication, missing connector, policy block, permissions) instead of a blank panel |

## How it is built

One HTML file with vanilla JavaScript and CSS, dark and light themes. In production it runs as a Claude artifact and reads Google Calendar with `window.claude.use('mcp')` and `watchTool('Google Calendar', 'list_events', …)`, with caching and timed refresh. Outside claude.ai the agenda falls back to fictitious events, so the whole board can be explored.

## Privacy

The demo replaces my real projects, tasks and prompts with professional examples. No calendar data is stored in the file.

## Resumen en español

Tablero de una página para organizar el día: agenda en vivo de Google Calendar, pendientes que se leen de las casillas `- [ ]` de los eventos, tareas en matriz de Eisenhower o Kanban, centro de proyectos de IA con su prompt maestro y biblioteca de prompts. Fuera de claude.ai abre en modo demostración con datos ficticios.

---
Roberto Calderón · Abogado de la República de El Salvador
