# Elastic Stack (ELK) & KQL Basics

## 1. Concept

**Elastic Stack** (thường gọi là **ELK Stack**) là bộ công cụ mã nguồn mở cực kỳ phổ biến dùng để xây dựng hệ thống **SIEM** (Elastic Security) và phân tích log tập trung. Bộ công cụ này gồm 3 mảnh ghép chính:

* **Elasticsearch:** "Nhà kho & cỗ máy tìm kiếm" lưu trữ toàn bộ log đã chuẩn hóa theo từng **Index**.
* **Logstash (và Beats/Elastic Agent):** "Đội vận chuyển & sơ chế" thu thập, bóc tách (parse) và đẩy log vào Elasticsearch.
* **Kibana:** **Giao diện mặt tiền (Front-end UI)** — nơi chuyên gia SOC L1 làm việc hàng ngày để tìm kiếm log bằng ngôn ngữ **KQL (Kibana Query Language)**, vẽ biểu đồ trực quan (**Visualizations**) và xây dựng bảng theo dõi (**Dashboards**).
* **Ví dụ thực tế (ELI5):** Nếu **Elasticsearch** là một nhà kho khổng lồ chứa hàng triệu hồ sơ mật đã được xếp theo từng ngăn tủ (**Index Pattern**), thì **Kibana** chính là **phòng điều khiển có kính hiển vi và bảng điện tử**:
  * Tab **Discover** là chiếc kính hiển vi giúp bạn soi từng dòng hồ sơ bằng bộ lọc từ khóa (**KQL**).
  * Tab **Visualization** giúp biến những con số khô khan thành biểu đồ tròn/cột để nhìn phát thấy ngay bất thường.
  * Tab **Dashboard** là bức tường ghép tất cả biểu đồ và bảng tìm kiếm quan trọng lên cùng một màn hình để trực chiến 24/7.

## 2. Key Mechanism <a href="#id-2-key-mechanism-c-ch-ho-t-ng" id="id-2-key-mechanism-c-ch-ho-t-ng"></a>

Quy trình điều tra log của một SOC Analyst trên giao diện **Kibana** diễn ra theo 4 bước tuần tự:

#### Bước 1: Thiết lập không gian tìm kiếm tại Tab Discover <a href="#b-c-1-thi-t-l-p-kh-ng-gian-t-m-ki-m-t-i-tab-discover" id="b-c-1-thi-t-l-p-kh-ng-gian-t-m-ki-m-t-i-tab-discover"></a>

**Discover Tab** là không gian làm việc chính của SOC L1, gồm các thành phần cốt lõi:

1. **Index Pattern (Data View):** Chọn đúng kho log cần điều tra (VD: chọn vpn\_connections để xem log VPN).
2. **Time Filter (Bộ lọc thời gian):** Chọn đúng khung thời gian diễn ra sự cố (Lưu ý thực chiến: Luôn kiểm tra Time Picker trước khi tìm log — nếu để mặc định "Last 15 minutes" bạn sẽ không thấy log lịch sử!).
3. **Timeline (Biểu đồ mật độ theo thời gian):** Thanh biểu đồ cột nằm ngang hiển thị số lượng sự kiện theo từng mốc thời gian. Giúp SOC nhận diện ngay các **Log Spikes** (lượng log tăng đột biến bất thường — VD: dấu hiệu bị Brute-force hoặc DDoS) và có thể kéo chuột chọn trực tiếp cột đó để phóng to.
4. **Fields Pane & Create Table:** Cột bên trái liệt kê các trường đã chuẩn hóa. Bấm vào một trường sẽ hiện **Top 5 giá trị** chiếm tỷ lệ cao nhất; dùng nút + để lọc lấy (Include) và - để loại trừ (Exclude). Nên chọn các trường quan trọng để tạo **Table** (giảm nhiễu so với xem raw log) và bấm **Save** để tái sử dụng.

