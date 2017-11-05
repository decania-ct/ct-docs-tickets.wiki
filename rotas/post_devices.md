#### POST /devices

Rota que cria um dispositivo. Esse dispositivo poderá ter permissões especiais através do uso do client_id e client_secret fornecido pela API.


Os atributos retornados são:
- **client_id**: é uma idenficação única gerada pela aplicação para identificar o dispositivo
- **client_secret**: é uma credencial que poderá ser usada pela aplicação para provar que se trata do mesmo dispositivo

Essa rota é autenticada e necessita de um JWT com permissão `device`, `device.create` ou `device.create.validated`. O JWT deve ser enviado no header `Authorization` com o schema `Bearer` conforme o exemplo a seguir.

##### Exemplos

###### Exemplo com permissão `device.create`
```
$ curl -v -H "Content-Type: application/json" -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJwZXJtaXNzaW9ucyI6WyJkZXZpY2UuY3JlYXRlIl0sImF1ZCI6ImNlM2tBTU9GMldROkFQQTkxYkVJUkxFZ2NyclMwbE9JdjY2Qko3WFh6UWpQa2p0dDU3NTlic21PclUxRVU3OV9DMnlWRHdNTFB4cFJQN3BLQVdabHZaUmF1X3VvZjJOdUhFWndDekZka3IwQ0ZPSGo5SXJkdmNJR0N1N3VxMnI2S3l2NGVYN2RZNmd1M1NtMlNWakdOSFBGIiwiZXhwIjoxNTEwMTA0NDgwLCJqdGkiOiI1YTBiNzJhOS1iNTRmLTQzMDItYjVhOS0zM2NhY2ExMTYwNDciLCJpYXQiOjE1MDk4NDUyODAsImlzcyI6InRpY2tldHMtc2VydmVyIiwibmJmIjoxNTA5ODQ1MjgwLCJzdWIiOiJleGFtcGxlQGV4YW1wbGUuY29tIn0.W0cUmA7U3KT6C6BY6tkJU9zuzUtBnf6uNmxb0aysZ4E" -X POST 'localhost:8080/devices'
* Connected to localhost (::1) port 8080 (#0)
> POST /devices HTTP/1.1
> Host: localhost:8080
> User-Agent: curl/7.43.0
> Accept: */*
> Content-Type: application/json
> Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJwZXJtaXNzaW9ucyI6WyJkZXZpY2UuY3JlYXRlIl0sImF1ZCI6ImNlM2tBTU9GMldROkFQQTkxYkVJUkxFZ2NyclMwbE9JdjY2Qko3WFh6UWpQa2p0dDU3NTlic21PclUxRVU3OV9DMnlWRHdNTFB4cFJQN3BLQVdabHZaUmF1X3VvZjJOdUhFWndDekZka3IwQ0ZPSGo5SXJkdmNJR0N1N3VxMnI2S3l2NGVYN2RZNmd1M1NtMlNWakdOSFBGIiwiZXhwIjoxNTEwMTA0NDgwLCJqdGkiOiI1YTBiNzJhOS1iNTRmLTQzMDItYjVhOS0zM2NhY2ExMTYwNDciLCJpYXQiOjE1MDk4NDUyODAsImlzcyI6InRpY2tldHMtc2VydmVyIiwibmJmIjoxNTA5ODQ1MjgwLCJzdWIiOiJleGFtcGxlQGV4YW1wbGUuY29tIn0.W0cUmA7U3KT6C6BY6tkJU9zuzUtBnf6uNmxb0aysZ4E
> 
< HTTP/1.1 200 OK
< Content-Type: application/json; charset=UTF-8
< X-Request-Id: dc8e6a9a-6e3b-40aa-92d7-a8eae2d11095
< Date: Sun, 05 Nov 2017 01:33:08 GMT
< Content-Length: 258
< 
* Connection #0 to host localhost left intact
{
    "device": {
        "CreatedAt": "0001-01-01T00:00:00Z",
        "DeletedAt": null,
        "ID": 0,
        "UpdatedAt": "0001-01-01T00:00:00Z",
        "client_id": "858e0d95-9f55-4c40-8795-ecbb4d6c99c0",
        "client_secret": "d727ebdf-43a0-4258-9cfb-b3f503364857",
        "name": "",
        "permissions": []
    },
    "result": "success"
}
```

