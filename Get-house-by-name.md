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

200:
```json
{"message":"Failure. No house with name \":houseName\" existing!"}
```
400
```json
{"message" : "Error", "error" : err}
```
