#### PUT /queues/:uid

Rota que permite modificar atributos da fila.

Os atributos que podem ser modificados são:
- **description**: descrição do atendimento
- **ou**: unidade organizacional onde o atendimento irá ocorrer
- **status**: status do atendimento
- **type**: tipo de atendimento
- **capacity**: capacidade por minuto de atendimento
- **delay**: atraso no atendimento (usado para controlar o horário mostrado nos telões)
- **qtd**: quantidade total de atendimentos
- **date_open**: hora do inicio do agendamento (hora a partir do qual o sistema passa a aceitar inscrições)
- **tolerance**: é o número de minutos que um usuário que agendou tem de tolerância para ter seu status alterado. Depois desse tempo, seu status é automaticamente alterado para `EXPIRED`

Essa rota é autenticada e necessita de um JWT com permissão `queue` ou `queue.update`. O JWT deve ser enviado no header `Authorization` com o schema `Bearer` conforme o exemplo a seguir.

##### Exemplos

###### Exemplo alterando `description`
```
$ curl -v -H "Content-Type: application/json" -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJwZXJtaXNzaW9ucyI6WyJxdWV1ZS51cGRhdGUiXSwiYXVkIjoiZVpHZ1V5MnljU1E6QVBBOTFiR2FheXFhYzRQQXNPdE9GZ0o3Ym9VTGotS1BwS0FZVVdiZm5kTlpDcktRcC1acjdud2ljdHViam1zNUNDa1pYNHAwQlRmVXFJTzcwQmZiaWpQZUdRUnFSZE51UGdYelZrNkNJeFlDOXlDRFUzWFJzVlVnTUJQeHgwb09vNFpYWkhDSm9LX0QiLCJleHAiOjE1MDk0ODg0NzMsImp0aSI6ImQ5Mzk3ZTdjLThjNTEtNGE3MS04MDNlLTg5ZTA1MjM1MmY2MCIsImlhdCI6MTUwOTIyOTI3MywiaXNzIjoidGlja2V0cy1zZXJ2ZXIiLCJuYmYiOjE1MDkyMjkyNzN9.Fe8m-J4aOpCIcGwSwev0wXMi20z4_7vVeJxtKQAG_3I" -X PUT -d '
{
	"description": "Corrigindo descricao da fila"
}' 'ru-api-dev.t.ct.ufrj.br/queues/49509025-83ec-4488-b19a-648854084ab7'
*   Trying 146.164.173.4...
* Connected to ru-api-dev.t.ct.ufrj.br (146.164.173.4) port 80 (#0)
> PUT /queues/49509025-83ec-4488-b19a-648854084ab7 HTTP/1.1
> Host: ru-api-dev.t.ct.ufrj.br
> User-Agent: curl/7.43.0
> Accept: */*
> Content-Type: application/json
> Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJwZXJtaXNzaW9ucyI6WyJxdWV1ZS51cGRhdGUiXSwiYXVkIjoiZVpHZ1V5MnljU1E6QVBBOTFiR2FheXFhYzRQQXNPdE9GZ0o3Ym9VTGotS1BwS0FZVVdiZm5kTlpDcktRcC1acjdud2ljdHViam1zNUNDa1pYNHAwQlRmVXFJTzcwQmZiaWpQZUdRUnFSZE51UGdYelZrNkNJeFlDOXlDRFUzWFJzVlVnTUJQeHgwb09vNFpYWkhDSm9LX0QiLCJleHAiOjE1MDk0ODg0NzMsImp0aSI6ImQ5Mzk3ZTdjLThjNTEtNGE3MS04MDNlLTg5ZTA1MjM1MmY2MCIsImlhdCI6MTUwOTIyOTI3MywiaXNzIjoidGlja2V0cy1zZXJ2ZXIiLCJuYmYiOjE1MDkyMjkyNzN9.Fe8m-J4aOpCIcGwSwev0wXMi20z4_7vVeJxtKQAG_3I
> Content-Length: 47
> 
* upload completely sent off: 47 out of 47 bytes
< HTTP/1.1 200 OK
< Content-Length: 20
< Content-Type: application/json; charset=UTF-8
< Date: Sat, 28 Oct 2017 22:22:24 GMT
< X-Request-Id: e576f2d1-6147-4fd3-a60d-ee08f887edb1
< 
* Connection #0 to host ru-api-dev.t.ct.ufrj.br left intact
{"result":"success"}
```

