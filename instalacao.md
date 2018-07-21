# Instalação e configuração do sistema

## API (server)

O sistema é distribuído utilizando um arquivo executável, onde sua saída (STDOUT) imprime os logs de acesso. O sistema suporta o envio de logs via GELF ou enviando para STDOUT. A configuração do sistema é realizada via variáveis de ambiente.

Um exemplo de configuração (comentada):

```
# Configurações da aplicação
## Nome da app (usado internamente e para verificar o JWT)
export APP_NAME='tickets-server'
## Porta que a aplicação vai escutar (> 1024)
export PORT='8080'
## Chave que será usada para assinar o JWT
export JWT_SECRET='dsakd...rehfnx'
## Ambiente onde a aplicação está rodando. Será enviado como um atributo nas notificações
export ENVIRONMENT='dev'
## Parêmetros de conexão com o MySQL (por exemplo), verifique outros aqui (jinzhu.me/gorm/)
export MYSQL_URI='rudev:UMdXf8UuWN9GxkiC7aY8M9ig@tcp(localhost:3306)/rudev?charset=utf8&parseTime=True&loc=Local&multiStatements=true'
## Tamanho máximo de mensagens enfileradas nos buffers de workers
export CHANNEL_SIZE='1000'
## Número de workers gravando as informações de auditoria
export WORKERS_AUDIT='10'
## Número de workers enviando as notificações push
export WORKERS_PUSH='10'

# Configuração do Graylog para envio dos logs em GELF
export GRAYLOG_HOST='log.ct.ufrj.br'
export GRAYLOG_PORT='12201'
# É possível desabilitar o envio de log via GELF e enviar para STDOUT usando:
export GRAYLOG_DISABLE=1

# Endpoind de um elasticsearch com os dados dos usuários para consulta
export SIGA_ENDPOINT='http://siga.ufrj.br'

# Chave privada do Google ReCAPTCHA para verificação
export RECAPTCHA_PRIVKEY='6...d'

# Configurações das opções de escolha disponíveis
export CONFIG_QUEUE_OU='CT,LETRAS,IFCS,CENTRAL'
export CONFIG_QUEUE_STATUS='PRIVATE,OPEN,CLOSED'
export CONFIG_QUEUE_TYPE='ALMOÇO,JANTAR'
export CONFIG_QUEUE_TICKET_STATUS='PENDING,CANCELED,BILLED,CLOSED,NOT_BILLED'
export CONFIG_RECEIVER_ENGINE='FCM'
export CONFIG_QUEUE_MAX_CAPACITY=10
export CONFIG_DEVICE_TYPE='Telão,Totem'

# Configurações das opções de tipos para um dispositivo
export CONFIG_DEVICE_TYPE='TELAO,TOTEM'
```

Para executar o sistema (após exportar as variáveis de ambiente), basta executar (conforme o Procfile disponível):

```
./server >> server.log
```

## RU-ADMIN (admin)

O RU-ADMIN é uma aplicação de Front-end escrita em Perl e, portanto, distribuída como um tar.gz ou múltiplos arquivos. Sua configuração é realizada com as seguintes variáveis de ambiente:

```

# Configurações das opções de escolha disponíveis
export CONFIG_QUEUE_OU='CT,LETRAS,IFCS,CENTRAL'
export CONFIG_QUEUE_STATUS='OPEN,PRIVATE'
export CONFIG_QUEUE_TYPE='Almoço,Jantar'
export CONFIG_QUEUE_TICKET_STATUS='PENDING,CANCELED,BILLED,CLOSED,NOT_BILLED'
export CONFIG_QUEUE_MAX_CAPACITY=10
export CONFIG_DEVICE_TYPE='Telão,Totem'

# Configuração do duplo fator de autenticação usando Duo Security
DUO_ACTIVE=1
DUO_AKEY=*** (private variable)
DUO_IKEY=*** (private variable)
DUO_SKEY=*** (private variable)

# Configuração do Log
LOG=LOCAL

# Configuração do Recaptcha no login
RECAPTCHA_PRIV_KEY=6LdlszcUAAAAAMfJ9_KTOJRcLOnPofie8mpEW7ed
RECAPTCHA_PUBL_KEY=6LdlszcUAAAAAPvTaKJGvvRSZCNlDHaOBOUxDrdb
RECAPTCHA_TIMEOUT=5

# Configuração específica do FE
RU_ADMIN_APP_NAME=br.ufrj.ct.ruadmin.web
RU_ADMIN_COOKIE_DOMAIN=ru-admin-dev.t.ct.ufrj.br
RU_ADMIN_COOKIE_EXPIRATION=36000
RU_ADMIN_COOKIE_NAME=ru_adm
RU_ADMIN_DEVICE_ID=4C72FE71-D2F1-4F0F-9418-7717344E87C2
RU_ADMIN_LOG_LEVEL=debug
RU_ADMIN_SECRET=*** (private variable)
RU_ADMIN_TIMEZONE=-03:00
RU_ADMIN_WORKERS=2
```
Para executar o RU-API (após exportar as variáveis de ambiente), basta executar (conforme o Procfile disponível):

```
carton exec hypnotoad ru-admin.pl -f
```