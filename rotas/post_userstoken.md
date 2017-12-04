#### POST /users/token

Rota que envia um token de acesso de usuário para um device via Firebase. Dispositivos de usuário confiáveis (como uma aplicação de Back-End), podem receber o token do usuário na resposta HTTP.

Os atributos que tem que ser envidos são:
- **device**: identificação do device para o Firebase (FCM_TOKEN)
- **app**: aplicação cuja o token se destina
- **mail**: identificação do usuário
- **password**: credencial do usuário

Para utilizar essa rota, o dispositivo do usuário deve ser previamente cadastrado ou após o uso, o mesmo deve ser aprovado por um usuário com as permissões `user`, `user.device` ou `user.device.update` (veja mais informações [aqui](put_usersiddevicesid)).

Exemplo:
```
curl -v -X POST -H "Content-Type: application/json" -d '
{
	"device": "eZGgUy2ycSQ:APA91bGaayqac4PAsOtOFgJ7boULj-KPpKAYUWbfndNZCrKQp-Zr7nwictubjms5CCkZX4p0BTfUqIO70BfbijPeGQRqRdNuPgXzVk6CIxYC9yCDU3XRsVUgMBPxx0oOo4ZXZHCJoK_D",
	"app":"br.ufrj.ct.ruadmin",
	"mail":"example@example.com",
	"password":"restaurante"
}' ru-api-dev.t.ct.ufrj.br/users/token 
*   Trying 146.164.173.4...
* Connected to ru-api-dev.t.ct.ufrj.br (146.164.173.4) port 80 (#0)
> POST /users/token HTTP/1.1
> Host: ru-api-dev.t.ct.ufrj.br
> User-Agent: curl/7.43.0
> Accept: */*
> Content-Type: application/json
> Content-Length: 248
> 
* upload completely sent off: 248 out of 248 bytes
< HTTP/1.1 200 OK
< Content-Length: 20
< Content-Type: application/json; charset=UTF-8
< Date: Sat, 28 Oct 2017 20:46:29 GMT
< X-Request-Id: 2c7cbd43-031a-440b-8940-eb4b774d2528
< 
* Connection #0 to host ru-api-dev.t.ct.ufrj.br left intact
{"result":"success"}
```

Exemplo de chamada com device não cadastrado:
```
$ curl -v -X POST -H "Content-Type: application/json" -d '
{
	"device": "eZGgUy2ycSQ:APA91bGaayqac4PAsOtOFgJ7boULj-KPpKAYUWbfndNZCrKQp-Zr7nwictubjms5CCkZX4p0BTfUqIO70BfbijPeGQRqRdNuPgXzVk6CIxYC9yCDU3XRsVUgMBPxx0oOo4ZXZHCJoK_D",
	"app":"br.ufrj.ct.ruadmin",
	"mail":"example@example.com",
	"password":"restaurante"
}' ru-api-dev.t.ct.ufrj.br/users/token 
*   Trying 146.164.173.4...
* Connected to ru-api-dev.t.ct.ufrj.br (146.164.173.4) port 80 (#0)
> POST /users/token HTTP/1.1
> Host: ru-api-dev.t.ct.ufrj.br
> User-Agent: curl/7.43.0
> Accept: */*
> Content-Type: application/json
> Content-Length: 248
> 
* upload completely sent off: 248 out of 248 bytes
< HTTP/1.1 400 Bad Request
< Content-Length: 49
< Content-Type: application/json; charset=UTF-8
< Date: Sat, 28 Oct 2017 20:55:06 GMT
< X-Request-Id: 6a067f7e-9b97-4efb-b8ca-2500509aaad6
< 
* Connection #0 to host ru-api-dev.t.ct.ufrj.br left intact
{
	"details":"device not verified",
	"result":"fail"
}
```

