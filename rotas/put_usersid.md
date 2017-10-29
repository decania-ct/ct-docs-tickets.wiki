#### PUT /users/:email

Rota que atualiza informações dos usuários.

Os atributos que podem ser modificados são:
- **permissions**: é uma lista com as permissões do usuário
- **password**: senha do usuário utilizada para obter um token

Essa rota é autenticada e necessita de um JWT com permissão `user` ou `user.update`. O JWT deve ser enviado no header `Authorization` com o schema `Bearer` conforme o exemplo a seguir.

Exemplo de atualização de senha:
```
$ curl -v -H "Content-Type: application/json" -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJwZXJtaXNzaW9ucyI6WyJ1c2VyLnVwZGF0ZSJdLCJhdWQiOiJlWkdnVXkyeWNTUTpBUEE5MWJHYWF5cWFjNFBBc090T0ZnSjdib1VMai1LUHBLQVlVV2JmbmROWkNyS1FwLVpyN253aWN0dWJqbXM1Q0NrWlg0cDBCVGZVcUlPNzBCZmJpalBlR1FScVJkTnVQZ1h6Vms2Q0l4WUM5eUNEVTNYUnNWVWdNQlB4eDBvT280WlhaSENKb0tfRCIsImV4cCI6MTUwOTU3NjgzMiwianRpIjoiYWZiYzBkMGQtNjFmZC00MzcxLTg4ZGEtYjQyMzlmY2FlZTVmIiwiaWF0IjoxNTA5MzE3NjMyLCJpc3MiOiJ0aWNrZXRzLXNlcnZlciIsIm5iZiI6MTUwOTMxNzYzMiwic3ViIjoiZXhhbXBsZUBleGFtcGxlLmNvbSJ9.L7VQO0cXJpKYgfLJPJ0yYx1foNlk6JGuvcNFffiXAOQ" -X PUT -d '
{
	"password":"restaurante"
}' 'ru-api-dev.t.ct.ufrj.br/users/example@example.com'
*   Trying 146.164.71.4...
* Connected to ru-api-dev.t.ct.ufrj.br (146.164.71.4) port 80 (#0)
> PUT /users/example@example.com HTTP/1.1
> Host: ru-api-dev.t.ct.ufrj.br
> User-Agent: curl/7.43.0
> Accept: */*
> Content-Type: application/json
> Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJwZXJtaXNzaW9ucyI6WyJ1c2VyLnVwZGF0ZSJdLCJhdWQiOiJlWkdnVXkyeWNTUTpBUEE5MWJHYWF5cWFjNFBBc090T0ZnSjdib1VMai1LUHBLQVlVV2JmbmROWkNyS1FwLVpyN253aWN0dWJqbXM1Q0NrWlg0cDBCVGZVcUlPNzBCZmJpalBlR1FScVJkTnVQZ1h6Vms2Q0l4WUM5eUNEVTNYUnNWVWdNQlB4eDBvT280WlhaSENKb0tfRCIsImV4cCI6MTUwOTU3NjgzMiwianRpIjoiYWZiYzBkMGQtNjFmZC00MzcxLTg4ZGEtYjQyMzlmY2FlZTVmIiwiaWF0IjoxNTA5MzE3NjMyLCJpc3MiOiJ0aWNrZXRzLXNlcnZlciIsIm5iZiI6MTUwOTMxNzYzMiwic3ViIjoiZXhhbXBsZUBleGFtcGxlLmNvbSJ9.L7VQO0cXJpKYgfLJPJ0yYx1foNlk6JGuvcNFffiXAOQ
> Content-Length: 29
> 
* upload completely sent off: 29 out of 29 bytes
< HTTP/1.1 200 OK
< Content-Length: 206
< Content-Type: application/json; charset=UTF-8
< Date: Sun, 29 Oct 2017 23:09:39 GMT
< X-Request-Id: cebab35d-33d6-425c-8d29-8135f59ece5b
< 
* Connection #0 to host ru-api-dev.t.ct.ufrj.br left intact
{
	"ID":1,
	"CreatedAt":"2017-10-29T17:47:38-02:00",
	"UpdatedAt":"2017-10-29T23:09:39.080784477Z",
	"DeletedAt":null,
	"verified_at":"0001-01-01T00:00:00Z",
	"mail":"example@example.com",
	"permissions": [
		"user.update"
	]
}
```

