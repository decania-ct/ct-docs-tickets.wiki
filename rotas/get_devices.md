#### GET /devices

Rota que lista os dispositivos cadastrados.

Essa rota é autenticada e necessita de um JWT com permissão `device`, `device.read`. O JWT deve ser enviado no header `Authorization` com o schema `Bearer` conforme o exemplo a seguir.

Exemplo:
```
$ curl -v -H "Content-Type: application/json" -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJwZXJtaXNzaW9ucyI6WyJkZXZpY2UucmVhZCJdLCJhdWQiOiJjZTNrQU1PRjJXUTpBUEE5MWJFSVJMRWdjcnJTMGxPSXY2NkJKN1hYelFqUGtqdHQ1NzU5YnNtT3JVMUVVNzlfQzJ5VkR3TUxQeHBSUDdwS0FXWmx2WlJhdV91b2YyTnVIRVp3Q3pGZGtyMENGT0hqOUlyZHZjSUdDdTd1cTJyNkt5djRlWDdkWTZndTNTbTJTVmpHTkhQRiIsImV4cCI6MTUxMDEwNjE4NiwianRpIjoiYmM4NjNjYTAtYzAzNi00OWIxLWE3N2QtYTI3OTcyNmE5Y2VjIiwiaWF0IjoxNTA5ODQ2OTg2LCJpc3MiOiJ0aWNrZXRzLXNlcnZlciIsIm5iZiI6MTUwOTg0Njk4Niwic3ViIjoiZXhhbXBsZUBleGFtcGxlLmNvbSJ9.nCJvmjxAFfVBSx1ZJ10IgryC1TM_4HNs4UJaLrm-3D8" 'localhost:8080/devices'
* Connected to localhost (::1) port 8080 (#0)
> GET /devices HTTP/1.1
> Host: localhost:8080
> User-Agent: curl/7.43.0
> Accept: */*
> Content-Type: application/json
> Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJwZXJtaXNzaW9ucyI6WyJkZXZpY2UucmVhZCJdLCJhdWQiOiJjZTNrQU1PRjJXUTpBUEE5MWJFSVJMRWdjcnJTMGxPSXY2NkJKN1hYelFqUGtqdHQ1NzU5YnNtT3JVMUVVNzlfQzJ5VkR3TUxQeHBSUDdwS0FXWmx2WlJhdV91b2YyTnVIRVp3Q3pGZGtyMENGT0hqOUlyZHZjSUdDdTd1cTJyNkt5djRlWDdkWTZndTNTbTJTVmpHTkhQRiIsImV4cCI6MTUxMDEwNjE4NiwianRpIjoiYmM4NjNjYTAtYzAzNi00OWIxLWE3N2QtYTI3OTcyNmE5Y2VjIiwiaWF0IjoxNTA5ODQ2OTg2LCJpc3MiOiJ0aWNrZXRzLXNlcnZlciIsIm5iZiI6MTUwOTg0Njk4Niwic3ViIjoiZXhhbXBsZUBleGFtcGxlLmNvbSJ9.nCJvmjxAFfVBSx1ZJ10IgryC1TM_4HNs4UJaLrm-3D8
> 
< HTTP/1.1 200 OK
< Content-Type: application/json; charset=UTF-8
< X-Request-Id: 435d4191-b7e9-4621-bdbc-24a3895f929d
< Date: Sun, 05 Nov 2017 02:16:08 GMT
< Content-Length: 209
< 
{ [209 bytes data]
100   209  100   209    0     0   6717      0 --:--:-- --:--:-- --:--:--  6966
* Connection #0 to host localhost left intact
[
    {
        "CreatedAt": "2017-11-05T00:06:00-02:00",
        "DeletedAt": null,
        "ID": 7,
        "UpdatedAt": "2017-11-05T00:06:00-02:00",
        "client_id": "ad489559-6426-4190-b250-6772bca4f7e9",
        "name": "",
        "ou": "CT",
        "type": "TELAO",
        "queue_id": 10,
        "permissions": [
            "queue.tickets.schedule"
        ]
    }
]
```