#### Bước 2: Truy vấn dữ liệu bằng KQL (Kibana Query Language) <a href="#b-c-2-truy-v-n-d-li-u-b-ng-kql-kibana-query-language" id="b-c-2-truy-v-n-d-li-u-b-ng-kql-kibana-query-language"></a>

Nhập truy vấn vào **Search Bar** theo 2 cách:

* **Free Text Search (Tìm tự do):** Gõ thẳng từ khóa (VD: "United States"), có hỗ trợ ký tự đại diện **Wildcard \*** (VD: United\* sẽ khớp cả United States lẫn United Nations).
* **Field-based Search (Tìm theo trường — Khuyên dùng trong SOC):** Dùng cú pháp Field: Value kết hợp với các toán tử logic **AND**, **OR**, **AND NOT** để khoanh vùng chính xác tuyệt đối.

#### Bước 3: Tạo Visualizations & Correlation (Trực quan hóa & Tương quan) <a href="#b-c-3-t-o-visualizations-correlation-tr-c-quan-h-a-t-ng-quan" id="b-c-3-t-o-visualizations-correlation-tr-c-quan-h-a-t-ng-quan"></a>

Chuyển dữ liệu từ dạng chữ sang dạng bảng (**Table**), biểu đồ tròn (**Pie Chart**) hoặc biểu đồ cột (**Bar Chart**). Tính năng **Correlation** cho phép kéo thả nhiều trường cùng lúc (VD: ghép Source\_IP với Source\_Country, hoặc ghép UserName với Source\_ip khi lọc action: failed) để thấy rõ mối liên hệ giữa kẻ tấn công và mục tiêu, sau đó bấm **Save and add to library**.

#### Bước 4: Xây dựng Custom Dashboard <a href="#b-c-4-x-y-d-ng-custom-dashboard" id="b-c-4-x-y-d-ng-custom-dashboard"></a>

Vào **Dashboard Tab** ➔ **Create dashboard** ➔ **Add from Library** để kéo toàn bộ các Saved Searches (từ Discover) và Visualizations vào cùng một màn hình tổng quan ➔ Sắp xếp bố cục ➔ **Save**.

## 3. Security Perspective <a href="#id-3-security-perspective-g-c-nh-n-b-o-m-t-quan-tr-ng-nh-t" id="id-3-security-perspective-g-c-nh-n-b-o-m-t-quan-tr-ng-nh-t"></a>

🔴 Attacker View (Red Team)

* **VPN Brute-Force & Password Spraying:** Kẻ tấn công dùng các công cụ tự động (như Hydra, Burp Intruder, Spray) thử hàng nghìn cặp tài khoản/mật khẩu vào cổng VPN doanh nghiệp từ nhiều IP khác nhau. Hành vi này tạo ra một **Log Spike** khổng lồ trên biểu đồ Timeline của Kibana.
* **Tấn công thẳng vào cụm ELK cấu hình sai:** Nếu doanh nghiệp mở cổng **Elasticsearch (9200)** hoặc **Kibana (5601)** ra ngoài Internet mà không bật xác thực (X-Pack Security), hacker có thể đọc trộm toàn bộ log nội bộ (chứa mật khẩu lộ lọt, cấu trúc mạng) hoặc chạy lệnh xóa sạch toàn bộ Indices để tống tiền (Elasticsearch Ransom-Wipe).

#### 🔵 Defender View (Blue Team / SOC) <a href="#defender-view-blue-team-soc" id="defender-view-blue-team-soc"></a>

Trên Kibana, SOC L1 không cần đọc từng dòng log VPN mà sẽ kết hợp **Timeline Spike** + **KQL (action: failed)** + **Visualization Table** để tóm gọn danh sách các IP và tài khoản đang bị tấn công chỉ trong 30 giây.

**Dấu hiệu nhận biết điển hình (VPN Brute-force / Impossible Travel trên Kibana):**

