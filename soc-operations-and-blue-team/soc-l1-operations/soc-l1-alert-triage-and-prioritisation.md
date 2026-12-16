# 📝 SOC L1 Alert Triage & Prioritisation

## 1. Concept (Khái niệm cơ bản)

Trong môi trường doanh nghiệp, mỗi ngày có hàng triệu hành động diễn ra (đăng nhập, mở file, chạy tiến trình...). Hệ thống ghi lại tất cả dưới dạng **Event (Sự kiện)** và lưu thành **Log**. Con người không thể ngồi đọc hàng triệu dòng log mỗi ngày bằng mắt thường.

Do đó, các giải pháp bảo mật sẽ tự động lọc và chỉ báo động khi thấy dấu hiệu bất thường — đó gọi là **Alert (Cảnh báo)**. **Alert Triage** là quá trình chuyên gia SOC L1 tiếp nhận, phân loại, điều tra sơ bộ các cảnh báo này để xác định đâu là mối đe dọa thật (**True Positive**) và đâu là báo động giả (**False Positive**).

* **Ví dụ thực tế (ELI5):** Hãy tưởng tượng một tòa nhà ngân hàng. Camera quay lại mọi người ra vào suốt 24/7 chính là **Event/Log**. Lúc 2 giờ sáng, cảm biến chuyển động ở két sắt reo chuông — đó là **Alert**. Nhân viên bảo vệ trực ca đêm chạy tới xem camera để kiểm tra xem đó là trộm thật hay chỉ là con mèo đi lạc — hành động đó chính là **Alert Triage**.

**Các nền tảng quản lý Alert phổ biến (Alert Management Platforms):**

<table data-header-hidden><thead><tr><th width="123"></th><th width="189.4000244140625"></th><th></th></tr></thead><tbody><tr><td>Nền tảng</td><td>Ví dụ tiêu biểu</td><td>Vai trò trong SOC</td></tr><tr><td><strong>SIEM</strong></td><td>Splunk ES, Elastic Security</td><td>Trung tâm thu thập log và quản lý alert chính của hầu hết các đội SOC.</td></tr><tr><td><strong>EDR / NDR</strong></td><td>MS Defender, CrowdStrike</td><td>Giám sát sâu ở mức Endpoint/Network. Có dashboard riêng nhưng thường được đổ về SIEM/SOAR.</td></tr><tr><td><strong>SOAR</strong></td><td>Splunk SOAR, Cortex XSOAR</td><td>Tổng hợp alert từ nhiều nguồn và tự động hóa quy trình xử lý (dùng ở các SOC lớn).</td></tr><tr><td><strong>ITSM</strong></td><td>Jira, TheHive</td><td>Quản lý công việc và theo dõi sự cố theo dạng Ticket chuyên biệt.</td></tr></tbody></table>

**Phân vai trong quy trình Triage:**

* **SOC L1 Analyst:** Tuyến phòng thủ đầu tiên — trực tiếp Triage alert, lọc nhiễu (False Positive) và leo thang (Escalate) các mối đe dọa thật lên L2.
* **SOC L2 Analyst:** Tiếp nhận alert từ L1, phân tích chuyên sâu (Deep-dive Analysis) và thực hiện ngăn chặn/khắc phục (Remediation).
* **SOC Engineer:** Xây dựng và tinh chỉnh hệ thống để đảm bảo Alert chứa đủ ngữ cảnh (context) giúp L1 điều tra hiệu quả.
* **SOC Manager:** Theo dõi tốc độ và chất lượng Triage để đảm bảo không bỏ lọt cuộc tấn công nào.

***

## 2. Key Mechanism (Cơ chế hoạt động)

Một Alert đi từ lúc sinh ra đến khi được đóng lại sẽ trải qua các bước cốt lõi sau:

#### Bước 1: Hình thành Alert & Đọc hiểu thuộc tính (Alert Properties) <a href="#b-c-1-h-nh-th-nh-alert-c-hi-u-thu-c-t-nh-alert-properties" id="b-c-1-h-nh-th-nh-alert-c-hi-u-thu-c-t-nh-alert-properties"></a>

Khi có sự kiện xảy ra, hệ thống đẩy log về SIEM/EDR. Nếu khớp với Detection Rule, Alert sẽ được tạo với 8 thuộc tính quan trọng:

1. **Alert Time:** Thời điểm tạo cảnh báo (thường trễ hơn Event Time vài phút do độ trễ xử lý log).
2. **Alert Name:** Tên mô tả ngắn gọn bản chất cảnh báo (VD: Windows RDP Bruteforce, Potential Data Exfiltration).
3. **Alert Severity:** Mức độ nghiêm trọng do Detection Engineer đặt sẵn: 🟢 Low/Informational -> 🟡 Medium -> 🟠 High -> 🔴 Critical.
4. **Alert Status:** Trạng thái xử lý: 🆕 New/Unassigned -> 🔄 In Progress -> ✅ Closed/Resolved.
5. **Alert Verdict:** Kết luận phân loại: 🔴 True Positive (Mối đe dọa thật) hoặc 🟢 False Positive (Không phải tấn công).
6. **Alert Assignee:** Người chịu trách nhiệm xử lý Alert đó.
7. **Alert Description:** Giải thích logic của rule, lý do nghi ngờ tấn công và hướng dẫn sơ bộ cách Triage.
8. **Alert Fields:** Các trường dữ liệu thực tế kích hoạt cảnh báo (Hostname, IP, User, Command-line...).

