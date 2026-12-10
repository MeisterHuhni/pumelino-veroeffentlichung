# Pumelino tools - Privacy Policy

Last updated: 10 December 2026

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

**What it does.** Once a day a small script on the owner's computer runs a few searches for short videos and reads public video and channel data (titles, publish dates, durations, view and like counts, public subscriber counts). The owner reviews the results once a week to find new short-video formats. It does not read private data, does not sign in to any account, and does not collect personal data of viewers or commenters.

**Where the data goes.** The raw API data is first written to files on the owner's computer. For the weekly review, the owner uses the AI assistant Claude (provided by Anthropic) in a private workspace under the owner's own account. For this review, copies of the raw files and short reports are stored in that private workspace and are read by the AI assistant, and a private status page of the owner shows summaries. Nobody else has access to this workspace or page. Anthropic acts as the provider of the assistant and workspace, so the data is also processed by that provider under its terms. We do not control that provider's own policies.

**Storage and deletion.** Raw API data, including its copies in the private workspace, is deleted no later than 30 days after it was retrieved. If YouTube approves derived analytics metrics for this project, only aggregated figures (such as averages, ratios and growth rates), clearly labelled as our own calculations, are kept for up to 36 calendar months. YouTube data is never sold, published, or handed to anyone else.

**Other sources.** Google Trends (a few searches per week, entered by hand in a browser) and the public TikTok Creative Center (viewed by hand) are used as additional information. They are not YouTube API data.

**Deletion requests.** Contact the owner via the [GitHub repository](https://github.com/MeisterHuhni/pumelino-veroeffentlichung/issues). Requests are handled within 7 days.

## Related policies

- [Google Privacy Policy](https://policies.google.com/privacy)
- [YouTube Terms of Service](https://www.youtube.com/t/terms)

## Contact

Open an issue in the [GitHub repository](https://github.com/MeisterHuhni/pumelino-veroeffentlichung/issues) of this tool.
