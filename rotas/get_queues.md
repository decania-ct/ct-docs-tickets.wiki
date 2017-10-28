#### GET /queues

Essa rota lista os agendamentos cadastrados no sistema. 

Essa rota suporta alguns parâmetros para filtragem dos resultados:
- **status**: exibe apenas os agendamentos com determinado status. É possível usar: OPEN, CLOSED e AVALIABLE (que significam os agendamentos dentro do horário disponível para marcação)
- **extra**: possibilita ativar dados extras. Atualmente só suporta o valor `STATISTICS` que retorna as estatísticas por hora.

Essa rota é autenticada e necessita de um JWT com permissão `queue` ou `queue.read`. O JWT deve ser enviado no header `Authorization` com o schema `Bearer` conforme o exemplo a seguir.

##### Exemplos:

###### Exemplo com curl de filas abertas
```
$ curl -v -H "Content-Type: application/json" -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJwZXJtaXNzaW9ucyI6WyJxdWV1ZS5yZWFkIl0sImF1ZCI6ImVaR2dVeTJ5Y1NROkFQQTkxYkdhYXlxYWM0UEFzT3RPRmdKN2JvVUxqLUtQcEtBWVVXYmZuZE5aQ3JLUXAtWnI3bndpY3R1YmptczVDQ2taWDRwMEJUZlVxSU83MEJmYmlqUGVHUVJxUmROdVBnWHpWazZDSXhZQzl5Q0RVM1hSc1ZVZ01CUHh4MG9PbzRaWFpIQ0pvS19EIiwiZXhwIjoxNTA5NDYwMzYyLCJqdGkiOiIxN2MzZTk3MC0zZmFiLTRjMTUtYjc1ZS1jZjZlNTVlYjY3MjQiLCJpYXQiOjE1MDkyMDExNjIsImlzcyI6InRpY2tldHMtc2VydmVyIiwibmJmIjoxNTA5MjAxMTYyLCJzdWIiOiJleGFtcGxlQGV4YW1wbGUuY29tIn0.TZx6uNc3mor72mjJWK2DiYccj9x8Ij-YZZLBf11ObSk"  'http://ru-api-dev.t.ct.ufrj.br/queues?status=OPEN'
*   Trying 146.164.71.4...
* Connected to ru-api-dev.t.ct.ufrj.br (146.164.71.4) port 80 (#0)
> GET /queues?status=OPEN HTTP/1.1
> Host: ru-api-dev.t.ct.ufrj.br
> User-Agent: curl/7.43.0
> Accept: */*
> Content-Type: application/json
> Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJwZXJtaXNzaW9ucyI6WyJxdWV1ZS5yZWFkIl0sImF1ZCI6ImVaR2dVeTJ5Y1NROkFQQTkxYkdhYXlxYWM0UEFzT3RPRmdKN2JvVUxqLUtQcEtBWVVXYmZuZE5aQ3JLUXAtWnI3bndpY3R1YmptczVDQ2taWDRwMEJUZlVxSU83MEJmYmlqUGVHUVJxUmROdVBnWHpWazZDSXhZQzl5Q0RVM1hSc1ZVZ01CUHh4MG9PbzRaWFpIQ0pvS19EIiwiZXhwIjoxNTA5NDYwMzYyLCJqdGkiOiIxN2MzZTk3MC0zZmFiLTRjMTUtYjc1ZS1jZjZlNTVlYjY3MjQiLCJpYXQiOjE1MDkyMDExNjIsImlzcyI6InRpY2tldHMtc2VydmVyIiwibmJmIjoxNTA5MjAxMTYyLCJzdWIiOiJleGFtcGxlQGV4YW1wbGUuY29tIn0.TZx6uNc3mor72mjJWK2DiYccj9x8Ij-YZZLBf11ObSk
> 
< HTTP/1.1 200 OK
< Content-Length: 1211
< Content-Type: application/json; charset=UTF-8
< Date: Sat, 28 Oct 2017 14:34:12 GMT
< X-Request-Id: 836b7a29-48e9-429e-b26d-b611c0f8b9e4
<
* Connection #0 to host ru-api-dev.t.ct.ufrj.br left intact
[
    {
        "capacity": 5,
        "created_tickets": 105,
        "date_created": "2017-10-28T01:39:32Z",
        "date_deleted": "0001-01-01T00:00:00Z",
        "date_end": "2017-10-28T01:59:00Z",
        "date_modified": "2017-10-28T01:39:32Z",
        "date_open": "2017-10-28T01:39:00Z",
        "date_start": "2017-10-28T01:39:00Z",
        "delay": 0,
        "description": "dsakl;kdl;as\ndsak;ldkl;as\nweqe\nqwqwee\nwqeqwe\neqw\ne\nqwe\nqwe",
        "id_queues": 1,
        "ou": "CT",
        "qtd": 5000,
        "status": "OPEN",
        "type": "ALMO\u00c7O"
    },
    {
        "capacity": 1,
        "created_tickets": 1379,
        "date_created": "2017-10-28T02:01:48Z",
        "date_deleted": "0001-01-01T00:00:00Z",
        "date_end": "2017-10-29T00:59:00Z",
        "date_modified": "2017-10-28T02:01:51Z",
        "date_open": "2017-10-28T02:01:00Z",
        "date_start": "2017-10-28T02:01:00Z",
        "delay": 0,
        "description": "aaa\nfdf\nfds\nfdsg\n\nrwe\nwq\nr\nwqeqwe\n",
        "id_queues": 2,
        "ou": "CT",
        "qtd": 5000,
        "status": "OPEN",
        "type": "ALMO\u00c7O"
    },
    {
        "capacity": 1,
        "created_tickets": 1379,
        "date_created": "2017-10-28T02:01:51Z",
        "date_deleted": "0001-01-01T00:00:00Z",
        "date_end": "2017-10-29T00:59:00Z",
        "date_modified": "2017-10-28T02:01:53Z",
        "date_open": "2017-10-28T02:01:00Z",
        "date_start": "2017-10-28T02:01:00Z",
        "delay": 0,
        "description": "aaa\nfdf\nfds\nfdsg\n\nrwe\nwq\nr\nwqeqwe\n",
        "id_queues": 3,
        "ou": "CT",
        "qtd": 5000,
        "status": "OPEN",
        "type": "ALMO\u00c7O"
    }
]
```


