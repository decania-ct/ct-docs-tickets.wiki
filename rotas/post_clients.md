#### POST /clients

Essa rota cadastra clientes manualmente no sistema. 

Os atributos que tem que ser envidos são:
- **client_id**: identificação do cliente para ser utilizada no sistema
- **type**: classificação do cliente no sistema

Essa rota é autenticada e necessita de um JWT com permissão `client` ou `client.create`. O JWT deve ser enviado no header `Authorization` com o schema `Bearer` conforme o exemplo a seguir.

Os atributos retornados são:
- **id**: é uma idenficação única para esse cliente no sistema

Exemplo:
```
$ curl -v -H "Content-Type: application/json" -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJwZXJtaXNzaW9ucyI6WyJjbGllbnQuY3JlYXRlIl0sImF1ZCI6ImVaR2dVeTJ5Y1NROkFQQTkxYkdhYXlxYWM0UEFzT3RPRmdKN2JvVUxqLUtQcEtBWVVXYmZuZE5aQ3JLUXAtWnI3bndpY3R1YmptczVDQ2taWDRwMEJUZlVxSU83MEJmYmlqUGVHUVJxUmROdVBnWHpWazZDSXhZQzl5Q0RVM1hSc1ZVZ01CUHh4MG9PbzRaWFpIQ0pvS19EIiwiZXhwIjoxNTA5NTM3NDMwLCJqdGkiOiI1NjljMTRiYi1jZDhhLTQ1ZDYtYTE3ZS03MDAyYTZlMjgxNTciLCJpYXQiOjE1MDkyNzgyMzAsImlzcyI6InRpY2tldHMtc2VydmVyIiwibmJmIjoxNTA5Mjc4MjMwfQ.-xAsPLwO5ANRK8AgkZ7b5V-ZWZAxPFvsNUBv4L7LSJE" -X POST -d '
{
	"client_id":"11626043794",
	"type":"Aluno Autorizado"
}' 'ru-api-dev.t.ct.ufrj.br/clients'
*   Trying 146.164.71.4...
* Connected to ru-api-dev.t.ct.ufrj.br (146.164.71.4) port 80 (#0)
> POST /clients HTTP/1.1
> Host: ru-api-dev.t.ct.ufrj.br
> User-Agent: curl/7.43.0
> Accept: */*
> Content-Type: application/json
> Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJwZXJtaXNzaW9ucyI6WyJjbGllbnQuY3JlYXRlIl0sImF1ZCI6ImVaR2dVeTJ5Y1NROkFQQTkxYkdhYXlxYWM0UEFzT3RPRmdKN2JvVUxqLUtQcEtBWVVXYmZuZE5aQ3JLUXAtWnI3bndpY3R1YmptczVDQ2taWDRwMEJUZlVxSU83MEJmYmlqUGVHUVJxUmROdVBnWHpWazZDSXhZQzl5Q0RVM1hSc1ZVZ01CUHh4MG9PbzRaWFpIQ0pvS19EIiwiZXhwIjoxNTA5NTM3NDMwLCJqdGkiOiI1NjljMTRiYi1jZDhhLTQ1ZDYtYTE3ZS03MDAyYTZlMjgxNTciLCJpYXQiOjE1MDkyNzgyMzAsImlzcyI6InRpY2tldHMtc2VydmVyIiwibmJmIjoxNTA5Mjc4MjMwfQ.-xAsPLwO5ANRK8AgkZ7b5V-ZWZAxPFvsNUBv4L7LSJE
> Content-Length: 57
> 
* upload completely sent off: 57 out of 57 bytes
< HTTP/1.1 200 OK
< Content-Length: 29
< Content-Type: application/json; charset=UTF-8
< Date: Sun, 29 Oct 2017 12:14:04 GMT
< X-Request-Id: a78b62df-b953-425b-a293-b6178d5a78bf
< 
* Connection #0 to host ru-api-dev.t.ct.ufrj.br left intact
{
	"id":"1",
	"result":"success"
}
```