Exemplo de chamada com dispositivo habilitado como confiável:
```
$ curl -v -X POST -H "Content-Type: application/json" -d '
{
	"device": "eZGgUy2ycSQ:APA91bGaayqac4PAsOtOFgJ7boULj-KPpKAYUWbfndNZCrKQp-Zr7nwictubjms5CCkZX4p0BTfUqIO70BfbijPeGQRqRdNuPgXzVk6CIxYC9yCDU3XRsVUgMBPxx0oOo4ZXZHCJoK_D",
	"app":"br.ufrj.ct.ruadmin",
	"mail":"example@example.com",
	"password":"restaurante"
}' ru-api-dev.t.ct.ufrj.br/users/token 
*   Trying 146.164.71.4...
* Connected to ru-api-dev.t.ct.ufrj.br (146.164.71.4) port 80 (#0)
> POST /users/token HTTP/1.1
> Host: ru-api-dev.t.ct.ufrj.br
> User-Agent: curl/7.43.0
> Accept: */*
> Content-Type: application/json
> Content-Length: 248
> 
* upload completely sent off: 248 out of 248 bytes
< HTTP/1.1 200 OK
< Content-Length: 530
< Content-Type: application/json; charset=UTF-8
< Date: Sat, 28 Oct 2017 20:58:09 GMT
< X-Request-Id: 28fa2233-319e-475d-809a-725ca96e8b87
< 
* Connection #0 to host ru-api-dev.t.ct.ufrj.br left intact
{
	"result":"success",
	"token":"eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJwZXJtaXNzaW9ucyI6WyJyZWNlaXZlci5yZWFkIl0sImF1ZCI6ImVaR2dVeTJ5Y1NROkFQQTkxYkdhYXlxYWM0UEFzT3RPRmdKN2JvVUxqLUtQcEtBWVVXYmZuZE5aQ3JLUXAtWnI3bndpY3R1YmptczVDQ2taWDRwMEJUZlVxSU83MEJmYmlqUGVHUVJxUmROdVBnWHpWazZDSXhZQzl5Q0RVM1hSc1ZVZ01CUHh4MG9PbzRaWFpIQ0pvS19EIiwiZXhwIjoxNTA5NDgzNDg5LCJqdGkiOiI1M2E1Mzg1Ny00YjNhLTRlMDUtOTJmMy04ODdlYmI1ZDZhOWYiLCJpYXQiOjE1MDkyMjQyODksImlzcyI6InRpY2tldHMtc2VydmVyIiwibmJmIjoxNTA5MjI0Mjg5fQ.iUhWTm67LH7ZDGT39EJQtZvAC25FP6wes2cvoE6qLcg"
}
```

##### Formato da mensagem enviada via Firebase

Essa rota envia para o dispositivo informado uma mensagem definida com os atributos:

- **environment**: é o ambiente da API onde o token é válido (ex: dev ou prod)
- **type**: é o tipo usado para identificar o formato da notificação (nesse caso é o valor `jwt_token`)
- **token**: é o valor do token que o dispositivo deve usar para se comunicar com a API em nome do usuário

##### Autenticação de dispositivos através de intermediários

Caso o dispositivo pelo qual o usuário está tentando autenticar esteja configurado com o para autenticar por confiança, uma notificação será enviada para os dispositivos já verificados do usuário. Essa notificação terá os seguintes atributos:

- **environment**: é o ambiente da API onde o token é válido (ex: dev ou prod)
- **type**: é o tipo usado para identificar o formato da notificação (nesse caso é o valor `second_factor`)
- **timeout**: é o valor em milisegundos que a notificação tem que ser exibida para o usuário antes de ser cancelada
- **accept_url**: é a URL que tem que ser acessada caso o usuário aceite a autenticação no dispositivo
- **deny_url**: é a URL que tem que ser acessada caso o usuário não permita a autenticação no dispositivo
- **mail**: é o email utilizado para login do usuário
- **date**: é a data e hora (no formato `2017-12-02T17:40:00-02:00`) que a tentativa de autenticação foi feita
- **location**: é uma string com informações sobre a localização da tentativa de autenticação