### Uso de dispositivos

A API possui 3 principais tipos de dispositivos que podem utilizá-la:

- **Dispositivos de clientes**: são os dispositivos que utlizam a API através de um token (JWT) enviado via Firebase com permissões específicas para o agendamento e consulta a dados de uma fila de atendimento. As permissões oferecidas a esses dispositivos são: `queue.read`, `queue.tickets.schedule`, `queue.tickets.update.cancel`, `queue.tickets.search`.

Os dispositivos de clientes, por padrão, são autenticados e estão utilizando a API através de um meio confiável (Aplicativo), logo não necessitam do uso de CAPTCHAs.

- **Dispositivos de usuários**: são dispositivos de usuários que possuem permissões específicas. Cabe lembrar que os usuários é que possuem permissões específicas e nesses dispositivos é necessário o usuário realizar o login com suas credenciais para obter um token válido, além do próprio dispositivo estar validado no sistema. Exemplo de dispositivos de usuário são os que possuem o aplicativo RUAdmin.

Os servidores que rodam a aplicação web admin.ru.ct.ufrj.br também são dispositivos de usuários, porém como eles não podem receber notificações via Firebase, os mesmos são configurados como dispositivos confiáveis.

- **Dispositivos do sistema**: são dispositivos que são de uso compartilhado, como por exemplo, TVs e Totens de atendimento, mas que devem possuir permissões específicas e diferentes de outros computadores que acessam a mesma interface (por exemplo, o computador de um Laboratório de Informática). Esses dispositivos também possuem permissões diferentes, como por exemplo, permitir o agendamento sem CAPTCHA. Isso é especialmente útil para dispositivos que são utilizados por uma ampla gama de usuários diferentes e podem confundir os sistemas de validação.

As permissões oferecidas a esses dispositivos podem ser configuradas de acordo com a demanda, sendo, por exemplo: `queue.read`, `queue.tickets.schedule`, `queue.tickets.update.cancel.validated`, `queue.tickets.search.validated`.

Cabe lembrar que os dispositivos do sistema após o cadastro, devem ser validados por um usuário do sistema e ter suas permissões configuradas. Por padrão, eles iniciam sem nenhuma permissão após seu cadastro inicial.

- **Outros dispositivos**: Os demais dispositivos que precisam acessar a API devem possuir um token (JWT) válido para o acesso. Esse JWT pode ser gerado no sistema e armazenado nas aplicações que farão uso do mesmo.