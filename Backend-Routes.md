### `Users`
- `CREATE /api/users` - create new user
### `Session`
- `POST /api/session` - sign in
- `DESTROY /api/session` - sign out
### `Movies`
- `GET /api/movies"` - return movies index
- `GET /api/movies/movie_id`- return specific movie given a movie_id
### `Shows`
- `GET /api/shows` - return shows index
- `GET /api/shows/show_id` - return specific show given show_id
### `Seasons`
- `GET /api/shows/show_id/seasons` - return all seasons of a given show
- `GET /api/shows/show_id/season_id` - return specific season of given show
### `Episodes`
- `GET /api/shows/show_id/season_id/episodes` - return all episodes of given season of given show
- `GET /api/shows/show_id/season_id/episode_id` - return specific episode from given season of given show
### `my_Stuff`
- 'GET /api/myStuff' - return users myStuff content
