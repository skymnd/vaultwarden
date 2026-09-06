# Vaultwarden in a homelab

This repo is my personal configuration for using vaultwarden
on my homelab.
[Vaultwarden](https://github.com/dani-garcia/vaultwarden)
is an unofficial Bitwarden compatible server written in Rust.
This vaultwarden instance is not internet-facing
and is deployed using the service in the `docker-compose.yml`
file.

## Access

Vaultwarden is accessed through Traefik.
To access Vaultwarden without using Traefik, port `81:80` will need
to be exposed in the `docker-compose.yml` file.
