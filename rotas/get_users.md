#### GET /users

Rota que lista os usuários cadastrados no sistema.

Os atributos retornados são:
- **verified_at**: horário que o usuário foi verificado
- **mail**: email do usuário
- **permissions**: permissões que o usuário possui

Essa rota é autenticada e necessita de um JWT com permissão `user` ou `user.read`. O JWT deve ser enviado no header `Authorization` com o schema `Bearer` conforme o exemplo a seguir.

Exemplo:
```
$ curl -v -H "Content-Type: application/json" -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJwZXJtaXNzaW9ucyI6WyJ1c2VyLnJlYWQiXSwiYXVkIjoiZVpHZ1V5MnljU1E6QVBBOTFiR2FheXFhYzRQQXNPdE9GZ0o3Ym9VTGotS1BwS0FZVVdiZm5kTlpDcktRcC1acjdud2ljdHViam1zNUNDa1pYNHAwQlRmVXFJTzcwQmZiaWpQZUdRUnFSZE51UGdYelZrNkNJeFlDOXlDRFUzWFJzVlVnTUJQeHgwb09vNFpYWkhDSm9LX0QiLCJleHAiOjE1MDk1NTI1MDksImp0aSI6IjdmNWFhYjczLTAyMjQtNGI5Zi1hNWE0LTA5MGI2ODAzYjNkYyIsImlhdCI6MTUwOTI5MzMwOSwiaXNzIjoidGlja2V0cy1zZXJ2ZXIiLCJuYmYiOjE1MDkyOTMzMDksInN1YiI6ImV4YW1wbGVAZXhhbXBsZS5jb20ifQ.QoLq0nUG_pwie7F5ofxgarpoEt9XNyGhjPqJp5P82WQ" 'ru-api-dev.t.ct.ufrj.br/users'
*   Trying 146.164.71.4...
* Connected to ru-api-dev.t.ct.ufrj.br (146.164.71.4) port 80 (#0)
> GET /users HTTP/1.1
> Host: ru-api-dev.t.ct.ufrj.br
> User-Agent: curl/7.43.0
> Accept: */*
> Content-Type: application/json
> Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJwZXJtaXNzaW9ucyI6WyJ1c2VyLnJlYWQiXSwiYXVkIjoiZVpHZ1V5MnljU1E6QVBBOTFiR2FheXFhYzRQQXNPdE9GZ0o3Ym9VTGotS1BwS0FZVVdiZm5kTlpDcktRcC1acjdud2ljdHViam1zNUNDa1pYNHAwQlRmVXFJTzcwQmZiaWpQZUdRUnFSZE51UGdYelZrNkNJeFlDOXlDRFUzWFJzVlVnTUJQeHgwb09vNFpYWkhDSm9LX0QiLCJleHAiOjE1MDk1NTI1MDksImp0aSI6IjdmNWFhYjczLTAyMjQtNGI5Zi1hNWE0LTA5MGI2ODAzYjNkYyIsImlhdCI6MTUwOTI5MzMwOSwiaXNzIjoidGlja2V0cy1zZXJ2ZXIiLCJuYmYiOjE1MDkyOTMzMDksInN1YiI6ImV4YW1wbGVAZXhhbXBsZS5jb20ifQ.QoLq0nUG_pwie7F5ofxgarpoEt9XNyGhjPqJp5P82WQ
> 
< HTTP/1.1 200 OK
< Content-Length: 244
< Content-Type: application/json; charset=UTF-8
< Date: Sun, 29 Oct 2017 19:54:28 GMT
< X-Request-Id: e0b6717b-5766-4833-abae-e8472d8f73a8
< 
* Connection #0 to host ru-api-dev.t.ct.ufrj.br left intact
[{
    "ID": 1,
    "CreatedAt": "2017-10-29T17:47:38-02:00",
    "UpdatedAt": "2017-10-29T17:47:38-02:00",
    "DeletedAt": null,
    "verified_at": "0001-01-01T00:00:00Z",
    "mail": "example@example.org",
    "permissions": ["user.read"]
}]
```