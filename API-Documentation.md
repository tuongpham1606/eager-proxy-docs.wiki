## API version 1.5 (Bổ sung thêm các API)
### 1. Lấy public IP của từng proxy
* URL: [host]:[port]/proxy/public_ip?proxy=[proxy ip:port]
* Method: GET

## API version 1.2 (Bổ sung thêm các API)
### 1. Lấy danh sách dcom 
* URL: [host]:[port]/api/v1/dongles/all
* Method: GET

### 2. Thay đổi ip theo port
* URL: [host]:[port]/reset?proxy=[proxy port]
* Method: GET | POST
* Ví dụ: http://192.168.10.111:6868/reset?proxy=4000

### 3. Thay đổi ip theo theo proxy

* URL: [host]:[port]/reset?proxy=[proxy ip:port]
* Method: GET/POST
* Ví dụ: http://192.168.10.111:6868/reset?proxy=192.168.10.111:4000

### 4. Thay đổi ip của tất cả dcom

* URL: [host]:[post]/reset_all
* Method: GET | POST
* Ví dụ: http://192.168.10.111:6868/reset_all

### 5. Kiểm tra trạng thái dcom

* URL: [host]:[post]/status?proxy=[proxy ip:port]
* Method: GET
* Ví dụ: http://192.168.10.111:6868/status?proxy=192.168.10.111:4000
* Response: **{status: true}** if dcom is ready


## API version 1.0

### 1. Lấy danh sách dcom 
* URL: [host]:[port]/api/v1/dongles/all
* Method: GET

### 2. Thay đổi ip theo theo dcom id

* URL: [host]:[port]/reset/id/{id}
* Method: GET | POST
* Ví dụ: http://192.168.10.111:6868/reset/id/eth1

### 3. Reboot dcom
* URL: [host]:[port]/api/v1/dongles/{dongle id}/reboot
* Method: GET | POST