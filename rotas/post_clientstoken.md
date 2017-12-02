#### POST /clients/token

Rota que envia um token de acesso para um device via Firebase. Dispositivos confiáveis (como um totem de atendimento), pode ter configurado nele um token próprio e podem não precisar chamar essa rota.

Os atributos que tem que ser envidos são:
- **device**: identificação do device para o Firebase (FCM_TOKEN) 
- **app**: aplicação cuja o token se destina
- **subject**: identificação do meio ao qual o token será destinado. Pode ser, por exemplo: "MotoG4Plus do Fulano" ou alguma coisa que identifique o meio para onde esse token será emitido (IMEI, número de telefone, número de série, etc).

Exemplo:
```
$ curl -v -X POST -H "Content-Type: application/json" -d '
{
  
  "device": "ce3kAMOF2WQ:APA91bEIRLEgcrrS0lOIv66BJ7XXzQjPkjtt5759bsmOrU1EU79_C2yVDwMLPxpRP7pKAWZlvZRau_uof2NuHEZwCzFdkr0CFOHj9IrdvcIGCu7uq2r6Kyv4eX7dY6gu3Sm2SVjGNHPF",
  "app":"br.ufrj.ct.ru",
  "subject":"CPF: 0001010010, MotoG4: 091029"
}' ru-api-dev.t.ct.ufrj.br/client/token 
*   Trying 146.164.71.4...
* Connected to ru-api-dev.t.ct.ufrj.br (146.164.71.4) port 80 (#0)
> POST /client/token HTTP/1.1
> Host: ru-api-dev.t.ct.ufrj.br
> User-Agent: curl/7.43.0
> Accept: */*
> Content-Type: application/json
> Content-Length: 215
> 
* upload completely sent off: 211 out of 211 bytes
< HTTP/1.1 200 OK
< Content-Type: application/json; charset=UTF-8
< Date: Tue, 17 Oct 2017 12:21:39 GMT
< X-Request-Id: 4a58f24c-765c-47d6-9068-31d0754f60d2
< 
* Connection #0 to host ru-api-dev.t.ct.ufrj.br left intact
{"result":"success"}
```

##### Formato da mensagem enviada via Firebase

Essa rota envia para o dispositivo informado uma mensagem definida com os atributos:

- **environment**: é o ambiente da API onde o token é válido (ex: dev ou prod)
- **type**: é o tipo usado para identificar o formato da notificação (nesse caso é o valor `jwt_token`)
- **token**: é o valor do token que o dispositivo deve usar para se comunicar com a API
