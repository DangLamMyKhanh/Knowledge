# SIEM Fundamentals & Log Ingestion

## 1. Concept

Trong một hệ thống mạng doanh nghiệp, mọi thiết bị từ máy tính cá nhân, máy chủ đến Firewall, Router đều liên tục sinh ra hàng trăm log mỗi giây. Nếu không có công cụ quản lý, đội SOC sẽ rơi vào tình trạng **"Logs everywhere, answers nowhere"** (Log ở khắp mọi nơi nhưng không tìm thấy câu trả lời) do 5 rào cản lớn: Quá nhiều nguồn log phân tán, không tập trung (phải SSH/RDP từng máy), thiếu ngữ cảnh khi xem log rời rạc, con người không thể đọc thủ công, và mỗi hãng lại dùng một định dạng (format) log khác nhau.

**SIEM (Security Information and Event Management)** là giải pháp bảo mật trung tâm giúp thu thập log từ mọi thiết bị trong mạng, chuẩn hóa chúng về cùng một định dạng, xâu chuỗi (tương quan) các sự kiện và tự động phát hiện mối đe dọa theo thời gian thực dựa trên **Detection Rules**.

* **Ví dụ thực tế (ELI5):** Hãy tưởng tượng một thành phố có 1.000 camera giao thông, cảm biến ngân hàng và báo cháy nhưng mỗi cái nói một thứ tiếng khác nhau và lưu băng tại chỗ. Nếu không có trung tâm chỉ huy, cảnh sát phải chạy tới từng ngã tư để xem lại băng. **SIEM** chính là **Trung tâm Chỉ huy Thông minh**: kéo toàn bộ tín hiệu về một màn hình duy nhất (**Centralized Collection**), dịch tất cả sang cùng một ngôn ngữ (**Normalization**), ghép nối manh mối từ nhiều khu vực (**Correlation**) và tự động hú còi khi thấy dấu hiệu tội phạm (**Real-time Alerting**).

**Phân loại 2 nhóm Nguồn Log (Log Sources) chính đổ về SIEM:**

<table data-header-hidden><thead><tr><th width="189.39996337890625"></th><th width="193.20001220703125"></th><th></th></tr></thead><tbody><tr><td>Loại nguồn Log</td><td>Thiết bị tiêu biểu</td><td>Ví dụ sự kiện được ghi lại</td></tr><tr><td><strong>Host-Centric Logs</strong> (Log từ thiết bị đầu cuối)</td><td>Windows, Linux, Servers</td><td>Đăng nhập/xác thực, truy cập file, chạy tiến trình (Process), chạy PowerShell, chỉnh sửa Registry.</td></tr><tr><td><strong>Network-Centric Logs</strong> (Log từ thiết bị mạng)</td><td>Firewall, IDS/IPS, Router, VPN</td><td>Kết nối SSH/FTP, lưu lượng Web (HTTP/HTTPS), truy cập VPN, chia sẻ file qua mạng (SMB).</td></tr></tbody></table>

## 2. Key Mechanism <a href="#id-2-key-mechanism-c-ch-ho-t-ng" id="id-2-key-mechanism-c-ch-ho-t-ng"></a>

Một dòng log thô đi từ thiết bị cho đến khi biến thành Alert trên màn hình SOC sẽ trải qua 5 bước cốt lõi:

#### Bước 1: Sinh Log tại nguồn (Log Sources) <a href="#b-c-1-sinh-log-t-i-ngu-n-log-sources" id="b-c-1-sinh-log-t-i-ngu-n-log-sources"></a>

* **Windows:** Lưu sự kiện trong **Event Viewer**, gán cho mỗi loại hành động một **Event ID** duy nhất (VD: 4624, 4688, 104).
* **Linux & Web Server:** Lưu log dưới dạng file văn bản trong thư mục /var/log/:
  * /var/log/auth.log (Ubuntu/Debian) hoặc /var/log/secure (CentOS/RHEL): Log xác thực (SSH, sudo).
  * /var/log/httpd hoặc /var/log/apache2: Log HTTP Request/Response và lỗi Web Server.
  * /var/log/cron: Log các tác vụ chạy ngầm định kỳ (Cron jobs).
  * /var/log/kern: Log các sự kiện của nhân hệ điều hành (Kernel).

#### Bước 2: Thu thập Log (Log Ingestion — 4 phương pháp) <a href="#b-c-2-thu-th-p-log-log-ingestion-4-ph-ng-ph-p" id="b-c-2-thu-th-p-log-log-ingestion-4-ph-ng-ph-p"></a>

