# Preview
![image](https://github.com/zvyap/hoyoverse-github-action-daily-checkin/assets/52874570/55a773d4-22b0-4725-84b4-1c75c135f256)


# A short tutorial, you need a basic to create Discord Webhook [[Official Article]](https://support.discord.com/hc/en-us/articles/228383668-Intro-to-Webhooks)

* Get the URL of the webhook

![image](https://github.com/zvyap/hoyoverse-github-action-daily-checkin/assets/52874570/cc4deeec-2b3d-41dc-bdd5-a13233e27d03)
* Go to file `./src/test/java/com/zvyap/dailycheckin/test/CheckInDailyTest.java`, click `Edit this file`

![image](https://github.com/zvyap/hoyoverse-github-action-daily-checkin/assets/52874570/04b681c6-6539-4098-8cdb-58dbe2a5cf5f)
* Follow the change below

### From
```java
                CheckInAction.builder()
                        .token(HoyoToken.of(System.getenv("USER_1_ID"), System.getenv("USER_1_TOKEN")))
                        .game(GameType.GENSHIN_IMPACT)
                        .game(GameType.HONKAI_STAR_RAIL)
                        .build()
```
### To
```java
                CheckInAction.builder()
                        .token(HoyoToken.of(System.getenv("USER_1_ID"), System.getenv("USER_1_TOKEN")))
                        .webhook(WebhookInfo.builder()
                                .url(System.getenv("WEBHOOK_URL"))
                                .avatar("https://github.githubassets.com/images/modules/logos_page/GitHub-Mark.png")
                                .name("HoyoDaily")
                                .build())
                        .game(GameType.GENSHIN_IMPACT)
                        .game(GameType.HONKAI_STAR_RAIL)
                        .build()
```

`Avatar` -> Avatar for Discord webhook <br>
`Name` -> Name for webhook <br>
`URL` -> URL for webhook [only support `Discord`]
Do not show your webhook URL here, other can abuse with this URL

## For context: Just follow [this](https://github.com/zvyap/hoyoverse-github-action-daily-checkin/#how-to-use) but add code block below
```java
                        .webhook(WebhookInfo.builder()
                                .url(System.getenv("WEBHOOK_URL"))
                                .avatar("https://github.githubassets.com/images/modules/logos_page/GitHub-Mark.png")
                                .name("HoyoDaily")
                                .build())
```

## Add your secret (webhook URL)
[FOLLOW THIS](https://github.com/zvyap/hoyoverse-github-action-daily-checkin/#put-the-token-into-github-last-step)
But use secret name `WEBHOOK_URL`

### Also don't forgot to edit `./.github/workflows/gradle.yml`

### https://github.com/zvyap/hoyoverse-github-action-daily-checkin/#check-is-it-working also will help