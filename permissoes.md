### Permissões

O sistema de agendamento conta com um mecanismo granular de permissões, onde elas se estruturam de forma organizada e hierárquica. Cada nível de hierarquia das permissões é separado por um ponto (`.`). A finalidade dessa estrutura de permissões é manter o controle de acesso de maneira granular e que cada usuário ou cliente possua somente as permissões que ele necessita.

Reproduzimos a seguir, a árvore de permissões do sistema para o contexto das filas de atendimento:

```
queue
queue.create
queue.delete
queue.read
queue.update
queue.tickets
queue.tickets.create
queue.tickets.read
queue.tickets.update
queue.tickets.update.cancel
queue.tickets.update.cancel.validated
queue.tickets.schedule
queue.tickets.schedule.validated
queue.tickets.search
queue.tickets.search.validated
```

A primeira permissão `queue` é a maior permissão que existe na árvore, concedendo a quem possui ela todas as possibilidades dentro da árvore.

A permissão seguinte `queue.create` permite aquele que a possui criar um nova fila de atendimento. Como as permissões são hierárquicas, repare que quem possui a permissão `queue` também pode criar filas de atendimento.

Avançando um pouco, temos um outro conjunto de permissões, as permissões `queue.tickets.update`, `queue.tickets.update.cancel` e `queue.tickets.update.cancel.validated`. Essas permissões estão relacionadas as permissões para atualizar o estado de um ticket, de forma a colocar o mesmo como pago, pendente, cancelado ou fechado no sistema. A permissão `queue.tickets.update` permite fazer isso, mas vamos ver as outras para entender as diferenças entre elas. A permissão `queue.tickets.update.cancel` permite somente atualizar um ticket para o estado de cancelamento, e a permissão `queue.tickets.update.cancel.validated` somente permite atualizar o ticket para o estado de cancelamento se uma validação do Google ReCaptcha for fornecida.

De forma semelhante a permissão `queue.tickets.schedule` e `queue.tickets.schedule.validated` atua da mesma maneira, essas permissões estão relacionadas a permissão de um usuário ou cliente agendar tickets em uma fila de atendimento. A primeira permissão não necessita de uma validação do Google ReCaptcha, mas a segunda, com o atributo `validated` precisa que a mesma seja enviada.

Para cada rota, em sua documentação, está presente as permissões que a mesma necessita.


#### Todas as permissões do sistema

```
queue
queue.create
queue.delete
queue.read
queue.update
queue.tickets
queue.tickets.create
queue.tickets.read
queue.tickets.update
queue.tickets.update.cancel
queue.tickets.update.cancel.validated
queue.tickets.schedule
queue.tickets.schedule.validated
queue.tickets.search
queue.tickets.search.validated
receiver
receiver.read
receiver.create
receiver.delete
client
client.read
client.create
user
user.read
user.update
user.device
user.device.read
user.device.update
user.device.update.verify
device
device.create
device.create.validated
device.read
device.update
device.token
```