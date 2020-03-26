[ITP 2020-03-25]

## Why Rancher K3s

1) [Why use K3s](https://k3s.io/) 

2) To permit fast development, deployment & destruction we should be using containers [See {link to be advised} for that discussion](https://github.com/leonardocastanodiaz/terraform-wordpress-ec2/wiki/Home) Kubernetes (K8s) is the defacto platform for orchestrating containers but it is resource hungry.  Running on no cost local computers is difficult but not impossible (See [Install Minikube](https://kubernetes.io/docs/tasks/tools/install-minikube/)) but that solution does not support multi-master High Availability (HA) solutions that should be used for production environments.

    K3s does support HA set-ups and is a lightweight version of K8s.  It has all the functionality of K8s but the lightweight nature of the binary allows local set-ups, even using HA, multi-master configurations. 