1. **Agent / Forwarder:** Cài phần mềm nhẹ (như Splunk Universal Forwarder, Elastic Beats) lên Endpoint để đẩy log về SIEM.
2. **Syslog:** Giao thức tiêu chuẩn cực phổ biến để đẩy log real-time từ Linux, Firewall, Router, Database về SIEM.
3. **Port-Forwarding:** SIEM mở sẵn một cổng mạng (port) lắng nghe, các thiết bị chủ động gửi log thẳng tới cổng đó.
4. **Manual Upload:** Tải file log offline lên SIEM thủ công để phân tích nhanh (thường dùng trong điều tra sự cố/DFIR).

#### Bước 3: Parsing & Normalization (Tách trường & Chuẩn hóa) <a href="#b-c-3-parsing-normalization-t-ch-tr-ng-chu-n-h-a" id="b-c-3-parsing-normalization-t-ch-tr-ng-chu-n-h-a"></a>

* **Parsing:** Bóc tách một dòng log thô rối rắm thành các cặp **Field-Value** (VD: src\_ip=10.0.0.5, user=haris).
* **Normalization:** Chuyển đổi các trường dữ liệu từ nhiều hãng khác nhau (Windows, Linux, Cisco...) về **một chuẩn thống nhất** để dễ viết rule và tìm kiếm đồng loạt.

#### Bước 4: Correlation & Detection Rules (Tương quan & Quy tắc phát hiện) <a href="#b-c-4-correlation-detection-rules-t-ng-quan-quy-t-c-ph-t-hi-n" id="b-c-4-correlation-detection-rules-t-ng-quan-quy-t-c-ph-t-hi-n"></a>

SIEM kết nối các sự kiện tưởng chừng vô hại ở nhiều nguồn khác nhau trong cùng khung thời gian.

* Ví dụ kinh điển (trong vòng 5 phút): (1) User Haris đăng nhập **VPN** từ IP lạ ➔ (2) Truy cập thư mục chia sẻ (**File Server**) ➔ (3) Chạy script **PowerShell** ➔ (4) Mở kết nối mạng đẩy dữ liệu ra ngoài (**Firewall**). Từng hành động riêng lẻ có thể bình thường, nhưng SIEM tương quan cả 4 lại sẽ nổ Alert **Potential Data Exfiltration**!

#### Bước 5: Alerting & Dashboards <a href="#b-c-5-alerting-dashboards" id="b-c-5-alerting-dashboards"></a>

Khi log khớp với điều kiện logic của **Detection Rule**, SIEM kích hoạt **Real-time Alert** và hiển thị tổng quan qua các **Dashboards** (thống kê số sự kiện thu thập, top failed logins, sức khỏe hệ thống, danh sách rule kích hoạt...).

## 3. Security Perspective <a href="#id-3-security-perspective-g-c-nh-n-b-o-m-t-quan-tr-ng-nh-t" id="id-3-security-perspective-g-c-nh-n-b-o-m-t-quan-tr-ng-nh-t"></a>

#### 🔴 Attacker View (Red Team) <a href="#attacker-view-red-team" id="attacker-view-red-team"></a>

Kẻ tấn công luôn tìm cách né tránh hoặc làm mù hệ thống SIEM trong giai đoạn sau khi xâm nhập (**Post-Exploitation**):

* **Xóa dấu vết (Indicator Removal — MITRE T1070.001):** Sau khi chiếm quyền, hacker chạy lệnh xóa sạch Windows Event Logs (wevtutil cl System hoặc Clear-EventLog) hoặc xóa trắng /var/log/auth.log trên Linux để phi tang chứng cứ.
* **Trinh sát nội bộ (System Owner/User Discovery — MITRE T1033):** Ngay khi vừa có được shell trên máy nạn nhân, phản xạ đầu tiên của hacker (hoặc kịch bản tự động) là gõ whoami, ipconfig, net user để xem mình đang có quyền gì.
* **Né ngưỡng Rule (Threshold Evasion):** Nếu Detection Rule đặt ngưỡng cảnh báo khi đăng nhập sai 5 lần trong 10 giây hoặc đẩy dữ liệu ra ngoài > 25 MB, hacker sẽ cố tình thử chậm lại (4 lần mỗi 15 giây) hoặc chia nhỏ file thành từng gói 15 MB để lách rule.

#### 🔵 Defender View (Blue Team / SOC) <a href="#defender-view-blue-team-soc" id="defender-view-blue-team-soc"></a>

Nhờ việc đẩy log **Real-time** về SIEM, ngay cả khi kẻ tấn công xóa sạch log trên máy nạn nhân, bản sao log trước đó vẫn nằm nguyên trong SIEM — **và chính hành động xóa log đó lại kích hoạt Alert nghiêm trọng!**

**2 Use-Case phát hiện kinh điển trên SIEM:**

1. **Use-Case 1 — Phát hiện xóa Event Log (Windows Event ID 104):** Bất cứ khi nào System/Application log bị xóa, Windows ghi nhận Event ID 104 (với Security log là 1102).
   * Logic Rule: Log Source == WinEventLog AND EventID == 104 ➔ Trigger Alert **Event Log Cleared**.
