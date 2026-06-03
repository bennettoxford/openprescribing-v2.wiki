The site is deployed at https://beta.openprescribing.net/.

It is deployed automatically via CI (see the [deploy.yml workflow](https://github.com/bennettoxford/openprescribing-v2/blob/main/.github/workflows/deploy.yml)) to dokku5.ebmdatalab.net.  This is a DigitalOcean droplet running dokku.

The dokku app is called `openprescribing` while the docker image is called `openprescribing-v2`.

## Setting environment variables

On dokku5, run:

    $ dokku config:set openprescribing KEY=value

## File storage

`/var/lib/dokku/data/storage/openprescribing/` is mounted inside the running docker container at `/storage/`.

`/mnt/volume_lon1_openprescribing/downloads` is inside the running docker container mounted at `/downloads/`.

`/mnt/volume_lon1_duckdb_tmp2/duckdb_tmp` is inside the running docker container mounted at `/duckdb_tmp/`.

Note that `/duckdb_tmp/` currently requires ~351GB of free space for the prescribing ingest to spill temporary tables to disk, so that it doesn't run out of free memory & get oom killed. Verify that it matches the environment variable `DUCKDB_TMP_DIRECTORY`.

## Initial setup

Assume we have a server correctly configured by the [sysadmin](https://github.com/bennettoxford/sysadmin) tooling with the role `dokku5`. This will ensure that Dokku is installed and configured with the necessary plugins and that an `openprescribing` user has been created.

We also assume that an appropriate "downloads" storage volume has been mounted at `/mnt/volume_lon1_openprescribing`.

First we create the app and do some basic configuration:
```bash
user=openprescribing
app=openprescribing

dokku apps:create "$app"

# Set up the domain
dokku domains:set "$app" beta.openprescribing.net
dokku letsencrypt:enable "$app"

# Create the default storage directory and mount it
sudo mkdir -p "/var/lib/dokku/data/storage/$app"
sudo chown "$user:$user" "/var/lib/dokku/data/storage/$app"
dokku storage:mount "$app" "/var/lib/dokku/data/storage/$app:/storage"

# Mount the downloads directory from the attached volume
sudo mkdir -p /mnt/volume_lon1_openprescribing/downloads
sudo chown "$user:$user" /mnt/volume_lon1_openprescribing/downloads
dokku storage:mount "$app" /mnt/volume_lon1_openprescribing/downloads:/downloads
dokku storage:mount "$app" /mnt/volume_lon1_duckdb_tmp2/duckdb_tmp:/duckdb_tmp

# Run app as correct user, both the deployed services and one-off commands
dokku docker-options:add "$app" deploy,run "--user=$(id -u $user):$(id -g $user)"
```

Define any sensitive config:
```bash
  secrets=(
  # If re-deploying just generate a new one of these with:
  #   head -c 45 /dev/urandom | base64
  DJANGO_SECRET_KEY='[XXXXX]'

  # Channel ID of the `#openprescribing` channel
  SLACK_CHANNEL_ID='[XXXXX]'
  # Use the token from Bitwarden: `BENNETTBOT_SLACK_BOT_TOKEN`
  SLACK_API_TOKEN='[XXXXX]'
)
```

Define the rest of the config:
```bash
config=(
  DJANGO_DEBUG=False
  OPENPRESCRIBING_DATA_DIR=/storage
  OPENPRESCRIBING_DOWNLOAD_DIR=/downloads
)
```

Finally we can apply the configuration and deploy the app:
```bash
dokku config:set "$app" "${config[@]}" "${secrets[@]}"
dokku git:from-image "$app" ghcr.io/bennettoxford/openprescribing-v2
```


## Cron configuration

The app currently runs a single, nightly cron job (defined in `app.json`) which attempts to fetch and ingest any new data. If this finds anything new (or if it encounters an error) it will post a message to the `#openprescribing` Slack channel using the credentials supplied in the `SLACK_*` environment variables.