# Flight Tracker

A small web app for saving and managing flights: add a flight, edit it, delete it, and see them all in one list. I built it during Launch School to practice server-side web development with a relational database, and I wrote the SQL by hand rather than using an ORM.

**Stack:** Ruby, Sinatra, PostgreSQL (`pg` gem), ERB

## What it does

- Lists every saved flight with its airline, flight number, origin, destination and time.
- Adds a flight in two steps: pick the details, confirm them, then name and save the flight.
- Edits and deletes flights.
- Rejects a flight whose origin and destination are the same, and rejects duplicate flight names.

## How it's built

- `schema.sql` has three tables: `airlines`, `airports` and `flights`. Flights reference both of the others through foreign keys.
- `database_persistence.rb` holds all the database access. Every query uses `exec_params` with placeholders, so user input never goes into a SQL string. The flight list is a single query with three joins.
- `flight_tracker.rb` holds the Sinatra routes. Session messages carry feedback between requests.

## Running it

Prerequisites: Ruby 3.2 and PostgreSQL.

```bash
bundle install
createdb flight_tracker
psql -d flight_tracker < schema.sql
```

The schema doesn't include seed data, so add a few airlines and airports first:

```sql
INSERT INTO airlines (name) VALUES ('Air Canada'), ('Delta');
INSERT INTO airports (name) VALUES ('YUL'), ('JFK'), ('LAX');
```

Then start the app:

```bash
ruby flight_tracker.rb
```

It runs at `http://localhost:4567`.
