Full documentation can be found at the [Ouroboros Wiki](https://github.com/pyouroboros/ouroboros/wiki)

You would want to put this in your docker-compose.override.yml

For Discord/Slack:

```yaml
  ouroboros:
    environment:
      - WEBHOOK_URLS=https://hooks.slack.com/something
```

or

```yaml
  ouroboros:
    environment:
      - WEBHOOK_URLS=https://discordapp.com/api/webhooks/something
```

For E-Mail:

```yaml
  ouroboros:
    environment:
      - SMTP_FROM_EMAIL=myemail@gmail.com
      - SMTP_FROM_NAME=Ouroboros
      - SMTP_HOST=smtp.gmail.com
      - SMTP_PASSWORD=secretPassword
      - SMTP_PORT=587
      - SMTP_RECIPIENTS=myemail@gmail.com
      - SMTP_STARTTLS=true
      - SMTP_USERNAME=myemail@gmail.com

```

This is what you **could have had** in your override **previously**:

```yaml
version: "3.4"  # this must match the version in docker-compose.yml
services:
    netdata:
      hostname: newhostname
```

So **now** your override would look like this:

```yaml
version: "3.4" # this must match the version in docker-compose.yml
services:
  netdata:
    hostname: newhostname
  ouroboros:
    environment:
      - WEBHOOK_URLS=https://hooks.slack.com/something
```
