By default the provided docker-compose.yml file uses [namshi/smtp](https://github.com/namshi/docker-smtp) container,
which by default runs in "SMTP Server" mode. Set `MAILNAME` to the outgoing mail hostname.
For example, use the same hostname as in `URL_HOST`.

You can configure it to act as GMail relay, Amazon SES relay or generic SMTP
relay. See
[namshi/docker-smtp README](https://github.com/namshi/docker-smtp/blob/master/README.md)
for details.

For example, to send emails through GMail add `GMAIL_USER` and `GMAIL_PASSWORD`
(most likely
[App Password](https://support.google.com/accounts/answer/185833?hl=en))
variables to the config file.

If you prefer using your existing SMTP server/relay follow the steps below.

## Create `custom.exs` file with SMTP config overrides

### Server/relay without authentication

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

## Bind mount the custom config file for the `phoenix` container

```yaml
services:
  phoenix:
    ...
    volumes:
      - ...
      - /path/to/custom.exs:/opt/app/etc/custom.exs
```