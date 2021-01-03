By default the provided docker-compose.yml file uses [namshi/smtp](https://github.com/namshi/docker-smtp) container as SMTP relay for sending emails.

If you prefer using your existing SMTP server or relay:

1. Create `custom.exs` file with the following contents:

```elixir
import Config

config :asciinema, Asciinema.Emails.Mailer,
  server: "smtp.example.org"
```

You can specify alternative port as well (if other than 25):

```elixir
import Config

config :asciinema, Asciinema.Emails.Mailer,
  server: "smtp.example.org",
  port: 2525
```

2. Add the following volume bind mount for the `phoenix` container:

```yaml
services:
  phoenix:
    ...
    volumes:
      - ...
      - /path/to/custom.exs:/opt/app/etc/custom.exs
```