**Override for Notifications to your favorite method (E-mail, Slack/Discord, MS Teams are supported in Watchtower currently):**

You would want to put this in your docker-compose.override.yml (For Discord/Slack):

```
     watchtower:
      environment:
      - WATCHTOWER_NOTIFICATIONS=slack \
      - WATCHTOWER_NOTIFICATION_SLACK_HOOK_URL="https://url.discord.com/slack" \
      - WATCHTOWER_NOTIFICATION_SLACK_IDENTIFIER=watchtower-server-1 \

```
This is what you **could have had** in your override **previously**:
```
version: "3.4"  # this must match the version in docker-compose.yml
services:
    netdata:
      hostname: newhostname
```
So **now** your override would look like this:
```
version: "3.4"  # this must match the version in docker-compose.yml
services:
    netdata:
      hostname: newhostname
    watchtower:
      environment:
      - WATCHTOWER_NOTIFICATIONS=slack \
      - WATCHTOWER_NOTIFICATION_SLACK_HOOK_URL="https://url.discord.com/slack" \
      - WATCHTOWER_NOTIFICATION_SLACK_IDENTIFIER=watchtower-server-1 \
```