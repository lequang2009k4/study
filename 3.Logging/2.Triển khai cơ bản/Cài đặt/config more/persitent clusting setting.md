&nbsp;1. Cấu hình **persistent cluster settings** trong Elasticsearch, thiết lập **các ngưỡng cảnh báo dung lượng ổ đĩa và bảo vệ dữ liệu** khi ổ đĩa sắp đầy

curl --cacert /etc/elasticsearch/certs/http\_ca.crt 

&nbsp; -u elastic:KHFDPeU6 

&nbsp; -X PUT "https://localhost:9200/\_cluster/settings" 

&nbsp; -H "Content-Type: application/json" 

&nbsp; -d '{

&nbsp;   "persistent": {

&nbsp;     "action.destructive\_requires\_name": "true",

&nbsp;     "cluster.routing.allocation.disk.watermark.low":  "85%",

&nbsp;     "cluster.routing.allocation.disk.watermark.high": "90%",

&nbsp;     "cluster.routing.allocation.disk.watermark.flood\_stage": "95%"

&nbsp;   }

&nbsp; }'



**Lưu ý**

* Đây là cấu hình persistent, nghĩa là vẫn giữ nguyên sau khi restart cluster.
* Nếu chỉ muốn test tạm thời, có thể đổi “persistent” thành “transient“.
* Nếu log tăng quá nhanh, tốt nhất là

1. Tăng dung lượng ổ đĩa.
2. Hoặc bật ILM (Index Lifecycle Management) để tự động xóa log cũ.



**Kinh nghiệm trong môi trường logging lớn**

* Bắt buộc set watermark, nếu không:

1. Ổ đĩa đầy → Elasticsearch dừng ghi log.
2. Hoặc xấu hơn → Cluster bị red status.

* Nên kết hợp:

1. ILM policy → Tự động xóa index cũ.
2. Watermark → Bảo vệ khi log tăng bất ngờ.
3. Monitor → Alert khi dung lượng > 80%.



