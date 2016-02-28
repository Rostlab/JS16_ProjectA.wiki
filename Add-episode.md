#### Description
Add episode

#### Method
POST

#### Position
/api/episodes

#### HEAD
See [episode model](https://github.com/Rostlab/JS16_ProjectA/blob/master/app/models/episode.js).

Property 'name' is required!

Example:
```json
{"name": "The Wars to Come"}
```
#### Results

200:
```json
{"message" : "Success", "data" : episode}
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