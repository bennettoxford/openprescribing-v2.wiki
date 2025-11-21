The site is deployed at https://beta.openprescribing.net/.

It is deployed automatically via CI (see the [deploy.yml workflow](https://github.com/bennettoxford/openprescribing-v2/blob/main/.github/workflows/deploy.yml)) to dokku5.ebmdatalab.net.  This is a DigitalOcean droplet running dokku.

The dokku app is called `openprescribing` while the docker image is called `openprescribing-v2`.

## Setting environment variables

On dokku5, run:

    $ dokku config:set openprescribing KEY=value

## File storage

`/var/lib/dokku/data/storage/openprescribing/` is mounted inside the running docker container at `/storage/`.

`/mnt/volume_lon1_openprescribing/downloads` is inside the running docker container mounted at `/downloads/`.