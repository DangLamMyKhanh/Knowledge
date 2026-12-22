# Lockheed Martin Cyber Kill Chain

## 1. Concept

**Cyber Kill Chain** (do tập đoàn quốc phòng Lockheed Martin phát triển dựa trên khái niệm quân sự) là mô hình chia một cuộc tấn công mạng thành **7 giai đoạn liên tiếp nhau** từ lúc kẻ tấn công bắt đầu lên kế hoạch cho đến khi đạt được mục đích cuối cùng.

Nguyên lý cốt lõi cho đội phòng thủ (SOC): Kẻ tấn công phải thành công ở **cả 7 mắt xích**, còn đội SOC chỉ cần **cắt đứt MỘT mắt xích bất kỳ** là có thể chặn đứng toàn bộ cuộc tấn công (cắt càng sớm, thiệt hại càng thấp!).

* **Ví dụ thực tế (ELI5 — Kế hoạch cướp ngân hàng 7 bước):**
  1. **Reconnaissance:** Đứng ngoài quan sát giờ bảo vệ đổi ca, tìm tên giám đốc ngân hàng.
  2. **Weaponization:** Chế tạo chìa khóa vạn năng và bom khói.
  3. **Delivery:** Gửi một gói hàng giả có chứa thiết bị nghe lén vào phòng bảo vệ.
  4. **Exploitation:** Kích hoạt thiết bị để mở khóa cửa hậu.
  5. **Installation:** Lén gắn một chốt ẩn giữ cửa hậu luôn mở để lần sau quay lại dễ dàng.
  6. **Command & Control (C2):** Bật bộ đàm liên lạc với đồng bọn đang ngồi ngoài xe điều khiển từ xa.
  7. **Actions on Objectives:** Vào két sắt hốt tiền và xóa sạch băng camera giám sát.

## 2. Key Mechanism <a href="#id-2-key-mechanism-c-ch-ho-t-ng" id="id-2-key-mechanism-c-ch-ho-t-ng"></a>

7 giai đoạn của Cyber Kill Chain diễn ra theo trình tự sau:

