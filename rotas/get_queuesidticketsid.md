#### GET /queues/:uid/tickets/:user_id

Rota que busca os tickets de um cliente.

Essa rota é autenticada e necessita de um JWT com permissão `queue`,`queue.tickets` ou `queue.tickets.search`. Adicionalmente, caso a permissão seja `queue.tickets.search.validated` o usuário deve enviar o header `X-CAPTCHA` com o valor do Google ReCaptcha nele. O JWT deve ser enviado no header `Authorization` com o schema `Bearer` conforme o exemplo a seguir.

##### Exemplos

###### Exemplo com permissão `queue.tickets.search`:
```
curl -v -H "Content-Type: application/json" -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJwZXJtaXNzaW9ucyI6WyJxdWV1ZS50aWNrZXRzLnNlYXJjaCJdLCJhdWQiOiJlWkdnVXkyeWNTUTpBUEE5MWJHYWF5cWFjNFBBc090T0ZnSjdib1VMai1LUHBLQVlVV2JmbmROWkNyS1FwLVpyN253aWN0dWJqbXM1Q0NrWlg0cDBCVGZVcUlPNzBCZmJpalBlR1FScVJkTnVQZ1h6Vms2Q0l4WUM5eUNEVTNYUnNWVWdNQlB4eDBvT280WlhaSENKb0tfRCIsImV4cCI6MTUwOTkwNjkxMCwianRpIjoiNmQ5NTYyOTYtM2RjNC00NWFiLTg5YWEtM2FmMTljN2ViMTgxIiwiaWF0IjoxNTA5NjQ3NzEwLCJpc3MiOiJ0aWNrZXRzLXNlcnZlciIsIm5iZiI6MTUwOTY0NzcxMCwic3ViIjoiZXhhbXBsZUBleGFtcGxlLmNvbSJ9.mqsSFVjVgBkzPYcGZjb04TbzI1tb0JWGZ7Hawk0lLGs" 'ru-api-dev.t.ct.ufrj.br/queues/49509025-83ec-4488-b19a-648854084ab7/tickets/11626043795'
* Connected to ru-api-dev.t.ct.ufrj.br (146.164.173.4) port 80 (#0)
> GET /queues/49509025-83ec-4488-b19a-648854084ab7/tickets/11626043795 HTTP/1.1
> Host: ru-api-dev.t.ct.ufrj.br
> User-Agent: curl/7.43.0
> Accept: */*
> Content-Type: application/json
> Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJwZXJtaXNzaW9ucyI6WyJxdWV1ZS50aWNrZXRzLnNlYXJjaCJdLCJhdWQiOiJlWkdnVXkyeWNTUTpBUEE5MWJHYWF5cWFjNFBBc090T0ZnSjdib1VMai1LUHBLQVlVV2JmbmROWkNyS1FwLVpyN253aWN0dWJqbXM1Q0NrWlg0cDBCVGZVcUlPNzBCZmJpalBlR1FScVJkTnVQZ1h6Vms2Q0l4WUM5eUNEVTNYUnNWVWdNQlB4eDBvT280WlhaSENKb0tfRCIsImV4cCI6MTUwOTkwNjkxMCwianRpIjoiNmQ5NTYyOTYtM2RjNC00NWFiLTg5YWEtM2FmMTljN2ViMTgxIiwiaWF0IjoxNTA5NjQ3NzEwLCJpc3MiOiJ0aWNrZXRzLXNlcnZlciIsIm5iZiI6MTUwOTY0NzcxMCwic3ViIjoiZXhhbXBsZUBleGFtcGxlLmNvbSJ9.mqsSFVjVgBkzPYcGZjb04TbzI1tb0JWGZ7Hawk0lLGs
> 
< HTTP/1.1 200 OK
< Content-Length: 1068
< Content-Type: application/json; charset=UTF-8
< Date: Thu, 02 Nov 2017 18:40:52 GMT
< X-Request-Id: 701641a6-3625-48c5-a8d3-d184ff3e9794
< 
* Connection #0 to host ru-api-dev.t.ct.ufrj.br left intact
{
    "result": "success",
    "tickets": [
        {
            "date_allocated": "2017-10-29T00:25:00-02:00",
            "date_billed": "0001-01-01T00:00:00Z",
            "date_canceled": "0001-01-01T00:00:00Z",
            "date_closed": "0001-01-01T00:00:00Z",
            "date_created": "2017-10-28T02:01:51-02:00",
            "date_modified": "2017-10-28T23:02:55-02:00",
            "date_requested": "2017-10-29T00:00:00-02:00",
            "foto": "https://sigadocker.ufrj.br:8090/86495CB8-92A4-FA37-00F3-E54B766CC7B7",
            "uid": "C01B55D1-212A-4820-8D22-8E4016DDE0F9",
            "status": "BILLED",
            "type": "Gradua\u00e7\u00e3o",
            "user_id": "11626043795"
        },
        {
            "date_allocated": "2017-10-29T00:52:00-02:00",
            "date_billed": "0001-01-01T00:00:00Z",
            "date_canceled": "0001-01-01T00:00:00Z",
            "date_closed": "0001-01-01T00:00:00Z",
            "date_created": "2017-10-28T02:01:51-02:00",
            "date_modified": "2017-10-29T03:06:48-02:00",
            "date_requested": "2017-10-29T00:00:00-02:00",
            "foto": "https://sigadocker.ufrj.br:8090/86495CB8-92A4-FA37-00F3-E54B766CC7B7",
            "uid": "EF007E2C-0EA7-403D-82CE-DDC4AEBE9351",
            "status": "CANCELED",
            "type": "Gradua\u00e7\u00e3o",
            "user_id": "11626043795"
        }
    ]
}
```

