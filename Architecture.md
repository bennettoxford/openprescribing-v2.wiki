The `openprescribing` Django project is split into two apps: `web` and `data`.


# The `web` app

This is responsible for everything user-facing which includes the web frontend, rendering charts, managing alert subscriptions and sending emails.

It has its own database which can run on any reasonable RDBMS (e.g. Postgres) and stores user data, alert subscriptions, saved searches etc.

This should be regularly backed up and, as it may contain user PII, treated with appropriate sensitivity.

The `web` app has read-only access to data managed by the `data` app. It does so via two interfaces:
 * Standard Django models imported from `openprescribing.data.models` and used in the normal way.
 * Functions exposed by the `openprescribing.data.rxdb` module.

The `rxdb` interface provides methods for executing SQL queries against the practice-level data, and efficiently handling the results.

The `web` app as it currently exists serves as a minimal demonstration of the functionality of the `data` app. We expect it to change significantly and none of the choices currently made in building it should be taken as foundational.


# The `data` app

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


## Fetching and Ingesting

Though they are closely related, we treat fetching and ingesting as separate steps: fetching involves pulling in data from an external source and persisting it to disk in an appropriate format; ingesting involves processing that data and writing it into the database.

We will have many different fetchers and ingestors. We'd expect them _mostly_ to line up one-to-one but not completely: there will be ingestors which use data fetched from multiple sources, or multiple different ingestors using the same fetched data.

As an example, we might have code that looks like this:
```
openprescribing/
    data/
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

 * Fetchers are passed a directory in which to store files and they should write files to a sub-directory named after themselves e.g. the `prescribing` fetcher should write its files to `download_dir / "prescribing"`.
 * They should not assume this directory exists and should create it if needed.
 * They should also use their own name as a prefix on any files they create e.g. the `prescribing` fetcher should produce files matching `downloads/prescribing/prescribing_*`. (This makes it immediately obvious where a file came from even when missing the directory context.)
 * They should name files such that the lexically greatest file is always the most recent version. Often we can do this by putting the publication date or datetime as part of the file name in ISO format e.g. `some_data_source_2025-11-20T1100.parquet`.
 * For some data sources there is a single latest version, others publish data for multiple time periods (usually months) in which case we're interested in the latest version _for each period_. In this latter case, fetchers should name their files with the related period first followed by whatever is needed to make them sort correctly. For example you might have: `some_data_source_2025-01-01_published_2025-02-10T1300.parquet`. Using this structure for names means that they will work with the `get_latest_files_by_date()` helper. 
 * Fetchers should preserve the semantics of the data files they fetch as closely as possible but should feel free to change the format so as to make them more compact to store and easier to query.
 * For tabular data the most appropriate format will almost always be Parquet. It is both much more compact than the equivalent CSV and much more efficient to query. This means we can use DuckDB to run queries directly against our original fetched data and efficiently answer questions like "when did this value first appear in the field?". It is also a standard archival format which can be read by many other libraries and services e.g. it can be queried directly in Google BigQuery.
 * In line with the "preserve semantics" requirement, Parquet files produced from CSV should use strings for all columns and not attempt to guess what types they might be. Type conversion can happen at the point we ingest the data. There is a `csv_to_parquet()` helper which does the right thing here.


### Ingestors

 * In keeping with the common principles above, ingestors should do their work atomically. For anything involving SQLite this means running the whole process in a transaction. We use WAL mode so that write transactions do not block readers, and as the ingestion process is the only writer to this database we do not need to worry about locking here and so holding the transaction open for a long time is perfectly acceptable.
 * Updates to the DuckDB database (which are currently only done by the `prescribing` ingestor) must be done by building an entirely new temporary database file and then swapping it into place and the end of the process.
 * Also in keeping with the common principles, ingestors must be able to quickly determine if there is any new data for them to ingest. They do so by recording the names of files they ingest using the `IngestedFile` ORM model. This model has some helper methods to make this easier.
 * In general ingestors should start by deleting all the data they previously ingested (within the same transaction that adds the new data, of course). The aim is that the state of the database after the ingestor runs should be determined solely by the data just ingested and not by the particularly history of what was previously ingested. Attempting to update the existing data in place, or merge new data with it risks creating these hard-to-reproduce states. Plus it's much more work. So deleting everything and starting fresh is the recommended pattern.
 * A positive side effect of the above is that it removes the temptation to create foreign key relationships between tables which are the responsibility of different ingestors. We should regard each ingested dataset as independent and relations between them should be determined at query time and must be able to cope with missing references.
 * A common pattern for ingestors is to use DuckDB to mount the various source Parquet files as if they were tables in a database. These can then be queried and the results written to the actual database. This can make for a much simpler implementation than a more traditional approach of reading the source data line-by-line and building up various structures in memory.


## Querying

The `data` app provides two interfaces for the `web` app to query its data:
 * Django models imported from `openprescribing.data.models`
 * The `openprescribing.data.rxdb` module


### Django models

All models exposed in `openprescribing.data.models` are available for querying in the usual way. These live in a separate database to that used by the `web` app, but a database router class defined in `settings.py` ensures that this is handled transparently. The `web` app should not write to these models but at present nothing enforces this. We could perhaps set an environment variable in `wsgi.py` which configures a read-only connection for the web process if we thought that was worthwhile.


### The `rxdb` module

This gives read-only access to the unified DuckDB/SQLite database storing all prescribing data and other metadata.

It provides a `get_cursor()` context manager which returns a DB-API 2.0 compatible database cursor:
```python
with rxdb.get_cursor() as cursor:
    results = cursor.execute("SELECT ...").fetchall() 
```

In addition to this it provides a `get_practice_date_matrix()` function for efficiently summing prescribing values grouped by practice and date, which is one the core operations OpenPrescribing needs to perform:
```python
with rxdb.get_cursor() as cursor:
    pdm = rxdb.get_practice_data_matrix(
        cursor,
        """
        SELECT practice_id, date_id, items AS value
        FROM prescribing
        WHERE bnf_code LIKE '0212000B0%'
        """
    )
```

The result of this is a 2D array where the rows represent practices and the columns represent dates.

To make working with such objects easier the type returned is a custom `LabelledMatrix` object. This is a thin wrapper around the underlying `numpy.ndarray` object we use to store the values, but it carries with it labels for the rows and columns – which in this case are practice IDs (as strings like `"K81645"`) and dates (as `datetime.date()` values).

...