Welcome to the Anime wiki!
# Database Schema
## `users`
|column name|data type| details|
|-|-|-|
|id|integer|not null, primary key|
|username|string|not null, indexed, unique|
|email|string|not null, indexed, unique|
|password_digest|string|not null|
|session_token|string|not null, indexed, unique|
|created_at|datetime|not null|
|updated_at|datetime|not null|
- index on username, unique: true
- index on email, unique: true
- index on session_token, unique: true


## `movies`
|column name|data type| details|
|-|-|-|
|id|integer|not null, primary key|
|title|string|not null, indexed|
|year|integer|not null|
|rating|integer|not null|
|description|text|not null|
|video_url|string|not null|
|created_at|datetime|not null|
|updated_at|datetime|not null|


## `shows`
|column name|data type| details|
|-|-|-|
|id|integer|not null, primary key|
|title|string|not null, indexed|
|year|integer|not null|
|rating|integer|not null|
|description|text|not null|
|video_url|string|not null|
|created_at|datetime|not null|
|updated_at|datetime|not null|


## `seasons`
|column name|data type| details|
|-|-|-|
|id|integer|not null, primary key|
|season_number|integer|not null, indexed|
|show_id|int|not null, foreign key, indexed, unique|
|created_at|datetime|not null|
|updated_at|datetime|not null|


## `episodes`
|column name|data type| details|
|-|-|-|
|id|integer|not null, primary key|
|title|string|not null|
|episode_number|int|not null|
|description|text|not null|
|season_id|int|not null|
|created_at|datetime|not null|
|updated_at|datetime|not null|
- not sure which to index if any??

## `categories`
|column name|data type| details|
|-|-|-|
|id|integer|not null, primary key|
|name|string|not null, indexed|
|created_at|datetime|not null|
|updated_at|datetime|not null|

## `my_stuff`
|column name|data type| details|
|-|-|-|
|id|integer|not null, primary key|
|user_id|integer|not null, foreign key, indexed, unique|
|video_id|integer|not null, foreign key, indexed, unique|
|created_at|datetime|not null|
|updated_at|datetime|not null|




