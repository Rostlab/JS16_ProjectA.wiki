#### Description
Remove character

#### Method
DELETE

#### Position
/api/character/:id

:id has to be replaced.

#### Results

200:
```json
{
  "message": "Success."
}
```

404
```json
{
  "message": "Failure: No character with that id is existing."
  "id": :id
}
```
