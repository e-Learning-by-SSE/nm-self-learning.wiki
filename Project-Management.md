We use this [Project Board](https://github.com/orgs/e-Learning-by-SSE/projects/1) to manage our conceptual and development activities, which should be used as follows.

# Columns
## Backlog
The Backlog contains already identified requirements. These requirements are rather unprecise and typically not assigned to a developer. Further information must usually be obtained and concepts must be elaborated, before these issues can be realized.

## Ready
These issues are assigned to a member who is responsible for its realization, where nevertheless multiple developers may work on its realization. Further, these issues should provide are more detailed description. However, do not hesitate to ask if there are still some details unclear.

## In Progress
The assigned developer started the development of the issue, but is not finished yet.

## Done
The issue was fully realized. This includes:
- Non-trivial parts are documented ([JSDoc](https://jsdoc.app/)). This includes complex algorithms, but also external interfaces, like REST endpoints.
- Non-UI components are tested with a test framework, like [Jest](https://jestjs.io/docs/expect). When creating a new project, make sure that a test overview and coverage data is provided by Jenkins.
- Jenkins builds the branch without any errors (green/stable)
- If build on a separate branch, provide a merge request without any merge conflicts