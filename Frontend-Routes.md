# Frontend Routes

The components are organized as follows:


    • Root

    • App

      • SideNav  

      • Main


The following routes, defined in Main, will render components:


    • /

    • /login

      • SessionForm

    • /signup

      • SessionForm

    • /notes

      • NoteIndex

      • NoteShow

    • /notes/new

      • NoteShow  

    • /notes/:noteId

      • NoteIndex

      • NoteShow

    • /notebooks/

      • NotebooksIndex

    • /notebooks/:notebookId

      • NoteIndex

      • NoteShow

    • /notebooks/new

      • NotebooksIndex

      • NotebookNewModal

    • /tags

      • TagIndex

    • /tags/:tagId

      • NoteIndex

      • NoteShow
