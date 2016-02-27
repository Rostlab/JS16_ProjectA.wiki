#### Description
Add house type

#### Method
POST

#### Position
http://example.net/api/houseTypes

#### HEAD
See [house type model](https://github.com/Rostlab/JS16_ProjectA/blob/master/app/models/houseType.js).

Property 'name' is required!

Example:
```json
{"name": "Extinct Great house"}
```
#### Results

200:
```json
{"message" : "Success", "data" : houseType}
```
Example:
```json
{
  "message": "Success",
  "data": {
    "__v": 0,
    "name": "Extinct Great house",
    "_id": "56d201b7979b3caaff90f183"
  }
}
```
400
```json
{"message" : "Error: Bad request", "error" : err}
```
Example:
```json
{
    "message": "Error: Bad request.",
    "error": {
        "message": "HouseType validation failed",
        "name": "ValidationError",
        "errors": {
            "name": {
                "properties": {
                    "type": "required",
                    "message": "Path `{PATH}` is required.",
                    "path": "name"
                },
                "message": "Path `name` is required.",
                "name": "ValidatorError",
                "kind": "required",
                "path": "name"
            }
        }
    }
}
```