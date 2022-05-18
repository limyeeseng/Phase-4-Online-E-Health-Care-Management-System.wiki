DESCRIPTION

E-Health Care Management System application is mainly divided into three parts.

Database (My SQL)
Back end (Spring boot)
Front end (Angular Framework)
 

You will deploy all of these components on a Kubernetes cluster. You should configure the cluster by creating Kubernetes objects. These Kubernetes objects willcontain the desired state of our deployment.

 

Using the current application, which is created for frontend and backend, you have to create a container image of the application using Docker and upload it to container registry ie Docker hub.

Perform following tasks.

Create Dockerfile to run the angular application
Create Dockerfile to run the spring boot application
Create Dockerfile to run mysql database or official images to run the my sql image.
 

Configure PVC, service, and deployment for database
Configure service and deployment for back end
Configure service and deployment for front end