<table data-header-hidden><thead><tr><th width="163"></th><th></th><th></th></tr></thead><tbody><tr><td>Giai đoạn (Phase)</td><td>Bản chất hoạt động</td><td>Kỹ thuật &#x26; Công cụ điển hình</td></tr><tr><td><strong>1. Reconnaissance</strong> (Trinh sát)</td><td>Thu thập thông tin mục tiêu qua <strong>OSINT</strong> (công cụ tìm kiếm, MXH, WHOIS, dữ liệu rò rỉ). Gồm <strong>Passive Recon</strong> (không chạm trực tiếp mục tiêu) và <strong>Active Recon</strong> (quét cổng, banner grabbing, social engineering).</td><td><strong>Email Harvesting</strong> (gom email cho phishing) bằng theHarvester, Hunter.io, OSINT Framework.</td></tr><tr><td><strong>2. Weaponization</strong> (Vũ khí hóa)</td><td>Kết hợp <strong>Malware</strong> + <strong>Exploit</strong> thành một <strong>Payload</strong> hoàn chỉnh (mua trên DarkWeb hoặc APT tự code). Dựng sẵn hạ tầng C2.</td><td>Chèn <strong>Macro/VBA</strong> độc hại vào file Word/Excel, tạo worm gắn vào USB, dựng trang OAuth/phishing giả mạo.</td></tr><tr><td><strong>3. Delivery</strong> (Phát tán)</td><td>Đưa payload vào môi trường mục tiêu.</td><td><strong>Phishing / Spear Phishing</strong> email, <strong>USB Drops</strong> (rải USB ở quán cafe/bãi xe hoặc gửi bưu điện in logo công ty), <strong>Watering Hole</strong> (hack website nạn nhân hay vào để tự động tải mã độc — Drive-by download).</td></tr><tr><td><strong>4. Exploitation</strong> (Khai thác)</td><td>Mã độc được thực thi, khai thác lỗ hổng để chiếm quyền truy cập ban đầu.</td><td>Thực thi Macro độc hại, khai thác <strong>Zero-day</strong> hoặc lỗ hổng <strong>CVE</strong> chưa vá.</td></tr><tr><td><strong>5. Installation</strong> (Cài đặt bền bỉ)</td><td>Cài đặt <strong>Persistent Backdoor</strong> để giữ quyền truy cập lâu dài ngay cả khi máy khởi động lại hoặc bị vá lỗi.</td><td>Cài <strong>Web Shell</strong> (.php, .asp, .jsp), <strong>Meterpreter</strong>, tạo/sửa <strong>Windows Service</strong> (T1543.003 qua sc.exe), thêm <strong>Registry Run Keys / Startup Folder</strong>, dùng <strong>Timestomping</strong> (sửa ngày giờ file để đánh lừa DFIR).</td></tr><tr><td><strong>6. Command &#x26; Control (C2)</strong> (Điều khiển từ xa)</td><td>Máy nạn nhân duy trì kết nối liên tục (<strong>C2 Beaconing</strong>) về máy chủ kẻ tấn công để nhận lệnh điều khiển.</td><td>Trước đây dùng IRC (nay dễ bị phát hiện). Hiện đại dùng <strong>HTTP (80) / HTTPS (443)</strong> để trà trộn vào lưu lượng web sạch, hoặc <strong>DNS Tunneling</strong> (giấu lệnh trong truy vấn DNS).</td></tr><tr><td><strong>7. Actions on Objectives</strong> (Thực hiện mục tiêu)</td><td>Kẻ tấn công tương tác trực tiếp (hands-on keyboard) để đạt mục đích cuối cùng.</td><td>Đánh cắp mật khẩu, <strong>Privilege Escalation</strong>, trinh sát nội bộ, <strong>Lateral Movement</strong>, đánh cắp dữ liệu (<strong>Exfiltration</strong>), <strong>xóa Backup &#x26; Volume Shadow Copies</strong>, mã hóa/phá hủy dữ liệu.</td></tr></tbody></table>

## 3. Security Perspective <a href="#id-3-security-perspective-g-c-nh-n-b-o-m-t-quan-tr-ng-nh-t" id="id-3-security-perspective-g-c-nh-n-b-o-m-t-quan-tr-ng-nh-t"></a>

#### 🔴 Attacker View (Red Team) <a href="#attacker-view-red-team" id="attacker-view-red-team"></a>

Kẻ tấn công luôn cố gắng làm cho mỗi mắt xích trở nên "tàng hình" nhất có thể:

* **Ở Phase 5 (Installation):** Thay vì đặt tên dịch vụ là hacker\_backdoor, attacker dùng kỹ thuật **Masquerading** (giả mạo tên giống dịch vụ Windows xịn như WinUpdateSvc) bằng sc.exe, kết hợp **Timestomping** sửa thời gian tạo file lùi về năm 2020 để đánh lừa nhà điều tra DFIR.
* **Ở Phase 6 (C2):** Chuyển toàn bộ C2 Beaconing sang cổng **HTTPS (443)** hoặc **DNS Tunneling** để lọt qua các Firewall truyền thống chỉ chặn cổng lạ.
* **Ở Phase 7 (Actions on Objectives):** Trước khi chạy Ransomware mã hóa dữ liệu, kẻ tấn công **luôn chạy lệnh xóa sạch Volume Shadow Copies** (vssadmin delete shadows /all /quiet) để nạn nhân không thể khôi phục file mà buộc phải trả tiền chuộc.

#### 🔵 Defender View (Blue Team / SOC) <a href="#defender-view-blue-team-soc" id="defender-view-blue-team-soc"></a>

SOC cần đặt các chốt giám sát xuyên suốt chuỗi Kill Chain — đặc biệt ở **Phase 4, 5, 6, 7** vì Phase 1 & 2 diễn ra hoàn toàn ngoài tầm kiểm soát của doanh nghiệp!

