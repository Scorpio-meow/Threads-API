# Threads API troubleshooting



## Publishing does not return a media ID

If you are able to create a container for a video but the `POST /{threads-user-id}/threads_publish` endpoint does not return the published media ID, then you can get the container's publishing status by querying the `GET /{threads-container-id}` endpoint. This endpoint returns one of the following:

* `EXPIRED` — The container was not published within 24 hours and has expired.
* `ERROR` — The container failed to complete the publishing process.
* `FINISHED` — The container and its media object are ready to be published.
* `IN_PROGRESS` — The container is still in the publishing process.
* `PUBLISHED` — The container's media object has been published.

If the status is `PUBLISHED`, the post has already been published. Sending the `POST /{threads-user-id}/threads_publish` request again with the same `creation_id` doesn't publish it again. Instead, it returns the ID of the existing post.

In case of an error, the endpoint returns one of the following error messages:

* `FAILED_DOWNLOADING_VIDEO`
* `FAILED_PROCESSING_AUDIO`
* `FAILED_PROCESSING_VIDEO`
* `INVALID_ASPEC_RATIO`
* `INVALID_BIT_RATE`
* `INVALID_DURATION`
* `INVALID_FRAME_RATE`
* `INVALID_AUDIO_CHANNELS`
* `INVALID_AUDIO_CHANNEL_LAYOUT`
* `UNKNOWN`

We recommend querying a container's status once per minute, for no more than 5 minutes.

### Example request

```bash
curl -s -X GET \
"https://graph.threads.com/v1.0/<MEDIA_CONTAINER_ID>?fields=status,error_message&access_token=<ACCESS_TOKEN>"
```

### Example response

```json
{
  "status": "FINISHED",
  "id": "17889615691921648"
}
```

### Example error response {#example-response-in-case-of-error}

```json
{
  "status": "ERROR",
  "id": "17889615691921648",
  "error_message": "FAILED_DOWNLOADING_VIDEO"
}
```

## Retrieve quota limits

To check that a user has not exhausted their API quota limits for publishing, reply publishing, deleting, and location search, you can make a call to the
`GET /{threads-user-id}/threads_publishing_limit` endpoint. This returns a user's current Threads API usage total.

### Example request

```bash
curl -s -X GET \
"https://graph.threads.com/v1.0/<THREADS_USER_ID>/threads_publishing_limit?fields=quota_usage,config,reply_quota_usage,reply_config,delete_quota_usage,delete_config,location_search_quota_usage,location_search_config&access_token=<ACCESS_TOKEN>"
```

### Example response

```json
{
  "data": [
    {
      "quota_usage": 0,
      "config": {
        "quota_total": 250,
        "quota_duration": 86400
      },
      "reply_quota_usage": 0,
      "reply_config": {
        "quota_total": 1000,
        "quota_duration": 86400
      },
      "delete_quota_usage": 0,
      "delete_config": {
        "quota_total": 100,
        "quota_duration": 86400
      },
      "location_search_quota_usage": 0,
      "location_search_config": {
        "quota_total": 500,
        "quota_duration": 86400
      }
    }
  ]
}
```