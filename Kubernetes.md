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
- [Kubernetes NodePort vs LoadBalancer vs Ingress? When should I use what?](https://medium.com/google-cloud/kubernetes-nodeport-vs-loadbalancer-vs-ingress-when-should-i-use-what-922f010849e0) ⭐
- [How to Make the Most of Kubernetes Environment Variables](https://release.com/blog/kubernetes-environment-variables)
- [Kubernetes equivalent of env-file in Docker](https://stackoverflow.com/questions/33478555/kubernetes-equivalent-of-env-file-in-docker)
- [Managing Secrets using Configuration File](https://kubernetes.io/docs/tasks/configmap-secret/managing-secret-using-config-file/)
- [Define Dependent Environment Variables](https://kubernetes.io/docs/tasks/inject-data-application/define-interdependent-environment-variables/) ⭐
- [Define Environment Variables for a Container](https://kubernetes.io/docs/tasks/inject-data-application/define-environment-variable-container/)
- [Understanding Kubernetes services & ingress networking](https://www.cortex.io/post/understanding-kubernetes-services-ingress-networking) ⭐
- [Combining Ingress Controllers and External Load Balancers with Kubernetes](https://traefik.io/blog/combining-ingress-controllers-and-external-load-balancers-with-kubernetes/)
- [Configure SSL certificate with cert-manager on Kubernetes](https://blog.knoldus.com/configure-ssl-certificate-with-cert-manager-on-kubernetes/)
- [Installing Cert manager with Helm](https://cert-manager.io/docs/installation/helm/)
- [SelfSigned Cert with Cert Manager](https://cert-manager.io/docs/configuration/selfsigned/)
- [Using a Network Load Balancer with the NGINX Ingress Controller on Amazon EKS](https://aws.amazon.com/blogs/opensource/network-load-balancer-nginx-ingress-controller-eks/) ⭐
- [What is a Kubernetes Ingress Controller, and How is it Different from a Kubernetes Ingress?](https://traefik.io/glossary/kubernetes-ingress-and-ingress-controller-101/) ⭐
- [Using NGINX or NGINX Plus as the Ingress Controller for Amazon Elastic Kubernetes Services](https://docs.nginx.com/nginx/deployment-guides/amazon-web-services/ingress-controller-elastic-kubernetes-services/)
- [ConfigMaps - Docs](https://kubernetes.io/docs/concepts/configuration/configmap/) ⭐
- [Secrets - Docs](https://kubernetes.io/docs/concepts/configuration/secret/) ⭐
- [Distribute Credentials Securely Using Secrets - Docs](kubernetes.io/docs/tasks/inject-data-application/distribute-credentials-secure/) ⭐⭐
- [Configure a Pod to Use a ConfigMap - Docs](https://kubernetes.io/docs/tasks/configure-pod-container/configure-pod-configmap/) ⭐⭐
- [Kubernetes–Override an appsettings.json file in an ASP.NET Core app through ConfigMaps](https://bartwullems.blogspot.com/2021/03/kubernetesoverride-appsettingsjson-file.html)
- [Kubernetes - Reload your ASP.NET Core configuration when a configmap changes–DOTNET_USE_POLLING_FILE_WATCHER](https://bartwullems.blogspot.com/2022/12/kubernetes-reload-your-aspnet-core.html)
- [Hot-Reload .NET Configuration in Kubernetes with ConfigMaps](https://www.thorsten-hans.com/hot-reload-net-configuration-in-kubernetes-with-configmaps/) ⭐⭐
- [Managing Resources](https://kubernetes.io/docs/concepts/cluster-administration/manage-deployment/) ⭐
- [How to use environment variables in a Kubernetes manifest](https://blog.8bitbuddhism.com/2022/11/12/how-to-use-environment-variables-in-a-kubernetes-manifest/) ⭐⭐
- [How to quickly replace environment variables in a file](https://skofgar.ch/dev/2020/08/how-to-quickly-replace-environment-variables-in-a-file/) ⭐
- [Using envsubst to Merge Environment Variables into Config Files](https://nickjanetakis.com/blog/using-envsubst-to-merge-environment-variables-into-config-files)
- [Service](https://kubernetes.io/docs/concepts/services-networking/service/) ⭐
- [Pods](kubernetes.io/docs/concepts/workloads/pods/)
- [Ingress](https://kubernetes.io/docs/concepts/services-networking/ingress/)
- [Annotations](https://kubernetes.io/docs/concepts/overview/working-with-objects/annotations/)
- [Labels and Selectors](https://kubernetes.io/docs/concepts/overview/working-with-objects/labels/) ⭐
- [Field Selectors](https://kubernetes.io/docs/concepts/overview/working-with-objects/field-selectors/) ⭐
- [Recommended Labels](https://kubernetes.io/docs/concepts/overview/working-with-objects/common-labels/) ⭐
- [Well-Known Labels, Annotations and Taints](https://kubernetes.io/docs/reference/labels-annotations-taints/)
- [Using labels effectively](https://kubernetes.io/docs/concepts/cluster-administration/manage-deployment/#using-labels-effectively)
- [Why K8s deployments need `matchLabels` keyword](https://rpadovani.com/kubernetes-deployments)
- [The Guide to Kubernetes Labels](https://blog.kubecost.com/blog/kubernetes-labels/) ⭐⭐
- [Kubernetes Error Codes: Field Is Immutable](www.datree.io/resources/kubernetes-error-codes-field-is-immutable)
- [Use Port Forwarding to Access Applications in a Cluster](https://kubernetes.io/docs/tasks/access-application-cluster/port-forward-access-application-cluster/)
- [Difference between kubectl port-forwarding and NodePort service](https://stackoverflow.com/questions/61032945/difference-between-kubectl-port-forwarding-and-nodeport-service)
- [Configure Liveness, Readiness and Startup Probes](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/) ⭐

## Notes
- kubernetes supports `substitute` and `replace` environment variable in kubernetes resource files but it only works for [env](https://kubernetes.io/docs/tasks/inject-data-application/define-interdependent-environment-variables/) section of our resource, actually we can use `$(VAR_NAME)` in the `value` of `env` attribute in the resource file. but we want to use environment variables in all attribute so we use [`envsubst`](https://skofgar.ch/dev/2020/08/how-to-quickly-replace-environment-variables-in-a-file/) approach. Then define these [`environment variables`](https://skofgar.ch/dev/2020/08/how-to-quickly-replace-environment-variables-in-a-file/) either by defining them in the `shell session` (will destroy after closing shell) or save them to a file (e.g. `.env`)
``` bash
export SERVER_URL=https://gitlab.com/test
export USER_NAME=foo_user
export USER_PASSWORD=test
```
then loading them into your `current shell session` by using `source .env`, then our resource will substitute with `envsubst < input.tmpl > output.text` (it is also possible to write your substitution to a new file). It is possible to pipe the output into other commands like `less` or `kubectl` for Kubernetes for example `envsubst < deploy.yml | kubectl apply -f -`.
- `load balancer` service type for choosing one node on the cluster and connect to node port on the cluster node, if we want for each service in our node create a separated load balancer service type it should allocate separate ip for that and with this ip connect to a node port on the cluster and then connect to internal service and container and it is expensive.
- if we have to add one more service to our node and access it from another URL. In this case, we will have to add another load balancer to our cluster. This means that each service exposed with a LoadBalancer will get its own IP address and we will have to pay for each of these load balancers which can be quite expensive.
- Ingress is not actually a type of service. Instead, it is an entry point that sits in front of multiple services in the cluster. It can be defined as a collection of routing rules that govern how external users access services running inside a Kubernetes cluster.
- we use `traefik` behind a `load balancer` service type, for load balancing between nodes and then use ingress for route traefik internal to each node 
- According to the [Kubernetes documentation](https://kubernetes.io/docs/concepts/cluster-administration/manage-deployment/), it is recommended to put resources related to the same microservice or application tier into the same file[1]. This helps in organizing and managing resources more efficiently. It also makes it easier to understand and maintain the configuration files.
- we [can skip](https://blog.kubecost.com/blog/kubernetes-labels/#1-learn-the-syntax-properly) the company.com `prefix` if we don’t intend to `distribute` our resources outside of our company (as long as we don’t expect a `naming conflict` with another third-party package installed in our environment using the `same label` without a `prefix`).
- we can visualize and manage Kubernetes objects with more tools than kubectl and the dashboard. A common set of labels allows tools to work interoperably, describing objects in a common manner that all tools can understand.
- Shared labels and annotations share a common prefix: `app.kubernetes.io`. Labels `without` a prefix are `private` to users. The shared prefix ensures that shared labels do not `interfere` with `custom user labels`.
- The `.spec.selector` field in deployment defines how the created ReplicaSet finds which Pods to `manage`. In this case, we use set-based label selector to select matchLabels labels, and finding pods for these labels (pods labels defined in the pod `template` section) 
- matchLabels is a Set-based label selector
- `matchLabels` is a map of {key,value} pairs. A single {key,value} in the matchLabels map is equivalent to an element of `matchExpressions``, whose key field is "key", the operator is "In", and the values array contains only "value".
- find resources with label selector `kubectl get pods -l environment=production,tier=frontend`
- `kubectl port-forward` allows using resource name, such as a `pod name` or `service name`, and forwards its port to `local port` or actually `http://127.0.0.1:<Forward_Port>` or `http://localhost:<Forward_Port>` or localhost ping -> `[::1]:<Forward_Port>`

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