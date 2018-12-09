# Backend Routes

## HTML
•  ```GET / StaticPagesController#root```
## API Endpoints

### users
•  ```POST /api/users ``` - sign up


### session
•  ```POST /api/session ``` - log in

•  ```POST /api/session ``` - log out

### notes
•  ```GET /api/notes ``` - return short 
data of all notes

•  ```GET /api/notes/:noteId ``` - returns specified note with rich text body

•  ```POST /api/notes ``` - creates a note

•  ```PATCH /api/notes/:noteId ``` - edit a note

•  ```DELETE /api/:noteId ``` - remove a note


### taggings

### tags