# Clientes

Os clientes são entidades do sistema que representam as informações básicas sobre um membro do corpo social da Universidade.

A seguir, encontra-se no formato JSON a estrutura de dados utilizada para representar um cliente.

```
	{
		"ID":1,
		"UID":"1250963A-1A82-4240-9EA8-A3242552F631",
		"client_id":"11626043794",
		"Active":true,
		"type":"Aluno Autorizado",
		"ExpireAt":"0001-01-01T00:00:00Z",
		"CreatedAt":"2017-10-29T10:14:05-02:00",
		"UpdatedAt":"2017-10-29T10:14:05-02:00",
		"DeletedAt":null
	}
```

#### Rotas com manipulação de dados de clientes
- [POST /clients](post_clients) - Detalhes sobre o significado de cada chave dentro da estrutura de dados.
- [GET /clients](get_clients)
- [POST /clients/token](post_clientstoken)



Referência: https://github.com/decania-ct/ct/blob/master/services/tickets/models/client.go
