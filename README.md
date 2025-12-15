# Kubernetes 101
This repository contains introductory materials and examples for learning Kubernetes, a powerful container orchestration platform. Whether you're new to Kubernetes or looking to refresh your knowledge, this guide will help you get started.

## Set up
To set up your Kubernetes environment, follow these steps:
1. Install a local Kubernetes cluster using Minikube, Kind, or Docker Desktop.
2. Install kubectl, the command-line tool for interacting with Kubernetes clusters.
3. Clone this repository to your local machine.

## Microservices Architecture
Kubernetes is designed to manage applications built using a microservices architecture. In this architecture, an application is composed of small, independent services that communicate with each other. This approach allows for greater flexibility, scalability, and maintainability.

This application is used to cast a vote between two options. It consists of voting and result microservices, along with a Redis instance to store the votes, and a worker service which moves data from Redis to the PostgreSQL database. Refer to the [architecture diagram](./architecture-excalidraw.png) for a visual representation.

### Deploy using Docker
To deploy the application using Docker, follow these steps:
1. Run Redis container using the command:
   ```bash
   docker run -d --name redis -p 6379:6379 redis:alpine
   ```
2. Run PostgreSQL container using the command:
   ```bash
   docker run -d --name db -e POSTGRES_USER=postgres -e POSTGRES_PASSWORD=postgres -p 5432:5432 postgres:alpine
   ```
3. Run the voting service:
   ```bash
   docker run -d --name vote -p 5000:80 --link redis:redis dockersamples/examplevotingapp_vote
   ```
4. Run the Worker service:
   ```bash
   docker run -d --name worker --link redis:redis --link db:db dockersamples/examplevotingapp_worker
   ```
5. Run the result service:
   ```bash
    docker run -d --name result -p 5001:80 --link db:db dockersamples/examplevotingapp_result
    ```
6. Access the voting application at `http://localhost:5000` and the results at `http://localhost:5001`.
7. To stop and remove all containers, run:
   ```bash
   docker rm -f redis db vote worker result
   ```

### Deploy using Docker Compose
To deploy the application using Docker Compose, follow these steps:
1. Run the following command to start the application:
   ```bash
   docker-compose -f ms-compose.yaml up -d
   ```
2. Check the status of the services:
   ```bash
   docker-compose -f ms-compose.yaml ps
   ```
3. Access the voting application at `http://localhost:5000` and the results at `http://localhost:5001`.
4. To stop and remove the containers, run:
   ```bash
   docker-compose -f ms-compose.yaml down
   ```

### Kubernetes Deployment using Pods
To deploy the application on Kubernetes using Pods and Services, follow these steps:
1. Change to the `ms-pods` directory:
   ```bash
   cd ms-pods
   ```
2. Apply the Kubernetes manifests:
   ```bash
    kubectl apply -f .
    ```
3. Check the status of the Pods and Services:
    ```bash
    kubectl get pods
    kubectl get services
    ```
4. Access the voting application at `http://localhost:31000` and the results at `http://localhost:31001`.
5. To delete the deployed resources, run:
   ```bash
   kubectl delete -f .
   ```
6. Check that all resources have been deleted:
   ```bash
   kubectl get all
   ```

### Kubernetes Deployment using Deployments
To deploy the application on Kubernetes using Deployments and Services, follow these steps:
1. Change to the `ms-deployments` directory:
   ```bash
   cd ms-deployments
   ```
2. Apply the Kubernetes manifests:
   ```bash
    kubectl apply -f .
    ```
3. Check the status of the Deployments and Services:
    ```bash
      kubectl get deployments
      kubectl get services
      kubectl get rs
      kubectl get pods
      kubectl get all
      kubectl get node -o wide
   ```
4. Access the voting application at `http://localhost:31000` and the results at `http://localhost:31001`.
5. Scale the voting deployment to 3 replicas:
   ```bash
   kubectl scale deployment vote --replicas=3
   ```
6. Verify the scaling operation:
   ```bash
   kubectl get deployments
   kubectl get pods
   ```
7. To delete the deployed resources, run:
   ```bash
   kubectl delete -f .
   ```
8. Check that all resources have been deleted:
   ```bash
   kubectl get all
   ```
