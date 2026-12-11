# Share posts to Instagram Stories



You can enable cross-sharing of a Threads post as a Story on your linked Instagram account by including the `crossreshare_to_ig` parameter when you create content using any of the Threads [publishing](https://developers.facebook.com/documentation/threads/create-posts) endpoints.

## Limitations

* The user must have a linked Instagram account. If the user has no linked account, the API rejects the request to create a container with `crossreshare_to_ig=true`.
* Cross-sharing creates an Instagram Story, which expires after 24 hours per standard Instagram Story behavior.
* The cross-shared Story is created through the standard Instagram Story flow, so it respects the user's existing Instagram account privacy settings and Story audience controls.

## Permissions

Sharing Threads posts to Instagram Stories requires an appropriate [access token](https://developers.facebook.com/documentation/threads/get-started/get-access-tokens-and-permissions) and permissions. While you are testing, you can generate tokens and grant your app permissions by using the [Graph API Explorer](https://developers.facebook.com/tools/explorer/).

The following permissions are required:

* `threads_basic` — Required for making calls to all Threads API endpoints.
* `threads_content_publish` — Required for Threads publishing endpoints only.
* `threads_share_to_instagram` — Required for cross-sharing the Threads post to the user's linked Instagram account as a Story.

If your app has not been approved for advanced access for the `threads_content_publish` permission, you can only post on behalf of [Threads testers](https://developers.facebook.com/documentation/threads/get-started#threads-testers) on your app. After your app is published and approved, you can post on behalf of any Threads user who grants your app the permission.

## Create a cross-shared post

To share a Threads post to a linked Instagram account as a Story, set `crossreshare_to_ig=true` when you create the media container. The Story uses light mode by default. To share in dark mode, also set `crossreshare_to_ig_dark_mode=true` on the same request. Setting the dark mode flag alone does not enable sharing.

You can share text, image, video, and carousel posts.

### Parameters

| Name | Description |
| --- | --- |
| `crossreshare_to_ig`<br><br>Boolean | Cross-shares a Threads post to a linked Instagram account as a Story when set to `true`.<br><br>**Values:** `true`, `false` *(default)* |
| `crossreshare_to_ig_dark_mode`<br><br>Boolean | Set to `true` to use dark mode for the Story. This parameter does not enable sharing. For dark mode, set both `crossreshare_to_ig` and `crossreshare_to_ig_dark_mode` to `true` on the same request.<br><br>**Values:** `true`, `false` *(default)* |

### Response fields

When you enable cross-sharing, the publish response can include `crossreshare_to_ig_status`:

| Name | Description |
| --- | --- |
| `id`<br><br>numeric string | The ID of the published Threads media. |
| `crossreshare_to_ig_status`<br><br>string | The status of the cross-share to Instagram Stories.  <br>**Values:** `SUCCESS`, `FAILED` |

**Note:** If sharing to Instagram Stories fails after the Threads post is published, the Threads post remains published. If `crossreshare_to_ig_status` is missing, the response does not confirm whether the Story was created.

### Step 1: Create a Threads media container

Set `crossreshare_to_ig=true` when you create the media container. For dark mode, also set `crossreshare_to_ig_dark_mode=true`.

#### Example request

This request creates a container for sharing in light mode.

```bash
curl -X POST \
  -d "media_type=TEXT" \
  --data-urlencode "text=<POST_TEXT>" \
  -d "crossreshare_to_ig=true" \
  -d "access_token=<ACCESS_TOKEN>" \
  "https://graph.threads.com/v1.0/<THREADS_USER_ID>/threads"
```

For dark mode, send both parameters:

```bash
curl -X POST \
  -d "media_type=TEXT" \
  --data-urlencode "text=<POST_TEXT>" \
  -d "crossreshare_to_ig=true" \
  -d "crossreshare_to_ig_dark_mode=true" \
  -d "access_token=<ACCESS_TOKEN>" \
  "https://graph.threads.com/v1.0/<THREADS_USER_ID>/threads"
```

#### Example response

```json
{
  "id": "<MEDIA_CONTAINER_ID>"
}
```

### Step 2: Publish the media container

Use the `POST /{threads-user-id}/threads_publish` endpoint to publish the media container. When present, `crossreshare_to_ig_status` reports the Story sharing result.

#### Example request

```bash
curl -X POST \
  -d "creation_id=<MEDIA_CONTAINER_ID>" \
  -d "access_token=<ACCESS_TOKEN>" \
"https://graph.threads.com/v1.0/<THREADS_USER_ID>/threads_publish"
```

#### Example response

```json
{
  "id": "<THREADS_MEDIA_ID>",
  "crossreshare_to_ig_status": "SUCCESS"
}
```