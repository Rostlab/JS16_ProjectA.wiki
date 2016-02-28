#### Description
Get house by data

#### Method
POST

#### Position
http://example.net/api/houses/find/

#### HEAD
See [house model](https://github.com/Rostlab/JS16_ProjectA/blob/master/app/models/house.js).

Example:
```json
{"name": "Lannister","words": "Hear Me Roar!"}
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
    "_id": "56d213b0bc9935e40b0d1091",
    "name": "Lannister",
    "__v": 0,
    "words": "Hear Me Roar!",
    "updatedAt": "2016-02-28T16:11:28.006Z",
    "createdAt": "2016-02-28T16:11:28.006Z",
    "ancestralWeapon": [],
    "title": []
  }
}
```

404:
```json
{"message":"Failure. No house with that data existing!","data": data}
```
400:
```json
{ message: 'Error: Bad request. Usage of non existing schema property!', errorProperty: err }
```
