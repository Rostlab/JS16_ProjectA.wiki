#### Description
Get character by name

#### Method
GET

#### Position
/api/characters/:name

:name has to be replaced by the name of the character.


#### Results

200:
```json
{"message" : "Success", "data" : character}
```

404:
```json
{ "message": "Failure. No character with that data existing!", "data": req };
```