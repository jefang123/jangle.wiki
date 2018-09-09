
Welcome to the discord-clone wiki!

## Users
| column name | data type | details |
| :--- | :---: | :--- |
| id | int | p-key | 
| username | string | not null |
| email | string | not null, unique |
| password-digest | string | not null | 
| session-token | string | not null | 
| server_id | int | not null |
| image_url | string | |
* Index on email

## Servers 
| column name | data type | details |
| :--- | :---: | :--- |
| id | int | p-key | 
| servername | string | not-null |
| creator_id | int | not-null |

## Server/User joins table 
| column name | data type | details |
| :--- | :---: | :--- |
| id | int | p-key | 
| server_id | int | f-key, not null |
| user_id | int | f-key, not null |
* How many users per server?

## Channel
| column name | data type | details |
| :--- | :---: | :--- |
| id | int | p-key | 
| channelname| string | not null |
| server_id| int | f-key, not null |

Private Messaging will take place on 'HOME' server
Channels will be name of PM'ed user

## Message
| column name | data type | details |
| :--- | :---: | :--- |
| id | int | p-key | 
| body | text | not null | 
| channel_id | int | not null | 
| user_id | int | not null |



### bonus?
## Categories 

| column name | data type | details |
| :--- | :---: | :--- |
| id | int | p-key | 
| category name | string | not null | 
| server_id | int | f-key, not null |
* channel will belong to certain category, which belongs to a server