# Cài đặt Rancher v2.9.2 bằng Docker Compose

Hướng dẫn này giả định máy chủ đã có Docker và Docker Compose. Rancher lưu dữ liệu tại `/data/rancher/data` trên máy chủ.

## 1. Gắn ổ đĩa vào `/data`

### 1.1. Xác định ổ đĩa

```bash
lsblk -f
```

Đối chiếu tên thiết bị, hệ thống tệp và điểm gắn. Nếu ổ đĩa đích có tên khác `/dev/sdb`, thay tên thiết bị trong các bước bên dưới.

### 1.2. Định dạng ổ đĩa mới

> **Cảnh báo mất dữ liệu**  
> Lệnh sau tạo hệ thống tệp ext4 trên toàn bộ `/dev/sdb`. Chỉ chạy khi đã xác nhận đúng ổ đĩa trống, chưa gắn và không có phân vùng cần giữ. Nếu ổ đã có hệ thống tệp ext4 cần sử dụng, bỏ qua bước này.

```bash
sudo mkfs.ext4 -m 0 /dev/sdb
```

### 1.3. Cấu hình tự động gắn ổ đĩa

Tạo thư mục và kiểm tra các mục hiện có trong `/etc/fstab`.

```bash
sudo mkdir -p /data
cat /etc/fstab
```

Chỉ thêm dòng sau một lần nếu chưa có cấu hình cho ổ đĩa này hoặc điểm gắn `/data`.

```bash
echo "/dev/sdb  /data  ext4  defaults  0  0" | sudo tee -a /etc/fstab
```

### 1.4. Gắn ổ đĩa và kiểm tra

```bash
sudo mount -a
sudo df -h /data
```

Chỉ tiếp tục khi kết quả hiển thị `/dev/sdb` được gắn tại `/data`.

## 2. Tạo tệp `docker-compose.yml`

Lưu cấu hình sau vào tệp `docker-compose.yml` trong thư mục triển khai /data/rancher.

```yaml
version: '3' #chú ý check rancher version metrics với k8s version

services:
  rancher-server:
    image: rancher/rancher:v2.9.2
    container_name: rancher-server
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - /data/rancher/data:/var/lib/rancher
    privileged: true
```

## 3. Khởi động Rancher

Trong thư mục chứa `docker-compose.yml`, kiểm tra cấu hình, khởi động dịch vụ và xem trạng thái container.

```bash
docker compose config --quiet && docker compose up -d
docker compose ps
```

# docker run --name rancher-server -d --restart=unless-stopped -p 80:80 -p 443:443 -v /data/rancher:/var/lib/rancher --privileged rancher/rancher:v2.9.2

## 4. Lấy mật khẩu khởi tạo Rancher

```bash
docker logs rancher-server 2>&1 | grep "Bootstrap Password:"
```

Dùng giá trị sau `Bootstrap Password:` để đăng nhập lần đầu tại `https://<IP-máy-chủ>`. Nếu chưa thấy mật khẩu, đợi Rancher khởi tạo xong rồi chạy lại lệnh trên.