Exemplo de atualização de permissões:
```
$ curl -v -H "Content-Type: application/json" -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJwZXJtaXNzaW9ucyI6WyJ1c2VyLnVwZGF0ZSJdLCJhdWQiOiJlWkdnVXkyeWNTUTpBUEE5MWJHYWF5cWFjNFBBc090T0ZnSjdib1VMai1LUHBLQVlVV2JmbmROWkNyS1FwLVpyN253aWN0dWJqbXM1Q0NrWlg0cDBCVGZVcUlPNzBCZmJpalBlR1FScVJkTnVQZ1h6Vms2Q0l4WUM5eUNEVTNYUnNWVWdNQlB4eDBvT280WlhaSENKb0tfRCIsImV4cCI6MTUwOTU3NjgzMiwianRpIjoiYWZiYzBkMGQtNjFmZC00MzcxLTg4ZGEtYjQyMzlmY2FlZTVmIiwiaWF0IjoxNTA5MzE3NjMyLCJpc3MiOiJ0aWNrZXRzLXNlcnZlciIsIm5iZiI6MTUwOTMxNzYzMiwic3ViIjoiZXhhbXBsZUBleGFtcGxlLmNvbSJ9.L7VQO0cXJpKYgfLJPJ0yYx1foNlk6JGuvcNFffiXAOQ" -X PUT -d '
{
	"permissions": ["user","queue"]
}' 'ru-api-dev.t.ct.ufrj.br/users/example@example.com'
*   Trying 146.164.173.4...
* Connected to ru-api-dev.t.ct.ufrj.br (146.164.173.4) port 80 (#0)
> PUT /users/example@example.com HTTP/1.1
> Host: ru-api-dev.t.ct.ufrj.br
> User-Agent: curl/7.43.0
> Accept: */*
> Content-Type: application/json
> Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJwZXJtaXNzaW9ucyI6WyJ1c2VyLnVwZGF0ZSJdLCJhdWQiOiJlWkdnVXkyeWNTUTpBUEE5MWJHYWF5cWFjNFBBc090T0ZnSjdib1VMai1LUHBLQVlVV2JmbmROWkNyS1FwLVpyN253aWN0dWJqbXM1Q0NrWlg0cDBCVGZVcUlPNzBCZmJpalBlR1FScVJkTnVQZ1h6Vms2Q0l4WUM5eUNEVTNYUnNWVWdNQlB4eDBvT280WlhaSENKb0tfRCIsImV4cCI6MTUwOTU3NjgzMiwianRpIjoiYWZiYzBkMGQtNjFmZC00MzcxLTg4ZGEtYjQyMzlmY2FlZTVmIiwiaWF0IjoxNTA5MzE3NjMyLCJpc3MiOiJ0aWNrZXRzLXNlcnZlciIsIm5iZiI6MTUwOTMxNzYzMiwic3ViIjoiZXhhbXBsZUBleGFtcGxlLmNvbSJ9.L7VQO0cXJpKYgfLJPJ0yYx1foNlk6JGuvcNFffiXAOQ
> Content-Length: 36
> 
* upload completely sent off: 36 out of 36 bytes
< HTTP/1.1 200 OK
< Content-Length: 207
< Content-Type: application/json; charset=UTF-8
< Date: Sun, 29 Oct 2017 23:14:52 GMT
< X-Request-Id: 240acf1c-b4b3-4b1f-a85f-80d780501388
< 
* Connection #0 to host ru-api-dev.t.ct.ufrj.br left intact
{
	"ID":1,
	"CreatedAt":"2017-10-29T17:47:38-02:00",
	"UpdatedAt":"2017-10-29T23:14:52.757997906Z",
	"DeletedAt":null,
	"verified_at":"0001-01-01T00:00:00Z",
	"mail":"example@example.com",
	"permissions":[
		"user",
		"queue"
	]
}
```