# SOAR (Security Orchestration, Automation & Response)

## 1. Concept <a href="#id-1-concept-kh-i-ni-m-c-b-n" id="id-1-concept-kh-i-ni-m-c-b-n"></a>

Một đội SOC truyền thống thường phải đối mặt với 4 thách thức lớn: **Alert Fatigue** (quá tải cảnh báo & False Positive), **Disconnected Tools** (quá nhiều công cụ rời rạc — Analyst phải mở hàng chục tab SIEM, EDR, Firewall, Threat Intel, IAM, Jira), **Manual Processes** (quy trình thủ công, thiếu tài liệu chuẩn hóa) và **Talent Shortage** (thiếu hụt nhân sự bảo mật).

**SOAR (Security Orchestration, Automation, and Response)** là nền tảng hợp nhất toàn bộ các công cụ bảo mật rời rạc trong SOC về **một giao diện duy nhất**, cho phép tự động hóa các quy trình điều tra lặp đi lặp lại bằng **Playbooks**, đồng thời tích hợp sẵn hệ thống quản lý sự cố (**Ticketing / Case Management**). (Các giải pháp tiêu biểu: Splunk SOAR, Palo Alto Cortex XSOAR, Microsoft Sentinel SOAR).

* **Ví dụ thực tế (ELI5 — Dàn nhạc giao hưởng tự động):**\
  Nếu SIEM là đôi mắt, EDR là cánh tay, Firewall là cánh cửa, Threat Intel là cuốn từ điển... thì trong SOC truyền thống, chuyên gia L1 phải tự mình chạy qua chạy lại bấm nút từng máy một. **SOAR** chính là **Nhạc trưởng kết hợp dây chuyền tự động**:
  * **Orchestration (Điều phối):** Kết nối tất cả công cụ (SIEM, EDR, Firewall, IAM...) về chung một bảng điều khiển.
  * **Automation (Tự động hóa):** Tự động chạy các bước kiểm tra theo kịch bản có sẵn (**Playbook**) mà không cần L1 phải click tay từng bước.
  * **Response (Phản ứng):** Tự động ra lệnh chặn IP trên Firewall, khóa tài khoản trên IAM và mở Ticket ngay trong cùng một nền tảng.
* **Câu hỏi kinh điển khi phỏng vấn: "Có SOAR rồi thì có cần SOC Analyst nữa không?"**\
  ➔ **CHẮC CHẮN LÀ CÓ!** SOAR chỉ thay con người làm các tác vụ lặp đi lặp lại để giảm tải (tránh burnout) và rút ngắn MTTR. SOAR **không thể** tự phán đoán các cuộc tấn công phức tạp, không hiểu bối cảnh kinh doanh (Business Context) và chính **SOC Analyst** mới là người thiết kế, bảo trì các Playbook cho SOAR chạy.

## 2. Key Mechanism <a href="#id-2-key-mechanism-c-ch-ho-t-ng" id="id-2-key-mechanism-c-ch-ho-t-ng"></a>

Cơ chế cốt lõi của SOAR là biến quy trình điều tra thành các **Playbooks** (tập hợp các câu lệnh rẽ nhánh If / Else chạy tự động qua API giữa các công cụ).

#### Ví dụ 1: SOAR xử lý Alert "VPN Brute-Force" trong vài giây <a href="#v-d-1-soar-x-l-alert-vpn-brute-force-trong-v-i-gi-y" id="v-d-1-soar-x-l-alert-vpn-brute-force-trong-v-i-gi-y"></a>

Thay vì L1 phải mất 20 phút mở 4 công cụ khác nhau, SOAR chạy Playbook tự động qua 5 bước:

1. **Trigger:** Nhận Alert VPN Brute-Force đẩy từ **SIEM** sang.
2. **Enrichment (SIEM):** Tự động truy vấn lịch sử SIEM xem user đó có hay dùng IP này không.
3. **Enrichment (Threat Intel):** Tự động gọi API tới VirusTotal / AbuseIPDB để kiểm tra độ uy tín của IP nguồn.
4. **Decision & Automated Response:** Nếu IP bị đánh dấu độc hại ➔ SOAR tự động gọi API lên **Firewall** để chặn IP và gọi lên **IAM (AD/Okta)** để vô hiệu hóa tạm thời tài khoản bị tấn công.
5. **Case Management:** Tự động mở một **Ticket** chứa đầy đủ bằng chứng đã thu thập để SOC Analyst rà soát lại.