###### Exemplo alterando `ou`
```
$ curl -v -H "Content-Type: application/json" -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJwZXJtaXNzaW9ucyI6WyJxdWV1ZS51cGRhdGUiXSwiYXVkIjoiZVpHZ1V5MnljU1E6QVBBOTFiR2FheXFhYzRQQXNPdE9GZ0o3Ym9VTGotS1BwS0FZVVdiZm5kTlpDcktRcC1acjdud2ljdHViam1zNUNDa1pYNHAwQlRmVXFJTzcwQmZiaWpQZUdRUnFSZE51UGdYelZrNkNJeFlDOXlDRFUzWFJzVlVnTUJQeHgwb09vNFpYWkhDSm9LX0QiLCJleHAiOjE1MDk0ODg0NzMsImp0aSI6ImQ5Mzk3ZTdjLThjNTEtNGE3MS04MDNlLTg5ZTA1MjM1MmY2MCIsImlhdCI6MTUwOTIyOTI3MywiaXNzIjoidGlja2V0cy1zZXJ2ZXIiLCJuYmYiOjE1MDkyMjkyNzN9.Fe8m-J4aOpCIcGwSwev0wXMi20z4_7vVeJxtKQAG_3I" -X PUT -d '
{
	"ou": "LETRAS"
}' 'ru-api-dev.t.ct.ufrj.br/queues/49509025-83ec-4488-b19a-648854084ab7'
*   Trying 146.164.71.4...
* Connected to ru-api-dev.t.ct.ufrj.br (146.164.71.4) port 80 (#0)
> PUT /queues/49509025-83ec-4488-b19a-648854084ab7 HTTP/1.1
> Host: ru-api-dev.t.ct.ufrj.br
> User-Agent: curl/7.43.0
> Accept: */*
> Content-Type: application/json
> Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJwZXJtaXNzaW9ucyI6WyJxdWV1ZS51cGRhdGUiXSwiYXVkIjoiZVpHZ1V5MnljU1E6QVBBOTFiR2FheXFhYzRQQXNPdE9GZ0o3Ym9VTGotS1BwS0FZVVdiZm5kTlpDcktRcC1acjdud2ljdHViam1zNUNDa1pYNHAwQlRmVXFJTzcwQmZiaWpQZUdRUnFSZE51UGdYelZrNkNJeFlDOXlDRFUzWFJzVlVnTUJQeHgwb09vNFpYWkhDSm9LX0QiLCJleHAiOjE1MDk0ODg0NzMsImp0aSI6ImQ5Mzk3ZTdjLThjNTEtNGE3MS04MDNlLTg5ZTA1MjM1MmY2MCIsImlhdCI6MTUwOTIyOTI3MywiaXNzIjoidGlja2V0cy1zZXJ2ZXIiLCJuYmYiOjE1MDkyMjkyNzN9.Fe8m-J4aOpCIcGwSwev0wXMi20z4_7vVeJxtKQAG_3I
> Content-Length: 16
> 
* upload completely sent off: 16 out of 16 bytes
< HTTP/1.1 200 OK
< Content-Length: 20
< Content-Type: application/json; charset=UTF-8
< Date: Sat, 28 Oct 2017 22:23:33 GMT
< X-Request-Id: ec2740a2-fdc1-4f68-8bdc-7ff880f95489
< 
* Connection #0 to host ru-api-dev.t.ct.ufrj.br left intact
{"result":"success"}
```

