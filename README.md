# IT Quiz Application

A two-person team quiz built with Flask, a TCP question service and MySQL. Each round draws 25 questions from a shared pool.

## Quiz flow

| Stage | What happens |
| --- | --- |
| Registration | The application checks both phone numbers against prior team entries. |
| Question selection | A TCP client receives a JSON question bank and randomly samples 25 questions. |
| Quiz | Flask tracks the current question and score in the session. |
| Results | The application stores the team and score in MySQL and renders the result page. |

## Local development

Start with [app.py](app.py) for the routes and [requirements.txt](requirements.txt) for the dependencies.

```bash
git clone https://github.com/yashdharmal21/IT-Quiz-Application.git
cd IT-Quiz-Application
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

Before starting the app, configure a local MySQL database named `quiz_event` with a `Student_record` table matching `save_score`. Point `fetch_questions` at a running question server that sends a JSON array of at least 25 entries and closes the connection. Set `QUIZ_SERVER_HOST` and `QUIZ_DB_HOST` if the question service or MySQL runs outside localhost. Set `QUIZ_DB_USER` and `QUIZ_DB_PASSWORD` to your local development credentials. Set `QUIZ_SECRET_KEY` to keep sessions valid across restarts. Otherwise the app generates a fresh key at startup.

Run `python app.py` and visit [localhost on port 5001](http://127.0.0.1:5001).

## Manual checks

Use fictional team data. Complete a round, check the stored score, then try registering another team with either of the earlier phone numbers. The second registration should be rejected.
