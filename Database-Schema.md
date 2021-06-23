# Database Schema

## users

 Column Name  |   Data Type   |    Details 
------------- | ------------- | -------------
id            | int           | not null, primary key
full_name     | varchar       | not null
user_name     | varchar       | not null, unique
email         | varchar       | not null, unique
password      | varchar       | not null

* UNIQUE index on [`user_name`, `email`]

## posts

 Column Name  |   Data Type   |    Details 
------------- | ------------- | -------------
id            | int           | not null, primary key
description   | text          | not null
image         | varchar       | 
postLikes     | int           | 
tagsId        | varchar       | not null
commentsId    | int           | 
userId        | int           | not null

* `tagsId` references Tags Table
* `commentsId` references Comments Table
* `userId` references User Table

## comments 

 Column Name  |   Data Type   |    Details 
------------- | ------------- | -------------
id            | int           | not null, primary key
description   | varchar       | not null
userId        | int           | not null
commentLikes  | int           | not null

* `userId` references User Table

## tags

 Column Name  |   Data Type   |    Details 
------------- | ------------- | -------------
id            | int           | not null, primary key
name          | varchar       | not null 
postId        | int           | not null

* `postId` references Posts Table

## commentLikes

 Column Name  |   Data Type   |    Details 
------------- | ------------- | -------------
id            | int           | not null, primary key
userId        | int           | not null
commentId     | int           | not null


* `userId` references User Table
* `commentId` references Comments Table

## postLikes

 Column Name  |   Data Type   |    Details 
------------- | ------------- | -------------
id            | int           | not null, primary key
userId        | int           | not null
commentId     | int           | not null

* `userId` references User Table
* `commentId` references Comments Table