###### Exemplo alterando `status`
```
$ curl -v -H "Content-Type: application/json" -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJwZXJtaXNzaW9ucyI6WyJxdWV1ZS51cGRhdGUiXSwiYXVkIjoiZVpHZ1V5MnljU1E6QVBBOTFiR2FheXFhYzRQQXNPdE9GZ0o3Ym9VTGotS1BwS0FZVVdiZm5kTlpDcktRcC1acjdud2ljdHViam1zNUNDa1pYNHAwQlRmVXFJTzcwQmZiaWpQZUdRUnFSZE51UGdYelZrNkNJeFlDOXlDRFUzWFJzVlVnTUJQeHgwb09vNFpYWkhDSm9LX0QiLCJleHAiOjE1MDk0ODg0NzMsImp0aSI6ImQ5Mzk3ZTdjLThjNTEtNGE3MS04MDNlLTg5ZTA1MjM1MmY2MCIsImlhdCI6MTUwOTIyOTI3MywiaXNzIjoidGlja2V0cy1zZXJ2ZXIiLCJuYmYiOjE1MDkyMjkyNzN9.Fe8m-J4aOpCIcGwSwev0wXMi20z4_7vVeJxtKQAG_3I" -X PUT -d '
{
	"status":"PRIVATE"
}' 'ru-api-dev.t.ct.ufrj.br/queues/49509025-83ec-4488-b19a-648854084ab7'
*   Trying 146.164.71.4...
* Connected to ru-api-dev.t.ct.ufrj.br (146.164.71.4) port 80 (#0)
> PUT /queues/49509025-83ec-4488-b19a-648854084ab7 HTTP/1.1
> Host: ru-api-dev.t.ct.ufrj.br
> User-Agent: curl/7.43.0
> Accept: */*
> Content-Type: application/json
> Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJwZXJtaXNzaW9ucyI6WyJxdWV1ZS51cGRhdGUiXSwiYXVkIjoiZVpHZ1V5MnljU1E6QVBBOTFiR2FheXFhYzRQQXNPdE9GZ0o3Ym9VTGotS1BwS0FZVVdiZm5kTlpDcktRcC1acjdud2ljdHViam1zNUNDa1pYNHAwQlRmVXFJTzcwQmZiaWpQZUdRUnFSZE51UGdYelZrNkNJeFlDOXlDRFUzWFJzVlVnTUJQeHgwb09vNFpYWkhDSm9LX0QiLCJleHAiOjE1MDk0ODg0NzMsImp0aSI6ImQ5Mzk3ZTdjLThjNTEtNGE3MS04MDNlLTg5ZTA1MjM1MmY2MCIsImlhdCI6MTUwOTIyOTI3MywiaXNzIjoidGlja2V0cy1zZXJ2ZXIiLCJuYmYiOjE1MDkyMjkyNzN9.Fe8m-J4aOpCIcGwSwev0wXMi20z4_7vVeJxtKQAG_3I
> Content-Length: 20
> 
* upload completely sent off: 20 out of 20 bytes
< HTTP/1.1 200 OK
< Content-Length: 20
< Content-Type: application/json; charset=UTF-8
< Date: Sat, 28 Oct 2017 22:24:30 GMT
< X-Request-Id: 7212ba50-608a-43dc-82ea-6c86e873a554
< 
* Connection #0 to host ru-api-dev.t.ct.ufrj.br left intact
{"result":"success"}
```

