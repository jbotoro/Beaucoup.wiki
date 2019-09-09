### `Users`
- `CREATE /api/users` - create new user
### `Session`
- `POST /api/session` - sign in
- `DESTROY /api/session` - sign out
### `Movies`
- `GET /api/movies"` - return movies index
- `GET /api/movies/movieId`- return specific movie given a movieId
### `Shows`
- `GET /api/shows` - return shows index
- `GET /api/shows/showId` - return specific show given showId
### `Seasons`
- `GET /api/shows/showId/seasons` - return all seasons of a given show
- `GET /api/shows/showId/seasonId` - return specific season of given show
### `Episodes`
- `GET /api/shows/showId/seasonId/episodes` - return all episodes of given season of given show
- `GET /api/shows/showId/seasonId/episodeId` - return specific episode from given season of given show
