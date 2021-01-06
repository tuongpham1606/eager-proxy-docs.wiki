## API version 1.2 (Bổ sung thêm các API)
### 1. Lấy danh sách dcom 
* URL: [host]:[port]/api/v1/dongles/all
* Method: GET

### 2. Thay đổi ip theo port
* URL: [host]:[port]/api/v1/proxy/change-ip?proxy=[proxy port]
* Method: GET | POST
* Ví dụ: http://192.168.10.111/api/v1/proxy/change-ip?proxy=4000

### 2. Thay đổi ip theo theo proxy

* URL: [host]:[port]/api/v1/proxy/reset?proxy=[proxy ip:port]
* Method: GET/POST
* Ví dụ: http://192.168.10.111/api/v1/proxy/reset?proxy=192.168.10.111:4000

### 3. Thay đổi ip của tất cả dcom

* URL: [host]:[post]/api/v1/proxy/reset-all
* Method: GET | POST
* Ví dụ: http://192.168.10.111/api/v1/proxy/reset-all

## API version 1.0

### 1. Lấy danh sách dcom 
* URL: [host]:[port]/api/v1/dongles/all
* Method: GET

### 2. Thay đổi ip theo theo dcom id

* URL: [host]:[port]/api/v1/proxy/id/{id}/reset
* Method: GET | POST
* Ví dụ: http://192.168.10.111/api/v1/proxy/id/eth1/reset

### 3. Reboot dcom
* URL: [host]:[port]/api/v1/{dongle id}/reboot
* Method: GET | POST