###### Exemplo alterando `type`
```
$ curl -v -H "Content-Type: application/json" -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJwZXJtaXNzaW9ucyI6WyJxdWV1ZS51cGRhdGUiXSwiYXVkIjoiZVpHZ1V5MnljU1E6QVBBOTFiR2FheXFhYzRQQXNPdE9GZ0o3Ym9VTGotS1BwS0FZVVdiZm5kTlpDcktRcC1acjdud2ljdHViam1zNUNDa1pYNHAwQlRmVXFJTzcwQmZiaWpQZUdRUnFSZE51UGdYelZrNkNJeFlDOXlDRFUzWFJzVlVnTUJQeHgwb09vNFpYWkhDSm9LX0QiLCJleHAiOjE1MDk0ODg0NzMsImp0aSI6ImQ5Mzk3ZTdjLThjNTEtNGE3MS04MDNlLTg5ZTA1MjM1MmY2MCIsImlhdCI6MTUwOTIyOTI3MywiaXNzIjoidGlja2V0cy1zZXJ2ZXIiLCJuYmYiOjE1MDkyMjkyNzN9.Fe8m-J4aOpCIcGwSwev0wXMi20z4_7vVeJxtKQAG_3I" -X PUT -d '
{
	"type": "Jantar"
}' 'ru-api-dev.t.ct.ufrj.br/queues/49509025-83ec-4488-b19a-648854084ab7'
*   Trying 146.164.71.4...
* Connected to ru-api-dev.t.ct.ufrj.br (146.164.71.4) port 80 (#0)
> PUT /queues/49509025-83ec-4488-b19a-648854084ab7 HTTP/1.1
> Host: ru-api-dev.t.ct.ufrj.br
> User-Agent: curl/7.43.0
> Accept: */*
> Content-Type: application/json
> Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJwZXJtaXNzaW9ucyI6WyJxdWV1ZS51cGRhdGUiXSwiYXVkIjoiZVpHZ1V5MnljU1E6QVBBOTFiR2FheXFhYzRQQXNPdE9GZ0o3Ym9VTGotS1BwS0FZVVdiZm5kTlpDcktRcC1acjdud2ljdHViam1zNUNDa1pYNHAwQlRmVXFJTzcwQmZiaWpQZUdRUnFSZE51UGdYelZrNkNJeFlDOXlDRFUzWFJzVlVnTUJQeHgwb09vNFpYWkhDSm9LX0QiLCJleHAiOjE1MDk0ODg0NzMsImp0aSI6ImQ5Mzk3ZTdjLThjNTEtNGE3MS04MDNlLTg5ZTA1MjM1MmY2MCIsImlhdCI6MTUwOTIyOTI3MywiaXNzIjoidGlja2V0cy1zZXJ2ZXIiLCJuYmYiOjE1MDkyMjkyNzN9.Fe8m-J4aOpCIcGwSwev0wXMi20z4_7vVeJxtKQAG_3I
> Content-Length: 18
> 
* upload completely sent off: 18 out of 18 bytes
< HTTP/1.1 200 OK
< Content-Length: 20
< Content-Type: application/json; charset=UTF-8
< Date: Sat, 28 Oct 2017 22:25:46 GMT
< X-Request-Id: 583c42cd-36b8-453e-82d0-cd5b071f0a43
< 
* Connection #0 to host ru-api-dev.t.ct.ufrj.br left intact
{"result":"success"}
```

