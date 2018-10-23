## Frontend Routes
Our components are organized as follows:
+ `Root`
  + `App`
    + `NavBar`
    + (main component goes here)
    + `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

+ `/`
  + `Splash`
+ `/login`
  + `SessionForm`
+ `/signup`
  + `SessionForm`
+ `/home/:userId`
  + `ProjectIndex`
    + `ProjectIndexItem`
+ `/:projectId/list`
  + `TaskIndex`
    + `TaskIndexItem`
  + `ChirpIndex`
    + `ChirpIndexItem`
+ `/:projectId/:taskId`
  + `TaskShow`
