  + `Root`
    - `App`
      - `Header/Navbar`
      - `Main content`
      - `Footer`  


### Main Content
- `/`
  - Splash
- `/welcome`
  - welcome page if not logged in
  - NavBar component that has login/ signup that opens Modal for SignUp or Login Component
- `/videos` 
  - VideoIndex Component
- `/users/:user_id` 
  - myStuff
  - UserProfile component
- `/videos/shows/:show_id` 
  - ShowsShow Component - shows description, year, etc for given show
- `/videos/movies/:movie_id` 
  - MoviesShow Component - shows description, year, etc for given movie
- `/videos/shows/:episode_id` 
  - Episodes Show Component - shows description, year, etc for given episode
- `/videos/watch/:video_url` 
  - MediaPlayer Component - plays a given show or movie for user
- `/search/categories` 
  - SearchCategories Component - find movies/shows by searching categories
- `/search` 
  - Search Component - find movies/shows by searching title

