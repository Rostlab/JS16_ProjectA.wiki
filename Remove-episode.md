#### Description
Remove episode

#### Method
DELETE

#### Position
/api/episodes/:id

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
  "message": "Failure: No episode with that id is existing."
  "id": :id
}
```