###### Exemplo com curl de filas disponíveis

Executado em: `Sat Oct 28 02:53:07 BRST 2017`

```
$ curl -v -H "Content-Type: application/json" -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJwZXJtaXNzaW9ucyI6WyJxdWV1ZS5yZWFkIl0sImF1ZCI6ImVaR2dVeTJ5Y1NROkFQQTkxYkdhYXlxYWM0UEFzT3RPRmdKN2JvVUxqLUtQcEtBWVVXYmZuZE5aQ3JLUXAtWnI3bndpY3R1YmptczVDQ2taWDRwMEJUZlVxSU83MEJmYmlqUGVHUVJxUmROdVBnWHpWazZDSXhZQzl5Q0RVM1hSc1ZVZ01CUHh4MG9PbzRaWFpIQ0pvS19EIiwiZXhwIjoxNTA5NDYwMzYyLCJqdGkiOiIxN2MzZTk3MC0zZmFiLTRjMTUtYjc1ZS1jZjZlNTVlYjY3MjQiLCJpYXQiOjE1MDkyMDExNjIsImlzcyI6InRpY2tldHMtc2VydmVyIiwibmJmIjoxNTA5MjAxMTYyLCJzdWIiOiJleGFtcGxlQGV4YW1wbGUuY29tIn0.TZx6uNc3mor72mjJWK2DiYccj9x8Ij-YZZLBf11ObSk"  'http://ru-api-dev.t.ct.ufrj.br/queues?status=AVALIABLE'
* Connected to ru-api-dev.t.ct.ufrj.br (146.164.173.4) port 80 (#0)
> GET /queues?status=AVALIABLE HTTP/1.1
> Host: ru-api-dev.t.ct.ufrj.br
> User-Agent: curl/7.43.0
> Accept: */*
> Content-Type: application/json
> Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJwZXJtaXNzaW9ucyI6WyJxdWV1ZS5yZWFkIl0sImF1ZCI6ImVaR2dVeTJ5Y1NROkFQQTkxYkdhYXlxYWM0UEFzT3RPRmdKN2JvVUxqLUtQcEtBWVVXYmZuZE5aQ3JLUXAtWnI3bndpY3R1YmptczVDQ2taWDRwMEJUZlVxSU83MEJmYmlqUGVHUVJxUmROdVBnWHpWazZDSXhZQzl5Q0RVM1hSc1ZVZ01CUHh4MG9PbzRaWFpIQ0pvS19EIiwiZXhwIjoxNTA5NDYwMzYyLCJqdGkiOiIxN2MzZTk3MC0zZmFiLTRjMTUtYjc1ZS1jZjZlNTVlYjY3MjQiLCJpYXQiOjE1MDkyMDExNjIsImlzcyI6InRpY2tldHMtc2VydmVyIiwibmJmIjoxNTA5MjAxMTYyLCJzdWIiOiJleGFtcGxlQGV4YW1wbGUuY29tIn0.TZx6uNc3mor72mjJWK2DiYccj9x8Ij-YZZLBf11ObSk
> 
< HTTP/1.1 200 OK
< Content-Length: 793
< Content-Type: application/json; charset=UTF-8
< Date: Sat, 28 Oct 2017 04:51:42 GMT
< X-Request-Id: 0ffe5a50-3c70-409e-8d72-2c6f10a18576
< 
* Connection #0 to host ru-api-dev.t.ct.ufrj.br left intact
[
    {
        "capacity": 1,
        "created_tickets": 1379,
        "date_created": "2017-10-28T02:01:48Z",
        "date_deleted": "0001-01-01T00:00:00Z",
        "date_end": "2017-10-29T00:59:00Z",
        "date_modified": "2017-10-28T02:01:51Z",
        "date_open": "2017-10-28T02:01:00Z",
        "date_start": "2017-10-28T02:01:00Z",
        "delay": 0,
        "description": "aaa\nfdf\nfds\nfdsg\n\nrwe\nwq\nr\nwqeqwe\n",
        "id_queues": 2,
        "ou": "CT",
        "qtd": 5000,
        "status": "OPEN",
        "type": "ALMO\u00c7O"
    },
    {
        "capacity": 1,
        "created_tickets": 1379,
        "date_created": "2017-10-28T02:01:51Z",
        "date_deleted": "0001-01-01T00:00:00Z",
        "date_end": "2017-10-29T00:59:00Z",
        "date_modified": "2017-10-28T02:01:53Z",
        "date_open": "2017-10-28T02:01:00Z",
        "date_start": "2017-10-28T02:01:00Z",
        "delay": 0,
        "description": "aaa\nfdf\nfds\nfdsg\n\nrwe\nwq\nr\nwqeqwe\n",
        "id_queues": 3,
        "ou": "CT",
        "qtd": 5000,
        "status": "OPEN",
        "type": "ALMO\u00c7O"
    }
]
```

