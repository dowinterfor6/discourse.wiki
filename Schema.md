# Database Schema  
## Users  
|Column|Type|Details|
|---|:-:|---|
|id|integer|not null, primary key|
|username|string|not null, indexed, unique|
|email|string|not null, unique|
|password_digest|string|not null|
|session_token|string|not null, indexed, unique|
|profile_picture_url|string||
|created_at|datetime|not null|
|updated_at|datetime|not null|  

* index on `username, unique: true`  
* index on `session_token, unique: true`  
* `profile_picture_url` defaults to icon with random color

## Servers  
|Column|Type|Details|
|---|:-:|---|
|id|integer|not null, primary key|
|name|string|not null, indexed|
|owner_id|integer|not null, foreign key|
|description|string||
|icon_url|string||
|created_at|datetime|not null|
|updated_at|datetime|not null|  

* `owner_id` refers to `users`  
* index on `server_name`  
* `icon_url` defaults to first letter of `name`

## Channels
|Column|Type|Details|
|---|:-:|---|
|id|integer|not null, primary key|
|name|string|not null|
|description|string||
|server_id|integer|not null, foreign key|
|created_at|datetime|not null|
|updated_at|datetime|not null|  

* `server_id` refers to `servers`

## Private Messages
|Column|Type|Details|
|---|:-:|---|
|id|integer|not null, primary key|
|message|string|not null|
|sender_id|integer|not null|
|created_at|datetime|not null|
|updated_at|datetime|not null|  
 
* `sender_id` refers to `users`
* `message` must exist for a private message

## User-Channel Join Table
|Column|Type|Details|
|---|:-:|---|
|id|integer|not null, primary key|
|user_id|integer|not null, indexed|
|channel_id|integer|not null, indexed|
|message|string|not null|
|created_at|datetime|not null|
|updated_at|datetime|not null|  

* `user_id` refers to `users`  
* `channel_id` refers to `channels`  
* index on `user_id`  
* index on `channel_id`  
* user cannot be in a channel without a `message` (they can be in a server without a `message`)

## User-Server Join Table
|Column|Type|Details|
|---|:-:|---|
|id|integer|not null, primary key|
|user_id|integer|not null, indexed|
|server_id|integer|not null, indexed|
|nickname|string||
|created_at|datetime|not null|
|updated_at|datetime|not null|  

* `user_id` refers to `users`  
* `server_id` refers to `servers`  
* index on `user_id`    
* index on `server_id`  
* `nickname` defaults to `username`  

## User-Message Join Table
|Column|Type|Details|
|---|:-:|---|
|id|integer|not null, primary key|
|user_id|integer|not null, indexed|
|private_message_id|integer|not null, indexed|
|created_at|datetime|not null|
|updated_at|datetime|not null|  

* `user_id` refers to `users`  
* `private_message_id` refers to `private messages`  
* index on `user_id`  
* index on `private_message_id`  
* many `users` can be in a `private message`
