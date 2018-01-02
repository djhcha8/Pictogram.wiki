# Database Schema

## users

|column name|data type|details|
|-|-|-|
|id|integer|not null, primary key|
|name|string|not null|
|username|string|not null, indexed, unique|
|email|string|not null, indexed, unique|
|img_url|string|not null|
|bio|string|not null|
|password_digest|string|not null|
|session_token|string|not null, indexed, unique|
|follower_id|integer|not null|
|followed_user_id|integer|not null|
|created_at|datetime|not n ull|
|updated_at|datetime|not null|

## photos

|column name|data type|details|
|-|-|-|
|id|integer|not null, primary key|
|caption|string|not null|
|author_id|integer|not null, indexed, foreign key|
|liker_id|integer|foreign key|
|created_at|datetime|not null|
|updated_at|datetime|not null|

## comments

|column name|data type|details|
|-|-|-|
|id|integer|not null, primary key|
|body|text|not null|
|author_id|integer|not null, foreign key|
|liker_id|integer|not null, foreign key|
|photo_id|integer|not null|
|created_at|datetime|not null|
|updated_at|datetime|not null|