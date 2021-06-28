# Database Schema

## users

 Column Name  |   Data Type   |    Details 
------------- | ------------- | -------------
id            | int           | not null, primary key
fullName      | varchar       | not null
userName     | varchar       | not null, unique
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
userId        | int           | not null

* `tagsId` references `tags` Table
* `commentsId` references `comments` Table
* `userId` references `users` Table

## comments 

 Column Name  |   Data Type   |    Details 
------------- | ------------- | -------------
id            | int           | not null, primary key
description   | varchar       | not null
userId        | int           | not null
commentLikes  | int           | not null
postId        | int           | not null

* `userId` references `users` Table

## tags

 Column Name  |   Data Type   |    Details 
------------- | ------------- | -------------
id            | int           | not null, primary key
name          | varchar       | not null 
userId        | int           | not null

* `postId` references `posts` Table

## manyTags

 Column Name  |   Data Type   |    Details 
------------- | ------------- | -------------
id            | int           | not null, primary key
userId        | varchar       | not null 
postId        | int           | not null

* `postId` references `posts` Table
* `userId` references `users` Table

## commentLikes

 Column Name  |   Data Type   |    Details 
------------- | ------------- | -------------
id            | int           | not null, primary key
userId        | int           | not null
commentId     | int           | not null


* `userId` references `users` Table
* `commentId` references `comments` Table

## postLikes

 Column Name  |   Data Type   |    Details 
------------- | ------------- | -------------
id            | int           | not null, primary key
userId        | int           | not null
commentId     | int           | not null

* `userId` references `users` Table
* `commentId` references `comments` Table