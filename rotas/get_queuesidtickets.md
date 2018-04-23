#### GET /queues/:uid/tickets

Essa rota retorna os tickets cadastrados para determinada fila.

Os atributos retornados de cada ticket são:
- **cancel_token**: token para cancelamento
- **date_allocated**: horário agendado
- **date_requested**: horário solicitado
- **foto**: URI da foto (vinda do SIGA)
- **status**: estado do ticket
- **type**: tipo de usuário (vindo do SIGA)
- **user_id**: identificaçõa do usuário
- **date_created**: data e hora que o ticket foi criada
- **date_modified**: data e hora da última modificação no ticket

Essa rota suporta alguns parâmetros para filtragem dos resultados:
- **before**: exibe os tickets a partir de `before` minutes atrás de agora
- **after**: exibe os tickets até `after` minutos depois de agora

Essa rota é autenticada e necessita de um JWT com permissão `queue`,`queue.tickets` ou `queue.tickets.read`. O JWT deve ser enviado no header `Authorization` com o schema `Bearer` conforme o exemplo a seguir.


Exemplo:
```
$ curl -v -H "Content-Type: application/json" -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJwZXJtaXNzaW9ucyI6WyJxdWV1ZS50aWNrZXRzLnJlYWQiXSwiYXVkIjoiZVpHZ1V5MnljU1E6QVBBOTFiR2FheXFhYzRQQXNPdE9GZ0o3Ym9VTGotS1BwS0FZVVdiZm5kTlpDcktRcC1acjdud2ljdHViam1zNUNDa1pYNHAwQlRmVXFJTzcwQmZiaWpQZUdRUnFSZE51UGdYelZrNkNJeFlDOXlDRFUzWFJzVlVnTUJQeHgwb09vNFpYWkhDSm9LX0QiLCJleHAiOjE1MDk0ODk3NDksImp0aSI6IjAwMjk5ZmJlLWIwMTgtNDVkZi04YWI0LWY3OTM3MjExNzhhMSIsImlhdCI6MTUwOTIzMDU0OSwiaXNzIjoidGlja2V0cy1zZXJ2ZXIiLCJuYmYiOjE1MDkyMzA1NDl9.H_iMJquWvTfFjQC-zVZ9uPblDt3wP5dLJhNcs51JCb4" 'ru-api-dev.t.ct.ufrj.br/queues/49509025-83ec-4488-b19a-648854084ab7/tickets'
* Connected to ru-api-dev.t.ct.ufrj.br (146.164.173.4) port 80 (#0)
> GET /queues/49509025-83ec-4488-b19a-648854084ab7/tickets HTTP/1.1
> Host: ru-api-dev.t.ct.ufrj.br
> User-Agent: curl/7.43.0
> Accept: */*
> Content-Type: application/json
> Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJwZXJtaXNzaW9ucyI6WyJxdWV1ZS50aWNrZXRzLnJlYWQiXSwiYXVkIjoiZVpHZ1V5MnljU1E6QVBBOTFiR2FheXFhYzRQQXNPdE9GZ0o3Ym9VTGotS1BwS0FZVVdiZm5kTlpDcktRcC1acjdud2ljdHViam1zNUNDa1pYNHAwQlRmVXFJTzcwQmZiaWpQZUdRUnFSZE51UGdYelZrNkNJeFlDOXlDRFUzWFJzVlVnTUJQeHgwb09vNFpYWkhDSm9LX0QiLCJleHAiOjE1MDk0ODk3NDksImp0aSI6IjAwMjk5ZmJlLWIwMTgtNDVkZi04YWI0LWY3OTM3MjExNzhhMSIsImlhdCI6MTUwOTIzMDU0OSwiaXNzIjoidGlja2V0cy1zZXJ2ZXIiLCJuYmYiOjE1MDkyMzA1NDl9.H_iMJquWvTfFjQC-zVZ9uPblDt3wP5dLJhNcs51JCb4
> 
< HTTP/1.1 200 OK
< Content-Length: 530
< Content-Type: application/json; charset=UTF-8
< Date: Sat, 28 Oct 2017 22:44:51 GMT
< X-Request-Id: 2bad197e-6d17-4530-87c5-734b190905d2
< 
* Connection #0 to host ru-api-dev.t.ct.ufrj.br left intact
{
    "result": "success",
    "tickets": [
        {
            "date_allocated": "2017-10-29T00:25:00Z",
            "date_billed": "0001-01-01T00:00:00Z",
            "date_canceled": "0001-01-01T00:00:00Z",
            "date_closed": "0001-01-01T00:00:00Z",
            "date_created": "2017-10-28T02:01:51Z",
            "date_modified": "2017-10-28T22:43:53Z",
            "date_requested": "2017-10-29T00:00:00Z",
            "foto": "https://sigadocker.ufrj.br:8090/86495CB8-92A4-FA37-00F3-E54B766CC7B7",
            "uid": "7EAA9722-EE40-455F-8E7D-10FD959FAFC9",
            "status": "PENDING",
            "type": "Gradua\u00e7\u00e3o",
            "user_id": "11626043795"
        }
    ]
}
```

