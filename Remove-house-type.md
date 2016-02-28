#### Description
Remove house type

#### Method
DELETE

#### Position
/api/houseTypes/:houseTypeId

:houseTypeId has to be replaced.

#### Results

200:
```json
{
  "message": "Success."
}
```

404:
```json
{
  "message": "Failure: No house with that id is existing.",
  "id": :houseTypeId
}
```