#### Ví dụ 2: 2 Playbook phổ biến nhất trong doanh nghiệp <a href="#v-d-2-2-playbook-ph-bi-n-nh-t-trong-doanh-nghi-p" id="v-d-2-2-playbook-ph-bi-n-nh-t-trong-doanh-nghi-p"></a>

* **Phishing Playbook:** Nhận báo cáo email nghi ngờ ➔ Tự động tạo Ticket ➔ Kiểm tra xem email có chứa **URL** hay **Attachment** không? (Nếu không -> Thông báo user & đóng; Nếu có -> Tự động đẩy URL/File lên Sandbox/Threat Intel phân tích -> Nếu độc hại thì tự động xóa email khỏi hòm thư toàn công ty & chặn tên miền gửi).
* **CVE Patching Playbook (Quản lý lỗ hổng):** Khi có lỗ hổng **CVE** mới công bố ➔ SOAR tự phân tích chi tiết CVE và rà soát Asset Inventory xem mạng công ty có bị dính không ➔ Đánh giá ngưỡng rủi ro (Risk Threshold) ➔ Tự tạo Ticket vá lỗi (Patching Ticket) ➔ Kiểm thử bản vá (Test) trước khi đẩy lên môi trường Production.

## 3. Security Perspective <a href="#id-3-security-perspective-g-c-nh-n-b-o-m-t-quan-tr-ng-nh-t" id="id-3-security-perspective-g-c-nh-n-b-o-m-t-quan-tr-ng-nh-t"></a>

#### 🔴 Attacker View (Red Team) <a href="#attacker-view-red-team" id="attacker-view-red-team"></a>

Dù SOAR rất mạnh, kẻ tấn công vẫn có thể lợi dụng chính sự tự động hóa hoặc quyền hạn quá lớn của SOAR:

* **Lợi dụng tự động hóa quá mức để gây Tự từ chối dịch vụ (Self-Inflicted DoS):** Nếu Playbook tự động khóa tài khoản hoặc chặn IP mà **không có danh sách ngoại lệ (Whitelist)** hoặc bước kiểm duyệt của con người, hacker có thể cố tình gửi hàng loạt yêu cầu đăng nhập sai vào tài khoản của CEO hoặc giả mạo IP của đối tác/DNS công ty để lừa SOAR tự tay khóa mất dịch vụ sống còn của chính doanh nghiệp!
* **Nhắm mục tiêu chiếm đoạt SOAR (Keys to the Kingdom):** Vì SOAR kết nối qua API tới hầu hết mọi công cụ quyền lực nhất (Firewall, EDR, Active Directory/IAM, SIEM), nó nắm giữ rất nhiều **API Keys / Service Accounts đặc quyền cao**. Nếu máy chủ SOAR bị chiếm quyền, hacker có thể tắt toàn bộ hệ thống phòng thủ chỉ bằng một cú click.

#### 🔵 Defender View (Blue Team / SOC) <a href="#defender-view-blue-team-soc" id="defender-view-blue-team-soc"></a>

Để vận hành SOAR an toàn và hiệu quả, đội SOC áp dụng nguyên tắc **Human-in-the-Loop** (bắt buộc L1/L2 bấm nút phê duyệt trước khi thực hiện các hành động rủi ro cao như cô lập Server Production hay khóa tài khoản VIP), thiết lập **Whitelist** chặt chẽ, và giám sát liên tục **SOAR Execution Audit Logs**.

**Giả lập SOAR Playbook Execution Audit Log (JSON) cho vụ VPN Brute-Force:**

