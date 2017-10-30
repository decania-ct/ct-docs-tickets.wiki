#### PUT /users/:id/devices/:id

Rota que atualiza um dispositivo de usuário.

Os atributos que podem ser modificados são:
- **verified**: torna o dispositivo verificado e um usuário consegue fazer o login a partir dele
- **trusted**: torna o dispositivo confiável e ele passa a receber os JWTs via resposta HTTP

Para utilizar essa rota, o dispositivo do usuário deve ser previamente cadastrado ou após o uso, o mesmo deve ser aprovado por um usuário com as permissões `user`, `user.device`, `user.device.update`. Caso o usuário possua somente a permissão `user.device.update.verified`, ele conseguirá somente alterar o atributo `verified`.

Exemplo:
```
$ curl -v -H "Content-Type: application/json" -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJwZXJtaXNzaW9ucyI6WyJ1c2VyLmRldmljZS51cGRhdGUiXSwiYXVkIjoiZVpHZ1V5MnljU1E6QVBBOTFiR2FheXFhYzRQQXNPdE9GZ0o3Ym9VTGotS1BwS0FZVVdiZm5kTlpDcktRcC1acjdud2ljdHViam1zNUNDa1pYNHAwQlRmVXFJTzcwQmZiaWpQZUdRUnFSZE51UGdYelZrNkNJeFlDOXlDRFUzWFJzVlVnTUJQeHgwb09vNFpYWkhDSm9LX0QiLCJleHAiOjE1MDk1ODEyNTcsImp0aSI6IjRhMDdjYjQ1LWI4N2YtNGI1My04YTU5LTc3NzAxMTI3NTQ4OSIsImlhdCI6MTUwOTMyMjA1NywiaXNzIjoidGlja2V0cy1zZXJ2ZXIiLCJuYmYiOjE1MDkzMjIwNTcsInN1YiI6ImV4YW1wbGVAZXhhbXBsZS5jb20ifQ.z1_pWf1m6XnEPj9PY2_fd8XRtwViRwTEXemidn0tPYI" -X PUT -d '
{
	"verified": true
}' 'ru-api-dev.t.ct.ufrj.br/users/example@example.org/devices/2'
*   Trying 146.164.173.4...
* Connected to ru-api-dev.t.ct.ufrj.br (146.164.173.4) port 80 (#0)
> PUT /users/example@example.org/devices/2 HTTP/1.1
> Host: ru-api-dev.t.ct.ufrj.br
> User-Agent: curl/7.43.0
> Accept: */*
> Content-Type: application/json
> Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJwZXJtaXNzaW9ucyI6WyJ1c2VyLmRldmljZS51cGRhdGUiXSwiYXVkIjoiZVpHZ1V5MnljU1E6QVBBOTFiR2FheXFhYzRQQXNPdE9GZ0o3Ym9VTGotS1BwS0FZVVdiZm5kTlpDcktRcC1acjdud2ljdHViam1zNUNDa1pYNHAwQlRmVXFJTzcwQmZiaWpQZUdRUnFSZE51UGdYelZrNkNJeFlDOXlDRFUzWFJzVlVnTUJQeHgwb09vNFpYWkhDSm9LX0QiLCJleHAiOjE1MDk1ODEyNTcsImp0aSI6IjRhMDdjYjQ1LWI4N2YtNGI1My04YTU5LTc3NzAxMTI3NTQ4OSIsImlhdCI6MTUwOTMyMjA1NywiaXNzIjoidGlja2V0cy1zZXJ2ZXIiLCJuYmYiOjE1MDkzMjIwNTcsInN1YiI6ImV4YW1wbGVAZXhhbXBsZS5jb20ifQ.z1_pWf1m6XnEPj9PY2_fd8XRtwViRwTEXemidn0tPYI
> Content-Length: 21
> 
* upload completely sent off: 21 out of 21 bytes
< HTTP/1.1 200 OK
< Content-Length: 375
< Content-Type: application/json; charset=UTF-8
< Date: Mon, 30 Oct 2017 01:24:08 GMT
< X-Request-Id: 868a4e39-7bf9-4819-8b10-9cdc6760108d
< 
* Connection #0 to host ru-api-dev.t.ct.ufrj.br left intact
{
	"ID":2,"CreatedAt":"2017-10-29T21:21:28-02:00","
	UpdatedAt":"2017-10-30T01:24:08.842225198Z",
	"DeletedAt":null,
	"id":0,
	"mail":"example@example.org",
	"verified":true,
	"retry_success":0,
	"retry_fail":2,
	"device":"eZGgUy2ycSQ:APA91bGaayqac4PAsOtOFgJ7boULj-KPpKAYUWbfndNZCrKQp-Zr7nwictubjms5CCkZX4p0BTfUqIO70BfbijPeGQRqRdNuPgXzVk6CIxYC9yCDU3XRsVUgMBPxx0oOo4ZXZHCJoK_D",
	"trusted":false
}
```