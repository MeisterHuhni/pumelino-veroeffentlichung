# Pumelino tools - Privacy Policy

Last updated: 12 December 2026

This policy covers two private tools of the Pumelino channel owner: **Pumelino Poster** (uploads the owner's own videos to the owner's own YouTube channel) and **Pumelino Trend Scout** (an internal analytics tool, described below). Neither is a public service.

## Pumelino Poster: what it accesses

It uses YouTube API Services with a single permission: uploading videos (`youtube.upload`). It does not read other people's data.

## Pumelino Poster: what it stores

The sign-in token is stored only on the channel owner's own computer. There is no server and no database.

## Sharing

No Poster data is sold, shared or passed on to third parties. (For the Trend Scout, see the section below.)

## Revoking access

Access can be removed at any time at <https://security.google.com/settings/security/permissions>. Deleting the local token file removes the stored sign-in.

## Pumelino Trend Scout (YouTube API Services)

The Trend Scout uses YouTube API Services (YouTube Data API v3, read-only, API key, no sign-in). By using it, the owner agrees to be bound by the [YouTube Terms of Service](https://www.youtube.com/t/terms). Google's privacy policy applies to data handled by YouTube: [Google Privacy Policy](https://policies.google.com/privacy).

**What it does.** Once a day a small script on the owner's computer runs 8 searches for recent short videos (`search.list`) and reads public data of the results (`videos.list`, `channels.list`). It stores video IDs, titles, channel names, publish dates, durations, view counts and public subscriber counts. It does not read private data, does not sign in to any account, and does not collect data about viewers or commenters.

**Where the data goes.** The raw API data stays on the owner's computer. The script also writes a simple list (an HTML file) on that computer, which the owner reads once a week to spot new short-video formats. The raw data and that list are not copied to any cloud storage, not uploaded anywhere, and not pasted into any chat or AI assistant. The owner may write down format ideas in their own words (for example a search phrase) and discuss those notes with an AI assistant; such notes contain no YouTube API data. A private status page shows only whether the daily run worked.

**Storage and deletion.** The script deletes every raw data file, the list, and any backup copy of them 28 days after retrieval, to stay within the 30-day limit. The deletion runs first at every start of the script. The scheduled task keeps running only for deletion until 5 February 2027, after the test period ends on 3 January 2027 (no further retrievals). A script cannot run while the computer is switched off: in that case the files stay on that computer until its next start, when they are deleted first. To catch this, the owner checks on 4 January, 12 January and 1 February 2027 that no file older than 30 days remains, and deletes such files by hand. If YouTube approves derived analytics metrics for this project, only aggregated figures (such as averages, ratios and growth rates), clearly labelled as our own calculations, are kept for up to 36 calendar months. YouTube data is never sold, published, or handed to anyone else.

**Other sources.** Google Trends (a few searches per week in a browser) and the public TikTok Creative Center (viewed by hand) are used as additional information. They are not YouTube API data.

**Deletion requests.** Contact the owner via the [GitHub repository](https://github.com/MeisterHuhni/pumelino-veroeffentlichung/issues). Requests are handled within 7 days.

## Related policies

- [Google Privacy Policy](https://policies.google.com/privacy)
- [YouTube Terms of Service](https://www.youtube.com/t/terms)

## Contact

Open an issue in the [GitHub repository](https://github.com/MeisterHuhni/pumelino-veroeffentlichung/issues) of this tool.
