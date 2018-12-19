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

•  ```GET /api/notebooks/:notebookId/ ``` - returns list of notes for specified notebook 

•  ```POST /api/notebooks ``` - create a notebook

•  ```PATCH /api/notebooks/:notebookId ``` - edit a notebook

•  ```DELETE /api/notebooks/:notebookId``` - remove a notebook

### tags
•  ```GET /api/tags ``` - return all tags

•  ```GET /api/tags/:tagId ``` - return list of notes for specified tag

•  ```POST /api/tags/ ``` - create a tag

•  ```DELETE /api/tags/:tagId ``` - remove a tag

### taggings
•  ```GET /api/taggings ``` - return all taggings

•  ```POST /api/taggings/ ``` - create a tagging

•  ```DELETE /api/taggings/:taggingId ``` - remove a tagging