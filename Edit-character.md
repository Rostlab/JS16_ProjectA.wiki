#### Description
Edit character

#### Method
PUT

#### Position
/api/characters/:id

:id has to be replaced.

#### HEAD
See [character model](https://github.com/Rostlab/JS16_ProjectA/blob/master/app/models/character.js).

Example:
```json
{"male": false}
```

#### Results

200:
```json
{
  "message": "Success",
  "data": updatedCharacter
}
```

404
```json
{
  "message": "Error. No character existing with that id",
  "id": :id
}
```

400
```json
{
  "message": "Error: Bad request. No such property.",
  "errorProperty": prop
}
```

400
```json
{
  "message": "Error: Bad request.",
  "error": error
}
```