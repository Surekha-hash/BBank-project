
pipeline {
    agent any

    options {
        timestamps()
        disableConcurrentBuilds()
    }

    environment {
        REPO_URL       = 'https://github.com/Surekha-hash/BBank-project.git'
        AWS_REGION     = 'ap-south-2'
        EKS_CLUSTER    = 'my-eks-cluster'
        TF_DIR         = 'terraform'
        MANIFEST_DIR   = 'manifests'
        K8S_NAMESPACE  = 'default'
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Cloning BBank project from GitHub'

                git branch: 'Main',
                    url: "${REPO_URL}"

                sh 'ls -la'
            }
        }

        stage('Terraform Init') {
            steps {
                dir("${TF_DIR}") {
                    sh 'terraform init -input=false'
                }
            }
        }

        stage('Terraform Validate') {
            steps {
                dir("${TF_DIR}") {
                    sh 'terraform fmt -check -recursive'
                    sh 'terraform validate'
                }
            }
        }

        stage('Terraform Plan') {
            steps {
                dir("${TF_DIR}") {
                    sh '''
                        terraform plan \
                        -input=false \
                        -out=tfplan
                    '''
                }
            }
        }

        stage('Approve Infrastructure') {
            steps {
                input message: 'Review and approve AWS infrastructure creation?',
                      ok: 'Apply Terraform'
            }
        }

        stage('Terraform Apply') {
            steps {
                dir("${TF_DIR}") {
                    sh 'terraform apply -input=false -auto-approve tfplan'
                }
            }
        }

        stage('Verify AWS Access') {
            steps {
                sh '''
                    aws sts get-caller-identity

                    aws eks describe-cluster \
                    --name ${EKS_CLUSTER} \
                    --region ${AWS_REGION}
                '''
            }
        }

        stage('Configure EKS') {
            steps {
                sh '''
                    aws eks update-kubeconfig \
                    --region ${AWS_REGION} \
                    --name ${EKS_CLUSTER}

                    kubectl get nodes
                '''
            }
        }

        stage('Install Kubernetes Add-ons') {
            steps {
                sh '''
                    helm repo add metrics-server \
                    https://kubernetes-sigs.github.io/metrics-server/

                    helm repo add ingress-nginx \
                    https://kubernetes.github.io/ingress-nginx

                    helm repo update

                    helm upgrade --install metrics-server \
                    metrics-server/metrics-server \
                    --namespace kube-system

                    helm upgrade --install ingress-nginx \
                    ingress-nginx/ingress-nginx \
                    --namespace ingress-nginx \
                    --create-namespace
                '''
            }
        }

        stage('Deploy BBank Application') {
            steps {
                sh '''
                    echo "Deploying existing Docker Hub images"

                    kubectl apply -R -f ${MANIFEST_DIR}/ \
                    -n ${K8S_NAMESPACE}
                '''
            }
        }

        stage('Verify Application') {
            steps {
                sh '''
                    kubectl get deployments -n ${K8S_NAMESPACE}
                    kubectl get statefulsets -n ${K8S_NAMESPACE}
                    kubectl get pods -n ${K8S_NAMESPACE}
                    kubectl get services -n ${K8S_NAMESPACE}
                    kubectl get ingress -n ${K8S_NAMESPACE}
                '''
            }
        }
    }

    post {
        success {
            echo 'BBank infrastructure and application deployment successful!'
        }

        failure {
            echo 'Pipeline failed. Check Jenkins console output.'
        }

        always {
            echo 'BBank CI/CD pipeline execution completed.'
        }
    }
}
