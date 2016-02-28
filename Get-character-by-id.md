#### Description
Get character by id

#### Method
GET

#### Position
/api/characters/byId/:id

:id has to be replaced by the id of the house.


#### Results

200:
```json
{"message" : "Success", "data" : character}
```

404:
```json
{ "message": "Failure. No character with that data existing!", "data": req };
```