```json
{
  "soar_platform": "Splunk SOAR / Cortex XSOAR",
  "playbook_name": "PB_VPN_BruteForce_AutoResponse_v2",
  "execution_id": "EXEC-20250328-0419",
  "trigger_source": "SIEM_Alert_#9921",
  "start_time": "2025-03-28T11:05:00Z",
  "end_time": "2025-03-28T11:05:04Z",
  "total_duration_seconds": 4,
  "steps_executed": [
    { "step": 1, "tool": "SIEM", "action": "query_user_history", "result": "IP 45.155.205.99 never seen for user j.doe" },
    { "step": 2, "tool": "AbuseIPDB", "action": "check_ip_reputation", "result": "Confidence Score: 98% (Malicious - SSH/VPN BruteForce)" },
    { "step": 3, "tool": "Firewall_PaloAlto", "action": "block_ip", "target": "45.155.205.99", "status": "SUCCESS" },
    { "step": 4, "tool": "IAM_Okta", "action": "disable_user", "target": "j.doe@corp.local", "status": "PENDING_L2_APPROVAL" },
    { "step": 5, "tool": "Jira_ITSM", "action": "create_ticket", "ticket_id": "SOC-4412", "status": "SUCCESS" }
  ]
}
```

Góc nhìn SOC: Nhờ SOAR, chỉ trong **4 giây**, toàn bộ bước Enrichment, chặn IP tấn công trên Firewall và mở Ticket đã hoàn tất tự động (đẩy **MTTR** từ hàng chục phút xuống vài giây!). Riêng bước khóa tài khoản j.doe được đặt ở trạng thái PENDING\_L2\_APPROVAL (Human-in-the-Loop) để tránh bị kẻ xấu lừa khóa nhầm nhân viên quan trọng.

## 4. Useful Commands / Cheatsheet <a href="#id-4-useful-commands-cheatsheet-l-nh-th-c-chi-n" id="id-4-useful-commands-cheatsheet-l-nh-th-c-chi-n"></a>

#### 1. Cấu trúc Logic của một SOAR Playbook (YAML Pseudo-code) <a href="#id-1-c-u-tr-c-logic-c-a-m-t-soar-playbook-yaml-pseudo-code" id="id-1-c-u-tr-c-logic-c-a-m-t-soar-playbook-yaml-pseudo-code"></a>

```yaml
# Playbook mẫu xử lý cảnh báo VPN Brute-Force (Minh họa luồng If/Else)
playbook_name: VPN_BruteForce_Response
trigger: siem.alert.name == "VPN Brute Force"
steps:
  - name: Check_IP_Reputation
    connector: AbuseIPDB
    input: "{{ alert.source_ip }}"
    output: ip_score

  - name: Automated_Containment
    condition: "{{ ip_score >= 80 }} AND {{ alert.source_ip not in WHITELIST }}"
    actions:
      - firewall.block_ip(ip="{{ alert.source_ip }}")
      - itsm.create_ticket(title="Blocked Malicious VPN Brute-Force", priority="High")
      - slack.request_approval(channel="#soc-l2", message="Approve disabling user {{ alert.user }}?")
```

#### 2. Python Mini-SOAR Script: Tự động kiểm tra IP qua API & Cảnh báo <a href="#id-2-python-mini-soar-script-t-ng-ki-m-tra-ip-qua-api-c-nh-b-o" id="id-2-python-mini-soar-script-t-ng-ki-m-tra-ip-qua-api-c-nh-b-o"></a>

```python
import requests

# Giả lập bước Enrichment & Automated Decision của SOAR bằng Python
API_KEY = "YOUR_ABUSEIPDB_API_KEY"
SUSPICIOUS_IP = "45.155.205.99"
WHITELIST = ["10.0.0.1", "203.113.131.1"] # Luôn có Whitelist để tránh tự chặn mình!

def soar_triage_ip(ip):
    if ip in WHITELIST:
        print(f"[INFO] IP {ip} thuộc Whitelist. Dừng Playbook.")
        return

    # Gọi API Threat Intelligence (AbuseIPDB) để kiểm tra uy tín IP
    url = "https://api.abuseipdb.com/api/v2/check"
    headers = {"Key": API_KEY, "Accept": "application/json"}
    params = {"ipAddress": ip, "maxAgeInDays": 90}
    
    response = requests.get(url, headers=headers, params=params).json()
    score = response["data"]["abuseConfidenceScore"]

    # Ra quyết định tự động (If/Else)
    if score >= 80:
        print(f"[CRITICAL] IP {ip} có điểm độc hại {score}% -> Kích hoạt chặn trên Firewall & Mở Ticket!")
    else:
        print(f"[LOW] IP {ip} có điểm {score}% -> Gửi cho L1 theo dõi thêm.")

soar_triage_ip(SUSPICIOUS_IP)
```