###### Exemplo alterando `capacity`
```
$ curl -v -H "Content-Type: application/json" -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJwZXJtaXNzaW9ucyI6WyJxdWV1ZS51cGRhdGUiXSwiYXVkIjoiZVpHZ1V5MnljU1E6QVBBOTFiR2FheXFhYzRQQXNPdE9GZ0o3Ym9VTGotS1BwS0FZVVdiZm5kTlpDcktRcC1acjdud2ljdHViam1zNUNDa1pYNHAwQlRmVXFJTzcwQmZiaWpQZUdRUnFSZE51UGdYelZrNkNJeFlDOXlDRFUzWFJzVlVnTUJQeHgwb09vNFpYWkhDSm9LX0QiLCJleHAiOjE1MDk0ODg0NzMsImp0aSI6ImQ5Mzk3ZTdjLThjNTEtNGE3MS04MDNlLTg5ZTA1MjM1MmY2MCIsImlhdCI6MTUwOTIyOTI3MywiaXNzIjoidGlja2V0cy1zZXJ2ZXIiLCJuYmYiOjE1MDkyMjkyNzN9.Fe8m-J4aOpCIcGwSwev0wXMi20z4_7vVeJxtKQAG_3I" -X PUT -d '
{
	"capacity": 1
}' 'ru-api-dev.t.ct.ufrj.br/queues/49509025-83ec-4488-b19a-648854084ab7'
*   Trying 146.164.71.4...
* Connected to ru-api-dev.t.ct.ufrj.br (146.164.71.4) port 80 (#0)
> PUT /queues/49509025-83ec-4488-b19a-648854084ab7 HTTP/1.1
> Host: ru-api-dev.t.ct.ufrj.br
> User-Agent: curl/7.43.0
> Accept: */*
> Content-Type: application/json
> Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJwZXJtaXNzaW9ucyI6WyJxdWV1ZS51cGRhdGUiXSwiYXVkIjoiZVpHZ1V5MnljU1E6QVBBOTFiR2FheXFhYzRQQXNPdE9GZ0o3Ym9VTGotS1BwS0FZVVdiZm5kTlpDcktRcC1acjdud2ljdHViam1zNUNDa1pYNHAwQlRmVXFJTzcwQmZiaWpQZUdRUnFSZE51UGdYelZrNkNJeFlDOXlDRFUzWFJzVlVnTUJQeHgwb09vNFpYWkhDSm9LX0QiLCJleHAiOjE1MDk0ODg0NzMsImp0aSI6ImQ5Mzk3ZTdjLThjNTEtNGE3MS04MDNlLTg5ZTA1MjM1MmY2MCIsImlhdCI6MTUwOTIyOTI3MywiaXNzIjoidGlja2V0cy1zZXJ2ZXIiLCJuYmYiOjE1MDkyMjkyNzN9.Fe8m-J4aOpCIcGwSwev0wXMi20z4_7vVeJxtKQAG_3I
> Content-Length: 15
> 
* upload completely sent off: 15 out of 15 bytes
< HTTP/1.1 200 OK
< Content-Length: 20
< Content-Type: application/json; charset=UTF-8
< Date: Sat, 28 Oct 2017 22:29:19 GMT
< X-Request-Id: 927edb28-01b1-411b-ad12-d761fe814c3f
< 
* Connection #0 to host ru-api-dev.t.ct.ufrj.br left intact
{"result":"success"}
```

###### Exemplo alterando `delay`

```
$ curl -v -H "Content-Type: application/json" -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJwZXJtaXNzaW9ucyI6WyJxdWV1ZS51cGRhdGUiXSwiYXVkIjoiZVpHZ1V5MnljU1E6QVBBOTFiR2FheXFhYzRQQXNPdE9GZ0o3Ym9VTGotS1BwS0FZVVdiZm5kTlpDcktRcC1acjdud2ljdHViam1zNUNDa1pYNHAwQlRmVXFJTzcwQmZiaWpQZUdRUnFSZE51UGdYelZrNkNJeFlDOXlDRFUzWFJzVlVnTUJQeHgwb09vNFpYWkhDSm9LX0QiLCJleHAiOjE1MDk0ODg0NzMsImp0aSI6ImQ5Mzk3ZTdjLThjNTEtNGE3MS04MDNlLTg5ZTA1MjM1MmY2MCIsImlhdCI6MTUwOTIyOTI3MywiaXNzIjoidGlja2V0cy1zZXJ2ZXIiLCJuYmYiOjE1MDkyMjkyNzN9.Fe8m-J4aOpCIcGwSwev0wXMi20z4_7vVeJxtKQAG_3I" -X PUT -d '
{
	"delay": 5
}' 'ru-api-dev.t.ct.ufrj.br/queues/49509025-83ec-4488-b19a-648854084ab7'
*   Trying 146.164.71.4...
* Connected to ru-api-dev.t.ct.ufrj.br (146.164.71.4) port 80 (#0)
> PUT /queues/49509025-83ec-4488-b19a-648854084ab7 HTTP/1.1
> Host: ru-api-dev.t.ct.ufrj.br
> User-Agent: curl/7.43.0
> Accept: */*
> Content-Type: application/json
> Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJwZXJtaXNzaW9ucyI6WyJxdWV1ZS51cGRhdGUiXSwiYXVkIjoiZVpHZ1V5MnljU1E6QVBBOTFiR2FheXFhYzRQQXNPdE9GZ0o3Ym9VTGotS1BwS0FZVVdiZm5kTlpDcktRcC1acjdud2ljdHViam1zNUNDa1pYNHAwQlRmVXFJTzcwQmZiaWpQZUdRUnFSZE51UGdYelZrNkNJeFlDOXlDRFUzWFJzVlVnTUJQeHgwb09vNFpYWkhDSm9LX0QiLCJleHAiOjE1MDk0ODg0NzMsImp0aSI6ImQ5Mzk3ZTdjLThjNTEtNGE3MS04MDNlLTg5ZTA1MjM1MmY2MCIsImlhdCI6MTUwOTIyOTI3MywiaXNzIjoidGlja2V0cy1zZXJ2ZXIiLCJuYmYiOjE1MDkyMjkyNzN9.Fe8m-J4aOpCIcGwSwev0wXMi20z4_7vVeJxtKQAG_3I
> Content-Length: 12
> 
* upload completely sent off: 12 out of 12 bytes
< HTTP/1.1 200 OK
< Content-Length: 20
< Content-Type: application/json; charset=UTF-8
< Date: Sat, 28 Oct 2017 22:30:25 GMT
< X-Request-Id: feef756e-03dc-4b6b-ae88-f79aca76dd62
< 
* Connection #0 to host ru-api-dev.t.ct.ufrj.br left intact
{"result":"success"}
```


