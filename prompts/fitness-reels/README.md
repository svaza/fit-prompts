# Fitness reel prompts

Turn a month or year of workouts into a vertical video. Choose **one** prompt below, paste the entire file into your AI agent, and answer its questions. Each prompt works on its own.

## Choose a reel

| Prompt | What you'll see | Length |
| --- | --- | --- |
| [Route Circle](01-Route-Circle.txt) | GPS routes build a circular drawing as your totals climb. | 30 seconds |
| [Calendar Grid to Globe](02-Calendar-Globe.txt) | Routes fill a calendar, form a rotating globe, and highlight one activity. | 15 seconds |
| [The Journey V4](03-The-Journey-V4.txt) | A comet flies through your routes in order, pauses for races, and ends on a rotating globe with your totals. | 20 seconds for a month or 60 seconds for a year, extended as needed |

## Get started

1. **Choose an agent** that can run code, render video, and return files. For an original soundtrack, it also needs music generation.
2. **Connect one data source.** Give the agent read access to **Strava**, **Garmin Connect**, or **Intervals.icu** through a compatible API integration or Model Context Protocol (MCP) server. Check that it can fetch all activities for your chosen period and retrieve GPS tracks for mapped workouts. You can also upload an activity export with summaries and matching FIT, GPX, TCX, or GeoJSON tracks.
3. **Open the prompt** and copy the full text into the agent. You can leave the settings as written and describe your preferences in the same message. Name your connected source if it differs from the default. Route Circle and Calendar Grid to Globe default to Garmin Connect. The Journey V4 defaults to Intervals.icu and runs only.
4. **Answer any follow-up questions.** Pick a calendar month or year, then specify the activities, units, colors, name, photo, and audio you want. For an unfinished period, the agent includes completed activities to date.
5. **Check the preview and totals.** The prompts show a preview and continue automatically. To review first, add “Wait for my approval after the preview.”

For example, paste this after The Journey V4 prompt.

> Use Strava for last year. Include all runs, walks, and hikes. Use miles and an orange theme. Show my initials and leave out my photo. Ask me to confirm the race list before rendering.

## What you'll get

The prompts request a vertical 1080 × 1920 MP4, a cover image, and a preview sheet. When audio is enabled and available, you get both a scored version and a silent version.

## Troubleshooting

- **Missing activities?** Check the account, date range, and sport filter. Ask the agent to fetch every page of results and check for duplicates.
- **Totals but no routes?** Some connections only return summaries. Provide matching track files for mapped workouts. Indoor sessions can count toward totals without a route.
- **No video file?** Check that the agent can execute code and encode MP4 video. If it only generates text, use the prompt in an environment with rendering tools.

## Privacy

Authorize access through your integration's sign-in or secret settings. Keep passwords, API keys, activity exports, and GPS tracks out of public repositories. Before sharing a reel, check the routes for recognizable home or work locations and review the name and photo shown.
