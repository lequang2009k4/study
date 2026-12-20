Thực hiện trên logging-server


**Cài đặt Elasticsearch**

$ curl -fsSL https://artifacts.elastic.co/GPG-KEY-elasticsearch | sudo gpg --dearmor -o /usr/share/keyrings/elastic.gpg
$ echo "deb \[signed-by=/usr/share/keyrings/elastic.gpg] https://artifacts.elastic.co/packages/9.x/apt stable main" | sudo tee /etc/apt/sources.list.d/elastic-9.x.list
// thêm elastic-9.x.list vào sources.list của ubuntu
$ sudo apt update -y
//update lại de nhận
$ sudo apt install elasticsearch



Chỉnh sửa cấu hình Elasticsearch: 
//Khi 1 công cụ cài dat, config lưu o /etc/name/..
elasticsearch.yml: cấu hình cluster, dia chỉ binding, port elasticsearch, discovery cluster, security, tls
jvm.options: xác dinh cấu hình jvm cho elasticsearch
 thiết lập heapsize-> quan trọng cho cấu hình performance, có 2 Xms4g+ Xmx4g nên de bang nhau và thường cấu hình 50% ram server( tùy dự án, nhưng nên dưới 32gbRam)
 GC bảo mật, JVM khác
jvm.options.d/ thư mục mở rộng cho jvm options-> cho phép tạo file jvm.options riêng de overite, hoặc bổ sung cấu hình mà k cẩn chỉnh file gốc
log4j2.properties: cấu hình logging của elasticsearch dung framework log4j2
 rootLogger.Level=infor// cấp do log, mặc định là infor nhưng có thể đổi thành error, debug tùy nhu cầu
 appender.rolling.fileName// vị trí lưu log
roles.yml// dinh nghia vai tro trong elasticsearch khi bật XPACKAGE_SEcurity
users// lưu us, pw dưới dạng hash khi bật security-> Ko nên dùng mà hãy dùng câu lệnh sinh pw
role_mapping.yml// map rolde với DN của user khi dùng sso,package directory ...
certs// thư mục chứa chứng chỉ ssl, tls cho elasticserch-> bật mode https, có 3 file http_ca.crt: file ca cho https, http.p12: ca cho cluster nội bộ, 
elasticsearch.keysotre //file lưu trữ các secret, key,.. -> có thể dung cli để quản lý


$ vi /etc/elasticsearch/elasticsearch.yml 
=> Tìm và sửa các nội dung như dưới đây:

cluster.name: elasticsearch-devopseduvn
// path.data-> ko lưu mặc định, mà cần phải mount ra o dĩa ngoài
network.host: 0.0.0.0 //anywhere de cac request co thể tới server, tuy nhiên thực tế ta thường cài trên server nội bộ do đó vẫn an toàn


http.port: 9200

xpack.security.enabled: true

xpack.monitoring.collection.enabled: true



Khởi động và kiểm tra trạng thái Elasticsearch service

$ sudo systemctl start elasticsearch
$ sudo systemctl enable elasticsearch
// khởi động cùng hệ thống
$ sudo systemctl status elasticsearch



Đặt mật khẩu cho tài khoản Elasticsearch( có thể search random password và dung)
$ sudo /usr/share/elasticsearch/bin/elasticsearch-reset-password -u elastic -i
>> KHFDPeU6



Kiểm tra trạng thái hoạt động của Elasticsearch
$ curl --cacert /etc/elasticsearch/certs/http_ca.crt -u elastic:KHFDPeU6 https://localhost:9200
// nếu k chỉ định cacert-> Lỗi , nếu muốn nơi khác truy cập cũng cần  dem cert này qua server đó thì mới có thể truy cập


**Cài đặt Kibana**



$ sudo apt update -y

$ sudo apt install kibana -y



Chỉnh sửa cấu hình Kibana:

$ vi /etc/kibana/kibana.yml

=>Tìm và sửa các nội dung như dưới đây:

server.name: "kibana-devopseduvn"

server.host: "0.0.0.0"

server.port: 5601

elasticsearch.hosts: \["http://localhost:9200"]

elasticsearch.ssl.certificateAuthorities: \["/etc/kibana/certs/http_ca.crt"]
// tạo thư mục và coppy cert vào day	



Copy và phân quyền file xác thực HTTPS của elasticsearch

$ sudo mkdir -p /etc/kibana/certs

$ sudo cp /etc/elasticsearch/certs/http_ca.crt /etc/kibana/certs/

$ sudo chown -R kibana:kibana /etc/kibana/certs/



Khởi động và kiểm tra trạng thái Kibana service

$ sudo systemctl restart kibana

$ sudo systemctl enable kibana

$ sudo systemctl status kibana



Tạo token xác thực

$ sudo /usr/share/elasticsearch/bin/elasticsearch-create-enrollment-token -s kibana
// chạy file elasticsearch-create-enrollment-token

Lấy verification code
$ sudo /usr/share/kibana/bin/kibana-verification-code



**Check hệ thống**



Thêm Index sample thử xem hệ thống đã hoạt động chưa

curl --cacert /etc/elasticsearch/certs/http_ca.crt 
  -u elastic:KHFDPeU6 
  -X PUT "https://localhost:9200/devopseduvn-logs-000001" // tạo 1 index
  -H "Content-Type: application/json" 
  -d '{
    "settings": {
      "number_of_shards": 1,
      "number_of_replicas": 0,
      "index.translog.durability": "request",
      "index.refresh_interval": "1s"
    },
    "mappings": {
      "properties": {
        "@timestamp":        { "type": "date" },
        "service":           { "type": "keyword" },
        "env":               { "type": "keyword" },
        "level":             { "type": "keyword" },
        "message":           { "type": "text" },
        "host.ip":           { "type": "ip" },
        "http.status_code":  { "type": "integer" }
      }
    }
  }'
 

Ghi thử log mẫu

curl --cacert /etc/elasticsearch/certs/http_ca.crt 
  -u elastic:KHFDPeU6 
  -X POST "https://localhost:9200/devopseduvn-logs-000001/_doc" // tạo 1 bản ghi
  -H "Content-Type: application/json" 
  -d '{
    "@timestamp": "2025-08-12T00:10:00Z",
    "service": "devopseduvn-api",
    "env": "prod",
    "level": "info",
    "message": "health check OK",
    "host": {
      "ip": "192.168.1.10"
    },
    "http": {
      "status_code": 200
    }
  }'

**=> Thành công truy cập trên trình duyệt vào Kibana với địa chỉ http://ip_server:5601**

Vào kibana-> stack managment-> Index managment-> có 1 index vừa tạo-> discovery-> createa dataviews-> name + indexxparten: đặt tiền tố+ format timestamp
