AWS EKS Microservices Architecture and Scaling Framework
Overview
This repository serves as a comprehensive reference architecture for deploying, securing, and scaling containerized microservices on Amazon Elastic Kubernetes Service (EKS). The project demonstrates a production-ready environment integrating automated infrastructure management, persistent storage, and multi-dimensional autoscaling.

Technical Implementation Details
1. Infrastructure and Cluster Management
Orchestration: Utilized eksctl for reproducible cluster provisioning.

Networking: Implemented AWS VPC CNI for high-performance pod networking and integrated the AWS Load Balancer Controller for Ingress management via Application Load Balancers (ALB).

2. Application Architecture
Workload: Deployed a polyglot microservices application consisting of a voting interface, result dashboard, and background workers.

Service Discovery: Configured internal communication using Kubernetes Service resources and CoreDNS.

3. Persistent Data Management
Stateful Components: Integrated the Amazon EBS CSI Driver to provide dynamic block storage for PostgreSQL and Redis databases.

Lifecycle: Managed data durability through PersistentVolume (PV) and PersistentVolumeClaim (PVC) abstractions.

4. Security and Identity (IAM)
IRSA Integration: Implemented IAM Roles for Service Accounts to enable fine-grained AWS permission management at the pod level, eliminating the need for long-lived IAM credentials within the cluster.

5. Automated Scaling and Resource Optimization
Horizontal Pod Autoscaler (HPA): Automated replica scaling based on real-time CPU utilization targets.

Vertical Pod Autoscaler (VPA): Leveraged for automated resource request/limit optimization to prevent over-provisioning.

Cluster Autoscaler (CA): Dynamic node group scaling to ensure underlying infrastructure capacity meets pod demand.

6. Observability
Monitoring Stack: Deployed Prometheus and Grafana for centralized logging and metrics visualization, enabling proactive performance tuning.

Project Structure
/cluster.yaml: Infrastructure-as-Code definition for the EKS cluster.

/deployments/: Manifests for microservices (Vote, Result, Worker).

/storage/: EBS StorageClass and PVC definitions.

/autoscaling/: HPA and VPA policy configurations.

/ingress/: ALB Ingress rules and controller setup.
