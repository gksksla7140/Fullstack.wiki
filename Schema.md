# Schema 


## Users
| Column Name  |  Data Type   |  Details  |
| ------------- |:-------------:| -----:|
| id           | integer .  | not null, primary key|
| email       | string      |   not null, indexed unique |
| username   | string      |    not null, indexed unique |
 |password_digest| string      |   not null|
| session_token  | string      |    not null, indexed, unique|
 |profile pic      | string      |   default: default profile pic |
 |fname| string      |   null: false  |
 |lname| string     |   null: false |
 |hosting| boolean      |   default: false |


## hosts

| Column Name  |  Data Type   |  Details  |
| ------------- |:-------------:| -----:|
| id           | integer .  | not null, primary key|
| host_id       | integer     |   not null, indexed |
| guest_id   | integer      |    optinal,default: null |
 |city| string      |   not null|
| address  | string      |    not null|
 |img     | string      |   not null |