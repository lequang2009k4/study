# Cài đặt cụm Kubernetes trên Ubuntu 22.04 bằng kubeadm

Hoàn thành phần 2 trên cả ba máy chủ, sau đó chọn **một** mô hình theo bài giảng.

- **Phần 3** dùng 1 master và 2 worker.
- **Phần 4** dùng 3 master.
- **Phần 5** chỉ dùng khi cần đặt lại cụm đã khởi tạo.

## 1. Cấu hình tài nguyên
Nên dùng mạng bridge

| Hostname | Hệ điều hành | Địa chỉ IP | RAM tối thiểu | CPU tối thiểu |
| --- | --- | --- | ---: | ---: |
| `k8s-master-1` | Ubuntu 22.04 | `192.168.1.111` | 3 GB | 2 |
| `k8s-master-2` | Ubuntu 22.04 | `192.168.1.112` | 3 GB | 2 |
| `k8s-master-3` | Ubuntu 22.04 | `192.168.1.113` | 3 GB | 2 |

Sửa hostname, địa chỉ IP
## 2. Chuẩn bị trên cả ba máy chủ

### 2.1. Khai báo tên máy chủ

```bash
sudo vi /etc/hosts
```

Thêm ba dòng sau vào cuối tệp, giữ nguyên các mục hiện có.

```text
192.168.1.111 k8s-master-1
192.168.1.112 k8s-master-2
192.168.1.113 k8s-master-3
```

shutdown -> khởi động lại -> snapshot
### 2.2. Cập nhật và nâng cấp hệ thống

```bash
sudo apt update -y && sudo apt upgrade -y
```

### 2.3. Tạo và chuyển sang tài khoản `devops`

Đảm bảo tài khoản `devops` có quyền dùng `sudo` cho các bước tiếp theo.

```bash
sudo adduser devops
usermod -aG sudo devops
su devops
cd /home/devops
```

### 2.4. Tắt swap

```bash
sudo swapoff -a
sudo sed -i '/swap.img/s/^/#/' /etc/fstab # thêm dấu #(comment) trước dòng kia để vô hiệu hóa
```

### 2.5. Cấu hình và nạp các mô-đun kernel

```bash
sudo vi /etc/modules-load.d/containerd.conf
```

Ghi hai dòng sau vào tệp.

```text
overlay
br_netfilter
```

Nạp các mô-đun vào kernel.

```bash
sudo modprobe overlay
sudo modprobe br_netfilter
```

### 2.6. Cấu hình mạng và áp dụng các tham số sysctl

```bash
echo "net.bridge.bridge-nf-call-ip6tables = 1" | sudo tee -a /etc/sysctl.d/kubernetes.conf
echo "net.bridge.bridge-nf-call-iptables = 1" | sudo tee -a /etc/sysctl.d/kubernetes.conf
echo "net.ipv4.ip_forward = 1" | sudo tee -a /etc/sysctl.d/kubernetes.conf
sudo sysctl --system
```

### 2.7. Cài các gói cần thiết và thêm kho Docker

```bash
sudo apt install -y curl gnupg2 software-properties-common apt-transport-https ca-certificates
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg \
  | sudo gpg --dearmor -o /etc/apt/trusted.gpg.d/docker.gpg
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
```

### 2.8. Cài đặt containerd

```bash
sudo apt update -y
sudo apt install -y containerd.io
```

### 2.9. Cấu hình và khởi động containerd

```bash
containerd config default | sudo tee /etc/containerd/config.toml >/dev/null 2>&1
sudo sed -i 's/SystemdCgroup = false/SystemdCgroup = true/g' /etc/containerd/config.toml
sudo systemctl restart containerd
sudo systemctl enable containerd
```

### 2.10. Thêm kho Kubernetes v1.30

```bash
echo "deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.30/deb/ /" \
  | sudo tee /etc/apt/sources.list.d/kubernetes.list
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.30/deb/Release.key \
  | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
```

### 2.11. Cài đặt và giữ phiên bản các gói Kubernetes

```bash
sudo apt update -y
sudo apt install -y kubelet kubeadm kubectl
sudo apt-mark hold kubelet kubeadm kubectl
```

> **Trước khi chạy `kubeadm join`** ở phần 3 hoặc 4, thay `your_token` và `your_sha` bằng giá trị tương ứng trong lệnh do `kubeadm init` trả về. Với mô hình 3 master, thay cả `your_cert` bằng giá trị của `--certificate-key`.

## 3. Mô hình 1 master và 2 worker

### 3.1. Khởi tạo cụm trên `k8s-master-1`

```bash
sudo kubeadm init
```

Cấu hình `kubectl` và cài Calico.

```bash
mkdir -p "$HOME/.kube"
sudo cp -i /etc/kubernetes/admin.conf "$HOME/.kube/config"
sudo chown "$(id -u):$(id -g)" "$HOME/.kube/config"
kubectl apply -f https://raw.githubusercontent.com/projectcalico/calico/v3.25.0/manifests/calico.yaml
```

### 3.2. Thêm `k8s-master-2` và `k8s-master-3` làm worker

Chạy lệnh sau trên từng máy.

```bash
sudo kubeadm join 192.168.1.111:6443 \
  --token your_token \
  --discovery-token-ca-cert-hash your_sha
```

## 4. Mô hình 3 master

> Bài giảng đề cập đến việc dùng các master kiêm worker. Các lệnh bên dưới chỉ trình bày bước thiết lập control plane. Xem video bài giảng để biết thêm về cách chạy ứng dụng trên các master.

### 4.1. Khởi tạo cụm trên `k8s-master-1`

```bash
sudo kubeadm init --control-plane-endpoint "192.168.1.111:6443" --upload-certs
```

Cấu hình `kubectl` và cài Calico.

```bash
mkdir -p "$HOME/.kube"
sudo cp -i /etc/kubernetes/admin.conf "$HOME/.kube/config"
sudo chown "$(id -u):$(id -g)" "$HOME/.kube/config"
kubectl apply -f https://raw.githubusercontent.com/projectcalico/calico/v3.25.0/manifests/calico.yaml
```

### 4.2. Thêm `k8s-master-2` và `k8s-master-3` vào control plane

Chạy lệnh sau trên từng máy.

```bash
sudo kubeadm join 192.168.1.111:6443 \
  --token your_token \
  --discovery-token-ca-cert-hash your_sha \
  --control-plane \
  --certificate-key your_cert
```

Sau khi mỗi máy gia nhập cụm thành công, cấu hình `kubectl` trên máy đó.

```bash
mkdir -p "$HOME/.kube"
sudo cp -i /etc/kubernetes/admin.conf "$HOME/.kube/config"
sudo chown "$(id -u):$(id -g)" "$HOME/.kube/config"
```
### 4.3. Chỉ định xuống làm worker


```bash
kubectl taint nodes k8s-master-1 node-role.kubernetees.io/control-plane:NoSchedule-
kubectl taint nodes k8s-master-2 node-role.kubernetees.io/control-plane:NoSchedule-
kubectl taint nodes k8s-master-3 node-role.kubernetees.io/control-plane:NoSchedule-
```

## 5. Đặt lại cụm đã khởi tạo (tùy chọn)

> **Cảnh báo**  
> Các lệnh này đặt lại cấu hình Kubernetes và xóa dữ liệu etcd cục bộ cùng các manifest trên máy đang thao tác. Chỉ chạy khi chủ động đặt lại máy đó. Sao lưu dữ liệu cần giữ trước khi thực hiện.

```bash
sudo kubeadm reset -f
sudo rm -rf /var/lib/etcd
sudo rm -rf /etc/kubernetes/manifests/*
```

