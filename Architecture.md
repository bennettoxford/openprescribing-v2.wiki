# Basic architectural principles

The `openprescribing` Django project is split into two apps: `data` and `web`.


## The `data` app

This is responsible for fetching, ingesting and querying prescribing data and all related metadata. Note that "querying" here involves not just issuing SQL queries but also any heavy number crunching required to make the results useful. It doesn't do anything related to the web frontend, or with managing users or sending emails etc. 

It manages its own data across two database files stored on disk:

 * **A SQLite database**<br>
   This is a vanilla SQLite database managed by Django in the normal way with normal Django models.

 * **A DuckDB database**<br>
   This contains all the practice-level data (prescribing and list size). Due to the data volumes we need to use DuckDB to be able to store and query this data efficiently. However DuckDB has a some downsides compared to SQLite. In particular, while it allows for multiple readers it does not allow for a writer and reader to be simultaneously connected. This means that updating the data require us to build a new database file and swap it into place. So we use SQLite where we can and DuckDB where we have to.

DuckDB has a feature whereby multiple database files, including SQLite files, can be ATTACHed and queried together as if they were a single database. This allows us to present the prescribing data and all the other metadata from SQLite behind a single, unified SQL interface.

Only the `data` app can write to these databases. This should happen relatively infrequently (hourly, at most; for many data sources: weekly or monthly) and only when there is new data to ingest.

We may decide to back these up somewhere, but in principle they can always be fully rebuilt from previously fetched data (assuming that itself is backed up somewhere).

Because these databases only contain public data there is no issue copying them to developer laptops for debugging or development purposes.


## The `web` app

This is responsible for everything else which includes the web frontend, rendering charts, managing alert subscriptions and sending emails.

It has its own database which can run on any reasonable RDBMS (e.g. Postgres) and stores user data, alert subscriptions, saved searches etc.

This should be regularly backed up and, as it may contain user PII, treated with appropriate sensitivity.

The `web` app has read-only access to data managed by the `data` app. It does so via two interfaces:
 * Standard Django models imported from `openprescribing.data.models` and used in the normal way.
 * Functions exposed by the `openprescribing.data.rxdb` module.

The `rxdb` interface provides methods for executing SQL queries against the practice-level data, and efficiently handling the results.