###### Exemplo alterando `qtd`

```
$ curl -v -H "Content-Type: application/json" -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJwZXJtaXNzaW9ucyI6WyJxdWV1ZS51cGRhdGUiXSwiYXVkIjoiZVpHZ1V5MnljU1E6QVBBOTFiR2FheXFhYzRQQXNPdE9GZ0o3Ym9VTGotS1BwS0FZVVdiZm5kTlpDcktRcC1acjdud2ljdHViam1zNUNDa1pYNHAwQlRmVXFJTzcwQmZiaWpQZUdRUnFSZE51UGdYelZrNkNJeFlDOXlDRFUzWFJzVlVnTUJQeHgwb09vNFpYWkhDSm9LX0QiLCJleHAiOjE1MDk0ODg0NzMsImp0aSI6ImQ5Mzk3ZTdjLThjNTEtNGE3MS04MDNlLTg5ZTA1MjM1MmY2MCIsImlhdCI6MTUwOTIyOTI3MywiaXNzIjoidGlja2V0cy1zZXJ2ZXIiLCJuYmYiOjE1MDkyMjkyNzN9.Fe8m-J4aOpCIcGwSwev0wXMi20z4_7vVeJxtKQAG_3I" -X PUT -d '{"qtd": 20}' 'ru-api-dev.t.ct.ufrj.br/queues/49509025-83ec-4488-b19a-648854084ab7'
*   Trying 146.164.71.4...
* Connected to ru-api-dev.t.ct.ufrj.br (146.164.71.4) port 80 (#0)
> PUT /queues/49509025-83ec-4488-b19a-648854084ab7 HTTP/1.1
> Host: ru-api-dev.t.ct.ufrj.br
> User-Agent: curl/7.43.0
> Accept: */*
> Content-Type: application/json
> Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJwZXJtaXNzaW9ucyI6WyJxdWV1ZS51cGRhdGUiXSwiYXVkIjoiZVpHZ1V5MnljU1E6QVBBOTFiR2FheXFhYzRQQXNPdE9GZ0o3Ym9VTGotS1BwS0FZVVdiZm5kTlpDcktRcC1acjdud2ljdHViam1zNUNDa1pYNHAwQlRmVXFJTzcwQmZiaWpQZUdRUnFSZE51UGdYelZrNkNJeFlDOXlDRFUzWFJzVlVnTUJQeHgwb09vNFpYWkhDSm9LX0QiLCJleHAiOjE1MDk0ODg0NzMsImp0aSI6ImQ5Mzk3ZTdjLThjNTEtNGE3MS04MDNlLTg5ZTA1MjM1MmY2MCIsImlhdCI6MTUwOTIyOTI3MywiaXNzIjoidGlja2V0cy1zZXJ2ZXIiLCJuYmYiOjE1MDkyMjkyNzN9.Fe8m-J4aOpCIcGwSwev0wXMi20z4_7vVeJxtKQAG_3I
> Content-Length: 11
> 
* upload completely sent off: 11 out of 11 bytes
< HTTP/1.1 200 OK
< Content-Length: 20
< Content-Type: application/json; charset=UTF-8
< Date: Sat, 28 Oct 2017 22:31:05 GMT
< X-Request-Id: ded4d1b9-0f0c-43fc-84d5-a3102448f411
< 
* Connection #0 to host ru-api-dev.t.ct.ufrj.br left intact
{"result":"success"}
```

