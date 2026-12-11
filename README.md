<div align="center">

# Threads API 文件

Meta 官方 Threads API 文件的 Markdown 副本

[![Threads](https://img.shields.io/badge/Threads-000000?style=for-the-badge&logo=threads&logoColor=white)](https://developers.facebook.com/documentation/threads/)
[![Meta](https://img.shields.io/badge/Meta-0467DF?style=for-the-badge&logo=meta&logoColor=white)](https://developers.facebook.com/)
[![Markdown](https://img.shields.io/badge/Markdown-000000?style=for-the-badge&logo=markdown&logoColor=white)](#命名與格式)

[![Pages](https://img.shields.io/badge/pages-50-000000?style=flat-square)](#完整索引)
[![Last sync](https://img.shields.io/badge/last%20sync-2026--12--11-0a7cff?style=flat-square)](#如何更新)
[![Changelog](https://img.shields.io/badge/official%20changelog-2026--08--18-6e40c9?style=flat-square)](./Threads%20Changelog.md)
[![Last commit](https://img.shields.io/github/last-commit/Scorpio-meow/Threads-API?style=flat-square&logo=github)](https://github.com/Scorpio-meow/Threads-API/commits/main)
[![Repo size](https://img.shields.io/github/repo-size/Scorpio-meow/Threads-API?style=flat-square)](https://github.com/Scorpio-meow/Threads-API)

[English](./README.en.md) · **繁體中文**

[快速開始](#快速開始) ·
[API 一覽](#api-一覽) ·
[常見任務](#常見任務) ·
[目錄結構](#目錄結構) ·
[完整索引](#完整索引) ·
[如何更新](#如何更新)

</div>

## 快速開始

1. [Threads API](./Threads%20API.md)、[Threads API overview](./Threads%20API%20overview.md)
2. [Create an app for the Threads API](./Get%20Started/Create%20an%20app%20for%20the%20Threads%20API.md) → [Get access tokens](./Get%20Started/Get%20access%20tokens.md) → [Threads long-lived access tokens](./Get%20Started/Threads%20long-lived%20access%20tokens.md)

## API 一覽

```mermaid
flowchart LR
    A["threads.com/oauth/authorize"] -->|code| B["POST /oauth/access_token<br/>短效 token"]
    B -->|th_exchange_token| C["GET /access_token<br/>長效 token"]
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

| 限制 | 值 |
| --- | --- |
| 發文數 | 24 小時 250 則，輪播算 1 則 |
| API 呼叫量 | 24 小時 `4800 × Impressions` |
| 貼文字數 | 500 字元 |
| 發布前等待 | 約 30 秒 |
| 長效 token | 60 天，滿 24 小時可刷新 |

## 常見任務

| 任務 | 文件 |
| --- | --- |
| 建立 app | [Create an app for the Threads API](./Get%20Started/Create%20an%20app%20for%20the%20Threads%20API.md) |
| Access token | [Get access tokens](./Get%20Started/Get%20access%20tokens.md)、[Threads long-lived access tokens](./Get%20Started/Threads%20long-lived%20access%20tokens.md)、[App access tokens](./Get%20Started/App%20access%20tokens.md) |
| 發文 | [Threads posts](./Create%20Posts/Threads%20posts.md) |
| 回覆 | [Create replies](./Create%20Posts/Create%20replies.md)、[Threads reply management](./Retrieve%20and%20Manage%20Replies/Threads%20reply%20management.md) |
| 讀取貼文與回覆 | [Retrieve user posts](./Retrieve%20and%20Discover%20Posts/Retrieve%20user%20posts.md)、[Retrieve media replies and conversations](./Retrieve%20and%20Manage%20Replies/Retrieve%20media%20replies%20and%20conversations.md) |
| 搜尋 | [Keyword and topic tag search](./Retrieve%20and%20Discover%20Posts/Keyword%20and%20topic%20tag%20search.md) |
| 熱門趨勢 | [Threads trending topics](./Retrieve%20and%20Discover%20Posts/Threads%20trending%20topics.md) |
| 成效數據 | [Threads Insights API](./Threads%20Insights%20API.md) |
| Webhooks | [Webhooks for Threads](./Webhooks%20for%20Threads.md) |
| 嵌入與分享連結 | [Embed a Threads post](./Embed%20a%20Threads%20post.md)、[Web intents](./Web%20intents.md) |
| 疑難排解 | [Threads API troubleshooting](./Threads%20API%20Troubleshooting/Threads%20API%20troubleshooting.md)、[Debug access token](./Threads%20API%20Troubleshooting/Debug%20access%20token.md) |
| 更新紀錄 | [Threads Changelog](./Threads%20Changelog.md) |

## 目錄結構

| 資料夾 | 頁數 | 內容 |
| --- | --- | --- |
| 根目錄 | 9 | 總目錄、概覽、個人檔案、成效、Webhooks、oEmbed、Web Intents、刪除貼文、Changelog |
| [`Get Started/`](./Get%20Started) | 5 | 建立 app、user token、app token |
| [`Create Posts/`](./Create%20Posts) | 13 | 單則與輪播、回覆、轉發、引用、幽靈貼文、投票、劇透、文字附件、IG 限時動態、地點、地理限制、替代文字 |
| [`Retrieve and Discover Posts/`](./Retrieve%20and%20Discover%20Posts) | 5 | 使用者貼文、Mentions、搜尋、熱門趨勢 |
| [`Retrieve and Manage Replies/`](./Retrieve%20and%20Manage%20Replies) | 4 | 回覆與對話串、隱藏回覆、回覆權限、回覆審核 |
| [`Threads API Reference/`](./Threads%20API%20Reference) | 10 | 端點與參數參考 |
| [`Threads API Troubleshooting/`](./Threads%20API%20Troubleshooting) | 2 | 疑難排解、token 除錯 |
| [`Tools and Resources/`](./Tools%20and%20Resources) | 2 | Postman Collection 等 |

## 完整索引

<details>
<summary><b>根目錄</b></summary>

| 頁面 | 官方網址 |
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

| 頁面 | 官方網址 |
| --- | --- |
| [Get started with the Threads API](./Get%20Started/Get%20started%20with%20the%20Threads%20API.md) | [https://developers.facebook.com/documentation/threads/get-started](https://developers.facebook.com/documentation/threads/get-started) |
| [Create an app for the Threads API](./Get%20Started/Create%20an%20app%20for%20the%20Threads%20API.md) | [https://developers.facebook.com/documentation/threads/get-started/create-an-app](https://developers.facebook.com/documentation/threads/get-started/create-an-app) |
| [Get access tokens](./Get%20Started/Get%20access%20tokens.md) | [https://developers.facebook.com/documentation/threads/get-started/get-access-tokens-and-permissions](https://developers.facebook.com/documentation/threads/get-started/get-access-tokens-and-permissions) |
| [Threads long-lived access tokens](./Get%20Started/Threads%20long-lived%20access%20tokens.md) | [https://developers.facebook.com/documentation/threads/get-started/long-lived-tokens](https://developers.facebook.com/documentation/threads/get-started/long-lived-tokens) |
| [App access tokens](./Get%20Started/App%20access%20tokens.md) | [https://developers.facebook.com/documentation/threads/get-started/app-access-tokens](https://developers.facebook.com/documentation/threads/get-started/app-access-tokens) |

</details>

<details>
<summary><b>Create Posts</b></summary>

| 頁面 | 官方網址 |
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

| 頁面 | 官方網址 |
| --- | --- |
| [Retrieve and discover posts](./Retrieve%20and%20Discover%20Posts/Retrieve%20and%20discover%20posts.md) | [https://developers.facebook.com/documentation/threads/retrieve-and-discover-posts](https://developers.facebook.com/documentation/threads/retrieve-and-discover-posts) |
| [Retrieve user posts](./Retrieve%20and%20Discover%20Posts/Retrieve%20user%20posts.md) | [https://developers.facebook.com/documentation/threads/retrieve-and-discover-posts/retrieve-posts](https://developers.facebook.com/documentation/threads/retrieve-and-discover-posts/retrieve-posts) |
| [Mentions on Threads](./Retrieve%20and%20Discover%20Posts/Mentions%20on%20Threads.md) | [https://developers.facebook.com/documentation/threads/threads-mentions](https://developers.facebook.com/documentation/threads/threads-mentions) |
| [Keyword and topic tag search](./Retrieve%20and%20Discover%20Posts/Keyword%20and%20topic%20tag%20search.md) | [https://developers.facebook.com/documentation/threads/keyword-search](https://developers.facebook.com/documentation/threads/keyword-search) |
| [Threads trending topics](./Retrieve%20and%20Discover%20Posts/Threads%20trending%20topics.md) | [https://developers.facebook.com/documentation/threads/trending-topics](https://developers.facebook.com/documentation/threads/trending-topics) |

</details>

<details>
<summary><b>Retrieve and Manage Replies</b></summary>

| 頁面 | 官方網址 |
| --- | --- |
| [Retrieve and manage replies](./Retrieve%20and%20Manage%20Replies/Retrieve%20and%20manage%20replies.md) | [https://developers.facebook.com/documentation/threads/retrieve-and-manage-replies](https://developers.facebook.com/documentation/threads/retrieve-and-manage-replies) |
| [Retrieve user replies](./Retrieve%20and%20Manage%20Replies/Retrieve%20user%20replies.md) | [https://developers.facebook.com/documentation/threads/retrieve-and-manage-replies/retrieve-replies](https://developers.facebook.com/documentation/threads/retrieve-and-manage-replies/retrieve-replies) |
| [Retrieve media replies and conversations](./Retrieve%20and%20Manage%20Replies/Retrieve%20media%20replies%20and%20conversations.md) | [https://developers.facebook.com/documentation/threads/retrieve-and-manage-replies/replies-and-conversations](https://developers.facebook.com/documentation/threads/retrieve-and-manage-replies/replies-and-conversations) |
| [Threads reply management](./Retrieve%20and%20Manage%20Replies/Threads%20reply%20management.md) | [https://developers.facebook.com/documentation/threads/reply-management](https://developers.facebook.com/documentation/threads/reply-management) |

</details>

<details>
<summary><b>Threads API Reference</b></summary>

| 頁面 | 官方網址 |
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

| 頁面 | 官方網址 |
| --- | --- |
| [Threads API troubleshooting](./Threads%20API%20Troubleshooting/Threads%20API%20troubleshooting.md) | [https://developers.facebook.com/documentation/threads/troubleshooting](https://developers.facebook.com/documentation/threads/troubleshooting) |
| [Debug access token](./Threads%20API%20Troubleshooting/Debug%20access%20token.md) | [https://developers.facebook.com/documentation/threads/troubleshooting/debug-access-token](https://developers.facebook.com/documentation/threads/troubleshooting/debug-access-token) |

</details>

<details>
<summary><b>Tools and Resources</b></summary>

| 頁面 | 官方網址 |
| --- | --- |
| [Tools and resources](./Tools%20and%20Resources/Tools%20and%20resources.md) | [https://developers.facebook.com/documentation/threads/tools-and-resources](https://developers.facebook.com/documentation/threads/tools-and-resources) |
| [Threads API Postman collection](./Tools%20and%20Resources/Threads%20API%20Postman%20collection.md) | [https://developers.facebook.com/documentation/threads/tools-and-resources/postman-collection](https://developers.facebook.com/documentation/threads/tools-and-resources/postman-collection) |

</details>

## 命名與格式

- 檔名 = 官方頁面標題（H1）。
- 內容與官方相同，僅還原 HTML 實體、移除頁尾的「Full documentation index」行。
- LF 換行。

## 如何更新

```bash
curl -sL https://developers.facebook.com/documentation/threads/llms.txt
curl -sL https://developers.facebook.com/documentation/threads/changelog.md
```

1. 對照 [Threads Changelog](./Threads%20Changelog.md) 與 `llms.txt`，找出新增、移除、改名的頁面。
2. 頁面網址加 `.md` 取得原文，只更新有差異的檔案；改名的頁面同步改檔名。
3. 更新兩份 README 徽章的日期與頁數。

## 聲明

非官方副本，與 Meta 無關。內容權利屬於 Meta，以[官方網站](https://developers.facebook.com/documentation/threads/)為準。
