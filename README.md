# BBank -- AWS EKS DevOps Project

An end-to-end DevOps practice project that deploys the BBank application
on Amazon EKS using Terraform, Jenkins, Kubernetes and Helm, with
Prometheus and Grafana for cluster monitoring.

> **Project status:** The application is deployed and accessible on EKS.
> Prometheus and Grafana are installed, and Grafana is connected to
> Prometheus. This repository documents the implementation that has
> actually been completed; planned features are listed separately.

## Architecture

``` text
                         GitHub
                           |
                           v
                     Jenkins Pipeline
                           |
             +-------------+-------------+
             |                           |
             v                           v
       Terraform (IaC)              Kubernetes manifests
             |                           |
             v                           |
      AWS VPC and EKS <------------------+
             |
             v
       EKS Worker Nodes
             |
       +-----+-------------------------------+
       |                                     |
       v                                     v
  BBank application                    MySQL StatefulSet
  (Kubernetes workload)                + persistent storage
       |
       v
  Kubernetes Services / Ingress
       |
       v
  NGINX Ingress Controller

  Monitoring:
  Prometheus <---- Kubernetes metrics / exporters
       |
       v
  Grafana dashboards
```

## Technology stack

  -----------------------------------------------------------------------
  Area                                Tools
  ----------------------------------- -----------------------------------
  Cloud                               AWS

  Infrastructure as Code              Terraform

  CI/CD                               Jenkins

  Containers                          Docker images (existing images are
                                      referenced; this pipeline does not
                                      build or push images)

  Container orchestration             Kubernetes, Amazon EKS

  Package/deployment management       Helm

  Ingress                             NGINX Ingress Controller

  Metrics and monitoring              Prometheus, Grafana, Metrics Server

  Persistent storage                  Amazon EBS CSI / EBS-backed
                                      PersistentVolumeClaims
  -----------------------------------------------------------------------

## Implemented work

### 1. AWS infrastructure

-   Provisioned AWS networking and an Amazon EKS cluster using
    Terraform.
-   Configured IAM access for cluster administration and automation.
-   Used an EC2-hosted Jenkins server with an instance role for AWS
    access rather than hardcoding AWS access keys in the pipeline.

### 2. Jenkins CI/CD

The Jenkins pipeline is used to automate the deployment workflow,
including: - Checking out the application/infrastructure repository. -
Initializing and validating Terraform. - Planning and applying
infrastructure changes when required. - Updating the local kubeconfig
for the EKS cluster. - Installing supporting Kubernetes components with
Helm. - Applying Kubernetes application manifests.

**Image build/push is not part of the current pipeline.** The Kubernetes
manifests use existing container images.

### 3. Kubernetes application deployment

-   Deployed the BBank application using Kubernetes workloads.
-   Deployed MySQL using a StatefulSet and persistent storage.
-   Exposed the application using Kubernetes Services and NGINX Ingress.
-   Validated that the application is reachable and its core
    functionality works.

### 4. Monitoring

Installed the `kube-prometheus-stack` Helm chart in the `monitoring`
namespace.

Components include: - Prometheus for metrics collection and querying. -
Grafana for metrics visualization. - Prometheus Operator and
kube-state-metrics. - Node Exporter for node-level metrics. - Metrics
Server for Kubernetes resource metrics.

Grafana is exposed through an AWS LoadBalancer Service and has been
connected to the in-cluster Prometheus service. Kubernetes monitoring
dashboards can be used to view cluster and workload metrics.

## Repository layout

``` text
BBank-project/
├── terraform/       # Terraform infrastructure configuration
├── manifests/       # Kubernetes application manifests
├── req.txt          # Project setup notes
└── README.md
```

The Jenkins pipeline may be maintained in the Jenkins UI rather than as
a repository `Jenkinsfile`, depending on the current job configuration.

## Prerequisites

-   AWS account and an IAM role/user with the required permissions.
-   Terraform CLI.
-   AWS CLI.
-   kubectl.
-   Helm.
-   Jenkins with the required tools available to its execution user.
-   Access to the Git repository.

## Useful validation commands

``` bash
# Check EKS cluster version and status
aws eks describe-cluster \
  --name my-eks-cluster \
  --region ap-south-2 \
  --query 'cluster.{status:status,version:version}'

# Configure kubectl for the cluster
aws eks update-kubeconfig \
  --region ap-south-2 \
  --name my-eks-cluster

# Check nodes and workloads
kubectl get nodes
kubectl get pods -A
kubectl get svc -A
kubectl get ingress -A

# Check Helm releases
helm list -A

# Check monitoring resources
kubectl get pods -n monitoring
kubectl get svc -n monitoring
kubectl get pvc -n monitoring
```

## Screenshots to add

Add screenshots captured from your own environment under a
`screenshots/` directory, then link them here:

-   Jenkins pipeline successful execution.
-   EKS cluster and worker nodes.
-   BBank application running in the browser.
-   Kubernetes workloads (`kubectl get pods -A`).
-   Prometheus targets or query page.
-   Grafana dashboard showing live metrics.

Do not include screenshots that expose account IDs, public IPs,
passwords, tokens, kubeconfig contents, or other sensitive information.

## Security notes

-   Do not commit AWS access keys, secret keys, passwords, private keys,
    kubeconfig files, or Terraform state.
-   Keep secret values out of Terraform variables committed to Git.
-   Restrict public access to Grafana and application LoadBalancers as
    appropriate; use authentication and least-privilege network rules.
-   Review IAM policies and remove temporary or overly broad permissions
    after setup.
-   Do not commit personal account-specific IAM access commands or
    administrator credentials.

## Current scope and possible future enhancements

The following are **not claimed as implemented** in this project: -
Docker image build and push in Jenkins. - Custom application-level
Prometheus instrumentation. - Prometheus/Grafana alert rules. -
Centralized logging with Loki. - Automated EKS version upgrade
pipeline. - AI-powered incident troubleshooting.

Possible future improvements include adding image build and
vulnerability scanning, automated tests, deployment approvals/rollback,
alerting, centralized logging, and application-level metrics.

## Learning outcomes

This project demonstrates hands-on practice with Infrastructure as Code,
Jenkins pipeline automation, AWS EKS, Kubernetes workloads and storage,
Helm-based component installation, ingress routing, and
Prometheus/Grafana monitoring.