###### Exemplo alterando `date_open`

```
$ curl -v -H "Content-Type: application/json" -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJwZXJtaXNzaW9ucyI6WyJxdWV1ZS51cGRhdGUiXSwiYXVkIjoiZVpHZ1V5MnljU1E6QVBBOTFiR2FheXFhYzRQQXNPdE9GZ0o3Ym9VTGotS1BwS0FZVVdiZm5kTlpDcktRcC1acjdud2ljdHViam1zNUNDa1pYNHAwQlRmVXFJTzcwQmZiaWpQZUdRUnFSZE51UGdYelZrNkNJeFlDOXlDRFUzWFJzVlVnTUJQeHgwb09vNFpYWkhDSm9LX0QiLCJleHAiOjE1MDk0ODg0NzMsImp0aSI6ImQ5Mzk3ZTdjLThjNTEtNGE3MS04MDNlLTg5ZTA1MjM1MmY2MCIsImlhdCI6MTUwOTIyOTI3MywiaXNzIjoidGlja2V0cy1zZXJ2ZXIiLCJuYmYiOjE1MDkyMjkyNzN9.Fe8m-J4aOpCIcGwSwev0wXMi20z4_7vVeJxtKQAG_3I" -X PUT -d '
{
	"date_open": "2017-10-28T19:00:00-02:00"
}' 'ru-api-dev.t.ct.ufrj.br/queues/49509025-83ec-4488-b19a-648854084ab7'
*   Trying 146.164.71.4...
* Connected to ru-api-dev.t.ct.ufrj.br (146.164.71.4) port 80 (#0)
> PUT /queues/49509025-83ec-4488-b19a-648854084ab7 HTTP/1.1
> Host: ru-api-dev.t.ct.ufrj.br
> User-Agent: curl/7.43.0
> Accept: */*
> Content-Type: application/json
> Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJwZXJtaXNzaW9ucyI6WyJxdWV1ZS51cGRhdGUiXSwiYXVkIjoiZVpHZ1V5MnljU1E6QVBBOTFiR2FheXFhYzRQQXNPdE9GZ0o3Ym9VTGotS1BwS0FZVVdiZm5kTlpDcktRcC1acjdud2ljdHViam1zNUNDa1pYNHAwQlRmVXFJTzcwQmZiaWpQZUdRUnFSZE51UGdYelZrNkNJeFlDOXlDRFUzWFJzVlVnTUJQeHgwb09vNFpYWkhDSm9LX0QiLCJleHAiOjE1MDk0ODg0NzMsImp0aSI6ImQ5Mzk3ZTdjLThjNTEtNGE3MS04MDNlLTg5ZTA1MjM1MmY2MCIsImlhdCI6MTUwOTIyOTI3MywiaXNzIjoidGlja2V0cy1zZXJ2ZXIiLCJuYmYiOjE1MDkyMjkyNzN9.Fe8m-J4aOpCIcGwSwev0wXMi20z4_7vVeJxtKQAG_3I
> Content-Length: 42
> 
* upload completely sent off: 42 out of 42 bytes
< HTTP/1.1 200 OK
< Content-Length: 20
< Content-Type: application/json; charset=UTF-8
< Date: Sat, 28 Oct 2017 22:34:07 GMT
< X-Request-Id: ae4ab005-8b48-4290-b1c6-11ceddb352db
< 
* Connection #0 to host ru-api-dev.t.ct.ufrj.br left intact
{"result":"success"}
```

