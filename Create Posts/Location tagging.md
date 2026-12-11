# Location tagging



You can use the Threads API to search for and tag locations when creating media.

## Permissions

Searching for and tagging locations requires an appropriate access token and permissions. While you are testing, you can generate tokens and grant your app permissions by using the Graph API Explorer.

* `threads_basic` — Required for making any calls to all Threads API endpoints.
* `threads_content_publish` — Required for Threads publishing endpoints only.
* `threads_location_tagging` — Required for making `GET` calls to the location search endpoint and for making `POST` calls to the publishing endpoints with a location tag.

If your app has not been approved for advanced access for the `threads_content_publish` permission, you can only post on behalf of [Threads testers](https://developers.facebook.com/documentation/threads/get-started#threads-testers) on your app. After your app is published and approved, you can post on behalf of any Threads user who grants your app the permission.

## Search

Use [`GET /location_search`](https://developers.facebook.com/documentation/threads/reference/location-search) to find locations by text or coordinates. Provide `q` for a text search or both `latitude` and `longitude` for a coordinate search. You can also combine all three parameters.

**Note:** With standard access to `threads_location_tagging`, the endpoint searches for "Menlo Park" instead of using the submitted query or coordinates. With advanced access, it uses the search parameters you send.

### Example request with query

```bash
curl -i -G \
  "https://graph.threads.com/v1.0/location_search?access_token=<ACCESS_TOKEN>" \
  --data-urlencode "q=some place" \
  -d "fields=id,name,address,city,country,latitude,longitude,postal_code"
```

### Example request with latitude and longitude

```bash
curl -i -G \
  "https://graph.threads.com/v1.0/location_search?access_token=<ACCESS_TOKEN>" \
  -d "latitude=12.3456" \
  -d "longitude=12.3456" \
  -d "fields=id,name,address,city,country,latitude,longitude,postal_code"
```

### Example response

```json
{
  "data": [
    {
      "id": "12345",
      "name": "Facebook Headquarters",
      "address": "1 Hacker Way",
      "city": "Menlo Park",
      "country": "USA",
      "latitude": 37.48375115774628,
      "longitude": -122.14892131843617,
      "postal_code": "94025"
    }
  ]
}
```

Location IDs are returned as strings. If you omit `fields`, the response includes `id` and `name` by default. The `location_search` response is not paginated.

## Tagging

You can attach a location tag when making a request to the `POST /threads` endpoint to create a media object. Include the following parameter in your request:

* `location_id` — The ID of the location being tagged.

### Example request

```bash
curl -i -X POST \
  "https://graph.threads.com/v1.0/<THREADS_USER_ID>/threads?media_type=TEXT&access_token=<ACCESS_TOKEN>" \
  --data-urlencode "text=<TEXT>" \
  -d location_id=12345
```

### Example response

```json
{
  "id": "1234567" // Threads Media Container ID
}
```

The request above creates a Threads media container that, once [published](https://developers.facebook.com/documentation/threads/posts#step-2-publish-the-threads-media-container), contains a location tag.

## Media retrieval

Make a request to the `GET /threads` or `GET /{threads-media-id}` endpoint to retrieve media object(s). Make sure to include the following fields with your API request:

* `location_id` — The ID of the location tagged to the media.
* `location` — The location tagged to the media.

### Example request

```bash
curl -i -G \
  "https://graph.threads.com/v1.0/<THREADS_MEDIA_ID>?access_token=<ACCESS_TOKEN>" \
  -d "fields=id,location_id,location{id,address,city,country,name,latitude,longitude,postal_code}"
```

### Example response

```json
{
  "id": "12345", // Threads Media ID
  "location_id": "12345", // Location Tag ID
  "location": {
    "data": [
      {
        // Location Tag Object
        "id": "12345",
        "address": "1 Hacker Way",
        "name": "Facebook Headquarters",
        "city": "Menlo Park",
        "country": "USA",
        "latitude": 37.48375115774628,
        "longitude": -122.14892131843617,
        "postal_code": "94025"
      }
    ]
  }
}
```

## Location retrieval

Make a request to the [`GET /{location-id}` endpoint](https://developers.facebook.com/documentation/threads/reference/locations) to retrieve a location object.

### Available fields

| Name | Description |
| --- | --- |
| `id` | The location's ID. |
| `address` | Address of the location. |
| `name` | Name of the location. |
| `city` | City of the location. |
| `country` | Country of the location. |
| `latitude` | Latitude of the location. |
| `longitude` | Longitude of the location. |
| `postal_code` | Postal Code of the location. |

### Example request

```bash
curl -i -G \
  "https://graph.threads.com/v1.0/<THREADS_LOCATION_ID>?access_token=<ACCESS_TOKEN>" \
  -d "fields=id,address,name,city,country,latitude,longitude,postal_code"
```

### Example response

```json
{
  "id": "12345",
  "address": "1 Hacker Way",
  "name": "Facebook Headquarters",
  "city": "Menlo Park",
  "country": "USA",
  "latitude": 37.48375115774628,
  "longitude": -122.14892131843617,
  "postal_code": "94025"
}
```