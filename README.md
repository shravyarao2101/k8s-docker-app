\# Kubernetes Deployment Project



This project demonstrates basic Kubernetes orchestration using a local Docker Desktop cluster.



\## Implemented

\- Deployment with replicas

\- Service for external access (NodePort)

\- Horizontal scaling

\- Self-healing behavior



\## Commands Used

kubectl apply -f deployment.yaml

kubectl apply -f service.yaml

kubectl scale deployment docker-app --replicas=4

kubectl get pods

