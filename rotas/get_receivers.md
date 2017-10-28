#### GET /receivers

Rota que cadastra um recebedor de tokens de usuários e clientes.

Os atributos retornados são:
- **engine**: é o tipo de engine usada para enviar a notificação. Atualmente somente `FCM` é suportado.
- **app**: aplicação de destino
- **sender_id**: identificação de origem fornecida pelo engine
- **description**: descrição do registro
- **restricted**: indica se diretivas de restrição de envio devem ser usadas

Essa rota é autenticada e necessita de um JWT com permissão `receiver` ou `receiver.read`. O JWT deve ser enviado no header `Authorization` com o schema `Bearer` conforme o exemplo a seguir.

Exemplo:
```
$ curl -v -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJwZXJtaXNzaW9ucyI6WyJyZWNlaXZlci5yZWFkIl0sImF1ZCI6ImVaR2dVeTJ5Y1NROkFQQTkxYkdhYXlxYWM0UEFzT3RPRmdKN2JvVUxqLUtQcEtBWVVXYmZuZE5aQ3JLUXAtWnI3bndpY3R1YmptczVDQ2taWDRwMEJUZlVxSU83MEJmYmlqUGVHUVJxUmROdVBnWHpWazZDSXhZQzl5Q0RVM1hSc1ZVZ01CUHh4MG9PbzRaWFpIQ0pvS19EIiwiZXhwIjoxNTA5NDYxMzk3LCJqdGkiOiI5ZjA4ZmMzYi04OGQxLTRkMDktYmEyZS1hMzllNDllODdjYzciLCJpYXQiOjE1MDkyMDIxOTcsImlzcyI6InRpY2tldHMtc2VydmVyIiwibmJmIjoxNTA5MjAyMTk3LCJzdWIiOiJleGFtcGxlQGV4YW1wbGUuY29tIn0.Pg2vhKEnmbU1lsC73uco3otyn1ypqF6fJJQKwBTmMNg" 'ru-api-dev.t.ct.ufrj.br/receivers'
*   Trying 146.164.71.4...
* Connected to ru-api-dev.t.ct.ufrj.br (146.164.71.4) port 80 (#1)
> GET /receivers HTTP/1.1
> Host: ru-api-dev.t.ct.ufrj.br
> User-Agent: curl/7.43.0
> Accept: */*
> Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJwZXJtaXNzaW9ucyI6WyJyZWNlaXZlci5yZWFkIl0sImF1ZCI6ImVaR2dVeTJ5Y1NROkFQQTkxYkdhYXlxYWM0UEFzT3RPRmdKN2JvVUxqLUtQcEtBWVVXYmZuZE5aQ3JLUXAtWnI3bndpY3R1YmptczVDQ2taWDRwMEJUZlVxSU83MEJmYmlqUGVHUVJxUmROdVBnWHpWazZDSXhZQzl5Q0RVM1hSc1ZVZ01CUHh4MG9PbzRaWFpIQ0pvS19EIiwiZXhwIjoxNTA5NDYxMzk3LCJqdGkiOiI5ZjA4ZmMzYi04OGQxLTRkMDktYmEyZS1hMzllNDllODdjYzciLCJpYXQiOjE1MDkyMDIxOTcsImlzcyI6InRpY2tldHMtc2VydmVyIiwibmJmIjoxNTA5MjAyMTk3LCJzdWIiOiJleGFtcGxlQGV4YW1wbGUuY29tIn0.Pg2vhKEnmbU1lsC73uco3otyn1ypqF6fJJQKwBTmMNg
> 
< HTTP/1.1 200 OK
< Content-Length: 921
< Content-Type: application/json; charset=UTF-8
< Date: Sat, 28 Oct 2017 14:50:56 GMT
< X-Request-Id: 079ff647-b8ce-4c47-a422-82376634273d
< 
* Connection #1 to host ru-api-dev.t.ct.ufrj.br left intact
[
    {
        "CreatedAt": "2017-10-17T12:13:41Z",
        "DeletedAt": null,
        "ID": 1,
        "UpdatedAt": "0001-01-01T00:00:00Z",
        "app": "br.ufrj.ct.RestauranteUniversitario",
        "description": "restauranteuniversitario-91cd4",
        "engine": "FCM",
        "restricted": false,
        "sender_id": "194637516744"
    },
    {
        "CreatedAt": "2017-10-17T12:13:41Z",
        "DeletedAt": null,
        "ID": 2,
        "UpdatedAt": "0001-01-01T00:00:00Z",
        "app": "br.ufrj.ct.ru",
        "description": "restauranteuniversitario-91cd4",
        "engine": "FCM",
        "restricted": false,
        "sender_id": "194637516744"
    },
    {
        "CreatedAt": "2017-10-19T14:11:52Z",
        "DeletedAt": null,
        "ID": 4,
        "UpdatedAt": "0001-01-01T00:00:00Z",
        "app": "br.ufrj.ct.ruadmin ",
        "description": "ruadmin-bba8c\n",
        "engine": "FCM",
        "restricted": false,
        "sender_id": "364118697349"
    },
    {
        "CreatedAt": "2017-10-28T14:45:37Z",
        "DeletedAt": null,
        "ID": 5,
        "UpdatedAt": "0001-01-01T00:00:00Z",
        "app": "br.ufrj.ct.ruapp",
        "description": "restauranteuniversitario-91cd4",
        "engine": "FCM",
        "restricted": false,
        "sender_id": "194637516744"
    }
]
```