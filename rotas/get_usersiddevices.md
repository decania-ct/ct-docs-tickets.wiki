#### GET /users/:mail/devices

Rota que lista os dispositivos de um determinado usuário.

Os atributos retornados são:
- **ID**: identificação única do dispositivo no sistema
- **mail**: e-mail do usuário ao qual o dispositivo está associado
- **verified**: estado de verificação do dispositivo. Caso esteja false, o dispositivo não é possível de ser utilizado pelo usuário até sua aprovação
- **trusted**: indica se o dispositivo é confiável. Caso seja confiável, o JWT do usuário é respondido na resposta HTTP ao invés de ser enviado via push (esse é o caso os dispositivos que rodam a aplicação web de BackEnd).
- **device**: identificação do dispositivo. Caso o dispositivo não seja confiável, essa identificação é utilizada para enviar o JWT de autenticação.
- **retry_success**: indica quantas vezes o dispositivo foi usado para emitir JWTs para o usuário
- **retry_fail**: indica quantas vezes o dispositivo foi usado sem estar verificado

Essa rota é autenticada e necessita de um JWT com permissão `user`,`user.device` ou `user.device.read`. O JWT deve ser enviado no header `Authorization` com o schema `Bearer` conforme o exemplo a seguir.

Exemplo:
```
$ curl -v -H "Content-Type: application/json" -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJwZXJtaXNzaW9ucyI6WyJ1c2VyLmRldmljZS5yZWFkIl0sImF1ZCI6ImVaR2dVeTJ5Y1NROkFQQTkxYkdhYXlxYWM0UEFzT3RPRmdKN2JvVUxqLUtQcEtBWVVXYmZuZE5aQ3JLUXAtWnI3bndpY3R1YmptczVDQ2taWDRwMEJUZlVxSU83MEJmYmlqUGVHUVJxUmROdVBnWHpWazZDSXhZQzl5Q0RVM1hSc1ZVZ01CUHh4MG9PbzRaWFpIQ0pvS19EIiwiZXhwIjoxNTA5NTc5NjI0LCJqdGkiOiI1MjkxMTM1Ni03NGVjLTRlOWUtODY0YS04ZTIwYzE5OTVjMTAiLCJpYXQiOjE1MDkzMjA0MjQsImlzcyI6InRpY2tldHMtc2VydmVyIiwibmJmIjoxNTA5MzIwNDI0LCJzdWIiOiJleGFtcGxlQGV4YW1wbGUuY29tIn0.5wiuUYxWNlyOPFU9baOGeNGmhxWQpZPXeCDWnmq-3OU" 'ru-api-dev.t.ct.ufrj.br/users/example@example.org/devices'
*   Trying 146.164.173.4...
* Connected to ru-api-dev.t.ct.ufrj.br (146.164.173.4) port 80 (#0)
> GET /users/example@example.org/devices HTTP/1.1
> Host: ru-api-dev.t.ct.ufrj.br
> User-Agent: curl/7.43.0
> Accept: */*
> Content-Type: application/json
> Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJwZXJtaXNzaW9ucyI6WyJ1c2VyLmRldmljZS5yZWFkIl0sImF1ZCI6ImVaR2dVeTJ5Y1NROkFQQTkxYkdhYXlxYWM0UEFzT3RPRmdKN2JvVUxqLUtQcEtBWVVXYmZuZE5aQ3JLUXAtWnI3bndpY3R1YmptczVDQ2taWDRwMEJUZlVxSU83MEJmYmlqUGVHUVJxUmROdVBnWHpWazZDSXhZQzl5Q0RVM1hSc1ZVZ01CUHh4MG9PbzRaWFpIQ0pvS19EIiwiZXhwIjoxNTA5NTc5NjI0LCJqdGkiOiI1MjkxMTM1Ni03NGVjLTRlOWUtODY0YS04ZTIwYzE5OTVjMTAiLCJpYXQiOjE1MDkzMjA0MjQsImlzcyI6InRpY2tldHMtc2VydmVyIiwibmJmIjoxNTA5MzIwNDI0LCJzdWIiOiJleGFtcGxlQGV4YW1wbGUuY29tIn0.5wiuUYxWNlyOPFU9baOGeNGmhxWQpZPXeCDWnmq-3OU
> 
< HTTP/1.1 200 OK
< Content-Length: 366
< Content-Type: application/json; charset=UTF-8
< Date: Sun, 29 Oct 2017 23:42:06 GMT
< X-Request-Id: 84dd3954-2a68-4e13-8eec-7fc6c63084d5
< 
* Connection #0 to host ru-api-dev.t.ct.ufrj.br left intact
[
	{
		"ID":2,
		"CreatedAt":"2017-10-29T21:21:28-02:00","
		UpdatedAt":"2017-10-29T21:41:50-02:00",
		"DeletedAt":null,
		"mail":"example@example.org",
		"verified":false,
		"retry_success":0,
		"retry_fail":2,
		"device":"eZGgUy2ycSQ:APA91bGaayqac4PAsOtOFgJ7boULj-KPpKAYUWbfndNZCrKQp-Zr7nwictubjms5CCkZX4p0BTfUqIO70BfbijPeGQRqRdNuPgXzVk6CIxYC9yCDU3XRsVUgMBPxx0oOo4ZXZHCJoK_D",
		"trusted":false
	}
]
```