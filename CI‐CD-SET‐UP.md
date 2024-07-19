**CI/CD Setup**
  * Choose a CI/CD Tool**
  * GitHub Actions CI
  * Implemented a GitHub Actions CI pipeline to automate the build, test, and deployment processes.
  * The pipeline runs all unit and integration tests before allowing code to be merged.

**Pipeline Setup**
  * Automate build, test, and deployment processes for all template projects.
  * Run all existing unit and integration tests against the build.
  * Collaborate with testers to include their tests in the CI pipeline.

**CI/CD Pipeline Setup**

  **Introduction**
    This page provides an overview and step-by-step guide for setting up a CI/CD pipeline for the Next.js application using GitHub Actions. The 
    pipeline includes using a script for Dockerizing the application and hosting it on an Ubuntu server.

**GitHub Actions Workflow**
  * Create a .github/workflows/ci-cd.yml file in your repository with the following content:

```yaml
name: Development CI/CD Pipeline

on:
  push:
    branches:
      - dev
    paths-ignore:
      - .github/workflows/**

concurrency:
  group: ${{ github.ref }}
  cancel-in-progress: true

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v3

      - name: Set up Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '20'

      - name: Cache pnpm modules
        uses: actions/cache@v3
        with:
          path: ~/.pnpm-store
          key: ${{ runner.os }}-pnpm-${{ hashFiles('**/pnpm-lock.yaml') }}
          restore-keys: |
            ${{ runner.os }}-pnpm-

      - name: Install pnpm
        uses: pnpm/action-setup@v4
        with:
          version: 9

      - name: Install dependencies
        run: pnpm install

      - name: Lint code
        run: pnpm lint

      - name: Build project
        run: pnpm build

      - name: Run tests
        run: pnpm run test:ci

  deploy:
    runs-on: ubuntu-latest
    needs: build

    steps:
      - name: Deploy to dev environment
        uses: appleboy/ssh-action@v1.0.3
        with:
          host: ${{ secrets.HOST }}
          username: ${{ secrets.USERNAME }}
          password: ${{ secrets.PASSWORD }}
          script: |
            ./deploy_dev.sh
```

**CI/CD Pipeline Configuration**
  * The CI pipeline is defined in a .github/workflows/ci.yml file and includes the following steps:

    * Checkout Code: Checks out the code from the repository.
    * Set Up Node.js: Sets up Node.js environment.
    * Install Dependencies: Installs project dependencies.
    * Run Tests: Runs unit and integration tests.
    * Build Docker Images: Builds Docker images for development and production environments.
    * Push Docker Images: Pushes Docker images to the container registry.
    * Deploy to Environment: Deploys the application to the respective environment based on the branch.

**Secrets Configuration**

  * In the GitHub repository, navigate to Settings > Secrets and add the following secrets:

**HOST**: Your server's IP address or hostname.

**USERNAME**: Your SSH username.

**PASSWORD**: Your SSH password.

**Running Tests**
  * All existing unit and integration tests are executed against the build to maintain code quality.

**Building the Application**
  * The pnpm build command will build the Next.js application, preparing it for deployment.

**Deployment Steps**
  * The deployment process uses an SSH action to run a deployment script (deploy_dev.sh) on the server. The script handles building the application 
    using docker-compose and bringing them live.

**Folder Structure**

```sh
├── CODE_OF_CONDUCT.md
├── CONTRIBUTING.md
├── LICENSE
├── README.md
├── components.json
├── docker
│   ├── development
│   └── prod
├── next.config.mjs
├── package.json
├── pnpm-lock.yaml
├── postcss.config.mjs
├── public
│   ├── next.svg
│   └── vercel.svg
├── src
│   ├── app
│   ├── components
│   ├── email
│   ├── env.ts
│   ├── hooks
│   ├── lib
│   └── test
├── tailwind.config.ts
├── tsconfig.json
└── vitest.config.ts
```