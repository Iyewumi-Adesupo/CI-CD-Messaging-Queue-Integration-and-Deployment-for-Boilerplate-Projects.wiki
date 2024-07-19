**Overview**

This stage involves setting up advanced CI/CD pipelines with GitHub Actions, integrating appropriate messaging queues, and managing the deployment of boilerplate projects. The focus is on automating build, test, and deployment tasks. Successful execution aims to streamline project management, ensure reliable deployments, and foster team success.

**CI/CD Setup**> 
> **Choose a CI/CD Tool**
  >  >  Use **GitHub Actions** for this task.

**Pipeline Setup**
   1. Automate build, test, and deployment processes for all template projects.
2.  Run all existing unit and integration tests against the build.
1.  Collaborate with testers to include their tests in the CI pipeline.

 **Branching Strategy**
  1. Merge code to a `dev` branch by default for development deployments.
1.   URL: `dev.domain-name.com`
1.   Merge the `dev` branch to `main` for production deployments when ready to ship any public version of the application.
1.   URL: `domain.com`

 **Database Setup**

> Set up unique databases for development and production environments on the same server.
> > Separate databases for development and production environments are configured and operational.

 **Deployment**
> Deploy Projects
1. Use CI/CD pipelines to deploy the template projects.
1. Aim for 99% uptime and ensure projects are accessible via domain names.
1. NGINX is set to listen to port 
1. Set up DNS for the domain names.