2. **Use-Case 2 — Phát hiện lệnh trinh sát whoami (Windows Event ID 4688):** Khi có tiến trình mới được tạo, Windows ghi nhận Event ID 4688 (cần bật Audit Process Creation).
   * Logic Rule: Log Source == WinEventLog AND EventID == 4688 AND NewProcessName CONTAINS "whoami" ➔ Trigger Alert **WHOAMI Command Execution Detected**.

**Giả lập 2 dòng Log đã được SIEM chuẩn hóa (Normalized Logs) kích hoạt Alert:**

```json
// Use-Case 1: Kẻ tấn công xóa System Event Log (Event ID 104)
{
  "timestamp": "2025-03-26T14:22:10Z",
  "log_source": "WinEventLog:System",
  "host": "WEB-SRV-02",
  "event_id": 104,
  "user": "CORP\\iis_apppool",
  "message": "The System log file was cleared.",
  "triggered_rule": "Event Log Cleared"
}

// Use-Case 2: Tài khoản dịch vụ Web chạy lệnh whoami (Event ID 4688)
{
  "timestamp": "2025-03-26T14:21:05Z",
  "log_source": "WinEventLog:Security",
  "host": "WEB-SRV-02",
  "event_id": 4688,
  "user": "CORP\\iis_apppool",
  "parent_process": "C:\\Windows\\System32\\inetsrv\\w3wp.exe",
  "new_process_name": "C:\\Windows\\System32\\whoami.exe",
  "triggered_rule": "WHOAMI command Execution DETECTED"
}
```

Phân tích của SOC: Tài khoản dịch vụ web (iis\_apppool / tiến trình w3wp.exe) tự dưng chạy whoami.exe, và chỉ 1 phút sau lại xóa sạch System Log (Event ID 104) -> **100% True Positive (Web Shell / RCE)!** SOC lập tức cô lập WEB-SRV-02, chặn IP tấn công và liên hệ chủ sở hữu hệ thống. (Ngược lại, nếu whoami do script kiểm tra tự động của IT Admin chạy thì đánh dấu False Positive và tinh chỉnh/tune rule loại trừ tài khoản đó).

## 4. Useful Commands / Cheatsheet <a href="#id-4-useful-commands-cheatsheet-l-nh-th-c-chi-n" id="id-4-useful-commands-cheatsheet-l-nh-th-c-chi-n"></a>

#### 1. Kiểm tra nhanh Log trên máy chủ Linux (Host & Web Logs) <a href="#id-1-ki-m-tra-nhanh-log-tr-n-m-y-ch-linux-host-web-logs" id="id-1-ki-m-tra-nhanh-log-tr-n-m-y-ch-linux-host-web-logs"></a>

```bash
# Theo dõi real-time các nỗ lực đăng nhập SSH (phát hiện brute-force trên Ubuntu/Debian)
tail -f /var/log/auth.log | grep -iE "Failed password|Accepted password"

# Kiểm tra log truy cập Web Server (Apache/HTTPD) để tìm dấu hiệu tấn công Web (SQLi, LFI, Webshell)
grep -iE "union|select|\.\./|whoami|cmd=" /var/log/apache2/access.log

# Kiểm tra các tác vụ chạy ngầm định kỳ (Cron jobs) xem hacker có cài Persistence không
cat /var/log/cron | tail -n 50
```

#### 2. Truy vấn Event ID 104 & 4688 trực tiếp trên Windows (PowerShell) <a href="#id-2-truy-v-n-event-id-104-4688-tr-c-ti-p-tr-n-windows-powershell" id="id-2-truy-v-n-event-id-104-4688-tr-c-ti-p-tr-n-windows-powershell"></a>

```powershell
# Kiểm tra xem System Log có từng bị xóa hay không (Event ID 104)
Get-WinEvent -FilterHashtable @{LogName='System'; ID=104} -MaxEvents 10 | Format-List TimeCreated, Message

# Tìm các sự kiện thực thi lệnh whoami trong Security Log (Event ID 4688)
Get-WinEvent -FilterHashtable @{LogName='Security'; ID=4688} | Where-Object {$_.Message -like "*whoami*"} | Select-Object TimeCreated, Message
```

#### 3. Viết Detection Rule tương ứng trên Splunk (SPL) <a href="#id-3-vi-t-detection-rule-t-ng-ng-tr-n-splunk-spl" id="id-3-vi-t-detection-rule-t-ng-ng-tr-n-splunk-spl"></a>

```spl
# Rule 1: Phát hiện hành vi xóa log (Event ID 104 hoặc 1102)
index=wineventlog (EventCode=104 OR EventCode=1102)
| table _time, host, user, EventCode, Message

# Rule 2: Phát hiện thực thi lệnh whoami (Event ID 4688)
index=wineventlog EventCode=4688 NewProcessName="*whoami*"
| table _time, host, Account_Name, ParentProcessName, NewProcessName
```