###### Exemplo com curl de filas disponíveis com estatísticas

Executado em: `Sat Oct 28 02:53:07 BRST 2017`

```
$ curl -v -H "Content-Type: application/json" -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJwZXJtaXNzaW9ucyI6WyJxdWV1ZS5yZWFkIl0sImF1ZCI6ImVaR2dVeTJ5Y1NROkFQQTkxYkdhYXlxYWM0UEFzT3RPRmdKN2JvVUxqLUtQcEtBWVVXYmZuZE5aQ3JLUXAtWnI3bndpY3R1YmptczVDQ2taWDRwMEJUZlVxSU83MEJmYmlqUGVHUVJxUmROdVBnWHpWazZDSXhZQzl5Q0RVM1hSc1ZVZ01CUHh4MG9PbzRaWFpIQ0pvS19EIiwiZXhwIjoxNTA5NDYwMzYyLCJqdGkiOiIxN2MzZTk3MC0zZmFiLTRjMTUtYjc1ZS1jZjZlNTVlYjY3MjQiLCJpYXQiOjE1MDkyMDExNjIsImlzcyI6InRpY2tldHMtc2VydmVyIiwibmJmIjoxNTA5MjAxMTYyLCJzdWIiOiJleGFtcGxlQGV4YW1wbGUuY29tIn0.TZx6uNc3mor72mjJWK2DiYccj9x8Ij-YZZLBf11ObSk"  'http://ru-api-dev.t.ct.ufrj.br/queues?status=AVALIABLE&extra=STATISTICS'
* Connected to ru-api-dev.t.ct.ufrj.br (146.164.173.4) port 80 (#0)
> GET /queues?status=AVALIABLE&extra=STATISTICS HTTP/1.1
> Host: ru-api-dev.t.ct.ufrj.br
> User-Agent: curl/7.43.0
> Accept: */*
> Content-Type: application/json
> Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJwZXJtaXNzaW9ucyI6WyJxdWV1ZSJdLCJhdWQiOiJlWkdnVXkyeWNTUTpBUEE5MWJHYWF5cWFjNFBBc090T0ZnSjdib1VMai1LUHBLQVlVV2JmbmROWkNyS1FwLVpyN253aWN0dWJqbXM1Q0NrWlg0cDBCVGZVcUlPNzBCZmJpalBlR1FScVJkTnVQZ1h6Vms2Q0l4WUM5eUNEVTNYUnNWVWdNQlB4eDBvT280WlhaSENKb0tfRCIsImV4cCI6MTUwOTM3Mzk1MCwianRpIjoiYzY0M2Q5YzktNDFlNy00NzkxLWE3MzktNjM1ZDcxOTUxOTQ2IiwiaWF0IjoxNTA5MTE0NzUwLCJpc3MiOiJ0aWNrZXRzLXNlcnZlciIsIm5iZiI6MTUwOTExNDc1MCwic3ViIjoibWRqQGN0LnVmcmouYnIifQ.JNrj5_MTxrb8NXUWbvRKGkCMA1zu5YKXZHH-luQpfFc
> 
< HTTP/1.1 200 OK
< Content-Type: application/json; charset=UTF-8
< Date: Sat, 28 Oct 2017 03:37:32 GMT
< X-Request-Id: 01249746-0360-4b6a-a5dd-839a704e80e6
< Transfer-Encoding: chunked
< 
* Connection #0 to host ru-api-dev.t.ct.ufrj.br left intact
[
    {
        "capacity": 1,
        "created_tickets": 1379,
        "date_created": "2017-10-28T02:01:48Z",
        "date_deleted": "0001-01-01T00:00:00Z",
        "date_end": "2017-10-29T00:59:00Z",
        "date_modified": "2017-10-28T02:01:51Z",
        "date_open": "2017-10-28T02:01:00Z",
        "date_start": "2017-10-28T02:01:00Z",
        "delay": 0,
        "description": "aaa\nfdf\nfds\nfdsg\n\nrwe\nwq\nr\nwqeqwe\n",
        "id_queues": 2,
        "ou": "CT",
        "qtd": 5000,
        "statistics": [
            {
                "free_tickets": "60",
                "time_window": "00:00"
            },
            {
                "free_tickets": "22",
                "time_window": "03:00"
            },
            {
                "free_tickets": "60",
                "time_window": "04:00"
            },
            {
                "free_tickets": "60",
                "time_window": "05:00"
            },
            {
                "free_tickets": "60",
                "time_window": "06:00"
            },
            {
                "free_tickets": "60",
                "time_window": "07:00"
            },
            {
                "free_tickets": "60",
                "time_window": "08:00"
            },
            {
                "free_tickets": "60",
                "time_window": "09:00"
            },
            {
                "free_tickets": "60",
                "time_window": "10:00"
            },
            {
                "free_tickets": "60",
                "time_window": "11:00"
            },
            {
                "free_tickets": "60",
                "time_window": "12:00"
            },
            {
                "free_tickets": "60",
                "time_window": "13:00"
            },
            {
                "free_tickets": "60",
                "time_window": "14:00"
            },
            {
                "free_tickets": "60",
                "time_window": "15:00"
            },
            {
                "free_tickets": "60",
                "time_window": "16:00"
            },
            {
                "free_tickets": "60",
                "time_window": "17:00"
            },
            {
                "free_tickets": "60",
                "time_window": "18:00"
            },
            {
                "free_tickets": "60",
                "time_window": "19:00"
            },
            {
                "free_tickets": "60",
                "time_window": "20:00"
            },
            {
                "free_tickets": "60",
                "time_window": "21:00"
            },
            {
                "free_tickets": "60",
                "time_window": "22:00"
            },
            {
                "free_tickets": "60",
                "time_window": "23:00"
            }
        ],
        "status": "OPEN",
        "type": "ALMO\u00c7O"
    },
    {
        "capacity": 1,
        "created_tickets": 1379,
        "date_created": "2017-10-28T02:01:51Z",
        "date_deleted": "0001-01-01T00:00:00Z",
        "date_end": "2017-10-29T00:59:00Z",
        "date_modified": "2017-10-28T02:01:53Z",
        "date_open": "2017-10-28T02:01:00Z",
        "date_start": "2017-10-28T02:01:00Z",
        "delay": 0,
        "description": "aaa\nfdf\nfds\nfdsg\n\nrwe\nwq\nr\nwqeqwe\n",
        "id_queues": 3,
        "ou": "CT",
        "qtd": 5000,
        "statistics": [
            {
                "free_tickets": "60",
                "time_window": "00:00"
            },
            {
                "free_tickets": "22",
                "time_window": "03:00"
            },
            {
                "free_tickets": "60",
                "time_window": "04:00"
            },
            {
                "free_tickets": "60",
                "time_window": "05:00"
            },
            {
                "free_tickets": "60",
                "time_window": "06:00"
            },
            {
                "free_tickets": "60",
                "time_window": "07:00"
            },
            {
                "free_tickets": "60",
                "time_window": "08:00"
            },
            {
                "free_tickets": "60",
                "time_window": "09:00"
            },
            {
                "free_tickets": "60",
                "time_window": "10:00"
            },
            {
                "free_tickets": "60",
                "time_window": "11:00"
            },
            {
                "free_tickets": "60",
                "time_window": "12:00"
            },
            {
                "free_tickets": "60",
                "time_window": "13:00"
            },
            {
                "free_tickets": "60",
                "time_window": "14:00"
            },
            {
                "free_tickets": "60",
                "time_window": "15:00"
            },
            {
                "free_tickets": "60",
                "time_window": "16:00"
            },
            {
                "free_tickets": "60",
                "time_window": "17:00"
            },
            {
                "free_tickets": "60",
                "time_window": "18:00"
            },
            {
                "free_tickets": "60",
                "time_window": "19:00"
            },
            {
                "free_tickets": "60",
                "time_window": "20:00"
            },
            {
                "free_tickets": "60",
                "time_window": "21:00"
            },
            {
                "free_tickets": "60",
                "time_window": "22:00"
            },
            {
                "free_tickets": "60",
                "time_window": "23:00"
            }
        ],
        "status": "OPEN",
        "type": "ALMO\u00c7O"
    }
]
```




