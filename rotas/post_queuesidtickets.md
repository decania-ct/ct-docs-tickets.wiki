#### POST /queues/:uid/tickets

Rota que cria um novo ticket na fila de atendimento. Essa rota é diferente da rota de agendamento, pois na rota de agendamento um ticket previamente existente (eles são criados no momento da criação da fila de atendimento) é alocado. Nessa rota o **user_id** é validado.

Os atributos que tem que ser envidos são:
- **user_id**: identificação do cliente para ser utilizada no sistema
- **status**: estado do ticket no momento da criação

Os atributos retornados são:
- **cancel_token**: token para cancelamento
- **date_allocated**: horário que a chamada foi realizada
- **date_requested**: horário que a chamada foi realizada
- **foto**: URI da foto (vinda do SIGA)
- **status**: estado do ticket
- **type**: tipo de usuário (vindo do SIGA)
- **user_id**: identificação do usuário
- **date_created**: horário que a chamada foi realizada
- **date_modified**: data e hora da última modificação no ticket (horário que a chamada foi realizada)

Essa rota é autenticada e necessita de um JWT com permissão `queue`, `queue.tickets` ou `queue.tickets.create`. O JWT deve ser enviado no header `Authorization` com o schema `Bearer` conforme o exemplo a seguir.


Exemplo:
```
$ curl -v -H "Content-Type: application/json" -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJwZXJtaXNzaW9ucyI6WyJxdWV1ZS50aWNrZXRzLmNyZWF0ZSJdLCJhdWQiOiJlWkdnVXkyeWNTUTpBUEE5MWJHYWF5cWFjNFBBc090T0ZnSjdib1VMai1LUHBLQVlVV2JmbmROWkNyS1FwLVpyN253aWN0dWJqbXM1Q0NrWlg0cDBCVGZVcUlPNzBCZmJpalBlR1FScVJkTnVQZ1h6Vms2Q0l4WUM5eUNEVTNYUnNWVWdNQlB4eDBvT280WlhaSENKb0tfRCIsImV4cCI6MTUwOTUzNzQ4OCwianRpIjoiYzBkNWVjOTctYTBkMi00NzY0LWE3ZmYtMThiMWEzYTE4MjRlIiwiaWF0IjoxNTA5Mjc4Mjg4LCJpc3MiOiJ0aWNrZXRzLXNlcnZlciIsIm5iZiI6MTUwOTI3ODI4OH0.5xE0yN-nnSQkCN5FIi-0y2gOe8OguaEenqqQ_PP649Y" -X POST -d '
{
	"user_id":"11626043795",
	"status":"BILLED"
}' 'ru-api-dev.t.ct.ufrj.br/queues/49509025-83ec-4488-b19a-648854084ab7/tickets'
*   Trying 146.164.71.4...
* Connected to ru-api-dev.t.ct.ufrj.br (146.164.71.4) port 80 (#0)
> POST /queues/49509025-83ec-4488-b19a-648854084ab7/tickets HTTP/1.1
> Host: ru-api-dev.t.ct.ufrj.br
> User-Agent: curl/7.43.0
> Accept: */*
> Content-Type: application/json
> Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJwZXJtaXNzaW9ucyI6WyJxdWV1ZS50aWNrZXRzLmNyZWF0ZSJdLCJhdWQiOiJlWkdnVXkyeWNTUTpBUEE5MWJHYWF5cWFjNFBBc090T0ZnSjdib1VMai1LUHBLQVlVV2JmbmROWkNyS1FwLVpyN253aWN0dWJqbXM1Q0NrWlg0cDBCVGZVcUlPNzBCZmJpalBlR1FScVJkTnVQZ1h6Vms2Q0l4WUM5eUNEVTNYUnNWVWdNQlB4eDBvT280WlhaSENKb0tfRCIsImV4cCI6MTUwOTUzNzQ4OCwianRpIjoiYzBkNWVjOTctYTBkMi00NzY0LWE3ZmYtMThiMWEzYTE4MjRlIiwiaWF0IjoxNTA5Mjc4Mjg4LCJpc3MiOiJ0aWNrZXRzLXNlcnZlciIsIm5iZiI6MTUwOTI3ODI4OH0.5xE0yN-nnSQkCN5FIi-0y2gOe8OguaEenqqQ_PP649Y
> Content-Length: 47
> 
* upload completely sent off: 47 out of 47 bytes
< HTTP/1.1 200 OK
< Content-Length: 481
< Content-Type: application/json; charset=UTF-8
< Date: Sun, 29 Oct 2017 12:19:14 GMT
< X-Request-Id: 227e9acc-6522-44f3-ba6b-cad5b140c795
< 
* Connection #0 to host ru-api-dev.t.ct.ufrj.br left intact
{
	"uid": "EBFE20A5-7753-4220-B54F-034A06546E7F",
	"user_id":"11626043795",
	"date_requested":"2017-10-29T12:19:14.391970577Z",
	"date_created":"2017-10-29T12:19:14.40619016Z",
	"date_modified":"2017-10-29T12:19:14.40619016Z",
	"date_canceled":"0001-01-01T00:00:00Z",
	"date_allocated":"2017-10-29T12:19:14.391970577Z",
	"date_billed":"0001-01-01T00:00:00Z",
	"date_closed":"0001-01-01T00:00:00Z",
	"foto":"https://sigadocker.ufrj.br:8090/86495CB8-92A4-FA37-00F3-E54B766CC7B7",
	"type":"Graduação",
	"status":"BILLED"
}
```
