## Dockerized Development Workflow with AWS ECR
This project demonstrates a hands-on DevOps workflow using Docker, AWS Elastic Container Registry (ECR), and Docker Compose. It simulates a CI/CD pipeline for a JavaScript application with a MongoDB backend and mongo-express UI, covering:

- Building the app into a Docker image

- Pushing the image to a private AWS ECR repository

- Pulling and running the image on a simulated development server using Docker Compose

- Running MongoDB and mongo-express containers alongside the app

## Tech Stack
- JavaScript (Node.js)

- MongoDB (Database)

- MongoExpress (Web-based MongoDB UI)

- Docker (Dockerfile, Docker Compose)

- AWS ECR (Private container registry)

## Project Structure
```
dockerized_development_workflow_with_aws_ecr
├── .gitignore
├── app
├── assets
├── docker-compose.yaml
├── Dockerfile
└── README.md
```

## Architecture Diagram
<img src="./assets/docker_arch.png" alt="Architecture Diagram" width=600px/>

## Architecture Overview
- JavaScript Application: Main application logic
- MongoDB: NoSQL database for storing app data
- MongoExpress: Web-based UI for managing MongoDB
- AWS ECR: Private registry for storing Docker images
- Docker Compose: Orchestration tool for multi-container setup
- Persistent Volume: Ensures MongoDB data is retained across restarts

## Workflow Summary
1. Build Phase
- The JavaScript application is containerized using a [Dockerfile](./Dockerfile)
- A Docker image is built locally.

    ` docker buid -t my-app:1.0 .`

2. Push Phase
- The image is tagged and pushed to a private repository on AWS Elastic Container Registry (ECR).

    `docker tag my-app:1.0 ${container-registry}/my-app:1.0`

    `docker push ${container-registry}/my-app:1.0`

3. Deployment phase
- A simulated development server uses Docker Compose [docker-compose.yaml](./docker-compose.yaml) to pull the image from AWS ECR.
    
    `docker compose -f docker-compose.yaml up`

- The Compose setup launches three containers:
    - JavaScript App
    - MongoDB
    - mongo-express

4. Persistent Volume
- A Docker volume is mounted to the MongoDB container to ensure data persists across container restarts.

5. Networking
- All containers are connected via a shared Docker network for internal communication.
- MongoExpress connects to MongoDB using environment variables and exposes a UI on localhost:8081.

## Screenshot of ECR with two Image tags of the JavaScript application.
Screenshot of AWS ECR showing two image tags for the JavaScript app
<img src="./assets/ECR.png" alt="Screenshot of ECR" width=500/>

## Screenshot of Running JavaScript Application UI
Screenshot of the JavaScript application running locally in the browser
<img src="./assets/App_UI.png" alt="App UI" width=500/>

## MongoDB View in mongo-express
Screenshot of the Mongo Express interface showing MongoDB collections and documents.
<img src="./assets/Mongo_Express.png" alt="Mongo Express UI" width=500/>

## Notes
- This project was part of my hands-on DevOps learning journey.
- I practiced containerizing a JavaScript application and managing multi-container setups with Docker Compose.

## Lessons Learned
- Learned how to build and tag Docker images.
- Practiced pushing images to a private AWS ECR repository.
- Gained hands-on experience with pulling and running images in a simulated development environment with Docker Compose.
- Learned how to connect services like MongoDB and mongo-express using Docker.
- Learned how to use persistent volumes to retain MongoDB data across container restarts.

## Author

**Oluwasegun [@Oluwasegun01]**

- DevOps Engineer in transition from a manufacturing career.
- Passionate about clean architecture, containerization, and workflow optimization
- [GitHub Profile](https://github.com/Oluwasegun01) • [LinkedIn](https://linkedin.com/in/oluwasegun-adeboye01)
