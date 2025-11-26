The site is deployed at https://beta.openprescribing.net/.

It is deployed automatically via CI (see the [deploy.yml workflow](https://github.com/bennettoxford/openprescribing-v2/blob/main/.github/workflows/deploy.yml)) to dokku5.ebmdatalab.net.  This is a DigitalOcean droplet running dokku.

The dokku app is called `openprescribing` while the docker image is called `openprescribing-v2`.

## Setting environment variables

On dokku5, run:

    $ dokku config:set openprescribing KEY=value

## File storage

`/var/lib/dokku/data/storage/openprescribing/` is mounted inside the running docker container at `/storage/`.

`/mnt/volume_lon1_openprescribing/downloads` is inside the running docker container mounted at `/downloads/`.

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

The app currently runs a single, nightly cron job (defined in `app.json`) which attempts to fetch and ingest any new data. If this finds anything new (or if it encounters an error) it will email an address which automatically posts into the `#openprescribing` Slack channel.

This address can be found on the channel settings on Slack.

We need to configure Dokku's cron system to use it:
```bash
dokku cron:set --global mailto [ADDRESS_WITH_TOKEN]@bennettoxford.slack.com
dokku cron:set --global mailfrom openprescribing@dokku5.ebmdatalab.net
```

We also need a minimal outgoing mail config to allow our server to send to Slack:
```bash
sudo apt install postfix
```

And add some settings to `/etc/postfix/main.cf`:
```ini
myhostname = dokku5.ebmdatalab.net

# set envelope-from domain (helps with some MXs)
myorigin = $myhostname

# outbound-only: do not listen on all interfaces
inet_interfaces = loopback-only

# do not accept mail for local domains
mydestination =

# restrict who can use the server to localhost
mynetworks = 127.0.0.0/8

# keep local delivery minimal (no local mailboxes required)
local_transport = error:local delivery disabled

# no relayhost → do direct MX delivery
relayhost =

# SMTP client TLS: opportunistic TLS for outbound connections
smtp_tls_security_level = may
smtp_tls_protocols = !SSLv2, !SSLv3
smtp_tls_CAfile = /etc/ssl/certs/ca-certificates.crt
```

Presumably in future we'll write some wrapper around the cron command which posts the output to Slack using the API at which point we can just uninstall `postfix`.