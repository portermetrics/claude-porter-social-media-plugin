# Social Media by Porter Metrics

One view of every network you manage. Claude compares Instagram, Facebook, TikTok, YouTube and LinkedIn, finds what to repeat, and helps you publish.

## What you can ask

- "Which network grew the most this month?"
- "What were my ten best posts across networks?"
- "Which topics work on Instagram but not on TikTok?"
- "Prepare next week's posts from what worked."
- "Create a social media report for my client."
- "Connect my accounts."
- "Send this data to my Google Sheet every Monday."

## What is included

- **Commands:** `connect`, `performance`, `audit`, `report`, `export`, `compare-networks` and `content-plan`.
- **Skills:** instagram insights reporting, instagram insights audit, instagram insights publishing and comments, facebook insights reporting, facebook insights audit, facebook insights publishing and comments, tiktok insights reporting, tiktok insights audit, tiktok insights publishing and comments, youtube reporting, youtube audit, youtube video management, linkedin pages reporting, linkedin pages audit, linkedin pages publishing and social media comparison, and Porter setup with blends, exports and reports.
- **From Porter's skill gallery:** `linkedin-template-giveaway-post-writer`, `social-media-content-brief-writer`, `short-form-video-script-interview`, `short-form-video-storyboard`, `youtube-script-writer`, `youtube-transcript-scraper`.
- **Agents:** an analyst and a change reviewer. Neither of them changes anything.

## What it can do in your account

The plugin connects to Porter's server, which uses Meta's official Instagram API, Meta's official Pages API, TikTok's official API for business accounts, the official YouTube APIs and LinkedIn's official API with the access you grant when you sign in. Through it, Claude can:

- **Read** in Instagram Insights, the account, posts, stories, comments, mentions and insights; in Facebook Insights, Pages, posts, comments and insights; in TikTok Insights, the account, videos, comments, audience and insights; in YouTube, the channel, videos, playlists, comments and analytics; in LinkedIn Pages, Pages, posts, followers and statistics.
- **Create** in Instagram Insights, posts and comment replies; in Facebook Insights, posts, photos, videos and comments; in TikTok Insights, posts and comments; in YouTube, videos, playlists and comment replies; in LinkedIn Pages, posts and comments.
- **Change** in Instagram Insights, comment settings of a post and whether a comment is hidden; in Facebook Insights, the text of posts and comments; in TikTok Insights, whether comments are hidden or liked, and the ad authorization of a post; in YouTube, titles, descriptions, tags, privacy, thumbnails and comment moderation; in LinkedIn Pages, the text of posts.
- **Delete** in Instagram Insights, comments; in Facebook Insights, posts and comments; in TikTok Insights, comments and ad authorizations; in YouTube, videos; in LinkedIn Pages, posts. Deleting cannot be undone.
- **Publish** to Instagram, where your followers see it, the media and captions you approve.
- **Publish** to your Page, where your followers see it, the posts and messages you approve.
- **Publish** to TikTok, where people see it, the videos, photos and replies you approve.
- **Publish** to YouTube, where people see it, the videos and replies you approve.
- **Publish** to your LinkedIn Page, where people see it, the posts you approve.
- **Create, change and delete** saved blends, scheduled exports and hosted reports in your Porter account.
- **Write** to the Google Sheet or BigQuery table you choose for an export.
- **Share** a report by link or by email with the people you name.
- **Send** to Porter a problem report, when you agree to it.

Claude asks before publishing, spending or deleting. You can keep approval on for every change in your connector settings.

## Data

Your questions go to Porter's server, and Porter queries the platform to answer them. The plugin installs no programs on your computer and has no hooks. To upload a file, Claude runs one short upload step that sends it to Porter or its file storage, and only for a file you choose. See the [privacy policy](https://portermetrics.com/en/privacy-policy/) and the [terms](https://portermetrics.com/en/tos/).

## Get started

```text
/plugin install porter-social-media --marketplace portermetrics/claude-porter-social-media-plugin
```

Sign in to Porter, or create your account there, and ask "connect my account". You need access to the accounts you want to use.

Support: support@portermetrics.com
