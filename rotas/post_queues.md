#### POST /queues

Rota que cria uma fila para agendamento.

Os atributos que tem que ser envidos são:
- **ou**: unidade organizacional onde o atendimento irá ocorrer
- **description**: descrição do atendimento
- **status**: status do atendimento
- **type**: tipo de atendimento
- **date_open**: hora do inicio do agendamento (hora a partir do qual o sistema passa a aceitar inscrições)
- **date_start**: hora do inicio da emissão de tickets (essa é a primeira hora onde um cliente será atendido)
- **date_end**: hora do encerramento da emissão de tickets (essa é a última hora onde um cliente será atendido)
- **capacity**: capacidade por minuto de atendimento
- **qtd**: quantidade total de atendimentos
- **tolerance**: é o número de minutos que um usuário que agendou tem de tolerância para ter seu status alterado. Depois desse tempo, seu status é automaticamente alterado para `EXPIRED`

Os atributos retornados são:
- **uid**: é uma idenficação única gerada pela aplicação para identificar a fila
- **tickets**: é a quantidade de tickets gerados para essa fila

Essa rota é autenticada e necessita de um JWT com permissão `queue` ou `queue.create`. O JWT deve ser enviado no header `Authorization` com o schema `Bearer` conforme o exemplo a seguir.

Exemplo:
```
$ curl -v -H "Content-Type: application/json" -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJwZXJtaXNzaW9ucyI6WyJxdWV1ZS5jcmVhdGUiXSwiYXVkIjoiZVpHZ1V5MnljU1E6QVBBOTFiR2FheXFhYzRQQXNPdE9GZ0o3Ym9VTGotS1BwS0FZVVdiZm5kTlpDcktRcC1acjdud2ljdHViam1zNUNDa1pYNHAwQlRmVXFJTzcwQmZiaWpQZUdRUnFSZE51UGdYelZrNkNJeFlDOXlDRFUzWFJzVlVnTUJQeHgwb09vNFpYWkhDSm9LX0QiLCJleHAiOjE1MDk0ODQ4MjIsImp0aSI6ImZlZmM0MTdlLTk4ZjgtNDA3NC04MWRhLTYzNzI2NWViYWJlYyIsImlhdCI6MTUwOTIyNTYyMiwiaXNzIjoidGlja2V0cy1zZXJ2ZXIiLCJuYmYiOjE1MDkyMjU2MjJ9.n522zW8MwSSQHcxqyfsHOB5o9GchRSKGeOui54-yFgA" -X POST -d '
{
    "ou": "CT",
    "description": "Fila de exemplo para documentação",
    "status": "OPEN",
    "type": "Almoço",
    "date_open": "2017-10-28T17:00:00-02:00",
    "date_start": "2017-10-28T18:00:00-02:00",
    "date_end": "2017-10-28T20:00:00-02:00",
    "capacity": 2,
    "qtd": 100,
    "tolerance": 15
}' 'ru-api-dev.t.ct.ufrj.br/queues'
* Connected to ru-api-dev.t.ct.ufrj.br (146.164.71.4) port 80 (#0)
> POST /queues HTTP/1.1
> Host: ru-api-dev.t.ct.ufrj.br
> User-Agent: curl/7.43.0
> Accept: */*
> Content-Type: application/json
> Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJwZXJtaXNzaW9ucyI6WyJxdWV1ZS5jcmVhdGUiXSwiYXVkIjoiZVpHZ1V5MnljU1E6QVBBOTFiR2FheXFhYzRQQXNPdE9GZ0o3Ym9VTGotS1BwS0FZVVdiZm5kTlpDcktRcC1acjdud2ljdHViam1zNUNDa1pYNHAwQlRmVXFJTzcwQmZiaWpQZUdRUnFSZE51UGdYelZrNkNJeFlDOXlDRFUzWFJzVlVnTUJQeHgwb09vNFpYWkhDSm9LX0QiLCJleHAiOjE1MDk0ODQ4MjIsImp0aSI6ImZlZmM0MTdlLTk4ZjgtNDA3NC04MWRhLTYzNzI2NWViYWJlYyIsImlhdCI6MTUwOTIyNTYyMiwiaXNzIjoidGlja2V0cy1zZXJ2ZXIiLCJuYmYiOjE1MDkyMjU2MjJ9.n522zW8MwSSQHcxqyfsHOB5o9GchRSKGeOui54-yFgA
> Content-Length: 295
> 
* upload completely sent off: 295 out of 295 bytes
< HTTP/1.1 200 OK
< Content-Length: 43
< Content-Type: application/json; charset=UTF-8
< Date: Sat, 28 Oct 2017 21:22:29 GMT
< X-Request-Id: 54897901-a18f-4c35-9261-5a736ba3ae73
< 
* Connection #0 to host ru-api-dev.t.ct.ufrj.br left intact
{
    "uid": "49509025-99ec-4488-b19a-648854084cd0",
    "result": "success",
    "tickets": 242
}
```