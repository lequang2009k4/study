Step 0. Đảm bảo đã cài đặt Harbor như trong link hướng dẫn.

 

Steo 1. Cấu hình xác thực

Tạo secret chứa thông tin xác thực Harbor (Thực hiện trên server k8s-master-1 hoặc kubectl shell rancher)

# kubectl create secret docker-registry auth-registry --docker-email=yourmail@gmail.com --docker-username=username-harbor --docker-password=password-harbor --docker-server=domain-harbor.com --namespace ecommerce
 

Step 2: Thêm secret vào Deployment

apiVersion: apps/v1
kind: Deployment
metadata:
  name: your-deployment
  namespace: your-namespace
spec:
  replicas: 1
  selector:
    matchLabels:
      app: your-app
  template:
    metadata:
      labels:
        app: your-app
    spec:
      containers:
      - name: your-container
        image: harbor-domain.com/devopseduvn/ecommerce-backend:v1
      imagePullSecrets:
      - name: auth-registry # thêm tên secret như thế này