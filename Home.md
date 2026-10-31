# Panorama Music

Panorama Music is a web application for a primary-school music department. It tracks students, instruments, lessons, teachers and progress.

This wiki is for people who want to run it themselves. You need to be comfortable with Docker, PostgreSQL and a reverse proxy.

## How it runs

The production stack has two containers:

- **PostgreSQL** stores all data.
- **The API** is an ASP.NET Core application. It also serves the built frontend. It listens on plain HTTP.

You put one reverse proxy in front of the API for HTTPS.

The application is invite-only. An admin creates users, and each user registers with an invite link.

## Start here

1. [Requirements](Requirements)
2. [Quick start](Quick-Start)
3. [Configuration reference](Configuration-Reference)

## Read before you go live

- [Reverse proxy and HTTPS](Reverse-Proxy-and-HTTPS): the API trusts exactly one proxy
- [Email](Email): the SMTP support is plain and has no sign-in
- [Data Protection key](Data-Protection-Key): lose the certificate and you lose protected data
- [Backups and upgrades](Backups-and-Upgrades)
- [Security notes](Security-Notes)

## Other pages

- [Database](Database)
- [Operations](Operations)
- [Hosting](Hosting): what any host must provide
- [Contributing](Contributing)

## Status

The beta is released. The source code and issues are in the [GitHub repository](https://github.com/dawidvanzyl/panorama-music).
