<div align="center">

# Threads API Docs

A Markdown mirror of Meta's official Threads API documentation

[![Threads](https://img.shields.io/badge/Threads-000000?style=for-the-badge&logo=threads&logoColor=white)](https://developers.facebook.com/documentation/threads/)
[![Meta](https://img.shields.io/badge/Meta-0467DF?style=for-the-badge&logo=meta&logoColor=white)](https://developers.facebook.com/)
[![Markdown](https://img.shields.io/badge/Markdown-000000?style=for-the-badge&logo=markdown&logoColor=white)](#naming-and-format)

[![Pages](https://img.shields.io/badge/pages-50-000000?style=flat-square)](#full-index)
[![Last sync](https://img.shields.io/badge/last%20sync-2026--12--11-0a7cff?style=flat-square)](#updating)
[![Changelog](https://img.shields.io/badge/official%20changelog-2026--08--18-6e40c9?style=flat-square)](./Threads%20Changelog.md)
[![Last commit](https://img.shields.io/github/last-commit/Scorpio-meow/Threads-API?style=flat-square&logo=github)](https://github.com/Scorpio-meow/Threads-API/commits/main)
[![Repo size](https://img.shields.io/github/repo-size/Scorpio-meow/Threads-API?style=flat-square)](https://github.com/Scorpio-meow/Threads-API)

**English** · [繁體中文](./README.md)

[Quick start](#quick-start) ·
[API at a glance](#api-at-a-glance) ·
[Common tasks](#common-tasks) ·
[Structure](#structure) ·
[Full index](#full-index) ·
[Updating](#updating)

</div>

## Quick start

1. [Threads API](./Threads%20API.md), [Threads API overview](./Threads%20API%20overview.md)
2. [Create an app for the Threads API](./Get%20Started/Create%20an%20app%20for%20the%20Threads%20API.md) → [Get access tokens](./Get%20Started/Get%20access%20tokens.md) → [Threads long-lived access tokens](./Get%20Started/Threads%20long-lived%20access%20tokens.md)

## API at a glance

```mermaid
flowchart LR
    A["threads.com/oauth/authorize"] -->|code| B["POST /oauth/access_token<br/>short-lived token"]
    B -->|th_exchange_token| C["GET /access_token<br/>long-lived token"]
    C -.->|th_refresh_token| C
    C --> D["POST /{user-id}/threads"]
    D --> E["POST /{user-id}/threads_publish"]
```

```bash
curl -i -X POST \
  -d "media_type=TEXT" \
  --data-urlencode "text=<TEXT>" \
  -d "access_token=<ACCESS_TOKEN>" \
"https://graph.threads.com/v1.0/<THREADS_USER_ID>/threads"

curl -i -X POST \
  -d "creation_id=<MEDIA_CONTAINER_ID>" \
  -d "access_token=<ACCESS_TOKEN>" \
"https://graph.threads.com/v1.0/<THREADS_USER_ID>/threads_publish"
```

| Limit | Value |
| --- | --- |
| Posts | 250 per 24 hours; a carousel counts as 1 |
| API calls | `4800 × Impressions` per 24 hours |
| Text length | 500 characters |
| Wait before publishing | About 30 seconds |
| Long-lived token | 60 days; refreshable once at least 24 hours old |

## Common tasks

| Task | Docs |
| --- | --- |
| Create an app | [Create an app for the Threads API](./Get%20Started/Create%20an%20app%20for%20the%20Threads%20API.md) |
| Access tokens | [Get access tokens](./Get%20Started/Get%20access%20tokens.md), [Threads long-lived access tokens](./Get%20Started/Threads%20long-lived%20access%20tokens.md), [App access tokens](./Get%20Started/App%20access%20tokens.md) |
| Publish | [Threads posts](./Create%20Posts/Threads%20posts.md) |
| Replies | [Create replies](./Create%20Posts/Create%20replies.md), [Threads reply management](./Retrieve%20and%20Manage%20Replies/Threads%20reply%20management.md) |
| Read posts and replies | [Retrieve user posts](./Retrieve%20and%20Discover%20Posts/Retrieve%20user%20posts.md), [Retrieve media replies and conversations](./Retrieve%20and%20Manage%20Replies/Retrieve%20media%20replies%20and%20conversations.md) |
| Search | [Keyword and topic tag search](./Retrieve%20and%20Discover%20Posts/Keyword%20and%20topic%20tag%20search.md) |
| Trending topics | [Threads trending topics](./Retrieve%20and%20Discover%20Posts/Threads%20trending%20topics.md) |
| Insights | [Threads Insights API](./Threads%20Insights%20API.md) |
| Webhooks | [Webhooks for Threads](./Webhooks%20for%20Threads.md) |
| Embeds and share links | [Embed a Threads post](./Embed%20a%20Threads%20post.md), [Web intents](./Web%20intents.md) |
| Troubleshooting | [Threads API troubleshooting](./Threads%20API%20Troubleshooting/Threads%20API%20troubleshooting.md), [Debug access token](./Threads%20API%20Troubleshooting/Debug%20access%20token.md) |
| Changelog | [Threads Changelog](./Threads%20Changelog.md) |

## Structure

| Folder | Pages | Contents |
| --- | --- | --- |
| Root | 9 | Index, overview, profiles, insights, webhooks, oEmbed, web intents, deleting posts, changelog |
| [`Get Started/`](./Get%20Started) | 5 | App setup, user tokens, app tokens |
| [`Create Posts/`](./Create%20Posts) | 13 | Single and carousel posts, replies, reposts, quotes, ghost posts, polls, spoilers, text attachments, IG Stories, location, geo-gating, alt text |
| [`Retrieve and Discover Posts/`](./Retrieve%20and%20Discover%20Posts) | 5 | User posts, mentions, search, trending topics |
| [`Retrieve and Manage Replies/`](./Retrieve%20and%20Manage%20Replies) | 4 | Replies and conversations, hiding replies, reply controls, moderation |
| [`Threads API Reference/`](./Threads%20API%20Reference) | 10 | Endpoint and parameter reference |
| [`Threads API Troubleshooting/`](./Threads%20API%20Troubleshooting) | 2 | Troubleshooting, token debugging |
| [`Tools and Resources/`](./Tools%20and%20Resources) | 2 | Postman collection and more |

## Full index

<details>
<summary><b>Root</b></summary>

| Page | Official URL |
| --- | --- |
| [Threads API](./Threads%20API.md) | [https://developers.facebook.com/documentation/threads](https://developers.facebook.com/documentation/threads) |
| [Threads API overview](./Threads%20API%20overview.md) | [https://developers.facebook.com/documentation/threads/overview](https://developers.facebook.com/documentation/threads/overview) |
| [Delete posts](./Delete%20posts.md) | [https://developers.facebook.com/documentation/threads/posts/delete-posts](https://developers.facebook.com/documentation/threads/posts/delete-posts) |
| [Threads profiles](./Threads%20profiles.md) | [https://developers.facebook.com/documentation/threads/threads-profiles](https://developers.facebook.com/documentation/threads/threads-profiles) |
| [Threads Insights API](./Threads%20Insights%20API.md) | [https://developers.facebook.com/documentation/threads/insights](https://developers.facebook.com/documentation/threads/insights) |
| [Webhooks for Threads](./Webhooks%20for%20Threads.md) | [https://developers.facebook.com/documentation/threads/webhooks](https://developers.facebook.com/documentation/threads/webhooks) |
| [Embed a Threads post](./Embed%20a%20Threads%20post.md) | [https://developers.facebook.com/documentation/threads/tools-and-resources/embed-a-threads-post](https://developers.facebook.com/documentation/threads/tools-and-resources/embed-a-threads-post) |
| [Web intents](./Web%20intents.md) | [https://developers.facebook.com/documentation/threads/threads-web-intents](https://developers.facebook.com/documentation/threads/threads-web-intents) |
| [Threads Changelog](./Threads%20Changelog.md) | [https://developers.facebook.com/documentation/threads/changelog](https://developers.facebook.com/documentation/threads/changelog) |

</details>

<details>
<summary><b>Get Started</b></summary>

| Page | Official URL |
| --- | --- |
| [Get started with the Threads API](./Get%20Started/Get%20started%20with%20the%20Threads%20API.md) | [https://developers.facebook.com/documentation/threads/get-started](https://developers.facebook.com/documentation/threads/get-started) |
| [Create an app for the Threads API](./Get%20Started/Create%20an%20app%20for%20the%20Threads%20API.md) | [https://developers.facebook.com/documentation/threads/get-started/create-an-app](https://developers.facebook.com/documentation/threads/get-started/create-an-app) |
| [Get access tokens](./Get%20Started/Get%20access%20tokens.md) | [https://developers.facebook.com/documentation/threads/get-started/get-access-tokens-and-permissions](https://developers.facebook.com/documentation/threads/get-started/get-access-tokens-and-permissions) |
| [Threads long-lived access tokens](./Get%20Started/Threads%20long-lived%20access%20tokens.md) | [https://developers.facebook.com/documentation/threads/get-started/long-lived-tokens](https://developers.facebook.com/documentation/threads/get-started/long-lived-tokens) |
| [App access tokens](./Get%20Started/App%20access%20tokens.md) | [https://developers.facebook.com/documentation/threads/get-started/app-access-tokens](https://developers.facebook.com/documentation/threads/get-started/app-access-tokens) |

</details>

<details>
<summary><b>Create Posts</b></summary>

| Page | Official URL |
| --- | --- |
| [Create posts](./Create%20Posts/Create%20posts.md) | [https://developers.facebook.com/documentation/threads/create-posts](https://developers.facebook.com/documentation/threads/create-posts) |
| [Threads posts](./Create%20Posts/Threads%20posts.md) | [https://developers.facebook.com/documentation/threads/posts](https://developers.facebook.com/documentation/threads/posts) |
| [Create replies](./Create%20Posts/Create%20replies.md) | [https://developers.facebook.com/documentation/threads/retrieve-and-manage-replies/create-replies](https://developers.facebook.com/documentation/threads/retrieve-and-manage-replies/create-replies) |
| [Reposts](./Create%20Posts/Reposts.md) | [https://developers.facebook.com/documentation/threads/posts/reposts](https://developers.facebook.com/documentation/threads/posts/reposts) |
| [Quote posts](./Create%20Posts/Quote%20posts.md) | [https://developers.facebook.com/documentation/threads/posts/quote-posts](https://developers.facebook.com/documentation/threads/posts/quote-posts) |
| [Ghost posts](./Create%20Posts/Ghost%20posts.md) | [https://developers.facebook.com/documentation/threads/create-posts/ghost-posts](https://developers.facebook.com/documentation/threads/create-posts/ghost-posts) |
| [Threads poll attachments](./Create%20Posts/Threads%20poll%20attachments.md) | [https://developers.facebook.com/documentation/threads/create-posts/polls](https://developers.facebook.com/documentation/threads/create-posts/polls) |
| [Spoilers](./Create%20Posts/Spoilers.md) | [https://developers.facebook.com/documentation/threads/create-posts/spoilers](https://developers.facebook.com/documentation/threads/create-posts/spoilers) |
| [Text attachments](./Create%20Posts/Text%20attachments.md) | [https://developers.facebook.com/documentation/threads/create-posts/text-attachments](https://developers.facebook.com/documentation/threads/create-posts/text-attachments) |
| [Share posts to Instagram Stories](./Create%20Posts/Share%20posts%20to%20Instagram%20Stories.md) | [https://developers.facebook.com/documentation/threads/create-posts/share-to-ig-stories](https://developers.facebook.com/documentation/threads/create-posts/share-to-ig-stories) |
| [Location tagging](./Create%20Posts/Location%20tagging.md) | [https://developers.facebook.com/documentation/threads/create-posts/location-tagging](https://developers.facebook.com/documentation/threads/create-posts/location-tagging) |
| [Geo-gated content](./Create%20Posts/Geo-gated%20content.md) | [https://developers.facebook.com/documentation/threads/posts/geo-gating](https://developers.facebook.com/documentation/threads/posts/geo-gating) |
| [Alt text on Threads](./Create%20Posts/Alt%20text%20on%20Threads.md) | [https://developers.facebook.com/documentation/threads/posts/accessibility](https://developers.facebook.com/documentation/threads/posts/accessibility) |

</details>

<details>
<summary><b>Retrieve and Discover Posts</b></summary>

| Page | Official URL |
| --- | --- |
| [Retrieve and discover posts](./Retrieve%20and%20Discover%20Posts/Retrieve%20and%20discover%20posts.md) | [https://developers.facebook.com/documentation/threads/retrieve-and-discover-posts](https://developers.facebook.com/documentation/threads/retrieve-and-discover-posts) |
| [Retrieve user posts](./Retrieve%20and%20Discover%20Posts/Retrieve%20user%20posts.md) | [https://developers.facebook.com/documentation/threads/retrieve-and-discover-posts/retrieve-posts](https://developers.facebook.com/documentation/threads/retrieve-and-discover-posts/retrieve-posts) |
| [Mentions on Threads](./Retrieve%20and%20Discover%20Posts/Mentions%20on%20Threads.md) | [https://developers.facebook.com/documentation/threads/threads-mentions](https://developers.facebook.com/documentation/threads/threads-mentions) |
| [Keyword and topic tag search](./Retrieve%20and%20Discover%20Posts/Keyword%20and%20topic%20tag%20search.md) | [https://developers.facebook.com/documentation/threads/keyword-search](https://developers.facebook.com/documentation/threads/keyword-search) |
| [Threads trending topics](./Retrieve%20and%20Discover%20Posts/Threads%20trending%20topics.md) | [https://developers.facebook.com/documentation/threads/trending-topics](https://developers.facebook.com/documentation/threads/trending-topics) |

</details>

<details>
<summary><b>Retrieve and Manage Replies</b></summary>

| Page | Official URL |
| --- | --- |
| [Retrieve and manage replies](./Retrieve%20and%20Manage%20Replies/Retrieve%20and%20manage%20replies.md) | [https://developers.facebook.com/documentation/threads/retrieve-and-manage-replies](https://developers.facebook.com/documentation/threads/retrieve-and-manage-replies) |
| [Retrieve user replies](./Retrieve%20and%20Manage%20Replies/Retrieve%20user%20replies.md) | [https://developers.facebook.com/documentation/threads/retrieve-and-manage-replies/retrieve-replies](https://developers.facebook.com/documentation/threads/retrieve-and-manage-replies/retrieve-replies) |
| [Retrieve media replies and conversations](./Retrieve%20and%20Manage%20Replies/Retrieve%20media%20replies%20and%20conversations.md) | [https://developers.facebook.com/documentation/threads/retrieve-and-manage-replies/replies-and-conversations](https://developers.facebook.com/documentation/threads/retrieve-and-manage-replies/replies-and-conversations) |
| [Threads reply management](./Retrieve%20and%20Manage%20Replies/Threads%20reply%20management.md) | [https://developers.facebook.com/documentation/threads/reply-management](https://developers.facebook.com/documentation/threads/reply-management) |

</details>

<details>
<summary><b>Threads API Reference</b></summary>

| Page | Official URL |
| --- | --- |
| [Threads API reference](./Threads%20API%20Reference/Threads%20API%20reference.md) | [https://developers.facebook.com/documentation/threads/reference](https://developers.facebook.com/documentation/threads/reference) |
| [Publish with the Threads API](./Threads%20API%20Reference/Publish%20with%20the%20Threads%20API.md) | [https://developers.facebook.com/documentation/threads/reference/publishing](https://developers.facebook.com/documentation/threads/reference/publishing) |
| [Media retrieval](./Threads%20API%20Reference/Media%20retrieval.md) | [https://developers.facebook.com/documentation/threads/reference/media-retrieval](https://developers.facebook.com/documentation/threads/reference/media-retrieval) |
| [Threads reply management (reference)](./Threads%20API%20Reference/Threads%20reply%20management%20%28reference%29.md) | [https://developers.facebook.com/documentation/threads/reference/reply-management](https://developers.facebook.com/documentation/threads/reference/reply-management) |
| [User](./Threads%20API%20Reference/User.md) | [https://developers.facebook.com/documentation/threads/reference/user](https://developers.facebook.com/documentation/threads/reference/user) |
| [Locations](./Threads%20API%20Reference/Locations.md) | [https://developers.facebook.com/documentation/threads/reference/locations](https://developers.facebook.com/documentation/threads/reference/locations) |
| [Location search](./Threads%20API%20Reference/Location%20search.md) | [https://developers.facebook.com/documentation/threads/reference/location-search](https://developers.facebook.com/documentation/threads/reference/location-search) |
| [Threads API insights](./Threads%20API%20Reference/Threads%20API%20insights.md) | [https://developers.facebook.com/documentation/threads/reference/insights](https://developers.facebook.com/documentation/threads/reference/insights) |
| [oEmbed](./Threads%20API%20Reference/oEmbed.md) | [https://developers.facebook.com/documentation/threads/reference/oembed](https://developers.facebook.com/documentation/threads/reference/oembed) |
| [Debug](./Threads%20API%20Reference/Debug.md) | [https://developers.facebook.com/documentation/threads/reference/debug](https://developers.facebook.com/documentation/threads/reference/debug) |

</details>

<details>
<summary><b>Threads API Troubleshooting</b></summary>

| Page | Official URL |
| --- | --- |
| [Threads API troubleshooting](./Threads%20API%20Troubleshooting/Threads%20API%20troubleshooting.md) | [https://developers.facebook.com/documentation/threads/troubleshooting](https://developers.facebook.com/documentation/threads/troubleshooting) |
| [Debug access token](./Threads%20API%20Troubleshooting/Debug%20access%20token.md) | [https://developers.facebook.com/documentation/threads/troubleshooting/debug-access-token](https://developers.facebook.com/documentation/threads/troubleshooting/debug-access-token) |

</details>

<details>
<summary><b>Tools and Resources</b></summary>

| Page | Official URL |
| --- | --- |
| [Tools and resources](./Tools%20and%20Resources/Tools%20and%20resources.md) | [https://developers.facebook.com/documentation/threads/tools-and-resources](https://developers.facebook.com/documentation/threads/tools-and-resources) |
| [Threads API Postman collection](./Tools%20and%20Resources/Threads%20API%20Postman%20collection.md) | [https://developers.facebook.com/documentation/threads/tools-and-resources/postman-collection](https://developers.facebook.com/documentation/threads/tools-and-resources/postman-collection) |

</details>

## Naming and format

- File name = official page title (H1).
- Content matches the official source, except HTML entities are decoded and the trailing "Full documentation index" line is removed.
- LF line endings.

## Updating

```bash
curl -sL https://developers.facebook.com/documentation/threads/llms.txt
curl -sL https://developers.facebook.com/documentation/threads/changelog.md
```

1. Check [Threads Changelog](./Threads%20Changelog.md) and `llms.txt` for added, removed or renamed pages.
2. Append `.md` to a page URL to get its source; update only files that differ, and rename files whose titles changed.
3. Update the badge dates and page count in both READMEs.

## Disclaimer

Unofficial mirror, not affiliated with Meta. Content rights belong to Meta; the [official site](https://developers.facebook.com/documentation/threads/) is authoritative.
