# Guide: Local Development Setup Using Docker

This guide outlines the steps to set up a local development environment using Docker, aiming to streamline the process of installing all necessary tools.

## Quick Setup

1. **Install Docker and VSCode**:  
   Ensure Docker is installed on your system. Install Visual Studio Code (VSCode) along with the [Dev Container Extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers).

2. **Use a Bootstrapper Script**:  
   The easiest way to set up your environment is by running the bootstrapper script directly in your shell.

   - For Linux:
   ```bash
    curl -o bootstrap.sh https://raw.githubusercontent.com/e-Learning-by-SSE/infrastructure-devenv/main/bootstrap/bootstrap.sh 

    bash bootstrap.sh --repo 'https://github.com/e-learning-by-sse/nm-self-learning' --project selflearn-devenv
   ```
    Afterwards you can omit the `--repo` parameter to start the environment.

   - For Windows:
   ```powershell
   Invoke-WebRequest -Uri "https://raw.githubusercontent.com/e-Learning-by-SSE/infrastructure-devenv/main/bootstrap/bootstrap.ps1" -OutFile "bootstrap.ps1"

   .\bootstrap.ps1 -repo 'https://github.com/e-learning-by-sse/nm-self-learning' -project selflearn-devenv
   ```

   When you want to relaunch the container, you can ommit the first command for downloading the script. If you want to start with a freshly cloned repository each time, appen the command with `--delete` argument. 
3. **Launch VSCode**:  
   Open the command palette in VSCode (press `F1`). Select `Dev Containers: Attach to running container` and choose the container with "app" in its name.

4. **Install Recommended Extensions**:  
   A popup will appear at the bottom right asking, "Do you want to install the recommended extensions?" Confirm with "Install."

5. **Configure Environment Variables**:  
   Copy `.env.example` to `.env` and change the `DATABASE_URL` from `localhost` to `dev-db`. 
**In case you encounter any errors, please refer to the [Environment Configuration](Development-Environment#environment-configuration) section for more details. Please note that additional environment variables may need to be configured.**

6. **Configure npm**:  
   Copy `.npmrc.example` to `.npmrc` and add your personal GitHub token to the environment or set it directly in the file.

7. **Development with npm**:
   - Run `npm install` to install dependencies.
   - Run `npm run prisma:seed` to prepare the database (errors may occur if the database is not up or if you skipped step 5).
   - Run `npm run dev` to start a web server on `localhost:4200` and Prisma Studio, a database viewer, on `localhost:5555`.

8. **Ensure Line Endings are Set to "LF"**:
   ![Line Endings](https://github.com/e-Learning-by-SSE/nm-self-learning/assets/113825305/9e5d4b7b-0e74-4edf-9a95-3d375bfca8e9)

## Note

For a more complete explanation of what happens at each stage or how to work with the provided infrastructure, please refer to the [Development Environment Wiki](https://github.com/e-Learning-by-SSE/nm-self-learning/wiki/Development-Environment).

If you encounter errors, in the linked guide is a **troubleshooting section**. 