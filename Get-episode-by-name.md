#### Description
Get episode by name

#### Method
GET

#### Position
/api/episodes/:name

:name has to be replaced by the name of the house.


#### Results

200:
```json
{"message" : "Success", "data" : episode}
```

404:
```json
{ "message": "Failure. No episode with that data existing!", "data": req };
```