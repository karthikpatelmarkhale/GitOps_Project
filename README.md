# Deploying Applications on AWS EKS Using Kubernetes and Argo CD

## Project Overview

In this project, I worked on deploying and managing applications on an Amazon EKS cluster using Kubernetes. I also installed Argo CD to explore GitOps-based application deployment and management.

The main idea was to understand how Kubernetes manages application workloads and how Argo CD can be used to manage deployments in a Kubernetes cluster.

## Technologies Used

- AWS EKS
- Kubernetes
- kubectl
- eksctl
- Argo CD
- AWS Elastic Load Balancer

## What I Worked On

- Created and connected to an Amazon EKS cluster using `eksctl`.
- Created a separate namespace for Argo CD.
- Installed Argo CD on the EKS cluster using Kubernetes manifests.
- Exposed the Argo CD server using a Kubernetes LoadBalancer service.
- Accessed the Argo CD dashboard through the AWS Load Balancer endpoint.
- Created a separate namespace called `mkp-prod` for application deployment.
- Deployed an application using Kubernetes Deployment resources.
- Exposed the application externally using a LoadBalancer service.
- Worked with Pods, Deployments, ReplicaSets and Services.
- Scaled the application from 3 to 4 replicas.
- Deleted individual Pods and observed how the ReplicaSet automatically created replacement Pods.
- Practiced deleting Deployments and observed Kubernetes workload reconciliation.

## Kubernetes Resources Practiced

| Resource | Purpose |
|---|---|
| Namespace | Separates application environments |
| Pod | Runs application containers |
| Deployment | Manages application replicas and updates |
| ReplicaSet | Maintains the desired number of Pods |
| Service | Exposes applications inside or outside the cluster |
| LoadBalancer | Provides external access through AWS |

## What I Learned

Through this project, I got hands-on experience with deploying applications on AWS EKS and managing Kubernetes resources.

I understood how Deployments and ReplicaSets work together to maintain the desired number of Pods. I also learned how Kubernetes replaces deleted Pods automatically and how LoadBalancer services provide external access to applications.

I also explored Argo CD and its role in GitOps-based deployments.

## Conclusion

This project helped me improve my practical understanding of Kubernetes, AWS EKS and Argo CD. It gave me experience working with application deployment, scaling, service exposure and basic workload management in a Kubernetes environment.
