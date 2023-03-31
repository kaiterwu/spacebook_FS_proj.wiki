# SpaceBook Schema

## `users`

| **column name**   | **data type** | **details**               |
|-------------------|---------------|---------------------------|
| `id`              | bigInt        | not null, primary key     |
| `email`           | string        | not null, indexed, unique |
| `first_name`      | string        | not null                  |
| `last_name`       | string        | not null                  |
| `birthday`        | date          | not null                  |
| `gender`          | string        | not null                  |
| `about_me`        | text          |                           |
| `password_digest` | string        | not null                  |
| `session_token`   | string        | not null,indexed,unique   |
| `created_at`      | datetime      | not null                  |
| `updated_at`      | datetime      | not null                  |

+ index on `email,unique:true`
+ index on `session_token,unique:true`
+ `has_many posts`
+ `has_many comments`
+ `has_many friends `
+ `has_many likes `

## posts

| **column name** | **data type** | **details**          |
|-----------------|---------------|----------------------|
| `id`            | bigInt        | not null,primary key |
| `user_id`       | bigInt        | not null,indexed     |
| `body`          | text          | not null             |
| `created_at`    | datetime      | not null             |
| `updated_at`    | datetime      | not null             |

+ `user_id` is a foreign key
+ indexed at `user_id`
+ `belongs_to user`
+ `has_many likes as: :likeable`
+ `has_many comments`

## friends

| **column name** | **data type** | **details**          |
|-----------------|---------------|----------------------|
| `id`            | bigInt        | not null,primary key |
| `user_id`       | bigInt        | not null,indexed     |
| `friend_id`     | integer       | not null,indexed     |
| `created_at`    | datetime      | not null             |
| `updated_at`    | datetime      | not null             |

+ `user_id` is a foreign key 
+ `friend_id` is a foreign key 
+ indexed at `user_id`
+ indexed at `friend_id`
+ indexed on `[user_id,friend_id], unique: true`
+ `belongs_to user`

## likes 

| **column name** | **data type** | **details**            |
|-----------------|---------------|------------------------|
| `id`            | bigInt        | not null,primary key   |
| `user_id`       | bigInt        | not null,unique,indexed|
| `likeable_id`   | bigInt        | not null,indexed       |
| `created_at`    | datetime      | not null               |
| `updated_at`    | datetime      | not null               |

+ `user_id` is a foreign key
+ `post_id` is a foreign key
+  indexed at `user_id`
+ indexed at `post_id`
+ `belongs_to user`
+ `belongs_to likeable(comment and/or post), polymorphic:true` 

## comments 

| **column name** | **data type** | **details**          |
|-----------------|---------------|----------------------|
| `id`            | bigInt        | not null,primary key |
| `user_id`       | bigInt        | not null,indexed     |
| `post_id`       | bigInt        | not null,indexed     |
| `body`          | text          | not null             |
| `created_at`    | datetime      | not null             |
| `updated_at`    | datetime      | not null             |

+ `user_id` is a foreign key
+ `post_id` is a foreign key 
+ `has many likes as: :likeable`
+ indexed at `user_id`
+ indexed at `post_id`
+ `belongs_to user` 
+ `belongs_to post` 

