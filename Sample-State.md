```js
{
  entities: {
    workspaces: {
      1: {
        id: 1
        name: "incredibles",
        description: "make indestructalbe red suit that will make Louboutin jealous",
        users: [1, 2, 3, 4, 5],
        projects: [1, 2, 3],
      },
      2: {
        id: 2,
        name: "frozone",
        description: "white",
        users: [1, 6],
        projects: [4, 5, 6],
      },
    },
    projects: {
      1: {
        id: 1,
        title: "Mr.Incredible",
        description: "He ripped my suit!!!",
        public_project: true,
        workspace_id: 1,
        author_id: 1,
      },
      2: {
        id: 2,
        title: "Ms.Incredible",
        description: "She didn't ask, but I can't stop",
        public_project: false,
        workspace_id: 1,
        author_id: 1,
      },
      3: {
        id: 3,
        title: "Frozone",
        description: "Future prospects",
        public_project: false,
        workspace_id: 2,
        author_id: 1,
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
      1: {
        id: 1,
        name: "Find the material",
        description: "Must be red",
        completed: false,
        start_date: 
        end_date: 
        due_date: 
        assignee_id: 1,
        author_id: 1,
        section_id: 1,
        prev_task_id: 1,
        next_task_id: 1,
        workspace_id: 1,
      },
    },
    users: {
      1: {
        id: 1,
        email: "edna@edna.com",
        last_name: "Mode",
        first_name: "Edna",
        pronouns: "Edna",
        role: "Owner",
        team: "Edna",
      },
      2: {
        id: 2,
        email: "mister@incredible.com",
        last_name: "Incredible",
        first_name: "Mister",
        pronouns: "He",
        role: "Super Hero",
        team: "Incredibles",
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