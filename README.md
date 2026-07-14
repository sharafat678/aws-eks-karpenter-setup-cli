# Getting Started with Karpenter on AWS EKS

This guide walks you through setting up karpenter on an Amazon EKS cluster using `AWS CLI`, `kubectl`, `eksctl`, and `Helm`. The process includes creating the cluster, setting up the necessary IAM roles and policies, and deploying the game application with an ALB Ingress.

Karpenter automatically provisions new nodes in response to unschedulable pods. Karpenter does this by observing events within the Kubernetes cluster, and then sending commands to the underlying cloud provider.

Pod Identity and IAM Roles for Service Accounts (IRSA) are two approaches to providing fine-grained access control for applications running in Amazon EKS (Elastic Kubernetes Service). Both methods allow your applications to access AWS resources securely without the need to manage static credentials. But in some organizations it is not allowed to create OIDC provider. So, in this tutorial instead of IRSA we use Pod identity Association to access aws resources.


## Prerequisites

1. **Tools:** Ensure you have the following installed and configured:
- [AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html#getting-started-install-instructions)
  
```bash
   curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
   unzip awscliv2.zip
   sudo ./aws/install
   aws --version

```
   - [kubectl](https://kubernetes.io/docs/tasks/tools/)
  ```bash
curl -O https://s3.us-west-2.amazonaws.com/amazon-eks/1.31.3/2024-12-12/bin/linux/amd64/kubectl

chmod +x ./kubectl

./kubectl version

sudo mv ./kubectl /usr/local/bin/     

kubectl version --client


```
   - [eksctl](https://eksctl.io/)
  ```bash
curl -sLO "https://github.com/eksctl-io/eksctl/releases/latest/download/eksctinux_amd64.tar.gz"
   
tar -xzf eksctinux_amd64.tar.gz

Chmod +x eksctl

sudo mv eksctl /usr/local/bin

eksctl version
```

- [AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html#getting-started-install-instructions)
  
```bash
   curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
   unzip awscliv2.zip
   sudo ./aws/install
   aws --version

```
   - [Helm](https://helm.sh/docs/intro/install/)
  ```bash
curl https://baltocdn.com/helm/signing.asc | gpg --dearmor | sudo tee /usr/share/keyrings/helm.gpg > /dev/null

sudo apt-get install apt-transport-https --yes

echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/helm.gpg] https://baltocdn.com/helm/stable/debian/ all main" | sudo tee /etc/apt/sources.list.d/
helm-stable-debian.list

sudo apt-get update

sudo apt-get install helm


```

2. **AWS IAM Permissions:** Your AWSCLI user must have sufficient permissions to create and manage EKS clusters. Example permissions include:
   - `eks:*`
   - `ec2:*`
   - `iam:*`
   - `elasticloadbalancing:*`



## Steps:

### 1. Setup environment variables

After setting up the tools, set the Karpenter and Kubernetes version:

```bash
export KARPENTER_NAMESPACE="kube-system"
export KARPENTER_VERSION="1.1.1"
export K8S_VERSION="1.31"
```
Then set the following environment variables and change the values according to your cluster, You can skip this part but in that case you need to pass the values manually in each step:
```bash
export AWS_PARTITION="aws" # if you are not using standard partitions, you may need to configure to aws-cn / aws-us-gov
export CLUSTER_NAME="my-eks"
export AWS_DEFAULT_REGION="us-west-2"
export AWS_ACCOUNT_ID="$(aws sts get-caller-identity --query Account --output text)"
export TEMPOUT="$(mktemp)"
export ARM_AMI_ID="$(aws ssm get-parameter --name /aws/service/eks/optimized-ami/${K8S_VERSION}/amazon-linux-2-arm64/recommended/image_id --query Parameter.Value --output text)"
export AMD_AMI_ID="$(aws ssm get-parameter --name /aws/service/eks/optimized-ami/${K8S_VERSION}/amazon-linux-2/recommended/image_id --query Parameter.Value --output text)"
export GPU_AMI_ID="$(aws ssm get-parameter --name /aws/service/eks/optimized-ami/${K8S_VERSION}/amazon-linux-2-gpu/recommended/image_id --query Parameter.Value --output text)"

```
Now run the following command, this command will download and deploy the necessary resources required for karpenter using cloudformation template.
```bash
curl -fsSL https://raw.githubusercontent.com/aws/karpenter-provider-aws/v"${KARPENTER_VERSION}"/website/content/en/preview/getting-started/getting-started-with-karpenter/cloudformation.yaml  > "${TEMPOUT}" \
&& aws cloudformation deploy \
  --stack-name "Karpenter-${CLUSTER_NAME}" \
  --template-file "${TEMPOUT}" \
  --capabilities CAPABILITY_NAMED_IAM \
  --parameter-overrides "ClusterName=${CLUSTER_NAME}"
```

### 2. Create a cluster-config.yml file 

```bash
apiVersion: eksctl.io/v1alpha5
kind: ClusterConfig

#replace these values according to your cluster.
metadata:
  name: my-eks
  region: cn-northwest-1
  version: "1.31"
tags:
    karpenter.sh/discovery: my-eks

vpc:
  subnets:
    private:
      cn-northwest-1a:
        id: subnet-055e42c6aaa #enter your subnet-id here
      cn-northwest-1b:
        id: subnet-0e215fcaed #enter your subnet-id here

addons:
  - name: coredns
    attachPolicyARNs:
      - arn:aws-cn:iam::aws:policy/AmazonEKS_CNI_Policy
    configurationValues: "{}"

  - name: eks-pod-identity-agent
    configurationValues: "{}"

  - name: kube-proxy
    configurationValues: "{}"

  - name: vpc-cni
    configurationValues: "{}"

  - name: aws-ebs-csi-driver
    configurationValues: "{}"

#This part will add this node role in CRD, so duringt the scale up operation of karpenter the new nodes will thee added in the cluster.
iamIdentityMappings:
- arn: "arn:aws-cn:iam::216962084862:role/KarpenterNodeRole-my-eks" #replace this role according to your node role, to see the role name you can check the resources that are created using cloudformation.

  username: system:node:{{EC2PrivateDNSName}}
  groups:
  - system:bootstrappers
  - system:nodes

cloudWatch:
  clusterLogging:
    enableTypes: ["api", "audit", "authenticator", "controllerManager", "scheduler"]
```

Run the following command to create an EKS cluster:

```bash
eksctl create cluster -f cluster-config.yml
```



2.1 Create a serviceaccount.yml file 

```bash
apiVersion: v1
kind: ServiceAccount
metadata:
  name: karpenter
  namespace: kube-system
```
Run the following command to create serviceaccount:

```bash
eksctl create serviceaccount -f serviceaccount.yml
```

### 3. Create IAM role for karpenter-controller

Create `trust-policy.json` file with following content for karpenter-controller-role:

```bash


echo 'echo{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Principal": {
                "Service": "pods.eks.amazonaws.com"
            },
            "Action": [
                "sts:AssumeRole",
                "sts:TagSession"
            ]
        }
    ]
}' > trust-policy.json

```

Create IAM role with this trust policy in AWS:

```bash
aws iam create-role \
  --role-name karpenter-controller-role \
  --assume-role-policy-document file://trust-policy.json \
  --region cn-northwest-1
```

Attach IAM policy (permissions) with this role, remember these permissions or polices that you are attaching are created through cloudformation in first step. You can find ARN of karpenter-controller-policy thtough cloudformation resources tab.

```bash
aws iam attach-role-policy \
  --role-name karpenter-controller-role \
  --policy-arn arn:aws-cn: \  #Replace the arn here
  --region cn-northwest-1

```

- **Description:** This role allows the karpenter controller to manage AWS resources, which in our case is creation and deletion of nodes.

---
### 3. Create Pod Identity Association
EKS Pod Identity is a method to associate pods with AWS IAM roles and service accounts for the workload to use. Replace the arn of actual controller role.

```bash
aws eks create-pod-identity-association \
  --cluster-name my-eks \
  --namespace kube-system \
  --service-account karpenter \
  --role-arn arn:aws-cn:iam::<Account-id>:role/alb-controller-role \
  --region cn-northwest-1
```

---


### 4. Create a nodegroup 

Create a nodegroup.yml file, and replace the role arn of node role.

```bash
apiVersion: eksctl.io/v1alpha5
kind: ClusterConfig

metadata:
  name: my-eks1
  region: cn-northwest-1

managedNodeGroups:
  - name: node2
    instanceType: t2.medium
    desiredCapacity: 2
    minSize: 1
    maxSize: 3
    privateNetworking: true
    subnets:
      - subnet-1
      - subnet-2
    iam:
      instanceRoleARN: arn:aws-cn:iam::<Account-id>:role/eks-node-group-role #put the arn of node role which is created in the cloudformation stack.
```
Run the following command to create nodegroup:

```bash
eksctl create nodegroup -f nodegroup.yml
```

### 5. Install karpenter Controller using Helm

```bash

helm upgrade --install karpenter oci://public.ecr.aws/karpenter/karpenter --version "${KARPENTER_VERSION}" --namespace "${KARPENTER_NAMESPACE}" --create-namespace \
  --set "settings.clusterName=${CLUSTER_NAME}" \
  --set "settings.interruptionQueue=${CLUSTER_NAME}" \
  --set controller.resources.requests.cpu=1 \
  --set controller.resources.requests.memory=1Gi \
  --set controller.resources.limits.cpu=1 \
  --set controller.resources.limits.memory=1Gi \
  --wait
```
- **Description:** The Helm command sets up the karpenter Controller(pod). 

---

Before jumpimg to next step make sure that your subnets and security groups associated with nodegroups have this tag `key= karpenter.sh/discovery, Value=my-eks` 
### 6. Create Nodepool

Create a `nodepool.yml` file. A node pool is a grouping of nodes (virtual machines or instances) within a Kubernetes cluster that share common configuration and are managed as a single entity. Node pools make it easier to manage and scale nodes in a cluster by applying consistent policies, such as instance type, auto-scaling settings, and labels.

```yaml
# This example NodePool will provision general purpose instances
---
apiVersion: karpenter.sh/v1
kind: NodePool
metadata:
  name: general-purpose
  namespace: kube-system
  annotations:
    kubernetes.io/description: "General purpose NodePool for generic workloads"
spec:
  template:
    spec:
      requirements:
        - key: kubernetes.io/arch
          operator: In
          values: ["amd64"]
        - key: kubernetes.io/os
          operator: In
          values: ["linux"]
        - key: karpenter.sh/capacity-type
          operator: In
          values: ["spot"]
        - key: karpenter.k8s.aws/instance-category
          operator: In
          values: ["t", "m"]
        - key: karpenter.k8s.aws/instance-generation
          operator: Gt
          values: ["2"]         #instance generation 2 means latest
      nodeClassRef:
        group: karpenter.k8s.aws
        kind: EC2NodeClass
        name: my-NC
---
apiVersion: karpenter.k8s.aws/v1
kind: EC2NodeClass
metadata:
  name: 
  namespace: kube-system
  annotations:
    kubernetes.io/description: "General purpose EC2NodeClass for running Amazon Linux 2 nodes"
spec:
  role: "KarpenterNodeRole-my-eks" # replace with your cluster name
  subnetSelectorTerms:
    - tags:     #make sure these tags are present in your subnets and security groups.
        karpenter.sh/discovery: "my-eks" # replace with your cluster name
  securityGroupSelectorTerms:
    - tags:
        karpenter.sh/discovery: "my-eks" # replace with your cluster name
  amiSelectorTerms:
    - id: ami-00cb3b04f480efdcf
    - id: ami-04f591a6fd6a33af8
  amiFamily: AL2
```
Create the nodegroup by using following command:

```bash
eksctl create nodepool -f nodepool.yml

```


### 7. Test Your karpenter
- Create the nginx deployment with 200 replicaes you will notice that new node will be created. You can scale up and scale down the nodes by changing the values of replicas.

```bash
create deploy nginx --replicas=200 --image=nginx
```