###### Exemplo com permissão `device.create.validated`

```
$  curl -v -H "Content-Type: application/json" -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJwZXJtaXNzaW9ucyI6WyJkZXZpY2UuY3JlYXRlLnZhbGlkYXRlZCJdLCJhdWQiOiJjZTNrQU1PRjJXUTpBUEE5MWJFSVJMRWdjcnJTMGxPSXY2NkJKN1hYelFqUGtqdHQ1NzU5YnNtT3JVMUVVNzlfQzJ5VkR3TUxQeHBSUDdwS0FXWmx2WlJhdV91b2YyTnVIRVp3Q3pGZGtyMENGT0hqOUlyZHZjSUdDdTd1cTJyNkt5djRlWDdkWTZndTNTbTJTVmpHTkhQRiIsImV4cCI6MTUxMDEwNTM3NCwianRpIjoiYzFhZjRlZTctM2U1OC00NGY1LThmNTAtNjg4YTY4NDUxMWYwIiwiaWF0IjoxNTA5ODQ2MTc0LCJpc3MiOiJ0aWNrZXRzLXNlcnZlciIsIm5iZiI6MTUwOTg0NjE3NCwic3ViIjoiZXhhbXBsZUBleGFtcGxlLmNvbSJ9.FFS6exzCBqKPBIHe0wnil3FW0QJG6seUcEPEzFIv9UM" -H 'X-CAPTCHA: opa123' -X POST 'localhost:8080/devices'
* Connected to localhost (::1) port 8080 (#0)
> POST /devices HTTP/1.1
> Host: localhost:8080
> User-Agent: curl/7.43.0
> Accept: */*
> Content-Type: application/json
> Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJwZXJtaXNzaW9ucyI6WyJkZXZpY2UuY3JlYXRlLnZhbGlkYXRlZCJdLCJhdWQiOiJjZTNrQU1PRjJXUTpBUEE5MWJFSVJMRWdjcnJTMGxPSXY2NkJKN1hYelFqUGtqdHQ1NzU5YnNtT3JVMUVVNzlfQzJ5VkR3TUxQeHBSUDdwS0FXWmx2WlJhdV91b2YyTnVIRVp3Q3pGZGtyMENGT0hqOUlyZHZjSUdDdTd1cTJyNkt5djRlWDdkWTZndTNTbTJTVmpHTkhQRiIsImV4cCI6MTUxMDEwNTM3NCwianRpIjoiYzFhZjRlZTctM2U1OC00NGY1LThmNTAtNjg4YTY4NDUxMWYwIiwiaWF0IjoxNTA5ODQ2MTc0LCJpc3MiOiJ0aWNrZXRzLXNlcnZlciIsIm5iZiI6MTUwOTg0NjE3NCwic3ViIjoiZXhhbXBsZUBleGFtcGxlLmNvbSJ9.FFS6exzCBqKPBIHe0wnil3FW0QJG6seUcEPEzFIv9UM
> X-CAPTCHA: opa123
> 
< HTTP/1.1 200 OK
< Content-Type: application/json; charset=UTF-8
< X-Request-Id: d955e69b-daf6-47f7-8fac-6be0b0c8f1b2
< Date: Sun, 05 Nov 2017 01:45:05 GMT
< Content-Length: 258
< 
* Connection #0 to host localhost left intact
{
    "device": {
        "CreatedAt": "0001-01-01T00:00:00Z",
        "DeletedAt": null,
        "ID": 0,
        "UpdatedAt": "0001-01-01T00:00:00Z",
        "client_id": "7d27b417-7574-4696-be85-3927b4da86a2",
        "client_secret": "ad5c5026-47c3-4025-ae94-aaaf4be6767c",
        "name": "",
        "permissions": []
    },
    "result": "success"
}
```
