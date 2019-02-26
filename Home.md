# TICKETS-API

A API de tickets foi criada para atender a demanda do Centro de Tecnologia por um sistema que permitisse aos usuários agendar horários para acesso ao Restaurante Universitário sem filas, de maneira a otimizar o fluxo de pessoas no Bloco A e a evitar um impacto nas atividades acadêmicas dos usuários que deixavam suas obrigações mais cedo ou chegavam atrasados devido a incosistência nos horários onde eles conseguiam uma refeição.

As principais funcionalidades do sistema são:
- Autenticação do dispositivo usado
- Validação dos dados no SIGA
- Operação e controle do sistema por usuários autenticados
- Alocação automática do próximo horário disponível caso o desejado não esteja disponível

Os possíveis próximos passos incluem:
- Inclusão de sistema de bilhetagem

## Documentação técnica de integração

- [Arquitetura do sistema](arquitetura)
- [Instalação e configuração do sistema](instalacao)
- [Rotas de acesso](rotas)
- [Documentação dos apps](apps)

### Entidades do sistema:
- [Clientes](clientes)
- [Atendimentos](queues)
- [Agendamentos](tickets)
- [Dispositivos](dispositivos)
- [Permissões](permissoes)