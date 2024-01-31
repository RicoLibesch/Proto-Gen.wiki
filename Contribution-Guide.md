# Prerequisites

Before you start contributing, ensure the following prerequisites are met:

1. **Docker and Docker Compose**: Install Docker and Docker Compose on your system. You can visit the official [Docker website](https://www.docker.com/) for instructions and downloads.
2. **Git**: Make sure Git is installed on your system to clone the project and push changes. You can visit the official [Git website](https://git-scm.com/) for instructions and downloads.

# Starting the Project

To start the project locally, follow these steps:

1. Clone the repository to your local system:

   ```bash
   git clone https://git.thm.de/jayt30/proto-gen.git
   ```
2. Navigate to the project directory:

   ```bash
   cd proto-gen
   ```
3. Rename the `.env.example` file to `.env`:

   ```bash
   mv .env.example .env
   ```

   Set appropriate values for all variables
4. Start the project using Docker Compose:

   ```bash
   docker compose up -d
   ```

   The `-d` flag starts the services in detached mode (the background).

   > :information_source: **Information:** For local development and testing, there are 5 test users set up, that can be extended if needed.

| Username | Password |
|----------|----------|
| test01 | test |
| test02 | test |
| test03 | test |
| test04 | test |
| test05 | test |

# Making Contributions

1. Switch to the `dev` branch and pull recent updates:

   ```bash
   git checkout dev
   git pull origin dev
   ```

   > :warning: **Important:** Before creating a new branch for your changes, make sure you are on the latest dev branch to incorporate recent updates.
2. Create a new branch for your changes. Choose either a fix or feature branch:
   - For bug fixes:

     ```bash
     git checkout -b fix/your-fix-description
     ```
   - For new features:

     ```bash
     git checkout -b feature/your-feature-description
     ```
3. Make your changes and stage them:

   ```bash
   git add file1 file2
   ```

   > :warning: **Important:** Replace `file1` and `file2` with the actual file names.
4. Commit your changes with a meaningful commit message:

   ```bash
   git commit -m "Description of your changes"
   ```
5. Push your changes to GitLab:

   ```bash
   git push origin feature/your-feature-description  # or fix/your-fix-description
   ```
6. Open a Merge Request on GitLab to propose your changes. Clearly describe what issues your changes address or what new features they introduce. You may look at the description of older Merge Requests for reference.

   > :warning: **Important:** Make sure to choose the `dev` branch as the target branch.

   > :information_source: **Information:** Merge Requests needs to be reviewed by at least one other team member and can be merged by a Maintainer or an Owner afterwards.

# Branches in this Project

Our project primarily utilizes two branches:

- **Main Branch (`main`):** The main branch represents the production state of our project. It contains the latest stable version of the code that is currently deployment.
- **Development Branch (`dev`):** The development branch is where active development takes place. Contributors should base their work on this branch and create feature or fix branches to propose changes.

When working on new features or bug fixes, please create a dedicated branch using the following naming conventions:

- For bug fixes:

  ```bash
  git checkout -b fix/your-fix-description
  ```
- For new features:

  ```bash
  git checkout -b feature/your-feature-description
  ```

  > :information_source: **Information:** feature and fix branches are not persistent and will be deleted upon successful merge into the `dev` branch. This ensures a clean and organized project history.

# CI Pipeline

## Stages

### Test

#### `test-app-node`

- **Description:** This job uses the `node:alpine` Docker image, switches to the backend directory and performs the installation of dependencies and the execution of tests for the Node.js application.

#### `doc-app-node`

- **Description:** Similar to `test-app-node`, but with the aim of generating the documentation by calling `npm run doc` in the backend directory.

#### `lint-app-node`

- **Description:** A temporarily commented out line intended for linting the Node.js application. The implementation is currently disabled.

#### `test-app-next`

- **Description:** This job also uses the `node:alpine` Docker image and runs tests for the Next.js application.

#### `doc-app-next`

- **Description:** Generates the documentation for the Next.js application, similar to `doc-app-node`.

#### `lint-app-next`

- **Description:** Performs the linting for the Next.js application.

### Build

#### `build-image-backend`

- **Description:** This job uses the `gcr.io/kaniko-project/executor:v1.14.0-debug` Docker image to build the backend image. It requires the prior execution of the test and documentation jobs.

#### `build-backend`

- **Description:** This job compiles the TypeScript files using `tsc` and uploads the `dist` directory as artifacts for the deployment.

#### `build-image-db`

- **Description:** Similar to `build-image-backend`, but for the database image.

#### `build-image-frontend`

- **Description:** Similar to `build-image-backend`, but for the frontend image. Requires prior execution of test and documentation jobs for the frontend.

### Deploy

#### `deploy-stack-dev`

- **Description:** This job is responsible for deployment in the development environment. It requires the prior execution of the build jobs for backend, database and frontend. The job executes SSH commands to update and restart the application on a development server.

### Important notes

Before contributing to the CI/CD pipeline, please read the guideline above for more information.