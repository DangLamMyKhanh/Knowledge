# Splunk Basics: Architecture & Navigation

## 1. Concept

**Splunk** là một trong những nền tảng phân tích dữ liệu và **SIEM** phổ biến nhất thế giới trong các doanh nghiệp lớn. Splunk giúp đội SOC thu thập log từ hàng nghìn thiết bị (Windows, Linux, Web Server, Database...), chuẩn hóa thành dữ liệu có cấu trúc và cho phép truy vấn, săn tìm mối đe dọa siêu nhanh thông qua ngôn ngữ truy vấn riêng gọi là **SPL (Search Processing Language)**.

* **Ví dụ thực tế (ELI5 — Thư viện khổng lồ):** Hãy tưởng tượng hệ thống Splunk giống như một **Thư viện Quốc gia**:
  * **Splunk Forwarder** là **Đội xe vận chuyển**: Chạy tới từng nhà xuất bản (Endpoint/Server) gom sách (Raw Logs) chở về thư viện mà không làm ảnh hưởng đến công việc của nhà xuất bản.
  * **Splunk Indexer** là **Đội ngũ Thủ thư**: Nhận sách về, phân loại theo chủ đề, dán mã vạch (Parsing & Normalization thành các cặp Field-Value) rồi xếp ngay ngắn lên từng kệ (Indexes).
  * **Splunk Search Head** là **Máy tính tra cứu tại quầy**: Nơi độc giả (**SOC Analyst**) gõ từ khóa (**SPL**) để hệ thống chạy vào kho của Thủ thư lấy ra đúng trang sách cần tìm chỉ trong vài giây.

## 2. Key Mechanism <a href="#id-2-key-mechanism-c-ch-ho-t-ng" id="id-2-key-mechanism-c-ch-ho-t-ng"></a>

#### Phần A: Luồng dữ liệu qua 3 thành phần cốt lõi (3 Core Components) <a href="#ph-n-a-lu-ng-d-li-u-qua-3-th-nh-ph-n-c-t-l-i-3-core-components" id="ph-n-a-lu-ng-d-li-u-qua-3-th-nh-ph-n-c-t-l-i-3-core-components"></a>

1. **Splunk Forwarder (Thu thập):** Là một Agent siêu nhẹ cài trực tiếp trên các Endpoint cần giám sát (Web Server, máy Windows chạy Event Logs/PowerShell/Sysmon, máy Linux, Database...). Nhiệm vụ duy nhất của nó là đọc log và đẩy về Indexer (thường qua cổng mặc định TCP 9997) mà tốn rất ít CPU/RAM.
2. **Splunk Indexer (Xử lý & Lưu trữ):** Đóng vai trò "trái tim" của Splunk. Nó nhận luồng log thô từ Forwarder, thực hiện **Parse & Normalize** thành các cặp **Field-Value**, phân loại vào các **Index** và lưu trữ dưới dạng các sự kiện (Events) tối ưu cho việc tìm kiếm.
3. **Splunk Search Head (Tìm kiếm & Hiển thị):** Giao diện web (mặc định chạy trên cổng TCP 8000) nơi SOC Analyst tương tác thông qua ứng dụng **Search & Reporting**. Khi Analyst gõ câu lệnh **SPL**, Search Head gửi yêu cầu xuống Indexer và trả kết quả về dưới dạng bảng/biểu đồ hoặc các cặp Field-Value.

#### Phần B: Điều hướng giao diện Splunk (Navigating Splunk UI) <a href="#ph-n-b-i-u-h-ng-giao-di-n-splunk-navigating-splunk-ui" id="ph-n-b-i-u-h-ng-giao-di-n-splunk-navigating-splunk-ui"></a>

Khi đăng nhập vào Search Head, SOC Analyst cần nắm vững 4 khu vực chính:

* **Splunk Bar (Thanh trên cùng):** Chuyển nhanh giữa các Apps và truy cập 5 mục hệ thống: Messages (thông báo hệ thống), Settings (cấu hình), Activity (theo dõi tiến độ các lệnh search đang chạy), Help và Find.
* **Apps Panel (Cột bên trái):** Liệt kê các ứng dụng đã cài đặt. Ứng dụng mặc định quan trọng nhất với SOC là **Search & Reporting**.
* **Explore Splunk:** Lối tắt nhanh để thêm nguồn dữ liệu (Add Data), cài thêm App bảo mật (Add New Apps) và xem tài liệu hướng dẫn.
* **Home Dashboard:** Màn hình hiển thị các bảng điều khiển tổng quan. Các Dashboard do chính Analyst tự tạo có thể xem riêng tại tab **Yours**.

## 3. Security Perspective <a href="#id-3-security-perspective-g-c-nh-n-b-o-m-t-quan-tr-ng-nh-t" id="id-3-security-perspective-g-c-nh-n-b-o-m-t-quan-tr-ng-nh-t"></a>

#### 🔴 Attacker View (Red Team) <a href="#attacker-view-red-team" id="attacker-view-red-team"></a>

Kẻ tấn công cực kỳ ngại bị Splunk ghi lại hành vi, nên thường nhắm vào chính hạ tầng Splunk (MITRE ATT\&CK **T1562.001 — Impair Defenses**):

