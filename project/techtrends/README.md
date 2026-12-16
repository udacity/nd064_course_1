# TechTreds Web Application

This is a Flask application that lists the latest articles within the cloud-native ecosystem.

## Run 

To run this application there are 2 steps required:

1. Initialize the database by using the `python init_db.py` command. This will create or overwrite the `database.db` file that is used by the web application.
2.  Run the TechTrends application by using the `python app.py` command. The application is running on port `3111` and you can access it by querying the `http://127.0.0.1:3111/` endpoint.

## Metrics

`GET /metrics` returns HTTP 200 with JSON containing `post_count`, the current
number of posts in the database, and `db_connection_count`, the total number of
successful connections opened by the application process. This includes the
connection used by the metrics request itself. The connection count resets when
the process restarts and is tracked separately for each worker process.

## Logging

Python logging is configured at the `DEBUG` level and writes to STDOUT. Each log
line includes a timestamp, severity, logger name, and message. The application
logs article retrieval and creation with the article title, missing articles
returned as HTTP 404, and visits to the About Us page.
