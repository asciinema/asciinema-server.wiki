The provided docker-compose.yml file uses [namshi/smtp](https://github.com/namshi/docker-smtp) container,
which by default runs in "SMTP Server" mode. Set `MAILNAME` env var to the outgoing mail hostname.
For example, use the same hostname as in `URL_HOST`.

You can configure it to act as GMail relay, Amazon SES relay or generic SMTP
relay. For example, to send emails through GMail set `GMAIL_USER` and `GMAIL_PASSWORD`
(most likely
[App Password](https://support.google.com/accounts/answer/185833?hl=en))
env vars.

See
[namshi/docker-smtp README](https://github.com/namshi/docker-smtp/blob/master/README.md)
for details.

If you prefer using your existing SMTP server/relay follow the steps below.

## 1. Create `custom.exs` file with SMTP config block

For all possible settings refer to [bamboo_smtp](https://github.com/fewlinesco/bamboo_smtp) project. Following are examples of the common configurations.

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

### Mailgun

```elixir
import Config

config :asciinema, Asciinema.Emails.Mailer,
  server: "smtp.mailgun.org",
  port: 587,
  username: "postmaster@mg.example.org",  # <- update this
  password: "...",                        # <- update this
  ssl: false,
  tls: :if_available,
  allowed_tls_versions: [:tlsv1, :"tlsv1.1", :"tlsv1.2"],
  retries: 1
```

### AWS SES

```elixir
import Config

config :asciinema, Asciinema.Emails.Mailer,
  adapter: Bamboo.SesAdapter,
  retries: 1
  ex_aws: [region: "eu-west-1"]  # option if AWS_REGION env var is set
```

### Office 365

```elixir
config :asciinema, Asciinema.Emails.Mailer,
  server: "smtp.partner.outlook.cn",
  port: 587,
  username: "a@b.com",
  password: "...",
  ssl: false,
  tls: :always,
  auth: :always,
  allowed_tls_versions: [:"tlsv1.2"],
  retries: 2
```

Thx @colinleefish for the snippet!

## 2. Bind mount the custom config file for the `phoenix` container

```yaml
services:
  phoenix:
    ...
    volumes:
      - ...
      - /path/to/custom.exs:/opt/app/etc/custom.exs
```