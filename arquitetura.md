### Arquitetura do sistema

O sistema foi desenvolvido em [Go](https://golang.org) e utiliza um banco de dados SQL para manutenção dos dados coletados.
O modelo de desenvolvimento do mesmo é baseado no [12 factor](https://12factor.net/pt_br/) e sua arquitetura foi pensada para rodar no [Tsuru](https://tsuru.io).

O sistema de controle de acesso funciona utilizando [JWT](https://jwt.io) através de notificações enviadas via [Firebase](https://firebase.google.com) com o objetivo de controlar o meio de acesso a API. Dispositivos que estão inaptos a receberem notificações do Firebase, podem ter um `deviceID` configurado como confiável e obter o JWT via HTTP (cabe lembrar que essa configuração não é recomendada para os dispositivos de terceiros).

O sistema funciona com dois principais atores, sendo eles o `usuário` e o `cliente`.
- **cliente**: O cliente é uma pessoa que deseja agendar um atendimento e utilizar o sistema para fazer o acompanhamento do seu pedido. Os clientes também são validados no SIGA ao realizar agendamentos e na base interna de clientes. Tradicionamente o cliente tem permissão para listar as filas (`queues.read`), fazer agendamentos validados (`queue.tickets.schedule.validated`), cancelar agendamentos (`queue.tickets.update.cancel`) e buscar agendamentos validados (`queue.tickets.search.validated`). As validações normalmente incluem uma verificação via SIGA/base local ou via Google Recaptcha.
- **usuário**: O usuário é uma pessoa que opera o sistema e portando é autenticado (através de uma combinação de usuário e senha) em um dispositivo previamente autorizado. Existe um amplo leque de permissões que um usuário pode ter, leia nosso [documento sobre permissões](permissoes) para mais detalhes.

O sistema também possui uma trilha de auditoria que é assíncrona, registrando os principais eventos de criação, modificação e exclusão de itens.