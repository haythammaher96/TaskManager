# Task Manager

A simple Task Manager Web Application built using HTML, CSS, and JavaScript.

## Technologies
- HTML
- CSS
- JavaScript
- Docker
- Nginx
- Kubernetes

## Docker Hub
https://hub.docker.com/r/haytham2006/taskmanager

## Build Docker Image
docker build -t taskmanager:v1 .

## Run Docker Container
docker run -d -p 8080:80 --name taskmanager-container taskmanager:v1

## Kubernetes Deployment
kubectl apply -f deployment.yaml

## Kubernetes Service
kubectl apply -f service.yaml

## Check Pods
kubectl get pods

## Check Deployment
kubectl get deployments

## Access Application
kubectl port-forward service/taskmanager-service 8081:80

Open: http://localhost:8081
