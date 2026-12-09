# Reposilite for TOS 7 (TerraMaster App Center package)

A TOS 7 **Docker application package** for
[Reposilite](https://github.com/dzikoysk/reposilite)
— a lightweight Maven repository manager — for
TerraMaster NAS devices running TOS 7.0+.

Single container, no external database: artifacts,
settings and the embedded database stay in the app
data folder. Packaged from the official Reposilite
container image, `dzikoysk/reposilite:3.6.9`
(amd64 + arm64).

## License

Reposilite is released under the **Apache-2.0**;
see `upstream-LICENSE.txt`.

## First run

Log in as `admin` with the secret generated randomly
on first start into `data/.admin-token` in the app
data folder, and create your own persistent tokens
in the dashboard console. By default the releases
and snapshots repositories can be read without
logging in; private needs a token. Tokens pass over
plain HTTP: use it only on a trusted LAN and never
expose it to the internet. The first download is
about 158 MB.

## Package contents

The submitted package
(`reposilite-fe2131art.tar.gz`, one per
architecture) contains `config.ini`,
`docker-compose.yml`, `reposilite-fe2131art.lang`
and `reposilite-fe2131art.svg`. Run
`python3 build_packages.py` to rebuild both
architecture archives deterministically into
`dist/`; the rebuild is byte-identical to the
release assets.
