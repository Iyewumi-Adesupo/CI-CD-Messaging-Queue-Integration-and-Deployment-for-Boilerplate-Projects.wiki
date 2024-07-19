**Overview**

This stage involves setting up advanced CI/CD pipelines with GitHub Actions, integrating appropriate messaging queues, and managing the deployment of boilerplate projects. The focus is on automating build, test, and deployment tasks. Successful execution aims to streamline project management, ensure reliable deployments, and foster team success.


Based on the task, we were required to set up a comprehensive CI/CD pipeline using GitHub Actions. This documentation outlines our approach, which included Docker integration, CI/CD pipeline setup, and Nginx configuration. The primary goal was to ensure a robust, automated build, test, and deployment process for our Next.js application, while maintaining high availability and minimizing downtime.

**Docker Integration**

**Project Structure**
 * Docker Directory: Integrated a docker directory within the root of our Next.js application.
 * Subdirectories: Created separate subdirectories for development and production environments:
    * `docker/development`
   *  `docker/production`

**Docker Compose Configuration**

**Development Environment**
  * docker/development/Dockerfile
  * docker/development/docker-compose.yml

**Production Environment**
  * docker/production/Dockerfile
  * docker/production/docker-compose.yml

**Container Management**
  * Each docker-compose.yml file is configured to spin up two Docker containers for the frontend application.
  * Running docker-compose up results in a total of four containers (two for development and two for production).
  * This setup ensures high availability by allowing updates to be applied to one container while the other continues to serve traffic, thus 
    preventing downtime.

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
 **Branching Strategy**
   * Development Branch: Code is merged to the dev branch for development deployments.
   * Main Branch: Once the code is ready for production, it is merged from the dev branch to the main branch for production deployments.
 
**Nginx Configuration**

**Local Configuration**
    * Configured Nginx to serve as a reverse proxy for our Docker containers.
    * Set up domain and HTTPS configurations for both development and production URLs.
  * Nginx Configuration File
    * Created an Nginx configuration file to route traffic to the appropriate Docker containers.

```nginx
server {
    listen 80;
    server_name dev.domain-name.com;

    location / {
        proxy_pass http://localhost:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}

server {
    listen 80;
    server_name domain.com;

    location / {
        proxy_pass http://localhost:4000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}

```

**Domain and HTTPS Configuration**
  * Configured the domain names and HTTPS for both development and production URLs.
  * Used Let's Encrypt for SSL certificates to secure the connections.

**Database Setup**
  * Set up unique databases for development and production environments on the same server.
  * Separate databases for development and production environments are configured and operational.

**Deployment**
  
**Deploy Projects**
  * Use CI/CD pipelines to deploy the template projects.
  * Aim for 99% uptime and ensure projects are accessible via domain names.
  * NGINX is set to listen to port 
  * Set up DNS for the domain names.