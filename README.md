# AWS ECR Docker Practical

## Project Overview

This project demonstrates how to build a Docker image, store it in Amazon Elastic Container Registry (ECR), push the image to ECR, pull the image from ECR, and run the container on an AWS EC2 instance.

## Architecture

Developer
   |
   v
Dockerfile
   |
   v
Docker Image
   |
   v
Amazon ECR
   |
   v
EC2
   |
   v
Docker Container
   |
   v
Nginx Web Server
   |
   v
Browser

## Technologies Used

- AWS EC2
- Amazon ECR
- Docker
- Nginx
- Ubuntu Linux
- Git
- GitHub

## Steps Performed

1. Created a simple HTML application.
2. Created a Dockerfile using Nginx.
3. Built the Docker image.
4. Created an Amazon ECR repository.
5. Authenticated Docker with Amazon ECR.
6. Tagged the Docker image.
7. Pushed the image to ECR.
8. Removed the local Docker image.
9. Pulled the image from ECR.
10. Ran the ECR image as a Docker container on EC2.

## Docker Commands

Build image:

docker build -t myapp .

Run container:

docker run -d -p 80:80 --name ecr-container myapp

Tag image:

docker tag myapp:latest <ACCOUNT_ID>.dkr.ecr.ap-south-1.amazonaws.com/myapp:latest

Push image:

docker push <ACCOUNT_ID>.dkr.ecr.ap-south-1.amazonaws.com/myapp:latest

Pull image:

docker pull <ACCOUNT_ID>.dkr.ecr.ap-south-1.amazonaws.com/myapp:latest

Run ECR image:

docker run -d -p 80:80 --name ecr-container <ACCOUNT_ID>.dkr.ecr.ap-south-1.amazonaws.com/myapp:latest

## Result

The Docker image was successfully pushed to Amazon ECR and pulled back to an AWS EC2 instance. The application was successfully deployed using a Docker container.
