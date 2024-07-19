**Overview**

This stage involves setting up advanced CI/CD pipelines with GitHub Actions, integrating appropriate messaging queues, and managing the deployment of boilerplate projects. The focus is on automating build, test, and deployment tasks. Successful execution aims to streamline project management, ensure reliable deployments, and foster team success.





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