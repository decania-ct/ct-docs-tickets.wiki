# Atendimentos

Um atendimento é uma estrutura de dados que contém informações gerais sobre um ciclo de funcionamento de uma unidade.

```
{
        "ID": 1235,
        "uid": "49509025-83ec-4488-b19a-648854084ab7",
        "date_created": "2017-12-02T14:51:00-02:00",
        "date_deleted": "0001-01-01T00:00:00Z",
        "date_modified": "2017-12-02T14:51:00-02:00",
        "closed_tickets": 0,
        "created_tickets": 546,
        "expired_tickets": 0,
        "issued_tickets": 2,
        "billed_tickets": 1,
        "canceled_tickets": 0,
        "capacity": 1,
        "date_open": "2017-12-02T14:50:00-02:00",
        "date_start": "2017-12-02T14:50:00-02:00",
        "date_end": "2017-12-02T23:55:00-02:00",
        "delay": 0,
        "description": "Teste",
        "ou": "CT",
        "qtd": 5000,
        "status": "OPEN",
        "tolerance": 0,
        "type": "ALMO\u00c7O"
    }
```

#### Rotas para manipulação de dados de atendimentos
- [POST /queues](post_queues) - Detalhes sobre o significado de cada chave dentro da estrutura de dados.
- [GET /queues](get_queues)
- [GET /queues/:uid](get_queuesid)
- [PUT /queues/:uid](put_queuesid)

Referência: https://github.com/decania-ct/ct/blob/master/services/tickets/models/queue.go