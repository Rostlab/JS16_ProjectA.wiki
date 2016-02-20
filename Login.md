#### Description
Login

#### Method
POST

#### Position
http://example.net/api/login

#### HEAD
`{"email" : "max.mustermann@web.de", "password" : "hashedPassword"}`

#### Results

```
200:
{"email" : "max.mustermann@web.de", "password" : "hashedPassword"}
```
```
401
{"message" : "Invalid credentials"}
```
```
404
{"message" : "User not found"}
```
```
500
{"message" : "Error while logging in user"}
```