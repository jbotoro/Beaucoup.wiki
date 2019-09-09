Welcome to the Anime wiki!
# Database Schema
## `users`
|column name|data type| details|
|-|-|-|
|`id`|integer|not null, primary key|
|`username`|string|not null, indexed, unique|
|`email`|string|not null, indexed, unique|
|`password_digest`|string|not null|
|`session_token`|string|not null, indexed, unique|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|
- index on `username, unique: true`
- index on `email, unique: true`
- index on `session_token, unique: true`


## `movies`
|column name|data type| details|
|-|-|-|
|`id`|integer|not null, primary key|
|`title`|string|not null, indexed, unique|
|`year`|integer|not null|
|`rating`|integer|not null|
|`description`|text|not null|
|`video_url`|string|not null|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|
- index on `title, unique: true`



## `shows`
|column name|data type| details|
|-|-|-|
|`id`|integer|not null, primary key|
|`title`|string|not null, indexed, unique|
|`year`|integer|not null|
|`rating`|integer|not null|
|`description`|text|not null|
|`video_url`|string|not null|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|
- index on `title, unique: true`


## `seasons`
|column name|data type| details|
|-|-|-|
|`id`|integer|not null, primary key|
|`season_number`|integer|not null|
|`show_id`|int|not null, foreign key, indexed, unique|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|
- index on `show_id`, foreign key, `unique: true`
- `show_id` references shows


## `episodes`
|column name|data type| details|
|-|-|-|
|`id`|integer|not null, primary key|
|`title`|string|not null|
|`episode_number`|int|not null|
|`description`|text|not null|
|`season_id`|int|not null, indexed|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|
- index on `season_id`
- `season_id` references seasons

## `categories`
|column name|data type| details|
|-|-|-|
|`id`|integer|not null, primary key|
|`name`|string|not null, indexed|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|
- index on `name` 

## `my_stuff`
|column name|data type| details|
|-|-|-|
|`id`|integer|not null, primary key|
|`user_id`|integer|not null, foreign key, indexed, unique|
|`shows_id`|integer|not null, foreign key, indexed, unique|
|`movies_id`|integer|not null, foreign key, indexed, unique|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|
- index on `user_id`, foreign key, `unique: true`
- index on `shows_id`, foreign key, `unique: true`
- index on `movies_id`, foreign key, `unique: true`
- `user_id` references users
- `show_id` references shows
- `movie_id` references movies





