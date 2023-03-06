# K3s
## Articles
- [Install Configuration Options](https://docs.k3s.io/installation/configuration)
- [K3s Server Configuration](https://docs.k3s.io/reference/server-config)
- [K3s Agent Configuration](https://docs.k3s.io/reference/agent-config)
- [`/etc/rancher/k3s/k3s.yaml` is world readable](https://github.com/k3s-io/k3s/issues/389)
- [Install And Configure Traefik Proxy with Helm](https://traefik.io/blog/install-and-configure-traefik-with-helm/) 
- [Use the Helm Chart](https://doc.traefik.io/traefik/getting-started/install-traefik/#use-the-helm-chart) ⭐
- [Traefik & Kubernetes](https://doc.traefik.io/traefik/providers/kubernetes-ingress/) ⭐
- [Quick Start Traefik](https://doc.traefik.io/traefik/getting-started/quick-start-with-kubernetes/) ⭐
- [How to deploy Traefik Ingress Controller on Kubernetes using Helm](https://platform9.com/learn/v1.0/tutorials/traefik-ingress) ⭐

## Tools
- [https://github.com/alexellis/k3sup](https://github.com/alexellis/k3sup)

## Notes

# Kubernetes
## Resources
- [kubectl Cheat Sheet](https://kubernetes.io/docs/reference/kubectl/cheatsheet/) ⭐
- [kubectl for Docker Users](https://kubernetes.io/docs/reference/kubectl/docker-cli-to-kubectl/)
- [kubectl-cheatsheet](https://www.bluematador.com/learn/kubectl-cheatsheet)

## Articles
- [Tools for working with Kubernetes](https://chris-ayers.com/2022/11/17/tools-for-working-with-kubernetes/)
- [A guide to swiftly managing your Kubernetes resources using K9s](https://earthly.dev/blog/managing-k8s-with-k9s/)
- [You MUST use these 6 Kubernetes Tools!!! (kubectx, kubens, kube-ps1, k9s, popeye, stern)](https://www.youtube.com/watch?v=xw3j4aNbHgQ)
- [10 Must-Have Kubernetes Tools](https://www.youtube.com/watch?v=CB79eTFbR0w)
- [the ULTIMATE kubernetes management tools comparison!](https://www.youtube.com/watch?v=R0HlJsugOAE)
- [Build a Lightweight Private Cloud with Harvester, K3s, and Traefik // Traefik Labs](https://www.youtube.com/watch?v=Lu60U2X7SYI)
- [Writing .NET Application Services for Kubernetes](https://mikehadlow.com/posts/2022-06-24-writing-dotnet-services-for-kubernetes/)
- [Series: Deploying ASP.NET Core applications to Kubernetes](https://andrewlock.net/series/deploying-asp-net-core-applications-to-kubernetes/)
- [Organizing Cluster Access Using kubeconfig Files](https://kubernetes.io/docs/concepts/configuration/organize-cluster-access-kubeconfig/)
- [Checking Kubernetes services status](https://www.ibm.com/docs/en/mvi/1.1.2?topic=environment-checking-kubernetes-services-status)
- [How to retry image pull in a kubernetes Pods?](https://stackoverflow.com/questions/40259178/how-to-retry-image-pull-in-a-kubernetes-pods)
- [Deploy and Access the Kubernetes Dashboard](https://kubernetes.io/docs/tasks/access-application-cluster/web-ui-dashboard/)
- [Checking Kubernetes services status](https://www.ibm.com/docs/en/mvi/1.1.2?topic=environment-checking-kubernetes-services-status)
- [How to retry image pull in a kubernetes Pods?](https://stackoverflow.com/questions/40259178/how-to-retry-image-pull-in-a-kubernetes-pods)
- [Deploy and Access the Kubernetes Dashboard](https://kubernetes.io/docs/tasks/access-application-cluster/web-ui-dashboard/)
- [How to set helpful aliases for Kubernetes commands in Ubuntu 20.04](https://brain2life.hashnode.dev/how-to-set-helpful-aliases-for-kubernetes-commands-in-ubuntu-2004) ⭐
- [Daily useful Kubernetes aliases](https://blog.devgenius.io/daily-useful-kubernetes-aliases-c35f7f411f39) ⭐
- [Assigning Static IP Addresses in WSL2](https://gist.github.com/wllmsash/1636b86eed45e4024fb9b7ecd25378ce)
- [How to Make the Most of Kubernetes Environment Variables](https://release.com/blog/kubernetes-environment-variables)
- [Understanding Kubernetes services & ingress networking](https://www.cortex.io/post/understanding-kubernetes-services-ingress-networking) ⭐

## Tools
- [https://github.com/telepresenceio/telepresence](https://github.com/telepresenceio/telepresence)
- [https://github.com/garden-io/garden](https://github.com/garden-io/garden)
- [https://github.com/kubernetes-sigs/kustomize](https://github.com/kubernetes-sigs/kustomize)

## Videos
- [Local Kubernetes Development with Telepresence](https://www.youtube.com/watch?v=k0C2M8_8olg)
- [Building Microservice Systems Without Cooking Your Laptop](https://www.youtube.com/watch?v=7bMWqlXF6C0)
- [Getting started with Garden Part1](https://www.youtube.com/watch?v=3gMJWGV0WE8)
- [See Garden.io in Action | Platform Demo](https://www.youtube.com/watch?v=M4uHHIoi6hs)

## Notes
- `load balancer` service type for choosing one node on the cluster and connect to node port on the cluster node, if we want for each service in our node create a separated load balancer service type it should allocate separate ip for that and with this ip connect to a node port on the cluster and then connect to internal service and container and it is expensive.
- if we have to add one more service to our node and access it from another URL. In this case, we will have to add another load balancer to our cluster. This means that each service exposed with a LoadBalancer will get its own IP address and we will have to pay for each of these load balancers which can be quite expensive.
- Ingress is not actually a type of service. Instead, it is an entry point that sits in front of multiple services in the cluster. It can be defined as a collection of routing rules that govern how external users access services running inside a Kubernetes cluster.
- we use `traefik` behind a `load balancer` service type, for load balancing between nodes and then use ingress for route traefik internal to each node, now we can connect to loadbalancer ip or dns (with set in hosts) file and load balance between nodes and connect to node port choose node and then connect traefik ingress pod and route with our domain 
## Samples
- [https://github.com/baotoq/micro-commerce](https://github.com/baotoq/micro-commerce/tree/master/deploy/k8s)
- [https://github.com/thangchung/shopping-cart-k8s](https://github.com/thangchung/shopping-cart-k8s)
- [https://github.com/twzhangyang/RestAirline](https://github.com/twzhangyang/RestAirline/tree/master/k8s)
- [https://github.com/microservices-demo/microservices-demo](https://github.com/microservices-demo/microservices-demo/tree/master/deploy/kubernetes)
- [https://github.com/vany0114/microservices-dotnetcore-docker-sf-k8s](https://github.com/vany0114/microservices-dotnetcore-docker-sf-k8s)
- [https://github.com/thangchung/shopping-cart-k8s](https://github.com/thangchung/shopping-cart-k8s)
- [https://github.com/ContainerSolutions/k8s-deployment-strategies](https://github.com/ContainerSolutions/k8s-deployment-strategies)
- [https://github.com/arashkaffamanesh/practical-kubernetes-problems](https://github.com/arashkaffamanesh/practical-kubernetes-problems)
- [https://github.com/vietnam-devs/coolstore-microservices/deploys](https://github.com/vietnam-devs/coolstore-microservices/tree/main/deploys)
- [https://github.com/mikehadlow/NetOnKubernetes](https://github.com/mikehadlow/NetOnKubernetes)
- [https://github.com/stefanprodan/podinfo](https://github.com/stefanprodan/podinfo)
- [https://github.com/fluxcd/flux2-kustomize-helm-example](https://github.com/fluxcd/flux2-kustomize-helm-example)
- [https://github.com/WolfgangOfner/MicroserviceDemo](https://github.com/WolfgangOfner/MicroserviceDemo)

# Kustomize
## Articles
- [Kubernetes: Merge Multiple YAML Files Into One](https://levelup.gitconnected.com/kubernetes-merge-multiple-yaml-into-one-e8844479a73a)
- [Kubernetes: Change base YAML config for different environments prod/test using Kustomize](https://levelup.gitconnected.com/kubernetes-change-base-yaml-config-for-different-environments-prod-test-6224bfb6cdd6)
- [Managing kubernetes environments with kustomize](https://lundbird.medium.com/managing-kubernetes-environments-with-kustomize-ab3ab819d079)

## Videos
- [Getting started with Kustomize tool for Kubernetes](https://www.youtube.com/watch?v=ASK6p2r-Yrk)
- [Simplify Kubernetes YAML with Kustomize](https://www.youtube.com/watch?v=5gsHYdiD6v8)

## Samples
- [https://github.com/marcel-dempers/docker-development-youtube-series/tree/master/kubernetes/kustomize](https://github.com/marcel-dempers/docker-development-youtube-series/tree/master/kubernetes/kustomize)
- [https://github.com/fluxcd/flux2-kustomize-helm-example](https://github.com/fluxcd/flux2-kustomize-helm-example)

# Helm
## Articles
- [Getting Started With Helm 3](https://www.thorsten-hans.com/getting-started-with-helm3/)

## Videos
- [Introduction to Helm | Kubernetes Tutorial | Beginners Guide](https://www.youtube.com/watch?v=5_J7RWLLVeQ)
- [Package Management with Helm // Kubernetes Tutorial](https://www.youtube.com/watch?v=zka4lJbA-y4)
- [What is Helm in Kubernetes? Helm and Helm Charts explained](https://www.youtube.com/watch?v=-ykwb1d0DXU)
- [Helm vs Kustomize - The Fight Between Templating and Patching in Kubernetes](https://www.youtube.com/watch?v=ZMFYSm0ldQ0)

## Samples
- [komodorio/helm-dashboard](https://github.com/komodorio/helm-dashboard) - The missing UI for Helm - visualize your releases
- [https://github.com/okteto/movies-with-helm](https://github.com/okteto/movies-with-helm)
- [https://github.com/fluxcd/flux2-kustomize-helm-example](https://github.com/fluxcd/flux2-kustomize-helm-example)
- [https://github.com/dotnet-architecture/eShopOnContainers/tree/dev/deploy/k8s/helm](https://github.com/dotnet-architecture/eShopOnContainers/tree/dev/deploy/k8s/helm)
- [https://github.com/thinktecture-labs/cloud-native-sample](https://github.com/thinktecture-labs/cloud-native-sample)