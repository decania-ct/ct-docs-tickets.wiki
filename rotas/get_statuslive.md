#### GET /status/live

Rota que retorna se a aplicação está funcionando (liveness).

Exemplo:
```
$ curl -v ru-api-dev.t.ct.ufrj.br/status/live
*   Trying 146.164.173.4...
* Connected to ru-api-dev.t.ct.ufrj.br (146.164.173.4) port 80 (#0)
> GET /status/live HTTP/1.1
> Host: ru-api-dev.t.ct.ufrj.br
> User-Agent: curl/7.43.0
> Accept: */*
> 
< HTTP/1.1 200 OK
< Content-Length: 7
< Content-Type: text/plain; charset=UTF-8
< Date: Tue, 17 Oct 2017 12:07:09 GMT
< X-Request-Id: f9b595ff-2cc0-4072-b577-d5e51e93f2e6
< 
* Connection #0 to host ru-api-dev.t.ct.ufrj.br left intact
WORKING
```