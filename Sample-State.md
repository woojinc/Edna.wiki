```js
{
  entities: {
    workspaces: {
      1: {
        name: "incredibles",
        description: "make indestructalbe red suit that will make Louboutin jealous",
        users: [1, 2],
        projects: [1, 2, 3],
      },
      2: {
        id: 2,
        name: "frozone",
        description: "white",
      },
    },
    projects: {
      1: {
        id: 1,
      },
      2: {
        id: 2,
      },
    },
    sections: {
      1: {
        id: 1,
        project_id: 1,
        prev_id: null,
        next_id: 2,
      },
      2: {
        id: 2,
        project_id: 2,
        prev_id: 3,
        next_id: null,
      },
      3: {
        id: 3,
        project_id: 3,
        prev_id: 1,
        next_id: 2,
      },
    },
    tasks: {
    },
    users: {
      1: {
        id:
        username:
        id:
      },
    },
  },
  ui: {
  },
  errors: {
    signupForm: []
    login: [],
    projectForm: [],
    taskFrom: [],
  },
  session: {
    currentUserId: 15
  }
}
```