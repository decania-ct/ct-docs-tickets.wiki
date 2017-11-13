#### PUT /devices/:id

Rota que edita os dispositivos com base no seu client_id.

Os atributos que podem ser modificados são:
- **permissions**: é uma lista com as permissões do dispositivo
- **name**: nome do dispositivo para facilitar sua localização
- **queue_id**: Identificação do atendimento que o dispositivo pode estar associado
- **ou**: unidade organizacional onde o dispositivo está instalado
- **type**: tipo de dispositivo (TELAO ou TOTEN), apenas para ser utilizado na seleção da interface de admin

Essa rota é autenticada e necessita de um JWT com permissão `device` ou `device.update`. O JWT deve ser enviado no header `Authorization` com o schema `Bearer` conforme o exemplo a seguir.

##### Exemplos

###### Exemplo de atualização do campo `name`
```
$ curl -v -H "Content-Type: application/json" -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJwZXJtaXNzaW9ucyI6WyJkZXZpY2UudXBkYXRlIl0sImF1ZCI6ImNlM2tBTU9GMldROkFQQTkxYkVJUkxFZ2NyclMwbE9JdjY2Qko3WFh6UWpQa2p0dDU3NTlic21PclUxRVU3OV9DMnlWRHdNTFB4cFJQN3BLQVdabHZaUmF1X3VvZjJOdUhFWndDekZka3IwQ0ZPSGo5SXJkdmNJR0N1N3VxMnI2S3l2NGVYN2RZNmd1M1NtMlNWakdOSFBGIiwiZXhwIjoxNTEwMTA4NTAwLCJqdGkiOiI2MzBhNTA1Ni0wNzliLTRlOGEtODk3ZC03YTVmMWQ4OTllYTYiLCJpYXQiOjE1MDk4NDkzMDAsImlzcyI6InRpY2tldHMtc2VydmVyIiwibmJmIjoxNTA5ODQ5MzAwLCJzdWIiOiJleGFtcGxlQGV4YW1wbGUuY29tIn0.860vQQm5lES95uUAk6k7Q7DHnm5bXn5e7jxZNKOyIVs" -X PUT -d '{"name":"TV do corredor"}' 'localhost:8080/devices/ad489559-6426-4190-b250-6772bca4f7e9'
* Connected to localhost (::1) port 8080 (#0)
> PUT /devices/ad489559-6426-4190-b250-6772bca4f7e9 HTTP/1.1
> Host: localhost:8080
> User-Agent: curl/7.43.0
> Accept: */*
> Content-Type: application/json
> Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJwZXJtaXNzaW9ucyI6WyJkZXZpY2UudXBkYXRlIl0sImF1ZCI6ImNlM2tBTU9GMldROkFQQTkxYkVJUkxFZ2NyclMwbE9JdjY2Qko3WFh6UWpQa2p0dDU3NTlic21PclUxRVU3OV9DMnlWRHdNTFB4cFJQN3BLQVdabHZaUmF1X3VvZjJOdUhFWndDekZka3IwQ0ZPSGo5SXJkdmNJR0N1N3VxMnI2S3l2NGVYN2RZNmd1M1NtMlNWakdOSFBGIiwiZXhwIjoxNTEwMTA4NTAwLCJqdGkiOiI2MzBhNTA1Ni0wNzliLTRlOGEtODk3ZC03YTVmMWQ4OTllYTYiLCJpYXQiOjE1MDk4NDkzMDAsImlzcyI6InRpY2tldHMtc2VydmVyIiwibmJmIjoxNTA5ODQ5MzAwLCJzdWIiOiJleGFtcGxlQGV4YW1wbGUuY29tIn0.860vQQm5lES95uUAk6k7Q7DHnm5bXn5e7jxZNKOyIVs
> Content-Length: 25
> 
} [25 bytes data]
* upload completely sent off: 25 out of 25 bytes
< HTTP/1.1 200 OK
< Content-Type: application/json; charset=UTF-8
< X-Request-Id: 6d34f5f3-4ebc-44e7-8099-e90bcb55d571
< Date: Sun, 05 Nov 2017 02:36:15 GMT
< Content-Length: 231
< 
* Connection #0 to host localhost left intact
{
    "CreatedAt": "2017-11-05T00:06:00-02:00",
    "DeletedAt": null,
    "ID": 7,
    "UpdatedAt": "2017-11-05T00:36:15.136743381-02:00",
    "client_id": "ad489559-6426-4190-b250-6772bca4f7e9",
    "name": "TV do corredor",
    "ou": "",
    "type": "",
    "queue_id": 0,
    "permissions": [
        "queue.tickets.schedule"
    ]
}
```

