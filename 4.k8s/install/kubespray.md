# Cài đặt cụm Kubernetes trên Ubuntu 24.04 bằng Kubespray

Cả ba máy chủ đều đóng vai trò master và worker. Máy `k8s-master-1` chạy Ansible và là thành viên duy nhất của nhóm `etcd` trong cấu hình mẫu.

## 1. Cấu hình tài nguyên

| Hostname | Địa chỉ IP | Hệ điều hành | CPU tối thiểu | RAM tối thiểu | Vai trò |
| --- | --- | --- | ---: | ---: | --- |
| `k8s-master-1` | `192.168.1.111` | Ubuntu 24.04 | 2 | 3 GB | Master / Worker / etcd |
| `k8s-master-2` | `192.168.1.112` | Ubuntu 24.04 | 2 | 3 GB | Master / Worker |
| `k8s-master-3` | `192.168.1.113` | Ubuntu 24.04 | 2 | 3 GB | Master / Worker |

> **Kiểm tra địa chỉ IP trước khi bắt đầu**  
> Bảng gốc ghi `192.168.213.111` đến `192.168.213.113`. Bản này dùng dải IP trong các lệnh. Nếu địa chỉ thực tế khác, hãy thay đồng bộ trong `/etc/hosts`, các lệnh SSH và `hosts.ini`.

## 2. Chuẩn bị trên cả ba máy chủ

### 2.1. Khai báo tên máy chủ

```bash
sudo vi /etc/hosts
```

Thêm ba dòng sau vào tệp và giữ nguyên các mục hiện có.

```text
192.168.1.111 k8s-master-1
192.168.1.112 k8s-master-2
192.168.1.113 k8s-master-3
```

### 2.2. Tắt swap

```bash
sudo swapoff -a
sudo sed -i '/ swap / s/^\(.*\)$/#\1/g' /etc/fstab
```

## 3. Triển khai từ `k8s-master-1`

Chạy tất cả lệnh trong phần này trên `k8s-master-1`.

### 3.1. Cài Git, Python và Ansible

```bash
sudo apt install git python3 python3-pip -y
sudo apt install ansible-core -y
```

### 3.2. Tạo khóa SSH và sao chép khóa công khai

Dùng tài khoản sẽ chạy Ansible. Nếu đã có khóa phù hợp, bỏ qua lệnh `ssh-keygen` để tránh ghi đè khóa hiện có.

```bash
ssh-keygen -t rsa
ssh-copy-id 192.168.1.111
ssh-copy-id 192.168.1.112
ssh-copy-id 192.168.1.113
```

### 3.3. Tải Kubespray và tạo inventory

> Bản gốc tạo thư mục `devopseduvn-cluster` nhưng dùng `beeshoes-cluster` khi mở tệp và chạy playbook. Bản này dùng thống nhất `beeshoes-cluster`.

```bash
git clone https://github.com/kubernetes-incubator/kubespray.git --branch release-2.24
cd kubespray/
cp -rfp inventory/sample inventory/beeshoes-cluster
```

### 3.4. Khai báo các nhóm máy chủ

```bash
vi inventory/beeshoes-cluster/hosts.ini
```

Cập nhật nội dung `hosts.ini` theo mẫu sau.

```ini
[all]
k8s-master-1  ansible_host=192.168.1.111      ip=192.168.1.111
k8s-master-2  ansible_host=192.168.1.112      ip=192.168.1.112
k8s-master-3  ansible_host=192.168.1.113      ip=192.168.1.113

[kube-master]
k8s-master-1
k8s-master-2
k8s-master-3

[kube-node]
k8s-master-1
k8s-master-2
k8s-master-3

[etcd]
k8s-master-1

[k8s-cluster:children]
kube-node
kube-master

[calico-rr]

[vault]
k8s-master-1
k8s-master-2
k8s-master-3
```

### 3.5. Chạy playbook triển khai cụm

Từ thư mục `kubespray/`, chạy lệnh sau.

```bash
ansible-playbook -i inventory/beeshoes-cluster/hosts.ini  --become --become-user=root cluster.yml
```

## 4. Cài đặt NGINX Ingress

Sau khi triển khai cụm, tiếp tục cài đặt `nginx-ingress` theo **Bài 5** của khóa học. Tài liệu gốc không kèm lệnh cho bước này.

> **Lưu ý về phiên bản**  
> Tài liệu dùng nhánh `release-2.24` của Kubespray. Các bước cài đặt có thể thay đổi theo phiên bản. Nếu gặp lỗi khi làm theo bài giảng, bạn có thể gửi phản hồi đến [DEVOPSEDU.VN](https://www.facebook.com/devopsedu.vn).
