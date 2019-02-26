# Agendamentos

A entidade agendamento se refere a um registro de horário associado a um cliente em determinado atendimento.

```
        {
            "date_allocated": "2017-10-29T00:25:00Z",
            "date_billed": "0001-01-01T00:00:00Z",
            "date_canceled": "0001-01-01T00:00:00Z",
            "date_closed": "0001-01-01T00:00:00Z",
            "date_created": "2017-10-28T02:01:51Z",
            "date_modified": "2017-10-28T22:43:53Z",
            "date_requested": "2017-10-29T00:00:00Z",
            "foto": "https://sigadocker.ufrj.br:8090/86495CB8-92A4-FA37-00F3-E54B766CC7B7",
            "uid": "7EAA9722-EE40-455F-8E7D-10FD959FAFC9",
            "status": "PENDING",
            "type": "Gradua\u00e7\u00e3o",
            "user_id": "11626043795"
        }
```

#### Manipulação de dados de agendamentos
- [POST /queues/:uid](post_queuesid) - Detalhes sobre o significado de cada chave dentro da estrutura de dados.
- [GET /queues/:uid/tickets](get_queuesidtickets)
- [POST /queues/:uid/tickets](post_queuesidtickets)
- [PUT /queues/:uid/tickets/:user_id](put_queuesidticketsid)
- [GET /queues/:uid/tickets/:user_id](get_queuesidticketsid)

Referência: https://github.com/decania-ct/ct/blob/master/services/tickets/models/ticket.go