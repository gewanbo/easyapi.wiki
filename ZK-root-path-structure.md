    easyapi --|-- servers
              |   |-- server1
              |   |   |-- 8801
              |   |   |-- 8802
              |   |   |-- 8803
              |   |
              |   |-- server2
              |       |-- 8801
              |       |-- 8802
              |       |-- 8803
              |   
              |-- clients
              |   |-- web1
              |   |   |-- server1
              |   |   |   |-- hits
              |   |   |   |-- hits
              |   |   |-- server2
              |   |       |-- hits
              |   |       |-- hits
              |   |
              |   |-- web2
              |   |   |-- server1
              |   |       |-- hits
              |   |       |-- miss
              |   |
              |   |-- app1
              |       |-- server1
              |           |-- hits
              |           |-- miss
              |
              |-- cache_leader
              |   |-- server1-0001
              |   |-- server2-0002
              |
              |-- settings
              |   |-- servers
              |   |-- clients
              |
