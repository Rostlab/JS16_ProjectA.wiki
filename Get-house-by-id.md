#### Description
Get house by id

#### Method
GET

#### Position
http://example.net/api/houses/byId/:houseId

:houseId has to be replaced by the id of the house.


#### Results

200:
```json
{"message" : "Success", "data" : house}
```

404:
```json
{ "message": "Failure. No house with that data existing!", "data": req };
```
