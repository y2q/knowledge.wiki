## AWS
* 参考https://docs.aws.amazon.com/eks/latest/userguide/getting-started.html

## Aliyun

### Master

#### 安装操作系统
CentOS 7.4

#### 初始化服务器
参见 [服务器管理规范](server_mgmt_rules) 完成服务器初始化
<pre>
systemctl disable firewalld.service
systemctl stop firewalld.service

# vim /etc/selinux/config
SELINUX=disabled
</pre>

#### 安装 nginx
* yum install nginx -y
* 配置日志到 /data/tools/nginx/log/
* systemctl enable nginx
* systemctl start nginx

#### 安装 etcd
* yum install etcd -y
* vim /etc/etcd/etcd.conf
<pre>
ETCD_DATA_DIR="/var/lib/etcd/default.etcd"
ETCD_LISTEN_PEER_URLS="http://0.0.0.0:2380"
ETCD_LISTEN_CLIENT_URLS="http://0.0.0.0:2379"
ETCD_NAME="lpdmaster01"
ETCD_INITIAL_ADVERTISE_PEER_URLS="http://lpdmaster01:2380"
ETCD_ADVERTISE_CLIENT_URLS="http://lpdmaster01:2379"
ETCD_INITIAL_CLUSTER="lpdmaster01=http://lpdmaster01:2380,lpdmaster02=http://lpdmaster02:2380,lpdmaster03=http://lpdmaster03:2380"
ETCD_INITIAL_CLUSTER_TOKEN="123456"
ETCD_INITIAL_CLUSTER_STATE="new"
</pre>
* systemctl enable etcd
* systemctl start etcd
* etcdctl cluster-health
* etcdctl member list

#### 安装 flannel
* yum install flannel -y
* vim /etc/sysconfig/flanneld
<pre>
FLANNEL_ETCD_ENDPOINTS="http://lpdmaster01:2379,http://lpdmaster02:2379,http://lpdmaster03:2379"
FLANNEL_ETCD_PREFIX="/atomic.io/network"
FLANNEL_OPTIONS="-iface eth0"
</pre>
* etcdctl set /atomic.io/network/config '{"Network": "192.168.0.0/16"}'
* systemctl enable flanneld
* systemctl start flanneld

#### 安装 kubernetes-master
* yum install kubernetes-master -y
* vim /etc/kubernetes/config
<pre>
KUBE_LOGTOSTDERR="--logtostderr=true"
KUBE_LOG_LEVEL="--v=0"
KUBE_ALLOW_PRIV="--allow-privileged=false"
KUBE_MASTER="--master=http://127.0.0.1:8080"
</pre>
* vim /etc/kubernetes/apiserver
<pre>
KUBE_API_ADDRESS="--insecure-bind-address=0.0.0.0"
KUBE_API_PORT="--port=8080"
KUBELET_PORT="--kubelet-port=10250"
KUBE_ETCD_SERVERS="--etcd-servers=http://lpdmaster01:2379,http://lpdmaster02:2379,http://lpdmaster03:2379"
KUBE_SERVICE_ADDRESSES="--service-cluster-ip-range=10.254.0.0/16"
KUBE_ADMISSION_CONTROL=""
KUBE_API_ARGS=""
</pre>
* vim /etc/kubernetes/controller-manager
<pre>
KUBE_CONTROLLER_MANAGER_ARGS=""
</pre>
* vim /etc/kubernetes/scheduler
<pre>
KUBE_SCHEDULER_ARGS=""
</pre>
* systemctl enable kube-apiserver
* systemctl enable kube-controller-manager
* systemctl enable kube-scheduler
* systemctl start kube-apiserver
* systemctl start kube-controller-manager
* systemctl start kube-scheduler

### Nodes

#### 安装操作系统
CentOS 7.4

#### 初始化服务器
参见 [服务器管理规范](server_mgmt_rules) 完成服务器初始化
<pre>
systemctl disable firewalld.service
systemctl stop firewalld.service

# vim /etc/selinux/config
SELINUX=disabled
</pre>

#### 安装 docker
* yum install docker -y
* rmdir /var/lib/docker
* mkdir -p /data/tools/docker
* ln -s /data/tools/docker /var/lib/docker
* systemctl enable docker
* systemctl start docker

#### 安装 flannel
* yum install flannel -y
* vim /etc/sysconfig/flanneld
<pre>
FLANNEL_ETCD_ENDPOINTS="http://lpdmaster01:2379,http://lpdmaster02:2379,http://lpdmaster03:2379"
FLANNEL_ETCD_PREFIX="/atomic.io/network"
FLANNEL_OPTIONS="-iface eth0"
</pre>
* systemctl enable flanneld
* systemctl start flanneld
* systemctl restart docker

#### 安装 kubernetes-node
* yum install kubernetes-node -y
* vim /etc/kubernetes/config
<pre>
KUBE_LOGTOSTDERR="--logtostderr=true"
KUBE_LOG_LEVEL="--v=0"
KUBE_ALLOW_PRIV="--allow-privileged=false"
KUBE_MASTER="--master=http://kuberneteslbs:8080"
</pre>
* vim /etc/kubernetes/kubelet
<pre>
KUBELET_ADDRESS="--address=0.0.0.0"
KUBELET_PORT="--port=10250"
KUBELET_HOSTNAME="--hostname-override=172.16.8.121" (local ip)
KUBELET_API_SERVER="--api-servers=http://kuberneteslbs:8080"
KUBELET_POD_INFRA_CONTAINER="--pod-infra-container-image=registry.access.redhat.com/rhel7/pod-infrastructure:latest"
KUBELET_ARGS=""
</pre>
* vim /etc/kubernetes/proxy
<pre>
KUBE_PROXY_ARGS="--hostname-override 172.16.8.121 --cluster-cidr 192.168.0.0/16" (cluster-cidr is flannel config)
</pre>
* systemctl enable kube-proxy
* systemctl enable kubelet
* systemctl start kube-proxy
* systemctl start kubelet

#### 其他配置
* mv /etc/docker/certs.d/registry.access.redhat.com /etc/docker/certs.d/registry.access.redhat.com.bak
* vim /etc/hosts，添加必要的域名IP映射

#### 配置 iptables 策略
* 每次服务器重启都需要重新配置 iptables 策略
<pre>
iptables -P FORWARD ACCEPT
</pre>