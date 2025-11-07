# Basic architectural principles

The `openprescribing` Django project is split into two apps: `datastore` and `webapp`.


## `datastore`

This is responsible for fetching, ingesting and querying prescribing data and all related metadata. Note that "querying" here involves any not just issuing SQL queries but also any heavy number crunching required to make the results useful. It doesn't do anything related to the web frontend, or with managing users or sending emails etc. 

It manages its own data across two database files stored on disk:

 * **A SQLite database**<br>
   This is a vanilla SQLite database managed by Django in the normal way with normal Django models.

 * **A DuckDB database**<br>
   This contains all the practice-level data (prescribing and list size). Due to the data volumes we need to use DuckDB to be able to store and query this data efficiently. However DuckDB has a some downsides compared to SQLite. In particular, while it allows for multiple readers it does not allow for a writer and reader to be simultaneously connected. This means that updating the data require us to build a new database file and swap it into place. So we use SQLite where we can and DuckDB where we have to.

DuckDB has a feature whereby multiple database files, including SQLite files, can be ATTACHed and queried together as if they were a single database. This allows us to present the prescribing data and all the other metadata from SQLite behind a single, unified SQL interface.

Only the `datastore` app can write to these databases. This should happen relatively infrequently (hourly, at most; for many data sources: weekly or monthly) and only when there is new data to ingest.

We may decide to back these up somewhere, but in principle they can always be fully rebuilt from previously fetched data (assuming that itself is backed up somewhere).

Because these databases only contain public data there is no issue copying them to developer laptops for debugging or development purposes.


## `webapp`

This is responsible for everything else which includes the web frontend, rendering charts, managing alert subscriptions and sending emails.

It has its own database which can run on any reasonable RDBMS (e.g. Postgres) and stores user data, alert subscriptions, saved searches etc.

The `webapp` has read-only access to the `datastore` databases. This is both via the standard Django mechanisms of importing models from `datastore` and running ORM queries, and also via any methods which the `datastore` app makes available for interacting with the data in DuckDB.

This should be regularly backed up and, as it may contain user PII, treated with appropriate sensitivity.


## Fetching and ingesting

Fetching and ingesting data is solely the concern of the `datastore` app. We treat these as separate steps: fetching involves pulling in data from an external source and persisting it to disk in an appropriate format; ingesting involves processing that data and writing it into the database.

We will have many different fetchers and ingestors. We'd expect them _mostly_ to line up one-to-one but not completely: there will be ingestors which use data fetched from multiple sources, or multiple different ingestors using the same fetched data.

As an example, we might have code that looks like this:
```
openprescribing/
    datastore/
        fetchers/
            prescribing.py
            list_size.py
            bnf_codes.py
        ingestors/
            prescribing.py
            bnf_codes.py
```

Each file in `fetchers/` defines a `fetch()` function; each file in `ingestors/` defines an `ingest()` function.

They are invoked by management commands, e.g.:

    ./manage.py fetch prescribing
    ./manage.py ingest prescribing

Both fetchers and ingestors should follow some common key principles:

 * If there is no new data to fetch or ingest then they should do nothing (i.e not modify any state).
 * If they do modify state (i.e. download a file or update the database) they must do so atomically (i.e. completely and successfully or not at all).
 * They should determine whether there is any work to be done as quickly and cheaply as possible so that it's reasonable to just run all of them regularly.
 * They should use the standard Python logging methods to report on their activity.
 * They should consistently log at level `INFO` when reporting on actual work being done and `DEBUG` when they are checking if there is work to be done. This allows us to run them in a "cron friendly" mode where they output nothing at all if there is nothing to do.

### Fetchers

... to be continued ...




