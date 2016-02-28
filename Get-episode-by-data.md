#### Description
Get episode by data

#### Method
POST

#### Position
/api/episodes/find/

#### HEAD
See [episode model](https://github.com/Rostlab/JS16_ProjectA/blob/master/app/models/episode.js).

Example:
```json
{"season": 2,"nr": 4}
```

#### Results

200:
```json
{"message" : "Success", "data" : episode}
```

404:
```json
{"message":"Failure. No episode with that data existing!","data": data}
```
400:
```json
{ message: 'Error: Bad request. Usage of non existing schema property!', errorProperty: err }
```
