#### Description
Get characters by data

#### Method
POST

#### Position
/api/characters/find/

#### HEAD
See [character model](https://github.com/Rostlab/JS16_ProjectA/blob/master/app/models/character.js).

Example:
```json
{"male": true,"title": "Prince of Dragonstone Ser"}
```

#### Results

200:
```json
{"message" : "Success", "data" : [characters]}
```

404:
```json
{"message":"Failure. No character with that data existing!","data": data}
```
400:
```json
{ "message": "Error: Bad request. Usage of non existing schema property!", "errorProperty": err }
```
