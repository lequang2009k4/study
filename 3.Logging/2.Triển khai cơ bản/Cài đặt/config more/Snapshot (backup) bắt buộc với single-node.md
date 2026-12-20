 **Snapshot (backup) bắt buộc với single-node (chú ý nên sử dụng disk khác mount vào server để đảm bảo dữ liệu)**



$ sudo mkdir -p /mnt/es-snapshots

$ sudo chown elasticsearch:elasticsearch /mnt/es-snapshots



**Thêm cấu hình trong file** /etc/elasticsearch/elasticsearch.yml 

path.repo: \["/mnt/es-snapshots"]

&nbsp;



**Restart lại Elasticsearch**

sudo systemctl restart elasticsearch

&nbsp;

**Đăng ký snapshot repository**

curl --cacert /etc/elasticsearch/certs/http\_ca.crt 

&nbsp; -u elastic:KHFDPeU6 

&nbsp; -X PUT "https://localhost:9200/\_snapshot/devopseduvn\_repo" 

&nbsp; -H "Content-Type: application/json" 

&nbsp; -d '{

&nbsp;   "type": "fs",

&nbsp;   "settings": {

&nbsp;     "location": "/mnt/es-snapshots",

&nbsp;     "compress": true

&nbsp;   }

&nbsp; }'

&nbsp;



**Tạo snapshot**

curl --cacert /etc/elasticsearch/certs/http\_ca.crt 

&nbsp; -u elastic:KHFDPeU6 

&nbsp; -X PUT "https://localhost:9200/\_snapshot/devopseduvn\_repo/snap\_$(date +%Y%m%d\_%H%M%S)?wait\_for\_completion=true"

&nbsp;



&nbsp; }'

