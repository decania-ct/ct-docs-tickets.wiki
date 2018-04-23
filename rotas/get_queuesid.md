#### GET /queues/:uid

Essa rota retorna os dados cadastrados no sistema para uma determinada fila. 

Os atributos retornados são:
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
- **date_created**: data e hora que a fila foi criada
- **date_modified**: data e hora da última modificação na fila


Essa rota é autenticada e necessita de um JWT com permissão `queue` ou `queue.read`. O JWT deve ser enviado no header `Authorization` com o schema `Bearer` conforme o exemplo a seguir.

Exemplo:
```
$ curl -v -H "Content-Type: application/json" -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJwZXJtaXNzaW9ucyI6WyJxdWV1ZS5yZWFkIl0sImF1ZCI6ImVaR2dVeTJ5Y1NROkFQQTkxYkdhYXlxYWM0UEFzT3RPRmdKN2JvVUxqLUtQcEtBWVVXYmZuZE5aQ3JLUXAtWnI3bndpY3R1YmptczVDQ2taWDRwMEJUZlVxSU83MEJmYmlqUGVHUVJxUmROdVBnWHpWazZDSXhZQzl5Q0RVM1hSc1ZVZ01CUHh4MG9PbzRaWFpIQ0pvS19EIiwiZXhwIjoxNTA5NDg3NTEwLCJqdGkiOiI2YTNlZTE4Ni03MzFkLTRjZmYtYTc2Yy03M2M5YjRlNGQ4MjkiLCJpYXQiOjE1MDkyMjgzMTAsImlzcyI6InRpY2tldHMtc2VydmVyIiwibmJmIjoxNTA5MjI4MzEwfQ.ACif9KlfefWuHhqrmjC83scpfVQBKWpcTxZb5Yku0kQ" 'ru-api-dev.t.ct.ufrj.br/queues/49509025-83ec-4488-b19a-648854084ab7'
* Connected to ru-api-dev.t.ct.ufrj.br (146.164.71.4) port 80 (#0)
> GET /queues/49509025-83ec-4488-b19a-648854084ab7 HTTP/1.1
> Host: ru-api-dev.t.ct.ufrj.br
> User-Agent: curl/7.43.0
> Accept: */*
> Content-Type: application/json
> Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJwZXJtaXNzaW9ucyI6WyJxdWV1ZS5yZWFkIl0sImF1ZCI6ImVaR2dVeTJ5Y1NROkFQQTkxYkdhYXlxYWM0UEFzT3RPRmdKN2JvVUxqLUtQcEtBWVVXYmZuZE5aQ3JLUXAtWnI3bndpY3R1YmptczVDQ2taWDRwMEJUZlVxSU83MEJmYmlqUGVHUVJxUmROdVBnWHpWazZDSXhZQzl5Q0RVM1hSc1ZVZ01CUHh4MG9PbzRaWFpIQ0pvS19EIiwiZXhwIjoxNTA5NDg3NTEwLCJqdGkiOiI2YTNlZTE4Ni03MzFkLTRjZmYtYTc2Yy03M2M5YjRlNGQ4MjkiLCJpYXQiOjE1MDkyMjgzMTAsImlzcyI6InRpY2tldHMtc2VydmVyIiwibmJmIjoxNTA5MjI4MzEwfQ.ACif9KlfefWuHhqrmjC83scpfVQBKWpcTxZb5Yku0kQ
> 
< HTTP/1.1 200 OK
< Content-Length: 399
< Content-Type: application/json; charset=UTF-8
< Date: Sat, 28 Oct 2017 22:07:32 GMT
< X-Request-Id: 4441ce1f-466f-4a5a-b6ad-199f0528510a
< 
* Connection #0 to host ru-api-dev.t.ct.ufrj.br left intact
{
    "uid": "49509025-83ec-4488-b19a-648854084ab7",
    "capacity": 2,
    "created_tickets": 242,
    "date_created": "2017-10-28T21:30:22Z",
    "date_deleted": "0001-01-01T00:00:00Z",
    "date_end": "2017-10-28T22:00:00Z",
    "date_modified": "2017-10-28T21:30:22Z",
    "date_open": "2017-10-28T19:00:00Z",
    "date_start": "2017-10-28T20:00:00Z",
    "delay": 0,
    "description": "Fila de exemplo para documenta\u00e7\u00e3o",
    "ou": "CT",
    "qtd": 100,
    "status": "OPEN",
    "tolerance": 0,
    "type": "ALMO\u00c7O"
}
```