**Dấu hiệu nhận biết điển hình & Giả lập Log trên SIEM:**

* **Phase 5 (Installation — Tạo Windows Service mới):** **Windows System Event ID 7045** (A new service was installed in the system).
* **Phase 6 (C2 — DNS Tunneling):** Hàng loạt truy vấn DNS có tên miền con (subdomain) dài ngoằng, chứa chuỗi mã hóa Hex/Base64 lặp đi lặp lại đều đặn gửi tới một domain lạ.
* **Phase 7 (Actions on Objectives — Xóa Shadow Copies):** **Windows Event ID 4688** (hoặc Sysmon 1) ghi nhận tiến trình vssadmin.exe hoặc wmic.exe chạy lệnh xóa bản sao lưu.

**Giả lập 2 dòng Log cực kỳ nguy hiểm ở Phase 5 & Phase 7:**

```
# 1. Phase 5 (Installation - Event ID 7045): Kẻ tấn công tạo Windows Service độc hại giả mạo tên dịch vụ hệ thống
2025-03-30T01:14:22Z EventCode=7045 Host=APP-SRV-01 ServiceName="WinDefendUpdateSvc" ImagePath="C:\ProgramData\svchost_upd.exe" ServiceType="user mode service" StartType="auto start"

# 2. Phase 7 (Actions on Objectives - Event ID 4688): Kẻ tấn công xóa sạch Volume Shadow Copies chuẩn bị kích hoạt Ransomware!
2025-03-30T01:40:05Z EventCode=4688 Host=APP-SRV-01 AccountName="Administrator" NewProcessName="C:\Windows\System32\vssadmin.exe" CommandLine="vssadmin.exe delete shadows /all /quiet"
```

## 4. Useful Commands / Cheatsheet <a href="#id-4-useful-commands-cheatsheet-l-nh-th-c-chi-n" id="id-4-useful-commands-cheatsheet-l-nh-th-c-chi-n"></a>

#### 1. Công cụ Recon ở Phase 1 (Hiểu cách Attacker thu thập Email/Subdomain) <a href="#id-1-c-ng-c-recon-phase-1-hi-u-c-ch-attacker-thu-th-p-email-subdomain" id="id-1-c-ng-c-recon-phase-1-hi-u-c-ch-attacker-thu-th-p-email-subdomain"></a>

```bash
# Sử dụng theHarvester để thu thập email, subdomain và IP công khai của một tên miền (OSINT)
theHarvester -d targetcorp.com -b google,bing,crtsh
```

#### 2. Truy vấn Splunk (SPL) phát hiện & cắt đứt Kill Chain ở Phase 5, 6, 7 <a href="#id-2-truy-v-n-splunk-spl-ph-t-hi-n-c-t-t-kill-chain-phase-5-6-7" id="id-2-truy-v-n-splunk-spl-ph-t-hi-n-c-t-t-kill-chain-phase-5-6-7"></a>

```splunk
# Phase 5 (Installation - MITRE T1543.003): Phát hiện tạo Windows Service mới đáng ngờ (Event ID 7045)
index=wineventlog EventCode=7045
| table _time, host, ServiceName, ImagePath, StartType

# Phase 6 (C2 - DNS Tunneling): Tìm các truy vấn DNS có độ dài tên miền bất thường (> 50 ký tự)
index=dns_logs
| eval query_len = len(query)
| where query_len > 50
| stats count by src_ip, query, query_len
| sort - count

# Phase 7 (Actions on Objectives - MITRE T1490): Phát hiện hành vi xóa Shadow Copies trước khi nổ Ransomware
index=wineventlog (EventCode=4688 OR EventCode=1) (CommandLine="*delete shadows*" OR CommandLine="*shadowcopy delete*")
| table _time, host, User, ParentImage, Image, CommandLine
```
