# Location search



The Threads location search endpoint allows you to search for locations which can then be tagged in Threads posts. See [Location tagging](https://developers.facebook.com/documentation/threads/create-posts/location-tagging) for more information.

## `GET /location_search`

Search for locations by text or coordinates. Provide `q`, both `latitude` and `longitude`, or all three parameters.

### Parameters

| Name | Description |
| --- | --- |
| `access_token`<br><br>string | **Required.**  <br>Threads API user access token. |
| `q`<br><br>string | **Optional.**  <br>The text to search for. Required unless you provide both `latitude` and `longitude`. |
| `latitude`<br><br>float | **Optional.**  <br>The latitude coordinate to search for. This must be used with `longitude`. |
| `longitude`<br><br>float | **Optional.**  <br>The longitude coordinate to search for. This must be used with `latitude`. |
| `fields`<br><br>string | **Optional.**  <br>A comma-separated list of the fields to be returned.  <br>**Values:** `id` *(default)*, `name` *(default)*, `address`, `city`, `country`, `latitude`, `longitude`, `postal_code` |