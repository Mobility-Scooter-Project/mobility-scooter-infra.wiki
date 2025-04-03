# Mobility Scooter Project Infrastructure
This repo is where all infrastructure bootstrapping is hosted for the Mobility Scooter Project being conducted at Cal Poly Pomona, led by Dr. Tingten Chen. The goal of this is to eventually enable a self-service model for new and existing teams within the project.

## Architecture Diagram
![MSWA CICD drawio](https://github.com/user-attachments/assets/9de8c9d3-b22e-4247-b40b-f95de0c77ea0)

## Administration
In order to obtain credentials for bootstrapping the cluster, login to [Jetstream Cloud](https://js2.jetstream-cloud.org) and create new appliaction credentials under Identity -> Application Credentials. These must contain the **load-balancer_member, reader, member** roles. Save your credentials as either a clouds.yaml file, or an opensh.rc file. Copy these credentials over to `terraform/.env` and `cluster/base/openstack/cloud.conf` respectively. `.example` files are also provided to showcase naming conventions and required values.

### Commands
After you have installed cdktf, and ran `pnpm/npm/bun i`, use the following commands to deploy and manage our main Kubernetes cluster. 
**Note:** These commands only work in the `terraform` directory.

To generate Terraform provider types:
```sh
cdktf provider get
```

To deploy the cluster:
```
cdktf deploy
```
This will produce a `cluster.config` file in the root directory of the repository. Running `export KUBECONFIG=cluster.config` in the root directory will enable you to run `kubectl` commands against the cluster from your local machine.

To tear down the cluster:
```
cdktf destroy
```
## Openstack
Openstack is an open-source cloud provider that is hosted by Jetstream. They provide infrastructure-as-a-service (Iaas) via the following subservices:
- Nova (Compute)
- Neutron (Networking)
- Designate (DNS)
- Octavia (Load Balancer)
- Barbican (Key Management)
- Swift (Object Storage)
- ...and [many more](https://docs.openstack.org/ocata/admin-guide/common/get-started-openstack-services.html)

### Openstack Cloud Controller (OCCM)
A cloud controller is Kubernetes resource that manages other resources within the cloud the cluster is hosted on. In our case, the controller creates a Load Balancer, Floating Ip, and Security Group Rules on Neutron for every `LoadBalancer` Service exposed by our cluster. The docs for the controller can be found [here](https://github.com/kubernetes/cloud-provider-openstack/tree/master/docs/openstack-cloud-controller-manager).

## Terraform
Terraform is an infrastructure-as-code (IaC) tool used to create replicatable environments. "Providers" are external facets for terraform to hook into and create resources, similar to the OCCM. Any changes to the code are then reflected in the environment, also known as the state. At the time of writing, are state is stored locally (also known as a state backend), meaning you will encounter errors if you attempt to change the state on a different machine than the one the cluster is deployed on. Addressing this is planned for the future.

### Terraform Cloud Development Kit (CDKTF)
Terraform code is natively written in Hashicorp Configuration Language (HCL), which is difficult to read and integrate advanced scripting capabilities with. Luckily, Hashicorp released a cloud development kit which allows us to write code that is transpiled into HCL. This repo was initially setup to service the Mobility Scooter Web App, and Typescript was chosen for better visibility given the stack that team is currently using. 

## Why Kubernetes
Kubernetes was chosen given our restraints with an extremely limited number of floating ips, security group rules and a decent amount of compute credits. Kubernetes excels at handling variable workloads that only require one external ip, and also has platform-as-a-service (PaaS) capabilities.

## k3s
[k3s](https://docs.k3s.io/) is a lightweight distribution of Kubernetes that is simple to install, and consumes very little vCPU and RAM. K3s was chosen for its ability to run both a control plane and worker nodes on the same machine, meaning we can achieve high availability with only 3 `m3.small` compute instances. 

### Traefik
[Traefik](https://doc.traefik.io/traefik/) is an ingress router, meaning it controls incoming traffic within the cluster, and is installed by default with k3s. It is exposed as a Load Balancer Service that is assigned a floating ip and security group rules by the OCCM.

### cert-manager
[cert-manager](https://cert-manager.io/docs/) is a tool for managing TLS certificates issued to the cluster. Every service that can be served over HTTPS will eventually be served over HTTPS.

### external-dns & Designate Webhook
(external-dns)[https://kubernetes-sigs.github.io/external-dns/latest/] is a controller for managing DNS records. It used to maintain an Open Stack provider, but it has been deprecated. The [Designate Webhook](https://github.com/inovex/external-dns-openstack-webhook) helm chart creates a custom webhook provider for ExternalDNS that monitors `Ingress` resources and assigns domains specified via an annotation. 

### Keycloack
[Keycloak](https://www.keycloak.org/documentation) is an open-source SAML and OAuth 2.0 server that ships with a dashboard that is available at: https://keycloak.cis240470.projects.jetstream-cloud.org

### Headlamp
[Headlamp](https://headlamp.dev/docs/latest/) is a light-weight cluster monitoring UI that is used primarily to monitor the CPU and RAM usage of each node in the cluster. It can be viewed at: http://dashboard.cis240470.projects.jetstream-cloud.org/c/main/token

### ArgoCD
[ArgoCD](https://argo-cd.readthedocs.io/en/stable/) is a continous deployment tool that watches changes in a git repository and updates the cluster appropriately. This will primarily enable self service in the future. The dashboard can be viewed here: https://argocd.cis240470.projects.jetstream-cloud.org