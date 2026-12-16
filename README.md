# Rooski for Coaches

Rooski's plugin for football coaches. It teaches your AI four things: how to build scouting reports, self-scouts and tendency studies from your program's play-by-play data; how to set up and keep your **Rooski Drive**, your football folders in Google Drive; how to run the **Rooski Reset** with you, from Rooski's Reset steps; and how to help with your own **job search** (your resume, portfolio, job openings and interview prep), from Rooski's career steps.

The plugin holds instructions only. Your data and every number come from the **Rooski connector**, which you add at https://app.rooski.com/mcp and sign in with the email you bought Rooski with (or with your program's private link, if your program gave you one). Without the connector, the plugin has nothing to read.

## Install in Claude (web or desktop app)

1. **Settings > Capabilities:** turn on **Code execution and file creation**.
2. **Customize > Plugins > Add > Add marketplace:** enter `rooski-football/rooski-for-coaches`, then add **Rooski**.
3. On the Rooski marketplace, turn on **Sync automatically** so updates reach you.
4. **Customize > Connectors:** add a custom connector named Rooski with https://app.rooski.com/mcp and sign in with your Rooski email, if it isn't added yet. For the Rooski Drive, add Google Drive there too.

Then just ask: "scout Kansas's offense", "self-scout our 3rd downs", "how often do they run on 2nd and long?", "set up my Rooski Drive", "where do I put my call sheet?", "start my Reset", "build my resume", "help me with this job"

## Claude Code

```
/plugin marketplace add rooski-football/rooski-for-coaches
/plugin install rooski@rooski
```

## What's new

See [CHANGELOG.md](CHANGELOG.md).

Questions: your Rooski contact, or https://rooski.com