* **Timeline Spike:** Lượng log trong Index Pattern vpn\_connections tăng vọt gấp 10–50 lần so với ngày thường tại một khung giờ cụ thể.
* **Correlation bất thường:** Một Source\_ip duy nhất gắn với hàng chục UserName khác nhau có action: failed (Password Spraying), HOẶC một UserName nhận hàng trăm action: failed liên tiếp từ một Source\_Country lạ.

**Giả lập 1 Document Log trong Index vpn\_connections trên Elasticsearch/Kibana:**

```json
{
  "_index": "vpn_connections-2022.01",
  "_source": {
    "@timestamp": "2022-01-11T04:18:32.000Z",
    "UserName": "Suleman",
    "Source_ip": "238.163.231.224",
    "Source_Country": "United States",
    "Source_State": "Virginia",
    "action": "failed",
    "auth_method": "password",
    "reason": "Invalid Credentials"
  }
}
```

Phân tích của SOC: Khi thấy cột Timeline dựng đứng vào ngày 11/01/2022, L1 khoanh vùng ngày đó, lọc KQL action: failed rồi tạo bảng tương quan giữa UserName và Source\_ip. Nếu thấy sau chuỗi failed xuất hiện một bản ghi action: success từ chính IP 238.163.231.224 ➔ Chốt ngay **True Positive** và Escalate cho L2 để ngắt phiên VPN và reset mật khẩu tài khoản Suleman!

## 4. Useful Commands / Cheatsheet <a href="#id-4-useful-commands-cheatsheet-l-nh-th-c-chi-n" id="id-4-useful-commands-cheatsheet-l-nh-th-c-chi-n"></a>

#### 1. Cheatsheet ngôn ngữ truy vấn KQL (Kibana Query Language) cho SOC L1 <a href="#id-1-cheatsheet-ng-n-ng-truy-v-n-kql-kibana-query-language-cho-soc-l1" id="id-1-cheatsheet-ng-n-ng-truy-v-n-kql-kibana-query-language-cho-soc-l1"></a>

```
# 1. Tìm kiếm tự do (Free text search) & dùng Wildcard (*)
"United States"
United*

# 2. Kết hợp toán tử logic (AND, OR, AND NOT)
"United States" AND "Virginia"
"United States" OR "England"
"United States" AND NOT ("Florida")

# 3. Tìm kiếm chính xác theo trường (Field-based search) — Chuẩn thực chiến SOC
Source_ip: 238.163.231.224 AND UserName: Suleman

# 4. Săn tìm các nỗ lực đăng nhập VPN thất bại (dùng để tạo Failed Connection Visualization)
action: failed

# 5. Lọc các kết nối thất bại KHÔNG đến từ dải IP nội bộ văn phòng (loại trừ False Positive)
action: failed AND NOT Source_ip: 10.0.0.*

# 6. Tìm kiếm nhiều giá trị trên cùng một trường (VD: kiểm tra nhiều tài khoản nhạy cảm)
UserName: ("admin" or "administrator" or "Suleman") AND action: ("failed" or "success")
```

#### 2. Lệnh CLI kiểm tra nhanh sức khỏe cụm Elasticsearch (dành cho Blue Team / SOC Engineer) <a href="#id-2-l-nh-cli-ki-m-tra-nhanh-s-c-kh-e-c-m-elasticsearch-d-nh-cho-blue-team-soc-engineer" id="id-2-l-nh-cli-ki-m-tra-nhanh-s-c-kh-e-c-m-elasticsearch-d-nh-cho-blue-team-soc-engineer"></a>

```bash
# Kiểm tra trạng thái sức khỏe (Health: green / yellow / red) của cụm Elasticsearch qua API
curl -s "http://localhost:9200/_cluster/health?pretty"

# Liệt kê toàn bộ danh sách các Indices đang lưu trữ log và dung lượng của chúng
curl -s "http://localhost:9200/_cat/indices?v"
```

