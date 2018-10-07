# Schema 


## Users
| Column Name  |  Data Type   |  Details  |
| ------------- |:-------------:| -----:|
| id           | integer   | not null, primary key|
| email       | string      |   not null, indexed unique |
| username   | string      |    not null, indexed unique |
 |password_digest| string      |   not null|
| session_token  | string      |    not null, indexed, unique|
 |profile pic      | string      |   default: default profile pic |
 |fname| string      |   null: false  |
 |lname| string     |   null: false |
 |hosting| boolean      |   default: false |
 |about| text      |   optional |
 |age| integer      |   null: false |
 |sex| string      |   M or F |




## hostings

| Column Name  |  Data Type   |  Details  |
| ------------- |:-------------:| -----:|
| id           | integer   | not null, primary key|
| host_id       | integer     |   not null, indexed |
| guest_id   | integer      |    optinal,default: null |
 |city_id| integer      |   not null|
| address  | string      |    not null|
 |img     | string      |   not null |
 |rating| integer      |   default: 0 |
 |ratingCounts| integer      |   default: 0 |
|description| string      |   not null |



## booking 

| Column Name  |  Data Type   |  Details  |
| ------------- |:-------------:| -----:|
| id           | integer   | not null, primary key|
| hostings_id       | integer     |   not null, indexed |
| guest_id   | integer      |   not null |
 |start_date| date      |   not null|
| end_date  | date      |    not null|
 |status     | string      |   default: PENDING|


## necessities 

| Column Name  |  Data Type   |  Details  |
| ------------- |:-------------:| -----:|
| id           | integer   | not null, primary key|
| hostings_id       | integer     |   not null, indexed |
 |wifi    | boolean      |   default: false|
 |shower    | boolean      |   default: false|
 |TV    | boolean      |   default: false|
 |Bathroom    | boolean      |   default: false|
 |Blanket    | boolean      |   default: false|
 |electricity    | boolean      |   default: false|
 |pet_allowed    | boolean      |   default: false|
 |laundry    | boolean      |   default: false|
|maxGuests    | integer      |   default: 1|
|electricity    | boolean      |   default: false|
|kitchen    | boolean      |   default: false|

## city

| Column Name  |  Data Type   |  Details  |
| ------------- |:-------------:| -----:|
| id           | integer   | not null, primary key|
| name       | string     |   not null, indexed |
 |picture    | string      |   not null|
 |zipcode    | integer      |   not null|
 |state    | string      |   notnull|









