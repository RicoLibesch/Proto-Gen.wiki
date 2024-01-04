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

ToDo