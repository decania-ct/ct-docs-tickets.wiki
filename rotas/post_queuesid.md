#### POST /queues/:uid

Rota que aloca um ticket em determinada fila. Nessa rota o **user_id** é validado.

Os atributos que tem que ser envidos são:
- **user_id**: identificação do usuário, por exemplo, CPF ou número do passaporte
- **date_requested**: data no qual o usuário deseja ser atendido, caso não esteja disponível, um horário posterior será fornecido

Os atributos retornados são:
- **ticket.uid_ticket**: é uma identificação única gerada pela aplicação para possibilitar a identificação de um ticket em um atendimento
- **ticket.cancel_token**: é uma identificação única gerada pela aplicação para possibilitar o cancelamento de um ticket
- **ticket.date_allocated**: é a data que foi alocada para o atendimento
- **ticket.message**: mensagem informativa relativa ao pedido realizado

O conjunto dos atributos **user_id**, **uid**, **ticket.uid_ticket** formam uma chave que pode ser usada para identificar um ticket unicamente. Essa chave pode ser usada para gerar QRCodes para identificação rápida dos tickets. Um exemplo seria: `11626043793--41A991AA-42B6-4795-AFB4-E1FBA7EE25EE--638224A2-91E4-41C1-8315-DF81EE7B35FD`, onde `11626043793` é o **user_id**, `41A991AA-42B6-4795-AFB4-E1FBA7EE25EE` é o **uid** do atendimento e `638224A2-91E4-41C1-8315-DF81EE7B35FD` é o **ticket.uid_ticket**.

Essa rota é autenticada e necessita de um JWT com permissão `queue`,`queue.tickets`,`queue.tickets.schedule` ou `queue.tickets.schedule.validated`. O JWT deve ser enviado no header `Authorization` com o schema `Bearer` conforme o exemplo a seguir.


Exemplo:
```
$ curl -v -H "Content-Type: application/json" -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJwZXJtaXNzaW9ucyI6WyJxdWV1ZS50aWNrZXRzLnNjaGVkdWxlIl0sImF1ZCI6ImVaR2dVeTJ5Y1NROkFQQTkxYkdhYXlxYWM0UEFzT3RPRmdKN2JvVUxqLUtQcEtBWVVXYmZuZE5aQ3JLUXAtWnI3bndpY3R1YmptczVDQ2taWDRwMEJUZlVxSU83MEJmYmlqUGVHUVJxUmROdVBnWHpWazZDSXhZQzl5Q0RVM1hSc1ZVZ01CUHh4MG9PbzRaWFpIQ0pvS19EIiwiZXhwIjoxNTA5NDg3MDkyLCJqdGkiOiI0MjNhMDE4YS00ZTE2LTRjYTAtODdjOC0yMjE2YjNjNTY2YWIiLCJpYXQiOjE1MDkyMjc4OTIsImlzcyI6InRpY2tldHMtc2VydmVyIiwibmJmIjoxNTA5MjI3ODkyfQ.0PfSmrGyGr6yGMleT8WY6ML7ZskKbLKNEEGPHhWnFWY" -X POST -d '
> {
> "user_id":"11626043795",
> "date_requested":"2017-10-28T20:00:00-02:00"
> }' 'ru-api-dev.t.ct.ufrj.br/queues/41A991AA-42B6-4795-AFB4-E1FBA7EE25EE'
* Connected to ru-api-dev.t.ct.ufrj.br (146.164.173.4) port 80 (#0)
> POST /queues/1 HTTP/1.1
> Host: ru-api-dev.t.ct.ufrj.br
> User-Agent: curl/7.43.0
> Accept: */*
> Content-Type: application/json
> Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJwZXJtaXNzaW9ucyI6WyJxdWV1ZS50aWNrZXRzLnNjaGVkdWxlIl0sImF1ZCI6ImVaR2dVeTJ5Y1NROkFQQTkxYkdhYXlxYWM0UEFzT3RPRmdKN2JvVUxqLUtQcEtBWVVXYmZuZE5aQ3JLUXAtWnI3bndpY3R1YmptczVDQ2taWDRwMEJUZlVxSU83MEJmYmlqUGVHUVJxUmROdVBnWHpWazZDSXhZQzl5Q0RVM1hSc1ZVZ01CUHh4MG9PbzRaWFpIQ0pvS19EIiwiZXhwIjoxNTA5NDg3MDkyLCJqdGkiOiI0MjNhMDE4YS00ZTE2LTRjYTAtODdjOC0yMjE2YjNjNTY2YWIiLCJpYXQiOjE1MDkyMjc4OTIsImlzcyI6InRpY2tldHMtc2VydmVyIiwibmJmIjoxNTA5MjI3ODkyfQ.0PfSmrGyGr6yGMleT8WY6ML7ZskKbLKNEEGPHhWnFWY
> Content-Length: 74
> 
* upload completely sent off: 74 out of 74 bytes
< HTTP/1.1 200 OK
< Content-Length: 228
< Content-Type: application/json; charset=UTF-8
< Date: Sat, 28 Oct 2017 21:59:20 GMT
< X-Request-Id: 46509022-9c6d-490a-aa5f-8dcd0acdd4cd
< 
* Connection #0 to host ru-api-dev.t.ct.ufrj.br left intact
{
    "result": "success",
    "ticket": {
	"uid_ticket": "638224A2-91E4-41C1-8315-DF81EE7B35FD",
        "cancel_token": "e8973596-8148-432d-a6fd-f96ae9b7827c",
        "date_allocated": "2017-10-28T20:00:00-02:00",
        "message": "N\u00e3o deixe de conferir atrav\u00e9s da busca se est\u00e1 tudo certo com seu agendamento."
    }
}
```
