Welcome to the Kubernetes wiki!

This document provides the architecture of Kubernetes. 

In a Kubernetes cluster, there is one master node and several worker nodes. The master node hosts the Kubernetes control plane and manages the cluster, including scheduling and scaling applications and maintaining the state of the cluster. The API server is a main component on the master node that Kubernetes CLI talks to when creating Kubernetes resources or managing the cluster. The worker nodes are responsible for running the containers and executing Docker containers.

**Master Node **

API Server: Heart of Kubernetes. Basically, Exposes the Kubernetes API and takes all the request from external world.  All the request has to pass through API Server. It generally validates requests received and then forwards them to other processes. API Server to inform what needs to be done like creating pods or deleting pods etc.

Scheduler: It schedules the component on Kubernetes, like scheduling a pod or resources on node. When API Server receives a request for Scheduling Pods then the request is passed on to the Scheduler. It intelligently decides on which node to schedule the pod for better efficiency of the cluster.

etcd : Etcd is a Kubernetes Cluster brain. It is a key-value store of a Cluster. The Cluster State Changes get stored in the etcd. It tells the Scheduler and other processes about which resources are available and about cluster state changes.

Controllers : In Kubernetes, a controller is a control loop that watches the shared state of the cluster through the API server and makes changes attempting to move the current state towards the desired state. Examples of controllers that ship with Kubernetes today are the replication controller, endpoints controller, namespace controller, and serviceaccounts controller.

Cloud Controller Manager : The cloud-controller-manager is a Kubernetes control plane component that embeds cloud-specific control logic. The cloud controller manager lets you link your cluster into your cloud provider's API, and separates out the components that interact with that cloud platform from components that only interact with your cluster. The cloud-controller-manager is structured using a plugin mechanism that allows different cloud providers to integrate their platforms with Kubernetes.


**Worker Node **

Container Runtime: A container runtime is needed to run the application containers running on pods inside a pod. For Example, Docker.

Kubelet : The kubelet is the primary "node agent" that runs on each node. Kubelet make sure pod is running and maintaining the pod state. kubelet interacts with both the container runtime as well as the Node. The kubelet works in terms of a PodSpec. A PodSpec is a YAML or JSON object that describes a pod. The kubelet takes a set of PodSpecs that are provided through various mechanisms (primarily through the apiserver) and ensures that the containers described in those PodSpecs are running and healthy.

Kube Proxy : Basically, used for networking in Kubernetes. It forwards the request from Services to the pods. It has intelligent logic to forward the request to the right pod in the worker node.


