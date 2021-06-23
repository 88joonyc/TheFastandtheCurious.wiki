# Database Schema

## Users

 Column Name  |   Data Type   |    Details 
------------- | ------------- | -------------
id            | int           | not null, primary key
full_name     | varchar       | not null
user_name     | varchar       | not null, unique
email         | varchar       | not null, unique
password      | varchar       | not null


## Posts

 Column Name  |   Data Type   |    Details 
------------- | ------------- | -------------
id            | int           | not null, primary key
description   | text          | not null
image         | varchar       | 
postLikes     | int           | 
tagsId        | tagsId        | not null
commentsId    | commentId     | 
userId        | userId        | not null

## Comments 

 Column Name  |   Data Type   |    Details 
------------- | ------------- | -------------
id            | int           | not null, primary key
description   | varchar       | not null
userId        | int           | not null
commentLikes  | int           | not null


## Tags

 Column Name  |   Data Type   |    Details 
------------- | ------------- | -------------
id            | int           | not null, primary key
name          | varchar       | not null 
postId        | int           | not null

## Likes

 Column Name  |   Data Type   |    Details 
------------- | ------------- | -------------
Content Cell  | Content Cell  | Content Cell
Content Cell  | Content Cell  | Content Cell
Content Cell  | Content Cell  | Content Cell
Content Cell  | Content Cell  | Content Cell
Content Cell  | Content Cell  | Content Cell
Content Cell  | Content Cell  | Content Cell
