#### Description
Get episode by id

#### Method
GET

#### Position
/api/episodes/byId/:id

:id has to be replaced by the id of the house.


#### Results

200:
```json
{"message" : "Success", "data" : episode}
```

404:
```json
{ "message": "Failure. No episode with that data existing!", "data": req };
```
