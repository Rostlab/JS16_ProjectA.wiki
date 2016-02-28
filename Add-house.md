#### Description
Add house

#### Method
POST

#### Position
http://example.net/api/houses

#### HEAD
See [house model](https://github.com/Rostlab/JS16_ProjectA/blob/master/app/models/house.js).

Property 'name' is required!

Example:
```json
{"name": "Stark"}
```
#### Results

200:
```json
{"message" : "Success", "data" : house}
```
Example:
```json
{
  "message": "Success",
  "data": {
    "__v": 0,
    "name": "Stark",
    "_id": "56d1f57a264a9604f8e18da3",
    "ancestralWeapon": [],
    "title": []
  }
}
```

400
```json
{
  "message": "Error. Property not valid to schema.",
  "errorProperty": prop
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
        "message": "House validation failed",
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