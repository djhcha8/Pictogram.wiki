# Database Schema

users

|column name|data type|details|
|-----------|---------|-------|
|id         | integer | not null, primary key |
|username|
|email|
|img_url|
|password_digest|
|session_token|
|follower_id|
|followed_user_id|
|created_at|
|updated_at|


photos

|column name|data type|details|
|-----------|---------|-------|
|id|
|body|
|author_id|
|liker_id|
|created_at|
|updated_at|


comments

|column name|data type|details|
|-----------|---------|-------|
|id|
|user_id|
|photo_id|
|liker_id|
|created_at|
|updated_at|