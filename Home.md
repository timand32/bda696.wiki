# A few notes

There's some general usage instructions in the [README](https://github.com/timand32/bda696).

## Docker

My Docker setup is pretty simple. 

I use MariaDB's default docker-compose service with a volume. 

Everything else is ran from the `final-project` service. The service enters by running [`wait-for-it.sh`](https://github.com/vishnubob/wait-for-it), which save me from having to write my own script that waits for the database service to finish setting up. `run.sh` is ran once the database is ready, and does the following:

1. Creates the database if it doesn't exist from the .sql files in ./scripts/sql.
2. Runs main.py, which will produce the reports in ./docker-output/

## table `mlb_games`

Early on I made a table that filters out all games featuring a non-MLB team (from joining a list of MLB teams). These eliminated only about 100 of the 16,000 games, so I am unsure if it was a necessary step.
