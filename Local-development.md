## Getting production data

You can get a copy of the production data from the `data` app with:

    $ just get-prod-data

This will download the databases at `settings.PRESCRIBING_DATABASE` and `settings.SQLITE_DATABASE` to the right place in your local working directory.

You can get a copy of just one of the databases with eg:

    $ just get-prod-data SQLITE_DATABASE
