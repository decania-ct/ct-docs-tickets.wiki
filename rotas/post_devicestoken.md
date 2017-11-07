#### POST /devices/token

Rota que retorna um token de acesso a um dispositivo.

Os atributos que tem que ser envidos são:
- **client_id**: é uma idenficação única gerada pela aplicação para identificar o dispositivo
- **client_secret**: é uma credencial que deve ser usada pela aplicação para provar que se trata do mesmo dispositivo

Para utilizar essa rota, o dispositivo deve estar previamente cadastrado (você pode cadastrá-lo na rota [POST /devices](post_devices)).

Essa rota é autenticada e necessita de um JWT com permissão `device` ou `device.token`. O JWT deve ser enviado no header `Authorization` com o schema `Bearer` conforme o exemplo a seguir.

Exemplo:
```
$ curl -v -H "Content-Type: application/json" -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJwZXJtaXNzaW9ucyI6WyJkZXZpY2UudG9rZW4iXSwiYXVkIjoiZVpHZ1V5MnljU1E6QVBBOTFiR2FheXFhYzRQQXNPdE9GZ0o3Ym9VTGotS1BwS0FZVVdiZm5kTlpDcktRcC1acjdud2ljdHViam1zNUNDa1pYNHAwQlRmVXFJTzcwQmZiaWpQZUdRUnFSZE51UGdYelZrNkNJeFlDOXlDRFUzWFJzVlVnTUJQeHgwb09vNFpYWkhDSm9LX0QiLCJleHAiOjE1MTAzMTY2MzQsImp0aSI6ImNjN2Y5ODdkLTJiMTItNDY1NC04ODMzLWNkOGI4YzkzNDU1NSIsImlhdCI6MTUxMDA1NzQzNCwiaXNzIjoidGlja2V0cy1zZXJ2ZXIiLCJuYmYiOjE1MTAwNTc0MzQsInN1YiI6ImV4YW1wbGVAZXhhbXBsZS5jb20ifQ.mQQCWgPi2t_J65Gru3s8ojWAYBxpKPcSvlXJFwbBMeo" -X POST -d '
> {
> "client_id":"544b8ca6-e3f2-4e69-b48d-16ec9da5e441",
> "client_secret":"d1feb6ac-0091-40fb-bdbb-2ad3f6e7b3fe"
> }' 'ru-api-dev.t.ct.ufrj.br/devices/token'
*   Trying 146.164.71.4...
* Connected to ru-api-dev.t.ct.ufrj.br (146.164.71.4) port 80 (#0)
> POST /devices/token HTTP/1.1
> Host: ru-api-dev.t.ct.ufrj.br
> User-Agent: curl/7.43.0
> Accept: */*
> Content-Type: application/json
> Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJwZXJtaXNzaW9ucyI6WyJkZXZpY2UudG9rZW4iXSwiYXVkIjoiZVpHZ1V5MnljU1E6QVBBOTFiR2FheXFhYzRQQXNPdE9GZ0o3Ym9VTGotS1BwS0FZVVdiZm5kTlpDcktRcC1acjdud2ljdHViam1zNUNDa1pYNHAwQlRmVXFJTzcwQmZiaWpQZUdRUnFSZE51UGdYelZrNkNJeFlDOXlDRFUzWFJzVlVnTUJQeHgwb09vNFpYWkhDSm9LX0QiLCJleHAiOjE1MTAzMTY2MzQsImp0aSI6ImNjN2Y5ODdkLTJiMTItNDY1NC04ODMzLWNkOGI4YzkzNDU1NSIsImlhdCI6MTUxMDA1NzQzNCwiaXNzIjoidGlja2V0cy1zZXJ2ZXIiLCJuYmYiOjE1MTAwNTc0MzQsInN1YiI6ImV4YW1wbGVAZXhhbXBsZS5jb20ifQ.mQQCWgPi2t_J65Gru3s8ojWAYBxpKPcSvlXJFwbBMeo
> Content-Length: 111
> 
* upload completely sent off: 111 out of 111 bytes
< HTTP/1.1 200 OK
< Content-Length: 415
< Content-Type: application/json; charset=UTF-8
< Date: Tue, 07 Nov 2017 12:30:03 GMT
< X-Request-Id: d0733362-2b25-40f6-baae-e001602502f1
< 
* Connection #0 to host ru-api-dev.t.ct.ufrj.br left intact
{
	"result":"success",
	"token":"eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJwZXJtaXNzaW9ucyI6W10sImF1ZCI6IjU0NGI4Y2E2LWUzZjItNGU2OS1iNDhkLTE2ZWM5ZGE1ZTQ0MSIsImV4cCI6MTUxMDMxNzAwMywianRpIjoiOTFhMjgxZmQtOTY5MS00NWFhLWE5ZmEtMTZjMTU2NDFhYmMwIiwiaWF0IjoxNTEwMDU3ODAzLCJpc3MiOiJ0aWNrZXRzLXNlcnZlciIsIm5iZiI6MTUxMDA1NzgwMywic3ViIjoiNTQ0YjhjYTYtZTNmMi00ZTY5LWI0OGQtMTZlYzlkYTVlNDQxIn0.PupfNoIklgr3uyjjHe4gpdhjR91_EDbtPYU3Qexv6Xs"
}
```