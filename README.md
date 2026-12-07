# Nginx Kubernetes Project

## Project Objective
Deploy an Nginx web application using Kubernetes.

## Technologies
- Docker
- Kubernetes
- Nginx
- kubectl

## Kubernetes Resources
- Deployment
- ReplicaSet
- Pods
- NodePort Service

## Deployment Commands

kubectl apply -f deployment.yaml

kubectl apply -f service.yaml

## Verification

kubectl get pods
kubectl get deployments
kubectl get services