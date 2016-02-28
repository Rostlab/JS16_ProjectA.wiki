#### Description
Get house by name

#### Method
GET

#### Position
http://example.net/api/houses/:houseName

:houseName has to be replaced by the name of the house.


#### Results

200:
```json
{"message" : "Success", "data" : house}
```

404:
```json
{ "message": "Failure. No house with that data existing!", "data": req };
```