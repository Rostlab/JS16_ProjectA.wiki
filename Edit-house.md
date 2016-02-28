#### Description
Edit house

#### Method
PUT

#### Position
/api/houses/:houseId

:houseId has to be replaced.

#### HEAD
See [house model](https://github.com/Rostlab/JS16_ProjectA/blob/master/app/models/house.js).

Example:
```json
{"name": "Lannister", "words" : "Hear Me Roar!"}
```

#### Results

200:
```json
{
  "message": "Success",
  "data": updatedHouse
}
```

Example:
```json
{
  "message": "Success",
  "data": {
    "_id": "56d213b0bc9935e40b0d1091",
    "name": "Lennister",
    "__v": 0,
    "words": "Hear Me Roar!",
    "ancestralWeapon": [],
    "title": []
  }
}
```

404
```json
{
  "message": "Error. No house existing with that id",
  "id": :houseId
}
```

400
```json
{
  "message": "Error: Bad request. No such property.",
  "errorProperty": prop
}
```



400
```json
{
  "message": "Error: Bad request.",
  "error": error
}
```
```json
{
  "message": "Error: Bad request.",
  "error": {
    "message": "Cast to ObjectId failed for value \"56d213b0bsc9935e40b0d1091\" at path \"_id\"",
    "name": "CastError",
    "kind": "ObjectId",
    "value": "56d213b0bsc9935e40b0d1091",
    "path": "_id"
  }
}
```
