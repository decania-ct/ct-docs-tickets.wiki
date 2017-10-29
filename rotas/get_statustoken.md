#### GET /status/token

Rota que retorna 200 OK se o JWT estiver válido.

Não é necessário nenhuma permissão para acessar essa rota.

Exemplo:
```
$ curl -v -H "Content-Type: application/json" -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJwZXJtaXNzaW9ucyI6WyJxdWV1ZS50aWNrZXRzLnNjaGVkdWxlLnZhbGlkYXRlZCJdLCJhdWQiOiJlWkdnVXkyeWNTUTpBUEE5MWJHYWF5cWFjNFBBc090T0ZnSjdib1VMai1LUHBLQVlVV2JmbmROWkNyS1FwLVpyN253aWN0dWJqbXM1Q0NrWlg0cDBCVGZVcUlPNzBCZmJpalBlR1FScVJkTnVQZ1h6Vms2Q0l4WUM5eUNEVTNYUnNWVWdNQlB4eDBvT280WlhaSENKb0tfRCIsImV4cCI6MTUwOTQ4NDIwOCwianRpIjoiMWYxZWNkMTItNjM2Zi00ZTA0LWE5YzYtZGQ2OTNhYjE2YjY3IiwiaWF0IjoxNTA5MjI1MDA4LCJpc3MiOiJ0aWNrZXRzLXNlcnZlciIsIm5iZiI6MTUwOTIyNTAwOH0.wTG1tJ8EdvKoVVKd4ksVzXakm3faHFM-89PxXay2yv4" 'ru-api-dev.t.ct.ufrj.br/status/token'
*   Trying 146.164.173.4...
* Connected to ru-api-dev.t.ct.ufrj.br (146.164.173.4) port 80 (#0)
> GET /status/token HTTP/1.1
> Host: ru-api-dev.t.ct.ufrj.br
> User-Agent: curl/7.43.0
> Accept: */*
> Content-Type: application/json
> Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJwZXJtaXNzaW9ucyI6WyJxdWV1ZS50aWNrZXRzLnNjaGVkdWxlLnZhbGlkYXRlZCJdLCJhdWQiOiJlWkdnVXkyeWNTUTpBUEE5MWJHYWF5cWFjNFBBc090T0ZnSjdib1VMai1LUHBLQVlVV2JmbmROWkNyS1FwLVpyN253aWN0dWJqbXM1Q0NrWlg0cDBCVGZVcUlPNzBCZmJpalBlR1FScVJkTnVQZ1h6Vms2Q0l4WUM5eUNEVTNYUnNWVWdNQlB4eDBvT280WlhaSENKb0tfRCIsImV4cCI6MTUwOTQ4NDIwOCwianRpIjoiMWYxZWNkMTItNjM2Zi00ZTA0LWE5YzYtZGQ2OTNhYjE2YjY3IiwiaWF0IjoxNTA5MjI1MDA4LCJpc3MiOiJ0aWNrZXRzLXNlcnZlciIsIm5iZiI6MTUwOTIyNTAwOH0.wTG1tJ8EdvKoVVKd4ksVzXakm3faHFM-89PxXay2yv4
> 
< HTTP/1.1 200 OK
< Content-Length: 7
< Content-Type: text/plain; charset=UTF-8
< Date: Sat, 28 Oct 2017 21:51:24 GMT
< X-Request-Id: 780bff2b-3e9e-417c-b072-9ee518cc54f6
< 
* Connection #0 to host ru-api-dev.t.ct.ufrj.br left intact
WORKING
```

Exemplo de falha:
```
$ curl -v -H "Content-Type: application/json" -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJwZXJtaXNzaW9ucyI6WyJxdWV1ZS50aWNrZXRzLnNjaGVkdWxlLnZhbGlkYXRlZCJdLCJhdWQiOiJlWkdnVXkyeWNTUTpBUEE5MWJHYWF5cWFjNFBBc090T0ZnSjdib1VMai1LUHBLQVlVV2JmbmROWkNyS1FwLVpyN253aWN0dWJqbXM1Q0NrWlg0cDBCVGZVcUlPNzBCZmJpalBlR1FScVJkTnVQZ1h6Vms2Q0l4WUM5eUNEVTNYUnNWVWdNQlB4eDBvT280WlhaSENKb0tfRCIsImV4cCI6MTUwOTQ4NDIwOCwianRpIjoiMWYxZWNkMTItNjM2Zi00ZTA0LWE5YzYtZGQ2OTNhYjE2YjY3IiwiaWF0IjoxNTA5MjI1MDA4LCJpc3MiOiJ0aWNrZXRzLXNlcnZlciIsIm5iZiI6MTUwOTIyNTAwOH0.wTG1tJ8EdvKoVVKd4ksVzXakm3faHFM-89PxXay2yv" 'ru-api-dev.t.ct.ufrj.br/status/token'
*   Trying 146.164.173.4...
* Connected to ru-api-dev.t.ct.ufrj.br (146.164.173.4) port 80 (#0)
> GET /status/token HTTP/1.1
> Host: ru-api-dev.t.ct.ufrj.br
> User-Agent: curl/7.43.0
> Accept: */*
> Content-Type: application/json
> Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJwZXJtaXNzaW9ucyI6WyJxdWV1ZS50aWNrZXRzLnNjaGVkdWxlLnZhbGlkYXRlZCJdLCJhdWQiOiJlWkdnVXkyeWNTUTpBUEE5MWJHYWF5cWFjNFBBc090T0ZnSjdib1VMai1LUHBLQVlVV2JmbmROWkNyS1FwLVpyN253aWN0dWJqbXM1Q0NrWlg0cDBCVGZVcUlPNzBCZmJpalBlR1FScVJkTnVQZ1h6Vms2Q0l4WUM5eUNEVTNYUnNWVWdNQlB4eDBvT280WlhaSENKb0tfRCIsImV4cCI6MTUwOTQ4NDIwOCwianRpIjoiMWYxZWNkMTItNjM2Zi00ZTA0LWE5YzYtZGQ2OTNhYjE2YjY3IiwiaWF0IjoxNTA5MjI1MDA4LCJpc3MiOiJ0aWNrZXRzLXNlcnZlciIsIm5iZiI6MTUwOTIyNTAwOH0.wTG1tJ8EdvKoVVKd4ksVzXakm3faHFM-89PxXay2yv
> 
< HTTP/1.1 401 Unauthorized
< Content-Length: 76
< Content-Type: application/json; charset=UTF-8
< Date: Sat, 28 Oct 2017 21:51:29 GMT
< X-Request-Id: 5dc1544f-bf28-4c6b-8e0b-d0588e2f5b7c
< 
* Connection #0 to host ru-api-dev.t.ct.ufrj.br left intact
{"message":"code=401, message=Invalid or expired jwt, signature is invalid"}
```