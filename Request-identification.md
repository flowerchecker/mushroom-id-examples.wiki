_Send us mushroom photos and get the JSON result with species suggestions._

See the Mushroom ID API [product page](https://web.plant.id/mushroom-id/) for more info.

# Request

Endpoint:
- ```https://mushroom.mlapi.ai/api/v1/identification```

Request method:
- POST

Required parameters:
- **`images`** - **a list** of one or more images of the mushroom you want to identify (images should be encoded as strings in Base64)

Optional POST parameters:
- `latitude` - geographic coordinate (float) - increases the identification accuracy
- `longitude` - geographic coordinate (float) - increases the identification accuracy
- `similar_images` - boolean - request similar images of the suggested taxons
- `custom_id` - unique identifier you can set for your purpose (int) - can be used for handling network connection errors

Optional GET parameters:
- `details` - strings separated by a comma (e.g., "common_names,gbif_id,taxonomy"),
  that determine which information about the suggested taxons will be included
  in the response. See the list of available details in [`details` documentation](https://github.com/flowerchecker/Mushroom-id-API/wiki/Details).
- `language` - languages codes (ISO 639-1) separated by a comma (e.g., "en,de") used for language-dependent details (default "en")
- `async` - make an asynchronous call

# Response example

The result in the JSON format represents the identification object with the following content:
- `access_token` - a unique identifier of the identification
- `model_version` - a version of the model used for the identification
- `custom_id` - a unique identifier you can set for your purpose
- `input`- a part of the response which sums up which imputes where sent in the request (including image and some of the optional parameters)
- `result` - a part of the response where the species suggestions and additional information are included, this part at the moment contains only `classification` (a part of the response where classification of the species is listed) in which a list of `suggestions` is submerged, each `suggestion` consists of: 
  - `id` - the id of the suggested taxon, which doesn't change over time
  - `name` - the name of the insect in our database (this name can change over time)
  - `probability` - certainty level that suggested the insect is the one from the photo
  - `similar_images` - list of representative images of the identified species carefully selected by the model, so it resembles the input image, the list contains dictionaries with image data (`id`, `similarity`, `url`, `url_small`) and license data (`license_name`, `license_url`, `citation`) if citation for the representative image is needed.
  - `details` - info you requested (if available), see [`details` documentation](https://github.com/flowerchecker/Mushroom-id-API/wiki/Details)
- `status` - `CREATED`, `COMPLETED`, or `FAILED`
- `sla_compliant_client` - boolean
- `sla_compliant_system` - boolean
- `created` - datetime
- `completed` - datetime

See the **[JSON response example](https://github.com/flowerchecker/Mushroom-id-API/blob/main/response_create_identification.json).**
