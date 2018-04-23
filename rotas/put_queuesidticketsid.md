#### PUT /queues/:uid/tickets/:user_id

Rota que atualiza o estado de um ticket. Essa rota também envia uma notificação para o dispositivo do usuário uma vez que o status do ticket tenha sido alterado, informando o novo status.

Os atributos que podem ser modificados são:
- **status**: indica o estado de um ticket

Essa rota é autenticada e necessita de um JWT com permissão `queue`,`queue.tickets`, `queue.tickets.update` ou `queue.tickets.update.cancel`. Adicionalmente, caso a permissão seja `queue.tickets.update.cancel.validated` o usuário deve enviar o header `X-CAPTCHA` com o valor do Google ReCaptcha nele. O JWT deve ser enviado no header `Authorization` com o schema `Bearer` conforme o exemplo a seguir.

##### Exemplos

###### Exemplo com permissão `queue.tickets.update`
```
$  curl -v -H "Content-Type: application/json" -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJwZXJtaXNzaW9ucyI6WyJxdWV1ZS50aWNrZXRzLnVwZGF0ZSJdLCJhdWQiOiJlWkdnVXkyeWNTUTpBUEE5MWJHYWF5cWFjNFBBc090T0ZnSjdib1VMai1LUHBLQVlVV2JmbmROWkNyS1FwLVpyN253aWN0dWJqbXM1Q0NrWlg0cDBCVGZVcUlPNzBCZmJpalBlR1FScVJkTnVQZ1h6Vms2Q0l4WUM5eUNEVTNYUnNWVWdNQlB4eDBvT280WlhaSENKb0tfRCIsImV4cCI6MTUwOTQ5MDkxMywianRpIjoiMzcxMDM2MzEtOGRjYy00ZDBhLTk1MTMtYWU3ZGU3YWI2MDgwIiwiaWF0IjoxNTA5MjMxNzEzLCJpc3MiOiJ0aWNrZXRzLXNlcnZlciIsIm5iZiI6MTUwOTIzMTcxM30.-16PGiVp0PiAcYXH-EQwWV9ZcFQNZlIB7uWdSnjTsZc" -X PUT -d '
{
	"status":"BILLED"
}' 'ru-api-dev.t.ct.ufrj.br/queues/49509025-83ec-4488-b19a-648854084ab7/tickets/11626043795'
*   Trying 146.164.173.4...
* Connected to ru-api-dev.t.ct.ufrj.br (146.164.173.4) port 80 (#0)
> PUT /queues/49509025-83ec-4488-b19a-648854084ab7/tickets/11626043795 HTTP/1.1
> Host: ru-api-dev.t.ct.ufrj.br
> User-Agent: curl/7.43.0
> Accept: */*
> Content-Type: application/json
> Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJwZXJtaXNzaW9ucyI6WyJxdWV1ZS50aWNrZXRzLnVwZGF0ZSJdLCJhdWQiOiJlWkdnVXkyeWNTUTpBUEE5MWJHYWF5cWFjNFBBc090T0ZnSjdib1VMai1LUHBLQVlVV2JmbmROWkNyS1FwLVpyN253aWN0dWJqbXM1Q0NrWlg0cDBCVGZVcUlPNzBCZmJpalBlR1FScVJkTnVQZ1h6Vms2Q0l4WUM5eUNEVTNYUnNWVWdNQlB4eDBvT280WlhaSENKb0tfRCIsImV4cCI6MTUwOTQ5MDkxMywianRpIjoiMzcxMDM2MzEtOGRjYy00ZDBhLTk1MTMtYWU3ZGU3YWI2MDgwIiwiaWF0IjoxNTA5MjMxNzEzLCJpc3MiOiJ0aWNrZXRzLXNlcnZlciIsIm5iZiI6MTUwOTIzMTcxM30.-16PGiVp0PiAcYXH-EQwWV9ZcFQNZlIB7uWdSnjTsZc
> Content-Length: 22
> 
* upload completely sent off: 22 out of 22 bytes
< HTTP/1.1 200 OK
< Content-Length: 506
< Content-Type: application/json; charset=UTF-8
< Date: Sat, 28 Oct 2017 23:02:54 GMT
< X-Request-Id: f259382e-e0f4-4dc5-ac12-fe0f8392836b
< 
* Connection #0 to host ru-api-dev.t.ct.ufrj.br left intact
{
	"uid": "E236C1D0-8985-4E11-8DAD-7197E7E3386B",
	"user_id":"11626043795",
	"date_requested":"2017-10-29T00:00:00Z",
	"date_created":"2017-10-28T02:01:51Z",
	"date_modified":"2017-10-28T23:02:54.658658126Z",
	"date_canceled":"0001-01-01T00:00:00Z",
	"date_allocated":"2017-10-29T00:25:00Z",
	"date_billed":"0001-01-01T00:00:00Z",
	"date_closed":"0001-01-01T00:00:00Z",
	"foto":"https://sigadocker.ufrj.br:8090/86495CB8-92A4-FA37-00F3-E54B766CC7B7",
	"type":"Graduação",
	"status":"BILLED",
	"cancel_token":"7ff0a8df-5c0b-46dc-bf33-6f28ae84af76"
}
```

