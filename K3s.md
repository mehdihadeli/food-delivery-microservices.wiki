
## Articles
- [Quick-Start Guide](https://docs.k3s.io/quick-start)
- [Organizing Cluster Access Using kubeconfig Files](https://kubernetes.io/docs/concepts/configuration/organize-cluster-access-kubeconfig/)
- [Installation Configuration Options](https://docs.k3s.io/installation/configuration) ⭐
- [K3s Configuration with Yaml file instead of passing CLI arguments](https://docs.k3s.io/installation/configuration#configuration-file) ⭐
- [K3s Server Configuration](https://docs.k3s.io/reference/server-config) ⭐
- [K3s Agent Configuration](https://docs.k3s.io/reference/agent-config)
- [Advanced Options and Configuration](https://docs.k3s.io/advanced)
- [Networking - CoreDNS, Traefik Ingress controller, Klipper Load Balancer(ServiceLB) ](https://docs.k3s.io/networking) ⭐
- [Helm and K3s](https://docs.k3s.io/helm) ⭐
- [Installing Helm](https://helm.sh/docs/intro/install/)
- [Cluster Access](https://docs.k3s.io/cluster-access) ⭐
- [`/etc/rancher/k3s/k3s.yaml` is world readable](https://github.com/k3s-io/k3s/issues/389) ⭐⭐
- [How to migrate from Helm v2 to Helm v3](https://helm.sh/blog/migrate-from-helm-v2-to-helm-v3/)
- [Stopping K3s](https://docs.k3s.io/upgrades/killall)
- [Restarting K3s](https://docs.k3s.io/upgrades/manual#restarting-k3s)
- [Kubernetes Dashboard](https://docs.k3s.io/installation/kube-dashboard)
- [Deploy and Access the Kubernetes Dashboard](https://kubernetes.io/docs/tasks/access-application-cluster/web-ui-dashboard/)
- [Install And Configure Traefik Proxy with Helm](https://traefik.io/blog/install-and-configure-traefik-with-helm/) 
- [Use the Helm Chart](https://doc.traefik.io/traefik/getting-started/install-traefik/#use-the-helm-chart) ⭐
- [Traefik & Kubernetes](https://doc.traefik.io/traefik/providers/kubernetes-ingress/) ⭐
- [Quick Start Traefik](https://doc.traefik.io/traefik/getting-started/quick-start-with-kubernetes/) ⭐
- [How to deploy Traefik Ingress Controller on Kubernetes using Helm](https://platform9.com/learn/v1.0/tutorials/traefik-ingress) ⭐
- [How to view status of a service on Linux using systemctl](https://www.cyberciti.biz/faq/systemd-systemctl-view-status-of-a-service-on-linux/)
- [Set environment variable in Windows and WSL Linux in terminal](https://dev.to/kapilgorve/set-environment-variable-in-windows-and-wsl-linux-in-terminal-3mg4)
- [How to Set Environment Variables in Linux](https://phoenixnap.com/kb/linux-set-environment-variable)
- [In Ubuntu WSL, how can you store permanent environment variables?](https://stackoverflow.com/questions/65258771/in-ubuntu-wsl-how-can-you-store-permanent-environment-variables)
- [Why doesn't .bashrc run automatically?](https://apple.stackexchange.com/questions/12993/why-doesnt-bashrc-run-automatically) ⭐
- [Setting up your own K3S home cluster](https://www.fullstaq.com/knowledge-hub/blogs/setting-up-your-own-k3s-home-cluster) ⭐⭐
- [WARNING: Kubernetes configuration file is group/world-readable](https://github.com/helm/helm/issues/9115) ⭐⭐
- [Configure SSL certificate with cert-manager on Kubernetes](https://blog.knoldus.com/configure-ssl-certificate-with-cert-manager-on-kubernetes/)
- [Installing Cert manager with Helm](https://cert-manager.io/docs/installation/helm/)
- [Metallb INSTALLATION](https://metallb.universe.tf/installation/)
- [Metallb Layer 2 Configuration](https://metallb.universe.tf/configuration/#layer-2-configuration)
- [Accessing network applications with WSL](https://learn.microsoft.com/en-us/windows/wsl/networking)
- [How to access host ip and port?](https://github.com/microsoft/WSL/issues/1032)
- [Fully Automated K3S etcd High Availability Install](https://docs.technotim.live/posts/k3s-etcd-ansible/)
- [Configuring Traefik 2 Ingress for Kubernetes](https://docs.technotim.live/posts/k3s-traefik-rancher/)

## Videos
- [The FASTEST Way to run Kubernetes at Home - k3s Ansible Automation](https://www.youtube.com/watch?v=CbkEWcUZ7zM)
- [High Availability Rancher on a Kubernetes Cluster](https://www.youtube.com/watch?v=APsZJbnluXg)
- [HIGH AVAILABILITY k3s (Kubernetes) in minutes!](https://www.youtube.com/watch?v=UoOcLXfa8EU)


## K3s Notes
- A [kubeconfig](https://kubernetes.io/docs/concepts/configuration/organize-cluster-access-kubeconfig/) file will be written to `/etc/rancher/k3s/k3s.yaml` and the `kubectl` installed by `K3s` will automatically use it.
- By default, `kubectl` looks for a file named `config` in the `$HOME/.kube` directory. You can specify other kubeconfig files by setting the `KUBECONFIG` environment variable or by setting the `--kubeconfig` flag.
- installing traefik with k3s with k3s `[ServiceLB (Klipper Load Balancer)](https://docs.k3s.io/networking#service-load-balancer)` load-balancer or install [traefik helm](https://doc.traefik.io/traefik/getting-started/install-traefik/#use-the-helm-chart) manually and install metallb for load-balancing 
- When we install traefik manullay with metallb as load-balancer for load-balancer, metallb reserved ips are not accessible outside of `wsl` because our wsl only accessible with its public ip `wsl hostname -I`, but by installing traefik and k3s load-balancer `[ServiceLB (Klipper Load Balancer)](https://docs.k3s.io/networking#service-load-balancer)` this problem will solve with assigning `wsl hostname -I` ip to load-balancer service type and traefik because this is ip of our wsl and it is accessible from the windows
- traefik helm install as default in k3s but for activating dashboard we should define a [custom HelmChartConfig](https://docs.k3s.io/helm#customizing-packaged-components-with-helmchartconfig) for traefik helm, also we can install traefik ingress [manually with helm](https://doc.traefik.io/traefik/getting-started/install-traefik/#use-the-helm-chart) by disable installing with installation scrip in yaml configuration with `disable: "traefik"`. traefik ingress controller as default is behind of a `external load-balancer` service type, if we use could provider, cloud load-balancer service type else we should install `metallb` else this service type will be pending (we can use its created node-port because each load-balancer service type creates a node-port on each cluster internally), with both approach manually or installing with k3s will create a `load-balancer` service type so if we don't have a load-balancer like `metallb` traefik service status in `EXTERNAL-IP` section will be `Pending`
- If the [ServiceLB](https://docs.k3s.io/networking#how-the-service-lb-works) Pod runs on a node that has an `external IP` configured, the node's external IP is populated into the Service's status.loadBalancer.ingress address list. Otherwise, the node's internal IP is used. we can see detail of external and internal ip cluster node with `kubectl get nodes -o wide` and for k3s with one cluster external ip is empty.
``` bash
NAME    STATUS   ROLES                       AGE    VERSION        INTERNAL-IP      EXTERNAL-IP  
mehdi   Ready    control-plane,etcd,master   2d5h   v1.25.6+k3s1   172.21.-.-   <none>        
```
- It is possible to expose multiple load-balancer Services type on the [same node](https://docs.k3s.io/networking#how-the-service-lb-works), as long as they use `different ports`.
- If you try to create a `LoadBalancer Service` that listens on port `80`, the ServiceLB will try to find a `free host` (cluster node internal ip) in the cluster for port `80`. If no host with that port is available, the LB will remain `Pending`, so in this case we should use different port on the host for load-balancer service type.
- we [setup Cert-Manager](https://cert-manager.io/docs/installation/helm/) as certificate manager
- setup rancher as cluster management
- According to the [Kubernetes documentation](https://kubernetes.io/docs/concepts/cluster-administration/manage-deployment/), it is recommended to put resources related to the same microservice or application tier into the same file[1]. This helps in organizing and managing resources more efficiently. It also makes it easier to understand and maintain the configuration files.

## Tools
- [https://github.com/alexellis/k3sup](https://github.com/alexellis/k3sup)
- [https://github.com/traefik/traefik-helm-chart](https://github.com/traefik/traefik-helm-chart)
- [https://github.com/k3s-io/helm-controller/](https://github.com/k3s-io/helm-controller/)
- [https://github.com/shayne/go-wsl2-host](https://github.com/shayne/go-wsl2-host)
- [https://github.com/techno-tim/k3s-ansible](https://github.com/techno-tim/k3s-ansible)