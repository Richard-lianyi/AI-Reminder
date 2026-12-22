# AI Reminder

A small reminder app with a FastAPI backend, SQLite storage and a single-page web UI. It is the groundwork for an assistant that will schedule reminders from plain language. **The AI part is not built yet.** What works today is the reminder engine underneath.

<img src="docs/screenshot.png" width="450" alt="The app with a form for adding a reminder and a list of pending reminders">

## How it works

```mermaid
stateDiagram-v2
  direction LR
  [*] --> Pending: add
  Pending --> Notified: scheduled time reached
  Notified --> Completed: mark as done
  Pending --> Completed: mark as done
```

A separate checker process looks for due reminders once a minute, prints them to its console and marks them as notified. Being notified and being done are separate states, so a reminder that has fired stays on the list until you complete it.

## Run it

Requires Python 3.

```bash
pip install -r requirements.txt
python -m uvicorn main:app --reload    # terminal 1: API and web page
python reminder_checker.py             # terminal 2: marks due reminders
```

Open <http://127.0.0.1:8000>. The page expects the API on port 8000.

On Windows, `start.bat` launches everything at once. `stop.bat` ends **every** running Python process, not only this app's.

## API

| Method | Path | Purpose |
| --- | --- | --- |
| `POST` | `/add?task=…&time=YYYY-MM-DD HH:MM` | Add a reminder |
| `GET` | `/list` | Pending reminders |
| `GET` | `/notified` | Reminders that have fired |
| `GET` | `/completed` | Completed reminders |
| `PUT` | `/complete/{id}` | Mark as done |
| `DELETE` | `/delete/{id}` | Delete |

FastAPI also serves interactive API docs at `/docs`.

## Code

| File | Contents |
| --- | --- |
| [`main.py`](main.py) | API routes, serves the web page |
| [`database.py`](database.py) | Creates and upgrades the SQLite table |
| [`reminder_checker.py`](reminder_checker.py) | Background check for due reminders |
| [`index.html`](index.html) | Web UI |

## Next steps

- [ ] Natural-language input ("remind me to call the bank tomorrow at 3")
- [ ] Browser notifications
- [ ] Editing reminders

## Author

Richard Chen