* **Tắt Splunk Forwarder trên máy nạn nhân:** Sau khi leo thang lên quyền Admin/Root, hacker chạy lệnh net stop SplunkForwarder (Windows) hoặc systemctl stop splunk (Linux), hoặc tạo rule Firewall chặn cổng 9997 để cắt đứt đường truyền log về Indexer.
* **Tấn công trực tiếp Search Head / Deployment Server:** Nếu doanh nghiệp để lộ cổng Web 8000 hoặc dùng mật khẩu yếu (admin:changeme), hacker có thể chiếm quyền điều khiển Splunk, tắt toàn bộ Detection Alerts hoặc lợi dụng chính Splunk Deployment Server để phát tán mã độc ngược lại xuống hàng nghìn máy đang cài Forwarder!

#### 🔵 Defender View (Blue Team / SOC) <a href="#defender-view-blue-team-soc" id="defender-view-blue-team-soc"></a>

Chuyên gia SOC không chỉ dùng Splunk để tìm mã độc mà còn phải giám sát xem **Forwarder của các máy có đang "sống" hay không**. Nếu một máy chủ quan trọng đột nhiên ngừng gửi log về Indexer, đó là dấu hiệu đỏ (Red Flag) của việc bị lỗi kỹ thuật hoặc bị hacker tắt Agent.

**Dấu hiệu nhận biết Splunk Forwarder bị tắt bất thường:**

* **Windows Event ID 7036 (System Log):** Ghi nhận dịch vụ SplunkForwarder chuyển sang trạng thái stopped.
* **Splunk Internal Log (index=\_internal):** Không còn nhận được tín hiệu nhịp tim (heartbeat) từ hostname đó trong một khoảng thời gian (VD: > 15 phút).

**Giả lập dòng Log Windows (Event ID 7036) khi Hacker tắt Splunk Forwarder:**

```
03/27/2025 03:12:44 AM
LogName=System
SourceName=Service Control Manager
EventCode=7036
Type=Information
ComputerName=DB-PROD-01
Message=The SplunkForwarder service entered the stopped state.
```

Phản ứng của SOC: Khi thấy cảnh báo SplunkForwarder trên máy chủ DB-PROD-01 bị tắt lúc 3 giờ sáng (không có lịch bảo trì từ IT), SOC L1 lập tức kiểm tra các log tiến trình (Event ID 4688 / Sysmon 1) ngay trước thời điểm 03:12:44 AM trên chính máy đó để xem tài khoản nào đã chạy lệnh tắt dịch vụ, sau đó Escalate ngay lên L2.

## 4. Useful Commands / Cheatsheet <a href="#id-4-useful-commands-cheatsheet-l-nh-th-c-chi-n" id="id-4-useful-commands-cheatsheet-l-nh-th-c-chi-n"></a>

#### 1. Các câu lệnh SPL (Search Processing Language) nền tảng nhất cho SOC L1 <a href="#id-1-c-c-c-u-l-nh-spl-search-processing-language-n-n-t-ng-nh-t-cho-soc-l1" id="id-1-c-c-c-u-l-nh-spl-search-processing-language-n-n-t-ng-nh-t-cho-soc-l1"></a>

```splunk
# 1. Tìm kiếm cơ bản theo Index, Sourcetype và từ khóa (lọc log đăng nhập thất bại trên Windows)
index=wineventlog sourcetype=WinEventLog:Security EventCode=4625

# 2. Chỉ hiển thị các cột quan trọng dạng bảng (table) và sắp xếp theo thời gian mới nhất (sort)
index=wineventlog EventCode=4625
| table _time, host, Account_Name, Source_Network_Address
| sort - _time

# 3. Thống kê số lượng sự kiện (stats count) để phát hiện IP nào đang Brute-force nhiều nhất
index=wineventlog EventCode=4625
| stats count by Source_Network_Address, Account_Name
| sort - count

# 4. Xem nhanh Top 10 giá trị xuất hiện nhiều nhất của một trường (VD: Top 10 IP truy cập Web)
index=web_logs | top limit=10 clientip

# 5. Kiểm tra sức khỏe hệ thống: Liệt kê các máy (Forwarder) đang gửi log về Splunk
| metadata type=hosts index=*
| eval last_seen=strftime(lastTime, "%Y-%m-%d %H:%M:%S")
| table host, totalCount, last_seen
```

#### 2. Lệnh CLI kiểm tra trạng thái Splunk Forwarder trên máy chủ Linux / Windows <a href="#id-2-l-nh-cli-ki-m-tra-tr-ng-th-i-splunk-forwarder-tr-n-m-y-ch-linux-windows" id="id-2-l-nh-cli-ki-m-tra-tr-ng-th-i-splunk-forwarder-tr-n-m-y-ch-linux-windows"></a>

```bash
# Kiểm tra trạng thái hoạt động của Splunk Universal Forwarder trên Linux
/opt/splunkforwarder/bin/splunk status

# Kiểm tra xem Forwarder đang trỏ về địa chỉ IP/Port Indexer nào
/opt/splunkforwarder/bin/splunk list forward-server
```

```powershell
# Kiểm tra trạng thái dịch vụ SplunkForwarder trên Windows (Running hay Stopped)
Get-Service -Name "SplunkForwarder"

# Kiểm tra trạng thái chi tiết bằng chính file thực thi của Splunk Forwarder
& "C:\Program Files\SplunkUniversalForwarder\bin\splunk.exe" status

# Kiểm tra xem Forwarder trên Windows đang đẩy log về IP/Port Indexer nào
& "C:\Program Files\SplunkUniversalForwarder\bin\splunk.exe" list forward-server
```
