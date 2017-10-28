#### POST /receivers

Rota que cadastra um recebedor de tokens de usuários e clientes.

Os atributos que tem que ser envidos são:
- **engine**: é o tipo de engine usada para enviar a notificação. Atualmente somente `FCM` é suportado.
- **app**: aplicação de destino
- **sender_id**: identificação de origem fornecida pelo engine
- **server_key**: chave do servidor para envio de notificações para app
- **description**: descrição do registro
- **restricted**: indica se diretivas de restrição de envio devem ser usadas

Essa rota é autenticada e necessita de um JWT com permissão `receivers` ou `receivers.create`. O JWT deve ser enviado no header `Authorization` com o schema `Bearer` conforme o exemplo a seguir.

Exemplo:
```
curl -v -H "Content-Type: application/json" -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJwZXJtaXNzaW9ucyI6WyJyZWNlaXZlci5jcmVhdGUiXSwiYXVkIjoiZVpHZ1V5MnljU1E6QVBBOTFiR2FheXFhYzRQQXNPdE9GZ0o3Ym9VTGotS1BwS0FZVVdiZm5kTlpDcktRcC1acjdud2ljdHViam1zNUNDa1pYNHAwQlRmVXFJTzcwQmZiaWpQZUdRUnFSZE51UGdYelZrNkNJeFlDOXlDRFUzWFJzVlVnTUJQeHgwb09vNFpYWkhDSm9LX0QiLCJleHAiOjE1MDk0NjEwNzMsImp0aSI6IjA1ZDViMWE4LWRhYTItNDFhZC1hMzAxLTMyZWUzOWUxNWVjNiIsImlhdCI6MTUwOTIwMTg3MywiaXNzIjoidGlja2V0cy1zZXJ2ZXIiLCJuYmYiOjE1MDkyMDE4NzMsInN1YiI6ImV4YW1wbGVAZXhhbXBsZS5jb20ifQ.lZxeWUQ9P8hJdLO55gO4tNPbw9EgNfKQb8Rkc9N1BfE" -X POST -d '{
	"engine": "FCM",
	"app": "br.ufrj.ct.ru",
	"sender_id": "194637516744",
	"server_key":"[...]-Dbk0a1-oAKYYkXK70QGAEc1yrA",
	"description": "restauranteuniversitario-91cd4",
	"restricted": true
}' 'ru-api-dev.t.ct.ufrj.br/receivers'
*   Trying 146.164.71.4...
* Connected to ru-api-dev.t.ct.ufrj.br (146.164.71.4) port 80 (#0)
> POST /receivers HTTP/1.1
> Host: ru-api-dev.t.ct.ufrj.br
> User-Agent: curl/7.43.0
> Accept: */*
> Content-Type: application/json
> Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJwZXJtaXNzaW9ucyI6WyJyZWNlaXZlci5jcmVhdGUiXSwiYXVkIjoiZVpHZ1V5MnljU1E6QVBBOTFiR2FheXFhYzRQQXNPdE9GZ0o3Ym9VTGotS1BwS0FZVVdiZm5kTlpDcktRcC1acjdud2ljdHViam1zNUNDa1pYNHAwQlRmVXFJTzcwQmZiaWpQZUdRUnFSZE51UGdYelZrNkNJeFlDOXlDRFUzWFJzVlVnTUJQeHgwb09vNFpYWkhDSm9LX0QiLCJleHAiOjE1MDk0NjEwNzMsImp0aSI6IjA1ZDViMWE4LWRhYTItNDFhZC1hMzAxLTMyZWUzOWUxNWVjNiIsImlhdCI6MTUwOTIwMTg3MywiaXNzIjoidGlja2V0cy1zZXJ2ZXIiLCJuYmYiOjE1MDkyMDE4NzMsInN1YiI6ImV4YW1wbGVAZXhhbXBsZS5jb20ifQ.lZxeWUQ9P8hJdLO55gO4tNPbw9EgNfKQb8Rkc9N1BfE
> Content-Length: 311
> 
* upload completely sent off: 311 out of 311 bytes
< HTTP/1.1 200 OK
< Content-Length: 29
< Content-Type: application/json; charset=UTF-8
< Date: Tue, 17 Oct 2017 12:13:40 GMT
< X-Request-Id: 2953ce53-a736-4fa9-9e52-276c1b2f2aeb
< 
* Connection #0 to host ru-api-dev.t.ct.ufrj.br left intact
{"id":"1","result":"success"}
```