#### Bước 2: Sắp xếp thứ tự ưu tiên (Alert Prioritisation) <a href="#b-c-2-s-p-x-p-th-t-u-ti-n-alert-prioritisation" id="b-c-2-s-p-x-p-th-t-u-ti-n-alert-prioritisation"></a>

Khi hàng đợi (Queue) có hàng chục cảnh báo, L1 phải chọn đúng Alert để làm trước theo nguyên tắc 3 bước:

1. **Filter (Lọc):** Chỉ nhận các Alert ở trạng thái New / Unassigned để tránh làm trùng với đồng đội.
2. **Sort by Severity (Xếp theo độ nghiêm trọng):** Luôn xử lý từ **Critical -> High -> Medium -> Low**.
3. **Sort by Time (Xếp theo thời gian):** Luôn chọn **Alert CŨ NHẤT trước (Oldest first)**. Lý do: Nếu cả 2 đều là tấn công thật, hacker ở vụ cũ hơn có thể đã sắp hoàn thành việc đánh cắp dữ liệu (Data Exfiltration), trong khi kẻ ở vụ mới chỉ mới đang dò quét.

#### Bước 3: Quy trình Alert Triage (3 Giai đoạn) <a href="#b-c-3-quy-tr-nh-alert-triage-3-giai-o-n" id="b-c-3-quy-tr-nh-alert-triage-3-giai-o-n"></a>

1. **Initial Actions (Hành động ban đầu):** Tự gán (Assign) Alert cho mình -> Chuyển trạng thái sang In Progress -> Đọc kỹ Name, Description và các Indicators (IP, Hostname, Hash...).
2. **Investigation (Điều tra):** Dựa vào **Workbook/Playbook** (nếu có) và thực hiện 4 bước:
   * Xác định đối tượng bị ảnh hưởng (User, Hostname, Network, Cloud...).
   * Xác định hành động nghi vấn (Brute-force, Malware, Phishing...).
   * Kiểm tra các **Surrounding Events** (các log diễn ra ngay trước và sau Event Time).
   * Tra cứu **Threat Intelligence** (VirusTotal, AbuseIPDB...) để kiểm chứng IP/Hash/Domain.
3. **Final Actions (Kết luận):** Đưa ra **Verdict** (True/False Positive) -> Viết Comment chi tiết giải thích quá trình phân tích và lý do kết luận -> Chuyển trạng thái sang Closed (hoặc Escalate lên L2 nếu là True Positive nghiêm trọng).

## 3. Security Perspective (Góc nhìn Bảo mật) <a href="#id-3-security-perspective-g-c-nh-n-b-o-m-t-quan-tr-ng-nh-t" id="id-3-security-perspective-g-c-nh-n-b-o-m-t-quan-tr-ng-nh-t"></a>

#### 🔴 Attacker View (Red Team) <a href="#attacker-view-red-team" id="attacker-view-red-team"></a>

Kẻ tấn công hiểu rất rõ cách vận hành của SOC L1 và thường tìm cách khai thác điểm yếu của con người/quy trình Triage:

* **Alert Fatigue (Gây quá tải cảnh báo / Đánh lạc hướng):** Attacker cố tình chạy các công cụ ồn ào (như Nmap, Hydra, Nuclei) tạo ra hàng trăm cảnh báo mức Medium/High ở một máy chủ không quan trọng để làm L1 bị rối và mất tập trung, trong khi âm thầm thực hiện hành vi nguy hiểm thật sự (như đánh cắp dữ liệu) ở một máy chủ khác.
* **Low-and-Slow / Off-hours Attack:** Tấn công chậm rãi (VD: thử mật khẩu 1 lần mỗi 15 phút để né ngưỡng Detection Rule) hoặc tấn công vào đêm khuya/cuối tuần khi nhân sự L1 mỏng và dễ mệt mỏi.
* **Living off the Land (LotL):** Sử dụng các công cụ hợp pháp có sẵn của Windows (PowerShell, certutil, WMI) để hòa lẫn vào các hoạt động bình thường của IT Admin, đánh lừa L1 đóng nhầm thành False Positive.

#### 🔵 Defender View (Blue Team / SOC) <a href="#defender-view-blue-team-soc" id="defender-view-blue-team-soc"></a>

Để không sập bẫy của Attacker, SOC L1 không bao giờ chỉ nhìn vào **một dòng Alert đơn lẻ** mà luôn phải phân tích **Surrounding Events** (ngữ cảnh xung quanh).

