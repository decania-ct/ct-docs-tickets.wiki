#### GET /status/ready

Rota que verifica se a aplicação está pronta para o uso (se todos os recursos necessários para o seu funcionamento estão disponíveis).

Essa rota também retorna headers que indicam qual subsistema está com problema e o tempo necessário para detectar o problema nesse subsistema.
- **X-Db-Time**: tempo gasto para realizar um `ping` no banco de dados
- **X-Siga-Time**: tempo gasto para realizar uma consusta de status no elasticsearch

Exemplo:
```
$ curl -v ru-api-dev.t.ct.ufrj.br/status/ready
*   Trying 146.164.173.4...
* Connected to ru-api-dev.t.ct.ufrj.br (146.164.173.4) port 80 (#0)
> GET /status/ready HTTP/1.1
> Host: ru-api-dev.t.ct.ufrj.br
> User-Agent: curl/7.43.0
> Accept: */*
> 
< HTTP/1.1 400 Bad Request
< Content-Length: 4
< Content-Type: text/plain; charset=UTF-8
< Date: Tue, 17 Oct 2017 12:01:54 GMT
< X-Db-Time: 0.002000093
< X-Request-Id: 93a49ab6-a895-400c-928c-4e36b9c27f18
< X-Siga: FAIL
< X-Siga-Time: 0.002999783
< 
* Connection #0 to host ru-api-dev.t.ct.ufrj.br left intact
FAIL
```