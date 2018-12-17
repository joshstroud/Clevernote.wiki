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

•  ```POST /api/notes ``` - create a note

•  ```PATCH /api/notes/:noteId ``` - edit a note

•  ```DELETE /api/notes/:noteId ``` - remove a note

### notebooks
•  ```GET /api/notebooks ``` - return all notebooks

•  ```GET /api/notebooks/:notebookId/notes ``` - returns list of notes for specified notebook 

•  ```GET /api/notebooks/:notebookId/notes/:noteId ``` - returns a single note for specified notebook 

•  ```POST /api/notebooks ``` - create a notebook

•  ```PATCH /api/notebooks/:notebookId ``` - edit a notebook

•  ```DELETE /api/notebooks/:notebookId``` - remove a note

### tags
•  ```GET /api/tags ``` - return all tags

•  ```GET /api/tags/:tagId ``` - return list of notes for specified tag

•  ```POST /api/tags/ ``` - create a tag

•  ```DELETE /api/tags/:tagId ``` - remove a tag