###### Exemplo alterando `tolerance`

```
$ curl -v -H "Content-Type: application/json" -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJwZXJtaXNzaW9ucyI6WyJxdWV1ZS51cGRhdGUiXSwiYXVkIjoiZVpHZ1V5MnljU1E6QVBBOTFiR2FheXFhYzRQQXNPdE9GZ0o3Ym9VTGotS1BwS0FZVVdiZm5kTlpDcktRcC1acjdud2ljdHViam1zNUNDa1pYNHAwQlRmVXFJTzcwQmZiaWpQZUdRUnFSZE51UGdYelZrNkNJeFlDOXlDRFUzWFJzVlVnTUJQeHgwb09vNFpYWkhDSm9LX0QiLCJleHAiOjE1MDk0ODg0NzMsImp0aSI6ImQ5Mzk3ZTdjLThjNTEtNGE3MS04MDNlLTg5ZTA1MjM1MmY2MCIsImlhdCI6MTUwOTIyOTI3MywiaXNzIjoidGlja2V0cy1zZXJ2ZXIiLCJuYmYiOjE1MDkyMjkyNzN9.Fe8m-J4aOpCIcGwSwev0wXMi20z4_7vVeJxtKQAG_3I" -X PUT -d '{"tolerance": 30}' 'ru-api-dev.t.ct.ufrj.br/queues/49509025-83ec-4488-b19a-648854084ab7'
*   Trying 146.164.71.4...
* Connected to ru-api-dev.t.ct.ufrj.br (146.164.71.4) port 80 (#0)
> PUT /queues/49509025-83ec-4488-b19a-648854084ab7 HTTP/1.1
> Host: ru-api-dev.t.ct.ufrj.br
> User-Agent: curl/7.43.0
> Accept: */*
> Content-Type: application/json
> Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJwZXJtaXNzaW9ucyI6WyJxdWV1ZS51cGRhdGUiXSwiYXVkIjoiZVpHZ1V5MnljU1E6QVBBOTFiR2FheXFhYzRQQXNPdE9GZ0o3Ym9VTGotS1BwS0FZVVdiZm5kTlpDcktRcC1acjdud2ljdHViam1zNUNDa1pYNHAwQlRmVXFJTzcwQmZiaWpQZUdRUnFSZE51UGdYelZrNkNJeFlDOXlDRFUzWFJzVlVnTUJQeHgwb09vNFpYWkhDSm9LX0QiLCJleHAiOjE1MDk0ODg0NzMsImp0aSI6ImQ5Mzk3ZTdjLThjNTEtNGE3MS04MDNlLTg5ZTA1MjM1MmY2MCIsImlhdCI6MTUwOTIyOTI3MywiaXNzIjoidGlja2V0cy1zZXJ2ZXIiLCJuYmYiOjE1MDkyMjkyNzN9.Fe8m-J4aOpCIcGwSwev0wXMi20z4_7vVeJxtKQAG_3I
> Content-Length: 17
> 
* upload completely sent off: 17 out of 17 bytes
< HTTP/1.1 200 OK
< Content-Length: 20
< Content-Type: application/json; charset=UTF-8
< Date: Sat, 28 Oct 2017 22:37:47 GMT
< X-Request-Id: 076567fb-da74-4ded-8ff0-125297129066
< 
* Connection #0 to host ru-api-dev.t.ct.ufrj.br left intact
{"result":"success"}
```