###### Exemplo de cancelamento com permissão `queue.tickets.update` (poderia ser a `queue.tickets.update.cancel`)
```
$ curl -v -H "Content-Type: application/json" -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJwZXJtaXNzaW9ucyI6WyJxdWVJdLCJhdWQiOiJlWkdnVXkyeWNTUTpBUEE5MWJHYWF5cWFjNFBBc090T0ZnSjdib1VMai1LUHBLQVlVV2JmbmROWkNyS1FwLVpyN253aWN0dWJqbXM1Q0NrWlg0cDBCVGZVcUlPNzBCZmJpalBlR1FScVJkTnVQZ1h6Vms2Q0l4WUM5eUNEVTNYUnNWVWdNQlB4eDBvT280WlhaSENKb0tfRCIsImV4cCI6MTUwOTQ5MDkxMywianRpIjoiMzcxMDM2MzEtOGRjYy00ZDBhLTk1MTMtYWU3ZGU3YWI2MDgwIiwiaWF0IjoxNTA5MjMxNzEzLCJpc3MiOiJ0aWNrZXRzLXNlcnZlciIsIm5iZiI6MTUwOTIzMTcxM30.-16PGiVp0PiAcYXH-EQwWV9ZcFQNZlIB7uWdSnjTsZc" -X PUT -d '
{
	"status":"CANCELED",
	"cancel_token": "7663aad4-0c58-4c36-bdde-3f814a4903d7"
}' 'ru-api-dev.t.ct.ufrj.br/queues/49509025-83ec-4488-b19a-648854084ab7/tickets/11626043795'
*   Trying 146.164.71.4...
* Connected to ru-api-dev.t.ct.ufrj.br (146.164.71.4) port 80 (#0)
> PUT /queues/49509025-83ec-4488-b19a-648854084ab7/tickets/11626043795 HTTP/1.1
> Host: ru-api-dev.t.ct.ufrj.br
> User-Agent: curl/7.43.0
> Accept: */*
> Content-Type: application/json
> Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJwZXJtaXNzaW9ucyI6WyJxdWV1ZS50aWNrZXRzLnVwZGF0ZSJdLCJhdWQiOiJlWkdnVXkyeWNTUTpBUEE5MWJHYWF5cWFjNFBBc090T0ZnSjdib1VMai1LUHBLQVlVV2JmbmROWkNyS1FwLVpyN253aWN0dWJqbXM1Q0NrWlg0cDBCVGZVcUlPNzBCZmJpalBlR1FScVJkTnVQZ1h6Vms2Q0l4WUM5eUNEVTNYUnNWVWdNQlB4eDBvT280WlhaSENKb0tfRCIsImV4cCI6MTUwOTQ5MDkxMywianRpIjoiMzcxMDM2MzEtOGRjYy00ZDBhLTk1MTMtYWU3ZGU3YWI2MDgwIiwiaWF0IjoxNTA5MjMxNzEzLCJpc3MiOiJ0aWNrZXRzLXNlcnZlciIsIm5iZiI6MTUwOTIzMTcxM30.-16PGiVp0PiAcYXH-EQwWV9ZcFQNZlIB7uWdSnjTsZc
> Content-Length: 80
> 
* upload completely sent off: 80 out of 80 bytes
< HTTP/1.1 200 OK
< Content-Length: 508
< Content-Type: application/json; charset=UTF-8
< Date: Sun, 29 Oct 2017 02:56:17 GMT
< X-Request-Id: bcad636c-1089-499f-a99a-12db130d8a4b
< 
* Connection #0 to host ru-api-dev.t.ct.ufrj.br left intact
{
	"uid":"94174EF8-4BB3-4822-8836-275D8B18BA75",
	"user_id":"11626043795",
	"date_requested":"2017-10-29T00:00:00Z",
	"date_created":"2017-10-28T02:01:51Z",
	"date_modified":"2017-10-29T02:56:17.059291997Z",
	"date_canceled":"0001-01-01T00:00:00Z",
	"date_allocated":"2017-10-29T00:52:00Z",
	"date_billed":"0001-01-01T00:00:00Z",
	"date_closed":"0001-01-01T00:00:00Z",
	"foto":"https://sigadocker.ufrj.br:8090/86495CB8-92A4-FA37-00F3-E54B766CC7B7",
	"type":"Graduação",
	"status":"CANCELED",
	"cancel_token":"7663aad4-0c58-4c36-bdde-3f814a4903d7"
}
```

