#### Description
Remove house

#### Method
DELETE

#### Position
/api/houses/:houseId

:houseId has to be replaced.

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
  "message": "Failure: No house with the id \":houseId\" is existing."
}
```
