Cấu hình tài nguyên

Hostname	    OS	            IP	        RAM (tối thiểu)	CPU (tối thiểu)
k8s-master-1	Ubuntu 22.04	192.168.1.111	3G	            2
k8s-master-2	Ubuntu 22.04	192.168.1.112	3G	            2
k8s-master-3	Ubuntu 22.04	192.168.1.113	3G	            2
 
Thực hiện trên cả 3 servers

Thêm hosts

# vi /etc/hosts/
Nội dung cấu hình

192.168.1.111 k8s-master-1
192.168.1.112 k8s-master-2
192.168.1.113 k8s-master-3
 
 # echo -e "192.168.100.105 k8s-master-1n192.168.100.106 k8s-master-2n192.168.100.107 k8s-master-3" | sudo tee -a /etc/hosts

Cập nhật và nâng cấp hệ thống

# sudo apt update -y && sudo apt upgrade -y
 

Tạo user devops và chuyển sang user devops

# adduser devops
# su devops
# usermod -aG sudo devops 
# cd /home/devops
 

Tắt swap

sudo swapoff -a
sudo sed -i '/swap.img/s/^/#/' /etc/fstab
 

Cấu hình module kernel

# vi /etc/modules-load.d/containerd.conf
Nội dung sau:

overlay
br_netfilter
 
hoặc: 
# echo -e "overlaynbr_netfilter" | sudo tee /etc/modules-load.d/containerd.conf > /dev/null
Tải module kernel

# sudo modprobe overlay
# 
 

Cấu hình hệ thống mạng

# echo "net.bridge.bridge-nf-call-ip6tables = 1" | sudo tee -a /etc/sysctl.d/kubernetes.conf
# echo "net.bridge.bridge-nf-call-iptables = 1" | sudo tee -a /etc/sysctl.d/kubernetes.conf
# echo "net.ipv4.ip_forward = 1" | sudo tee -a /etc/sysctl.d/kubernetes.conf
 

Áp dụng cấu hình sysctl

# sudo sysctl --system
 

Cài đặt các gói cần thiết và thêm kho Docker

# sudo apt install -y curl gnupg2 software-properties-common apt-transport-https ca-certificates ( thấy giao diện-> chỉ cần tab-> Oke để bỏ qua )
# sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmour -o /etc/apt/trusted.gpg.d/docker.gpg
# sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
 

Cài đặt containerd

# sudo apt update -y
# sudo apt install -y containerd.io
 

Cấu hình containerd

# containerd config default | sudo tee /etc/containerd/config.toml >/dev/null 2>&1
# sudo sed -i 's/SystemdCgroup = false/SystemdCgroup = true/g' /etc/containerd/config.toml
 

Khởi động containerd

# sudo systemctl restart containerd
# sudo systemctl enable containerd
 

Thêm kho lưu trữ Kubernetes


# echo "deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.30/deb/ /" | sudo tee /etc/apt/sources.list.d/kubernetes.list 
( ver: stable-> 1.30)
# curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.30/deb/Release.key | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
 
Cài đặt các gói Kubernetes
# sudo apt update -y
( Khi thêm 1 giá trị trên hệ thống=> update lại)
# sudo apt install -y kubelet kubeadm kubectl

# sudo apt-mark hold kubelet kubeadm kubectl
( Giữ lại phiên bản khi dùng lệnh apt update)
 

 

Xem tiếp bài giảng để cài đặt K8s cluster phù hợp (xác định mô hình cụm cần cài đặt và reset cụm nếu cài không như mong muốn)

Khối lệnh reset cụm khi đã khởi tạo cụm

# sudo kubeadm reset -f
# sudo rm -rf /var/lib/etcd
# sudo rm -rf /etc/kubernetes/manifests/*
 

Mô hình đầu tiên:  1 master 2 worker

Thực hiện trên server k8s-master-1

# sudo kubeadm init
# mkdir -p $HOME/.kube
# sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
# sudo chown $(id -u):$(id -g) $HOME/.kube/config
# kubectl apply -f https://raw.githubusercontent.com/projectcalico/calico/v3.25.0/manifests/calico.yaml
( Thêm network=> calico. Nếu không, kubectl get node(no)=> Trạng thái NotReady)
 

Thực hiện trên server k8s-master-2 và k8s master-3

# sudo kubeadm join 192.168.1.111:6443 --token your_token --discovery-token-ca-cert-hash your_sha
( Join cụm theo hướng dẫn)
 

 

Mô hình thứ hai: 3 master (worker) – xem video bài giảng để hiểu

Thực hiện trên server k8s-master-1

# sudo kubeadm init --control-plane-endpoint "192.168.1.105:6443" --upload-certs
( endpoint=> ip: port, upload-cert=> xác thực cho server khác muốn join)

# mkdir -p $HOME/.kube ( Tạo thư mục .kube ở user hiện tại)
# sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config  ( coppy config kubeadm vào thư mục vừa tạo)
# sudo chown $(id -u):$(id -g) $HOME/.kube/config( thay đổi chủ sở hữu để có thể dùng được)
# kubectl get nodes
# kubectl apply -f https://raw.githubusercontent.com/projectcalico/calico/v3.25.0/manifests/calico.yaml

Thực hiện trên server k8s-master-2 và k8s-master-3

# sudo kubeadm join 192.168.1.111:6443 --token your_token --discovery-token-ca-cert-hash your_sha --control-plane --certificate-key your_cert
( join với vai trò là root)
setup 
# mkdir -p $HOME/.kube 
# sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config 
# sudo chown $(id -u):$(id -g) $HOME/.kube/config

chỉ định cả 3 làm worker( đổi x =1, 2, 3)
kubectl taint nodes k8s-master-2 node-role.kubernetes.io/control-plane:NoSchedule-

Cài ingress nginx

Cài đặt Helm

# wget https://get.helm.sh/helm-v3.16.2-linux-amd64.tar.gz
# tar xvf helm-v3.16.2-linux-amd64.tar.gz
# sudo mv linux-amd64/helm /usr/bin/
# helm version
 

Cài đặt Ingress controller

# helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
# helm repo update
# helm pull ingress-nginx/ingress-nginx
# tar -xzf ingress-nginx-4.11.3.tgz
# vi ingress-nginx/values.yaml
>> Sửa type: LoadBalancing => type: NodePort
>> Sửa nodePort http: "" => http: "30080"
>> Sửa nodePort https: "" => https: "30443"
# kubectl create ns ingress-nginx
# helm -n ingress-nginx install ingress-nginx -f ingress-nginx/values.yaml ingress-nginx