Exemplo de cancelamento com a permissão `queue.tickets.update.cancel.validated`:
```
$ curl -v -H "Content-Type: application/json" -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJwZXJtaXNzaW9ucyI6WyJxdWV1ZS50aWNrZXRzLnVwZGF0ZS5jYW5jZWwudmFsaWRhdGVkIl0sImF1ZCI6ImVaR2dVeTJ5Y1NROkFQQTkxYkdhYXlxYWM0UEFzT3RPRmdKN2JvVUxqLUtQcEtBWVVXYmZuZE5aQ3JLUXAtWnI3bndpY3R1YmptczVDQ2taWDRwMEJUZlVxSU83MEJmYmlqUGVHUVJxUmROdVBnWHpWazZDSXhZQzl5Q0RVM1hSc1ZVZ01CUHh4MG9PbzRaWFpIQ0pvS19EIiwiZXhwIjoxNTA5OTA2NjgwLCJqdGkiOiJkMmJlZjFlNS1iZDkyLTRlMzMtOWY3ZC0yY2MwYmE2NTk4YWQiLCJpYXQiOjE1MDk2NDc0ODAsImlzcyI6InRpY2tldHMtc2VydmVyIiwibmJmIjoxNTA5NjQ3NDgwLCJzdWIiOiJleGFtcGxlQGV4YW1wbGUuY29tIn0.MhWwv6-jIasE9MoS8DqY4aBa8jY5VgbNylfADNw_Zsw" -X PUT -d '
{
	"status":"CANCELED",
	"cancel_token": "7663aad4-0c58-4c36-bdde-3f814a4903d7"
}' -H 'X-CAPTCHA: opa123' 'ru-api-dev.t.ct.ufrj.br/queues/49509025-83ec-4488-b19a-648854084ab7/tickets/11626043795'
*   Trying 146.164.173.4...
* Connected to ru-api-dev.t.ct.ufrj.br (146.164.173.4) port 80 (#0)
> PUT /queues/49509025-83ec-4488-b19a-648854084ab7/tickets/11626043795 HTTP/1.1
> Host: ru-api-dev.t.ct.ufrj.br
> User-Agent: curl/7.43.0
> Accept: */*
> Content-Type: application/json
> Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJwZXJtaXNzaW9ucyI6WyJxdWV1ZS50aWNrZXRzLnVwZGF0ZS5jYW5jZWwudmFsaWRhdGVkIl0sImF1ZCI6ImVaR2dVeTJ5Y1NROkFQQTkxYkdhYXlxYWM0UEFzT3RPRmdKN2JvVUxqLUtQcEtBWVVXYmZuZE5aQ3JLUXAtWnI3bndpY3R1YmptczVDQ2taWDRwMEJUZlVxSU83MEJmYmlqUGVHUVJxUmROdVBnWHpWazZDSXhZQzl5Q0RVM1hSc1ZVZ01CUHh4MG9PbzRaWFpIQ0pvS19EIiwiZXhwIjoxNTA5OTA2NjgwLCJqdGkiOiJkMmJlZjFlNS1iZDkyLTRlMzMtOWY3ZC0yY2MwYmE2NTk4YWQiLCJpYXQiOjE1MDk2NDc0ODAsImlzcyI6InRpY2tldHMtc2VydmVyIiwibmJmIjoxNTA5NjQ3NDgwLCJzdWIiOiJleGFtcGxlQGV4YW1wbGUuY29tIn0.MhWwv6-jIasE9MoS8DqY4aBa8jY5VgbNylfADNw_Zsw
> X-CAPTCHA: opa123
> Content-Length: 80
> 
* upload completely sent off: 80 out of 80 bytes
< HTTP/1.1 200 OK
< Content-Length: 508
< Content-Type: application/json; charset=UTF-8
< Date: Sun, 29 Oct 2017 03:06:48 GMT
< X-Request-Id: 0ea2e0c9-9038-4e71-86b3-941ab7f6af85
< 
* Connection #0 to host ru-api-dev.t.ct.ufrj.br left intact
{
	"uid":"E518E72A-880F-4F6D-A14F-22F562D07F7E",
	"user_id":"11626043795",
	"date_requested":"2017-10-29T00:00:00Z",
	"date_created":"2017-10-28T02:01:51Z",
	"date_modified":"2017-10-29T03:06:48.305323639Z",
	"date_canceled":"0001-01-01T00:00:00Z",
	"date_allocated":"2017-10-29T00:52:00Z",
	"date_billed":"0001-01-01T00:00:00Z",
	"date_closed":"0001-01-01T00:00:00Z",
	"foto":"https://sigadocker.ufrj.br:8090/86495CB8-92A4-FA37-00F3-E54B766CC7B7",
	"type":"Graduação",
	"status":"CANCELED",
	"cancel_token":"7663aad4-0c58-4c36-bdde-3f814a4903d7"
}
```

##### Formato da mensagem enviada via Firebase

Essa rota envia para o dispositivo utilizado pelo usuário ao solicitar o ticker uma mensagem definida com os atributos:

- **environment**: é o ambiente da API onde o token é válido (ex: dev ou prod)
- **type**: é o tipo usado para identificar o formato da notificação (nesse caso é o valor `ticket_status_updated`)
- **status**: novo status do ticket após atualização