**Dấu hiệu nhận biết điển hình (Windows RDP Brute-force dẫn đến Compromise):**

* **Event ID 4625 (Windows Security Log):** Đăng nhập thất bại (An account failed to log on) lặp lại liên tục với tần suất cao từ cùng một Source IP.
* **Event ID 4624 (Windows Security Log):** Đăng nhập thành công (An account was successfully logged on) với Logon Type: 10 (RemoteInteractive / RDP) xuất hiện ngay sau chuỗi 4625. -> **Dấu hiệu cực kỳ nguy hiểm (True Positive)!**

**Giả lập Alert JSON trên SIEM (Elastic/Splunk) khi Triage:**

```json
{
  "alert_time": "2025-03-21T15:35:02Z",
  "event_time": "2025-03-21T15:32:10Z",
  "alert_name": "Windows RDP Bruteforce Followed by Successful Logon",
  "severity": "Critical",
  "status": "New",
  "assignee": "Unassigned",
  "alert_fields": {
    "destination_host": "FIN-SRV-01",
    "target_user": "administrator",
    "source_ip": "185.220.101.45",
    "failed_attempts_count": 142,
    "event_ids": [4625, 4624],
    "logon_type": 10
  }
}
```

Phân tích nhanh của L1: Alert Time trễ \~3 phút so với Event Time. Có 142 lần thất bại (4625) theo sau bởi 1 lần thành công (4624, Logon Type 10) vào tài khoản administrator trên máy chủ tài chính (FIN-SRV-01) từ một IP nước ngoài (sau khi L1 tra cứu trên AbuseIPDB/IPinfo thấy thuộc dải Tor Exit Node tại nước ngoài). L1 cần lập tức kiểm tra các log tiến trình (Process Creation - Event ID 4688 hoặc Sysmon 1) sau thời điểm 15:32:10Z để xem kẻ tấn công đã chạy lệnh gì, sau đó đánh dấu **True Positive** và **Escalate** ngay cho L2.

## 4. Useful Commands / Cheatsheet (Lệnh thực chiến) <a href="#id-4-useful-commands-cheatsheet-l-nh-th-c-chi-n" id="id-4-useful-commands-cheatsheet-l-nh-th-c-chi-n"></a>

Khi thực hiện bước **Investigation (Điều tra)** trong quá trình Triage, SOC L1 thường sử dụng các truy vấn SIEM để kiểm tra ngữ cảnh xung quanh Alert:

#### 1. Truy vấn Splunk (SPL) khi Triage Alert Windows Login <a href="#id-1-truy-v-n-splunk-spl-khi-triage-alert-windows-login" id="id-1-truy-v-n-splunk-spl-khi-triage-alert-windows-login"></a>

```spl
# Tìm tất cả các sự kiện đăng nhập thất bại (4625) và thành công (4624) từ IP nghi vấn
index=windows_security (EventCode=4625 OR EventCode=4624) src_ip="185.220.101.45"
| table _time, host, Account_Name, EventCode, Logon_Type, src_ip
| sort _time asc

# Kiểm tra Surrounding Events (các lệnh/tiến trình đã chạy) trên máy bị ảnh hưởng sau khi đăng nhập thành công
index=sysmon host="FIN-SRV-01" EventCode=1
| table _time, User, ParentImage, Image, CommandLine
| sort _time asc
```

#### 2. Truy vấn Elastic Security (KQL) khi Triage <a href="#id-2-truy-v-n-elastic-security-kql-khi-triage" id="id-2-truy-v-n-elastic-security-kql-khi-triage"></a>

```
# Lọc nhanh các sự kiện RDP (Logon Type 10) trên host bị ảnh hưởng
host.name: "FIN-SRV-01" and event.code: ("4624" or "4625") and winlog.event_data.LogonType: "10"

# Tìm các hành động tạo tiến trình đáng ngờ của user sau khi bị nghi chiếm quyền
host.name: "FIN-SRV-01" and user.name: "administrator" and event.category: "process"
```

#### 3. Checklist nhanh cho L1 trước khi đóng Alert (Triage Cheat Sheet) <a href="#id-3-checklist-nhanh-cho-l1-tr-c-khi-ng-alert-triage-cheat-sheet" id="id-3-checklist-nhanh-cho-l1-tr-c-khi-ng-alert-triage-cheat-sheet"></a>

```
[1] Assign alert -> Chuyển status sang "In Progress"
[2] Đọc kỹ Alert Time vs Event Time, Hostname, User, Source IP, CommandLine
[3] Check Threat Intel (VirusTotal / AbuseIPDB / Talos) cho IP, Domain, File Hash
[4] Search SIEM các Surrounding Events (+/- 15 phút quanh Event Time)
[5] Chốt Verdict (True Positive / False Positive) -> Ghi rõ bằng chứng vào Comment -> Close / Escalate
```

