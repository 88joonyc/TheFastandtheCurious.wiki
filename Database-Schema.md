# Database Schema

## Users

 Column Name  |   Data Type   |    Details 
------------- | ------------- | -------------
id            | int           | not null, primary key
full_name     | varchar       | not null
user_name     | varchar       | not null, unique
email         | varchar       | not null, unique
password      | varchar       | not null

* index/ref?

## Posts

 Column Name  |   Data Type   |    Details 
------------- | ------------- | -------------
id            | int           | not null, primary key
description   | text          | not null
image         | varchar       | 
postLikes     | int           | 
tagsId        | varchar       | not null
commentsId    | int           | 
userId        | int           | not null

* index/ref?

## Comments 

 Column Name  |   Data Type   |    Details 
------------- | ------------- | -------------
id            | int           | not null, primary key
description   | varchar       | not null
userId        | int           | not null
commentLikes  | int           | not null

* index/ref?

## Tags

 Column Name  |   Data Type   |    Details 
------------- | ------------- | -------------
id            | int           | not null, primary key
name          | varchar       | not null 
postId        | int           | not null

* index/ref?

## Likes

 Column Name  |   Data Type   |    Details 
------------- | ------------- | -------------
Content Cell  | Content Cell  | Content Cell
Content Cell  | Content Cell  | Content Cell
Content Cell  | Content Cell  | Content Cell
Content Cell  | Content Cell  | Content Cell
Content Cell  | Content Cell  | Content Cell
Content Cell  | Content Cell  | Content Cell

* index/ref?
