#### GET /clients

Essa rota lista os clientes manualmente cadastrados no sistema. 

Essa rota é autenticada e necessita de um JWT com permissão `client` ou `client.read`. O JWT deve ser enviado no header `Authorization` com o schema `Bearer` conforme o exemplo a seguir.

Exemplo:

```
$ curl -v -H "Content-Type: application/json" -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJwZXJtaXNzaW9ucyI6WyJjbGllbnQucmVhZCJdLCJhdWQiOiJlWkdnVXkyeWNTUTpBUEE5MWJHYWF5cWFjNFBBc090T0ZnSjdib1VMai1LUHBLQVlVV2JmbmROWkNyS1FwLVpyN253aWN0dWJqbXM1Q0NrWlg0cDBCVGZVcUlPNzBCZmJpalBlR1FScVJkTnVQZ1h6Vms2Q0l4WUM5eUNEVTNYUnNWVWdNQlB4eDBvT280WlhaSENKb0tfRCIsImV4cCI6MTUwOTUwNzczOSwianRpIjoiZTU5ZTk2MDAtMzkzZC00NDM3LTg3MWQtZTRiNTg0NWI2MGQxIiwiaWF0IjoxNTA5MjQ4NTM5LCJpc3MiOiJ0aWNrZXRzLXNlcnZlciIsIm5iZiI6MTUwOTI0ODUzOX0.2haC7Du9mN5eTFAUMshGWVzzz8NxXA_h8uVU9x8slnU" 'ru-api-dev.t.ct.ufrj.br/clients'
* Connected to ru-api-dev.t.ct.ufrj.br (146.164.173.4) port 80 (#0)
> GET /clients HTTP/1.1
> Host: ru-api-dev.t.ct.ufrj.br
> User-Agent: curl/7.43.0
> Accept: */*
> Content-Type: application/json
> Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJwZXJtaXNzaW9ucyI6WyJjbGllbnQucmVhZCJdLCJhdWQiOiJlWkdnVXkyeWNTUTpBUEE5MWJHYWF5cWFjNFBBc090T0ZnSjdib1VMai1LUHBLQVlVV2JmbmROWkNyS1FwLVpyN253aWN0dWJqbXM1Q0NrWlg0cDBCVGZVcUlPNzBCZmJpalBlR1FScVJkTnVQZ1h6Vms2Q0l4WUM5eUNEVTNYUnNWVWdNQlB4eDBvT280WlhaSENKb0tfRCIsImV4cCI6MTUwOTUwNzczOSwianRpIjoiZTU5ZTk2MDAtMzkzZC00NDM3LTg3MWQtZTRiNTg0NWI2MGQxIiwiaWF0IjoxNTA5MjQ4NTM5LCJpc3MiOiJ0aWNrZXRzLXNlcnZlciIsIm5iZiI6MTUwOTI0ODUzOX0.2haC7Du9mN5eTFAUMshGWVzzz8NxXA_h8uVU9x8slnU
> 
< HTTP/1.1 200 OK
< Content-Length: 2
< Content-Type: application/json; charset=UTF-8
< Date: Sun, 29 Oct 2017 03:42:38 GMT
< X-Request-Id: d2117e7c-e692-4aae-9c29-4efdde7b57d4
< 
* Connection #0 to host ru-api-dev.t.ct.ufrj.br left intact
[
	{
		"ID":1,
		"CreatedAt":"2017-10-29T10:14:05-02:00",
		"UpdatedAt":"2017-10-29T10:14:05-02:00",
		"DeletedAt":null,
		"ExpireAt":"0001-01-01T00:00:00Z",
		"client_id":"11626043794",
		"Active":true,
		"type":"Aluno Autorizado"
	}
]
```