###### Exemplo de atualização do campo `permissions`

```
$ curl -v -H "Content-Type: application/json" -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJwZXJtaXNzaW9ucyI6WyJkZXZpY2UudXBkYXRlIl0sImF1ZCI6ImNlM2tBTU9GMldROkFQQTkxYkVJUkxFZ2NyclMwbE9JdjY2Qko3WFh6UWpQa2p0dDU3NTlic21PclUxRVU3OV9DMnlWRHdNTFB4cFJQN3BLQVdabHZaUmF1X3VvZjJOdUhFWndDekZka3IwQ0ZPSGo5SXJkdmNJR0N1N3VxMnI2S3l2NGVYN2RZNmd1M1NtMlNWakdOSFBGIiwiZXhwIjoxNTEwMTA4NTAwLCJqdGkiOiI2MzBhNTA1Ni0wNzliLTRlOGEtODk3ZC03YTVmMWQ4OTllYTYiLCJpYXQiOjE1MDk4NDkzMDAsImlzcyI6InRpY2tldHMtc2VydmVyIiwibmJmIjoxNTA5ODQ5MzAwLCJzdWIiOiJleGFtcGxlQGV4YW1wbGUuY29tIn0.860vQQm5lES95uUAk6k7Q7DHnm5bXn5e7jxZNKOyIVs" -X PUT -d '{"permissions":["queuesqueue.tickets.schedule","queue.tickets.search","queue.tickets.update.cancel"]}' 'localhost:8080/devices/ad489559-6426-4190-b250-6772bca4f7e9' 
* Connected to localhost (::1) port 8080 (#0)
> PUT /devices/ad489559-6426-4190-b250-6772bca4f7e9 HTTP/1.1
> Host: localhost:8080
> User-Agent: curl/7.43.0
> Accept: */*
> Content-Type: application/json
> Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJwZXJtaXNzaW9ucyI6WyJkZXZpY2UudXBkYXRlIl0sImF1ZCI6ImNlM2tBTU9GMldROkFQQTkxYkVJUkxFZ2NyclMwbE9JdjY2Qko3WFh6UWpQa2p0dDU3NTlic21PclUxRVU3OV9DMnlWRHdNTFB4cFJQN3BLQVdabHZaUmF1X3VvZjJOdUhFWndDekZka3IwQ0ZPSGo5SXJkdmNJR0N1N3VxMnI2S3l2NGVYN2RZNmd1M1NtMlNWakdOSFBGIiwiZXhwIjoxNTEwMTA4NTAwLCJqdGkiOiI2MzBhNTA1Ni0wNzliLTRlOGEtODk3ZC03YTVmMWQ4OTllYTYiLCJpYXQiOjE1MDk4NDkzMDAsImlzcyI6InRpY2tldHMtc2VydmVyIiwibmJmIjoxNTA5ODQ5MzAwLCJzdWIiOiJleGFtcGxlQGV4YW1wbGUuY29tIn0.860vQQm5lES95uUAk6k7Q7DHnm5bXn5e7jxZNKOyIVs
> Content-Length: 101
> 
} [101 bytes data]
* upload completely sent off: 101 out of 101 bytes
< HTTP/1.1 200 OK
< Content-Type: application/json; charset=UTF-8
< X-Request-Id: a3e52e41-dd5e-4cd8-aaf9-651c0257c445
< Date: Sun, 05 Nov 2017 02:39:50 GMT
< Content-Length: 290
< 
* Connection #0 to host localhost left intact
{
    "CreatedAt": "2017-11-05T00:06:00-02:00",
    "DeletedAt": null,
    "ID": 7,
    "UpdatedAt": "2017-11-05T00:39:50.534536292-02:00",
    "client_id": "ad489559-6426-4190-b250-6772bca4f7e9",
    "name": "TV do corredor",
    "ou": "",
    "type": "",
    "queue_id": 0,
    "permissions": [
        "queuesqueue.tickets.schedule",
        "queue.tickets.search",
        "queue.tickets.update.cancel"
    ]
}

```


