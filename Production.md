# Running in Production(Public)

## Navigate to your server shell

## Install requirements

1. git
2. docker | ^20
3. docker-compose

## Clone nocloud repo

`git clone https://github.com/slntopp/nocloud`

## Navigate to public deployment assets dir

`cd examples/nocloud_public`

## Fill in .env file

Here are `BASE_DOMAIN` and default credentials you should necessary change to yours.

## Traefik

If you want to access Traefik dashaboard you'd need to white list your IP address or attach some other middleware.

In order to generate certs you ought to write your email address in `traefik.yml`

> You might also need to `chmod 600 letsencrypt/acme.json`

## Start service

```shell
docker compose up -d
```

## Custom setups

If you need to change something, like shutdown traefik or rabbitmq dashboard, use certificates different from letsenctypt, refer to [Traefik Docs](https://doc.traefik.io/traefik/)

## Operator

If you find some of the maintenance sides too complicated, [[Operator|Operator]] might help.