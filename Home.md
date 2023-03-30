# Mushroom ID API v1 Documentation
*⚠️ This service is in beta version and may undergo changes which may not be compatible with the current version.*

[Mushoom ID](https://web.plant.id/mushroom-id/) is a mushroom identification service based on machine learning. Once you [obtain the API key](https://admin.mlapi.ai/signup), you can try our [example code](https://github.com/flowerchecker/Mushroom-id-API/tree/main/python) to speed up the development of your implementation.

## API description
Mushroom ID provides JSON REST API. 
Basic usage of the API is through POST, GET and DELETE requests with Content-Type `application/json`. 
The POST requests usually contain your data in the following format:
```
{
    "str_param": "value",
    "int_param": 123,
    ...
}
```
In this format, images are decoded as [Base64 encoded](https://en.wikipedia.org/wiki/Base64) strings.

As an alternative, you can send your data with Content-Type `multipart/form-data`. In that case, images are sent as files and your parameters as JSON strings in the field `data`.

## Authentication
For authentication you need a personal `api_key` ([request one here](https://admin.mlapi.ai/signup)).

The easiest way how to authenticate is to include `Api-Key` header with your `api_key`. 
For more authentication methods see [Authentication](https://github.com/flowerchecker/Mushroom-id-API/wiki/Authentication).

## API endpoints
* [**Request identification 🍄**](https://github.com/flowerchecker/Mushroom-id-API/wiki/Request-identification)

* [**Retrieve identification 🔁**](https://github.com/flowerchecker/Mushroom-id-API/wiki/Retrieve-identification) 

* [**Delete identification 🗑️**](https://github.com/flowerchecker/Mushroom-id-API/wiki/Delete-identification)

## API response example
The result is in JSON format. See an example [here](https://github.com/flowerchecker/Mushroom-id-API/blob/main/response_create_identification.json).

## Usage examples
You can see an example of request in [Python](https://github.com/flowerchecker/Mushroom-id-API/tree/main/python).

## Online support
If you need help, contact us at [support@mlapi.ai](mailto:support@mlapi.ai).