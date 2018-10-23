# Sample State

```js
{
  entities: {
    projects: {
      1: {
        id: 1,
        name: "Building new WebApp",
        privacy: "public",
        teamId: 1,
      },
      2: {
        id: 2,
        name: "Building Second WebApp",
        privacy: "public",
        teamId: 2,
      },
    tasks: {
      1: {
        id: 1,
        projectId: 1,
        nextId: 2,
        section: true,
        description: "Creating Wiki"
      },
      2: {
        id: 2,
        projectId: 1,
        userId: 1,
        prevId: 1,
        nextId: 3,
        section: false,
        deadline: "10/23/18"
        description: "MVP List"
      },
      3: {
        id: 3,
        projectId: 1,
        userId: 1,
        prevId: 2,
        section: false,
        description: "DB Schema"
      },
    teams: {
      1: {
        id: 1,
        name: "Product Team"
        leaderId: 1
      },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
  },
  session: { currentUserId: 1 }
}
```
