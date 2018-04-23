### Rotas

#### Operação da aplicação
- [GET /status/live](get_statuslive)
- [GET /status/ready](get_statusready)
- [GET /status/token](get_statustoken)

#### Manipulação de recebedores de tokens
- [GET /receivers](get_receivers)
- [POST /receivers](post_receivers)

#### Manipulação de dados de clientes
- [POST /clients/token](post_clientstoken)
- [GET /clients](get_clients)
- [POST /clients](post_clients)

#### Manipulação de dados do usuário
- [POST /users/token](post_userstoken)
- [GET /users](get_users)
- [POST /users](post_users)
- [PUT /users/:id](put_usersid)
- [GET /users/:id/devices](get_usersiddevices)
- [PUT /users/:id/devices/:id](put_usersiddevicesid)

#### Manipulação de dados de atendimentos
- [GET /queues](get_queues)
- [POST /queues](post_queues)
- [GET /queues/:uid](get_queuesid)
- [POST /queues/:uid](post_queuesid)
- [PUT /queues/:uid](put_queuesid)
- [GET /queues/:uid/tickets](get_queuesidtickets)
- [POST /queues/:uid/tickets](post_queuesidtickets)
- [PUT /queues/:uid/tickets/:user_id](put_queuesidticketsid)
- [GET /queues/:uid/tickets/:user_id](get_queuesidticketsid)

#### Manipulação de dispositivos
- [POST /devices/token](post_devicestoken)
- [GET /devices](get_devices)
- [GET /devices/:id](get_devicesid)
- [POST /devices](post_devices)
- [PUT /devices/:id](put_devicesid)
