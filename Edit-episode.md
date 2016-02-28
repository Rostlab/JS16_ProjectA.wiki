#### Description
Edit episode

#### Method
PUT

#### Position
/api/episodes/:id

:id has to be replaced.

#### HEAD
See [episode model](https://github.com/Rostlab/JS16_ProjectA/blob/master/app/models/episode.js).

Example:
```json
{"name": "The Wars to Come", "season" : 5}
```

#### Results

200:
```json
{
  "message": "Success",
  "data": updatedEpisode
}
```

404
```json
{
  "message": "Error. No episode existing with that id",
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