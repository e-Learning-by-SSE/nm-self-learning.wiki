This guide describes a local development setup using Docker, aiming to simplify the setup of all necessary tools with Docker. The following tools are required:
- [Visual Studio Code](https://code.visualstudio.com/) with this [plugin](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers) (which will also be automatically offered at a later step).
- [Docker Desktop](https://www.docker.com/products/docker-desktop/)

## Setup
### A. Docker Desktop
1. Start Docker Desktop.
2. Go to the tab `Dev Environment > Create new`.
3. Enter the following information:
   - Choose a name.
   - Use this GIT Repo: https://github.com/e-Learning-by-SSE/nm-self-learning.git
   - Select Visual Studio Code as the IDE.
4. After successful installation, two containers will appear. Select "Open in VSCode" for the "app" container.

> Note:
> - The Docker image in .docker/Dockerfile is used. If dependencies are needed, they can be added there.
> - Docker Desktop uses volumes for the code, so it remains intact even if the container is stopped.
> - A Postgres database is set up automatically.

### B. VSCode
1. A popup appears (bottom right): "Do you want to install the recommended extensions", confirm with "Install". 
2. Copy `.env.example` to `.env`.
   - 2.1 Change the `DATABASE_URL` from `localhost` to `dev-db`.
3. Copy `.npmrc.example` to `.npmrc` and add your personal github token to environment or set it directly in the file
4. Development with npm
   - 3.1 Run `npm install` to install dependencies.
   - 3.2 Run `npm run prisma:seed` to prepare the database (errors may occur if the DB is not up or if you skipped step 2).
   - 3.3 Run `npm run dev` to start a webserver on localhost:4200 and Prisma Studio, a database viewer, on localhost:5555.

Please ensure that line endings are set to "LF":
![Image](https://github.com/e-Learning-by-SSE/nm-self-learning/assets/113825305/9e5d4b7b-0e74-4edf-9a95-3d375bfca8e9)

> Note:
> This guide briefly explains the most convenient method. For a more complete explanation of what happens at each stage or how to work with the provided infrastructure, please refer to https://github.com/e-Learning-by-SSE/nm-self-learning/wiki/Development-Environment