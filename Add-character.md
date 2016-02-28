#### Description
Add character

#### Method
POST

#### Position
/api/characters

#### HEAD
See [character model](https://github.com/Rostlab/JS16_ProjectA/blob/master/app/models/character.js).

Property 'name' is required!

Example:
```json
{"name": "Robert Stark"}
```
#### Results

200:
```json
{"message" : "Success", "data" : character}
```

400
```json
{
  "message": "Error. Property not valid to schema.",
  "errorProperty": prop
}
```

400
```json
{"message" : "Error: Bad request", "error" : err}
```