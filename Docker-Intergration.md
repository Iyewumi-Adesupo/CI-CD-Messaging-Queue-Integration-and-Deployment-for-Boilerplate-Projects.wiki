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