###### Exemplo com permissão `queue.tickets.search.validated`:

```
curl -v -H "Content-Type: application/json" -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJwZXJtaXNzaW9ucyI6WyJxdWV1ZS50aWNrZXRzLnNlYXJjaC52YWxpZGF0ZWQiXSwiYXVkIjoiZVpHZ1V5MnljU1E6QVBBOTFiR2FheXFhYzRQQXNPdE9GZ0o3Ym9VTGotS1BwS0FZVVdiZm5kTlpDcktRcC1acjdud2ljdHViam1zNUNDa1pYNHAwQlRmVXFJTzcwQmZiaWpQZUdRUnFSZE51UGdYelZrNkNJeFlDOXlDRFUzWFJzVlVnTUJQeHgwb09vNFpYWkhDSm9LX0QiLCJleHAiOjE1MDk5MDc1MDgsImp0aSI6IjE3N2ExOGUyLTk1YzItNGIwMy1iZmY1LWZlMDdiNWUwZjRkNiIsImlhdCI6MTUwOTY0ODMwOCwiaXNzIjoidGlja2V0cy1zZXJ2ZXIiLCJuYmYiOjE1MDk2NDgzMDgsInN1YiI6ImV4YW1wbGVAZXhhbXBsZS5jb20ifQ.BPxB6qh9_yAWUWLjsfuwOPuSH2PN4eofhP5qa637Hw8" -H "X-CAPTCHA: opa123" 'ru-api-dev.t.ct.ufrj.br/queues/49509025-83ec-4488-b19a-648854084ab7/tickets/11626043795'
* Connected to ru-api-dev.t.ct.ufrj.br (146.164.173.4) port 80 (#0)
> GET /queues/49509025-83ec-4488-b19a-648854084ab7/tickets/11626043795 HTTP/1.1
> Host: ru-api-dev.t.ct.ufrj.br
> User-Agent: curl/7.43.0
> Accept: */*
> Content-Type: application/json
> Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJwZXJtaXNzaW9ucyI6WyJxdWV1ZS50aWNrZXRzLnNlYXJjaC52YWxpZGF0ZWQiXSwiYXVkIjoiZVpHZ1V5MnljU1E6QVBBOTFiR2FheXFhYzRQQXNPdE9GZ0o3Ym9VTGotS1BwS0FZVVdiZm5kTlpDcktRcC1acjdud2ljdHViam1zNUNDa1pYNHAwQlRmVXFJTzcwQmZiaWpQZUdRUnFSZE51UGdYelZrNkNJeFlDOXlDRFUzWFJzVlVnTUJQeHgwb09vNFpYWkhDSm9LX0QiLCJleHAiOjE1MDk5MDc1MDgsImp0aSI6IjE3N2ExOGUyLTk1YzItNGIwMy1iZmY1LWZlMDdiNWUwZjRkNiIsImlhdCI6MTUwOTY0ODMwOCwiaXNzIjoidGlja2V0cy1zZXJ2ZXIiLCJuYmYiOjE1MDk2NDgzMDgsInN1YiI6ImV4YW1wbGVAZXhhbXBsZS5jb20ifQ.BPxB6qh9_yAWUWLjsfuwOPuSH2PN4eofhP5qa637Hw8
> X-CAPTCHA: opa123
> 
< HTTP/1.1 200 OK
< Content-Length: 1068
< Content-Type: application/json; charset=UTF-8
< Date: Thu, 02 Nov 2017 18:46:13 GMT
< X-Request-Id: 43986c8e-e57d-41d2-8c93-c84877262bc9
< 
* Connection #0 to host ru-api-dev.t.ct.ufrj.br left intact
{
    "result": "success",
    "tickets": [
        {
            "cancel_token": "7ff0a8df-5c0b-46dc-bf33-6f28ae84af76",
            "date_allocated": "2017-10-29T00:25:00-02:00",
            "date_billed": "0001-01-01T00:00:00Z",
            "date_canceled": "0001-01-01T00:00:00Z",
            "date_closed": "0001-01-01T00:00:00Z",
            "date_created": "2017-10-28T02:01:51-02:00",
            "date_modified": "2017-10-28T23:02:55-02:00",
            "date_requested": "2017-10-29T00:00:00-02:00",
            "foto": "https://sigadocker.ufrj.br:8090/86495CB8-92A4-FA37-00F3-E54B766CC7B7",
            "uid": "C01B55D1-212A-4820-8D22-8E4016DDE0F9",
            "status": "BILLED",
            "type": "Gradua\u00e7\u00e3o",
            "user_id": "11626043795"
        },
        {
            "cancel_token": "7663aad4-0c58-4c36-bdde-3f814a4903d7",
            "date_allocated": "2017-10-29T00:52:00-02:00",
            "date_billed": "0001-01-01T00:00:00Z",
            "date_canceled": "0001-01-01T00:00:00Z",
            "date_closed": "0001-01-01T00:00:00Z",
            "date_created": "2017-10-28T02:01:51-02:00",
            "date_modified": "2017-10-29T03:06:48-02:00",
            "date_requested": "2017-10-29T00:00:00-02:00",
            "foto": "https://sigadocker.ufrj.br:8090/86495CB8-92A4-FA37-00F3-E54B766CC7B7",
            "uid": "EF007E2C-0EA7-403D-82CE-DDC4AEBE9351",
            "status": "CANCELED",
            "type": "Gradua\u00e7\u00e3o",
            "user_id": "11626043795"
        }
    ]
}

```



