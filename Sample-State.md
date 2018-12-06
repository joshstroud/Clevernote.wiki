```js
  {
  entities: {
    notes: {
      1: {
        id: 1,
        title: "Steve Jobs Speaks at Stanford Commencement",
        body: "The only way to be truly satisfied is to do what you believe is great work. And the only way to do great work is to love what you do.",
        notebookId: 1,
        authorId: 1,
        taggingId: [1, 2]
      }, 
      2: {
        id: 1,
        title: "Lessons from Benjamin Franklin: An American Life",
        body: "To endeavor to speak truth in every instance; to give nobody expectations that are not likely to be answered, but aim at sincerity in every word and action.",
        notebookId: 2,
        authorId: 2,
        taggingId: [3, 4]
      }, 
    },
    notebooks: {
      1: {
        id: 1,
        title: "Silicon Valley Heros",
        ownerId: 1
      }, 
      2: {
        id: 2,
        title: "American Heros",
        ownerId: 2
      }
    },
    tags: {
      1: {
        id: 1,
        name: "modern-day",
        taggingId: [1]
      },
      2: {
        id: 1,
        name: "entrepreneur",
        taggingId: [2, 3]
      },
      3: {
        id: 3,
        name: "19th century",
        taggingId: [4]
      },
    },
    taggings: {
      1: {
        id: 1,
        tagId: 1,
        noteId: 1
      },
      2: {
        id: 2,
        tagId: 2,
        noteId: 1
      },
      3: {
        id: 3,
        tagId: 2,
        noteId: 2
      },
      4: {
        id: 4,
        tagId: 3,
        noteId: 2
      },
    }
  },
  ui: {
    loading: false,
    currentSelectedNoteId: 3,
    fullscreen: true
  },
  errors: {
    login: ["Incorrect username/password combination"],
    notebook: ["Notebook name cannot be blank"],
    note: ["Note title cannot be blank"]
  },
  session: { 
    currentUser {
      id: 25,
      username: joshstroud
    }
  }
}
```