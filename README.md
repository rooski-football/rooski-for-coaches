# Rooski for Coaches

Rooski's plugin for football coaches. It teaches your AI four things: how to build scouting reports, self-scouts and tendency studies from your program's play-by-play data; how to set up and keep your **Rooski Drive**, your football folders in Google Drive; how to run the **Rooski Reset** with you, from Rooski's Reset steps; and how to help with your own **job search** (your resume, portfolio, job openings and interview prep), from Rooski's career steps.

The plugin holds instructions only. Your data and every number come from the **Rooski connector**, which you add from Claude's connector directory at https://claude.ai/directory/connectors/rooski and sign in with the email you bought Rooski with. If Rooski already set up a connection for your program, keep using that one. Without the connector, the plugin has nothing to read.

## Install in Claude (web or desktop app)

1. **Settings > Capabilities:** turn on **Code execution and file creation**.
2. **Customize > Plugins > Add > Add marketplace:** enter `rooski-football/rooski-for-coaches`, then add **Rooski**.
3. On the Rooski marketplace, turn on **Sync automatically** so updates reach you.
4. **Rooski connector:** if Rooski isn't connected yet, open https://claude.ai/directory/connectors/rooski, connect it and sign in with your Rooski email. For the Rooski Drive, add Google Drive under **Customize > Connectors** too.

Then just ask: "scout Kansas's offense", "self-scout our 3rd downs", "how often do they run on 2nd and long?", "set up my Rooski Drive", "where do I put my call sheet?", "start my Reset", "build my resume", "help me with this job"

## Claude Code

```
/plugin marketplace add rooski-football/rooski-for-coaches
/plugin install rooski@rooski
```

## Player information

Coaches use Rooski for football work about their players: rosters, depth charts, football grades, film notes. When a school or program uses Rooski, Rooski acts for the school as a school official under FERPA and uses player information only for that coaching work. Rooski never sells player information, uses it for ads, builds player profiles beyond coaching, or uses it to train AI models. Players don't log in; Rooski is for adult coaches. A coach or school can ask support@rooski.com to delete any player's information. Details: [rooski.com/privacy](https://rooski.com/privacy).

## What you publish

Resumes, portfolios, letters and plans Rooski AI builds with you carry one small "Built with Rooski" line in the footer of the last page, and no other Rooski name, logo or link. Your own files are yours to edit, so you can delete it from them; on a web portfolio Rooski hosts for you, the line stays.

## What's new

See [CHANGELOG.md](CHANGELOG.md).

Questions: your Rooski contact, or https://rooski.com