Exemplo com `before` e `after`
```
 curl -v -H "Content-Type: application/json" -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJwZXJtaXNzaW9ucyI6WyJxdWV1ZS50aWNrZXRzLnJlYWQiXSwiYXVkIjoiZVpHZ1V5MnljU1E6QVBBOTFiR2FheXFhYzRQQXNPdE9GZ0o3Ym9VTGotS1BwS0FZVVdiZm5kTlpDcktRcC1acjdud2ljdHViam1zNUNDa1pYNHAwQlRmVXFJTzcwQmZiaWpQZUdRUnFSZE51UGdYelZrNkNJeFlDOXlDRFUzWFJzVlVnTUJQeHgwb09vNFpYWkhDSm9LX0QiLCJleHAiOjE1MDk0ODk3NDksImp0aSI6IjAwMjk5ZmJlLWIwMTgtNDVkZi04YWI0LWY3OTM3MjExNzhhMSIsImlhdCI6MTUwOTIzMDU0OSwiaXNzIjoidGlja2V0cy1zZXJ2ZXIiLCJuYmYiOjE1MDkyMzA1NDl9.H_iMJquWvTfFjQC-zVZ9uPblDt3wP5dLJhNcs51JCb4" 'ru-api-dev.t.ct.ufrj.br/queues/49509025-83ec-4488-b19a-648854084ab7/tickets?after=10m&before=20m'
* Connected to ru-api-dev.t.ct.ufrj.br (146.164.71.4) port 80 (#0)
> GET /queues/49509025-83ec-4488-b19a-648854084ab7/tickets?after=10m HTTP/1.1
> Host: ru-api-dev.t.ct.ufrj.br
> User-Agent: curl/7.43.0
> Accept: */*
> Content-Type: application/json
> Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJwZXJtaXNzaW9ucyI6WyJxdWV1ZS50aWNrZXRzLnJlYWQiXSwiYXVkIjoiZVpHZ1V5MnljU1E6QVBBOTFiR2FheXFhYzRQQXNPdE9GZ0o3Ym9VTGotS1BwS0FZVVdiZm5kTlpDcktRcC1acjdud2ljdHViam1zNUNDa1pYNHAwQlRmVXFJTzcwQmZiaWpQZUdRUnFSZE51UGdYelZrNkNJeFlDOXlDRFUzWFJzVlVnTUJQeHgwb09vNFpYWkhDSm9LX0QiLCJleHAiOjE1MDk0ODk3NDksImp0aSI6IjAwMjk5ZmJlLWIwMTgtNDVkZi04YWI0LWY3OTM3MjExNzhhMSIsImlhdCI6MTUwOTIzMDU0OSwiaXNzIjoidGlja2V0cy1zZXJ2ZXIiLCJuYmYiOjE1MDkyMzA1NDl9.H_iMJquWvTfFjQC-zVZ9uPblDt3wP5dLJhNcs51JCb4
> 
< HTTP/1.1 200 OK
< Content-Length: 33
< Content-Type: application/json; charset=UTF-8
< Date: Sat, 28 Oct 2017 22:53:36 GMT
< X-Request-Id: 0c2c9b0f-e2c4-48aa-92b1-a03a126c5f26
< 
* Connection #0 to host ru-api-dev.t.ct.ufrj.br left intact
{
    "result": "success",
    "tickets": []
}

```