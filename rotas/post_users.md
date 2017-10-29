#### POST /users

Rota que cria um usuário.

Os atributos que tem que ser envidos são:
- **mail**: email do usuário a ser cadastrado no sistema
- **password**: senha do usuário a ser cadastrada no sistema
- **permissions**: permissões do usuário a ser cadastrado no sistema

Os atributos retornados são:
- **id**: é uma idenficação única para esse usuário no sistema

Essa rota é autenticada e necessita de um JWT com permissão `user` ou `user.create`. O JWT deve ser enviado no header `Authorization` com o schema `Bearer` conforme o exemplo a seguir.

Exemplo:
```
$ curl -v -H "Content-Type: application/json" -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJwZXJtaXNzaW9ucyI6WyJ1c2VyLmNyZWF0ZSJdLCJhdWQiOiJlWkdnVXkyeWNTUTpBUEE5MWJHYWF5cWFjNFBBc090T0ZnSjdib1VMai1LUHBLQVlVV2JmbmROWkNyS1FwLVpyN253aWN0dWJqbXM1Q0NrWlg0cDBCVGZVcUlPNzBCZmJpalBlR1FScVJkTnVQZ1h6Vms2Q0l4WUM5eUNEVTNYUnNWVWdNQlB4eDBvT280WlhaSENKb0tfRCIsImV4cCI6MTUwOTU2NDAxNCwianRpIjoiOTAzZjcwMjgtMjU1YS00YmM3LWJmNjEtZjNkZmFhZTY1MTg0IiwiaWF0IjoxNTA5MzA0ODE0LCJpc3MiOiJ0aWNrZXRzLXNlcnZlciIsIm5iZiI6MTUwOTMwNDgxNCwic3ViIjoiZXhhbXBsZUBleGFtcGxlLmNvbSJ9.zVXH7S93ZUG-GoxhsYplsIo91OdLbFs4Pr2YAEXGTis" -X POST -d '
{
	"mail":"example@example.org",
	"password":"BillIsGone",
	"permissions":["user.read"]
}' 'ru-api-dev.t.ct.ufrj.br/users'
*   Trying 146.164.71.4...
* Connected to ru-api-dev.t.ct.ufrj.br (146.164.71.4) port 80 (#0)
> POST /users HTTP/1.1
> Host: ru-api-dev.t.ct.ufrj.br
> User-Agent: curl/7.43.0
> Accept: */*
> Content-Type: application/json
> Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJwZXJtaXNzaW9ucyI6WyJ1c2VyLmNyZWF0ZSJdLCJhdWQiOiJlWkdnVXkyeWNTUTpBUEE5MWJHYWF5cWFjNFBBc090T0ZnSjdib1VMai1LUHBLQVlVV2JmbmROWkNyS1FwLVpyN253aWN0dWJqbXM1Q0NrWlg0cDBCVGZVcUlPNzBCZmJpalBlR1FScVJkTnVQZ1h6Vms2Q0l4WUM5eUNEVTNYUnNWVWdNQlB4eDBvT280WlhaSENKb0tfRCIsImV4cCI6MTUwOTU2NDAxNCwianRpIjoiOTAzZjcwMjgtMjU1YS00YmM3LWJmNjEtZjNkZmFhZTY1MTg0IiwiaWF0IjoxNTA5MzA0ODE0LCJpc3MiOiJ0aWNrZXRzLXNlcnZlciIsIm5iZiI6MTUwOTMwNDgxNCwic3ViIjoiZXhhbXBsZUBleGFtcGxlLmNvbSJ9.zVXH7S93ZUG-GoxhsYplsIo91OdLbFs4Pr2YAEXGTis
> Content-Length: 87
> 
* upload completely sent off: 87 out of 87 bytes
< HTTP/1.1 200 OK
< Content-Length: 29
< Content-Type: application/json; charset=UTF-8
< Date: Sun, 29 Oct 2017 19:47:37 GMT
< X-Request-Id: a331029b-7d14-4afb-99d2-a9c09e8e604e
< 
* Connection #0 to host ru-api-dev.t.ct.ufrj.br left intact
{"id":"1","result":"success"}
```