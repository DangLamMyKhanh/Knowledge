# 🛠️ SOC Metrics, SLAs & Performance Optimization

## 1. Concept

Mục tiêu tối thượng của một đội SOC là bảo vệ bộ ba **CIA Triad** (Confidentiality - Bảo mật, Integrity - Toàn vẹn, Availability - Sẵn sàng) cho tài sản số của tổ chức. Tuy nhiên, "Bạn không thể cải thiện thứ mà bạn không đo lường được".

**SOC Metrics (Các chỉ số đo lường SOC)** là những con số giúp đánh giá hiệu quả hoạt động, khối lượng công việc và tốc độ phản ứng của đội ngũ SOC. Những cam kết về tốc độ phát hiện và xử lý này thường được văn bản hóa trong **SLA (Service Level Agreement — Thỏa thuận mức dịch vụ)** ký giữa đội SOC nội bộ với Ban lãnh đạo, hoặc giữa nhà cung cấp dịch vụ SOC thuê ngoài (**MSSP**) với khách hàng.

* **Ví dụ thực tế (ELI5):** Hãy tưởng tượng một đội cứu hỏa 114. Để biết đội cứu hỏa hoạt động tốt hay dở, người ta sẽ đo:
  * Mỗi ngày nhận bao nhiêu cuộc gọi (**Alerts Count**).
  * Trong đó có bao nhiêu cuộc gọi trêu đùa/báo cháy giả (**False Positive Rate**).
  * Mất bao lâu từ lúc lửa bùng lên đến khi chuông báo cháy kêu (**MTTD**).
  * Mất bao lâu để lính trực nhấc máy nghe (**MTTA**).
  * Mất bao lâu để dập tắt hoàn toàn đám cháy (**MTTR**).
  * Bản cam kết "phải có mặt trong vòng 10 phút" với thành phố chính là **SLA**.

***

## 2. Key Mechanism

Hiệu năng của SOC được đo lường và tối ưu qua 3 lớp cơ chế chính:

#### Bước 1: Đo lường Chất lượng & Tải công việc (Core Metrics) <a href="#b-c-1-o-l-ng-ch-t-l-ng-t-i-c-ng-vi-c-core-metrics" id="b-c-1-o-l-ng-ch-t-l-ng-t-i-c-ng-vi-c-core-metrics"></a>

| Chỉ số (Metric)                 | Công thức (Formula)              | Ý nghĩa đo lường                | Ngưỡng chuẩn (Benchmark)                                                                                  |
| ------------------------------- | -------------------------------- | ------------------------------- | --------------------------------------------------------------------------------------------------------- |
| **Alerts Count (AC)**           | Tổng số Alert nhận được          | Khối lượng công việc của L1     | **5 – 30 alerts/ngày/L1**. Quá cao gây quá tải; bằng 0 lại đáng lo (có thể SIEM lỗi hoặc mất visibility). |
| **False Positive Rate (FPR)**   | False Positives / Total Alerts   | Mức độ "nhiễu" của hệ thống     | 0% là bất khả thi, nhưng **≥ 80% là báo động đỏ** (gây Alert Fatigue, cần False Positive Remediation).    |
| **Alert Escalation Rate (AER)** | Escalated Alerts / Total Alerts  | Kinh nghiệm & sự độc lập của L1 | Mục tiêu **< 50%**, lý tưởng là **< 20%** (L1 lọc tốt nhiễu, chỉ đẩy ca khó/nghiêm trọng lên L2).         |
| **Threat Detection Rate (TDR)** | Detected Threats / Total Threats | Độ tin cậy của đội SOC          | **Luôn phải đạt 100%**. Chỉ cần lọt 1 vụ tấn công có thể dẫn tới Ransomware/rò rỉ dữ liệu.                |

#### Bước 2: Đo lường Tốc độ Phản ứng theo SLA (Triage Metrics) <a href="#b-c-2-o-l-ng-t-c-ph-n-ng-theo-sla-triage-metrics" id="b-c-2-o-l-ng-t-c-ph-n-ng-theo-sla-triage-metrics"></a>

| Chỉ số (Metric)                     | SLA phổ biến        | Định nghĩa                                                                                               |
| ----------------------------------- | ------------------- | -------------------------------------------------------------------------------------------------------- |
| **SOC Team Availability**           | **24/7** (hoặc 8/5) | Thời gian trực chiến của đội ngũ SOC.                                                                    |
| **Mean Time to Detect (MTTD)**      | **5 phút**          | Thời gian trung bình từ lúc cuộc tấn công xảy ra đến khi công cụ SOC phát hiện ra Alert.                 |
| **Mean Time to Acknowledge (MTTA)** | **10 phút**         | Thời gian trung bình từ lúc Alert xuất hiện đến khi L1 tiếp nhận (chuyển In Progress) và bắt đầu Triage. |
| **Mean Time to Respond (MTTR)**     | **60 phút**         | Thời gian trung bình để SOC thực sự ngăn chặn mối đe dọa lây lan (cô lập máy, khóa tài khoản...).        |

#### Bước 3: Tối ưu hóa khi chỉ số vượt ngưỡng (Improving Metrics) <a href="#b-c-3-t-i-u-h-a-khi-ch-s-v-t-ng-ng-improving-metrics" id="b-c-3-t-i-u-h-a-khi-ch-s-v-t-ng-ng-improving-metrics"></a>

Khi các chỉ số vi phạm SLA, SOC không đổ lỗi cho cá nhân mà phải tối ưu lại quy trình và kỹ thuật:

* **Nếu FPR > 80% (Quá nhiều nhiễu):**
  1. Tinh chỉnh rule (Rule Tuning): Loại trừ (Exclude) các hoạt động tin cậy như Windows Update, phần mềm backup khỏi rule SIEM/EDR.
  2. Tự động hóa Triage các Alert lặp đi lặp lại bằng **SOAR** hoặc custom scripts.
* **Nếu MTTD > 30 phút (Phát hiện quá chậm):**
  1. Liên hệ SOC Engineer đẩy nhanh tần suất chạy (frequency) của các Detection Rules.
  2. Kiểm tra đường truyền log (Log Ingestion) xem log có bị trễ trước khi vào SIEM hay không.
* **Nếu MTTA > 30 phút (L1 nhận Alert chậm):**
  1. Thiết lập thông báo thời gian thực (Real-time Notifications qua Slack/Teams/Email) khi có Alert mới.
  2. Phân bổ đều hàng đợi Alert giữa các chuyên viên L1 trong ca trực.
* **Nếu MTTR > 4 giờ (Ngăn chặn quá chậm):**
  1. L1 cần tối ưu tốc độ Triage và **Escalate thật nhanh** các mối đe dọa thật lên L2.
  2. Chuẩn hóa tài liệu hướng dẫn phản ứng sự cố (**Workbooks/Playbooks**) cho từng kịch bản tấn công.

## 3. Security Perspective <a href="#id-3-security-perspective-g-c-nh-n-b-o-m-t-quan-tr-ng-nh-t" id="id-3-security-perspective-g-c-nh-n-b-o-m-t-quan-tr-ng-nh-t"></a>

#### 🔴 Attacker View (Red Team) <a href="#attacker-view-red-team" id="attacker-view-red-team"></a>

Kẻ tấn công hiện đại vận hành theo chiến lược "chạy đua với các chỉ số SLA" của SOC:

* **Chạy đua với MTTR (Breakout Time):** Các nhóm Ransomware chuyên nghiệp luôn tối ưu **Breakout Time** (thời gian từ lúc xâm nhập máy đầu tiên đến khi leo thang và lây lan sang Domain Controller) xuống dưới **30–60 phút**. Nếu SOC có tổng MTTD + MTTA + MTTR > 4 giờ, toàn bộ hệ thống sẽ bị mã hóa trước khi L2 kịp cô lập máy.
* **Khai thác FPR cao (Alert Fatigue) để đánh sập TDR:** Hacker cố tình hòa lẫn hành vi độc hại vào giữa "cơn bão" False Positive. Khi L1 phải xử lý 80+ alert/ngày mà 94% là rác, tâm lý chủ quan sẽ khiến L1 bấm đóng nhầm True Positive -> **TDR tụt xuống dưới 100%**.
* **Phá hủy Log Ingestion (Làm tê liệt MTTD & AC):** Sau khi có quyền Admin, hacker dùng lệnh tắt SIEM/EDR Agent (như splunkd, elastic-agent) hoặc xóa Windows Event Log (wevtutil cl Security). Lúc này **Alerts Count rớt về 0**, khiến đội SOC thiếu kinh nghiệm tưởng nhầm hệ thống đang "bình yên".

#### 🔵 Defender View (Blue Team / SOC) <a href="#defender-view-blue-team-soc" id="defender-view-blue-team-soc"></a>

Đội SOC trưởng thành không chỉ giám sát hacker mà còn phải **giám sát chính sức khỏe của hệ thống SIEM và SLA của mình**.

**Dấu hiệu nhận biết hệ thống mất Visibility / Bị phá log (Khi Alerts Count đột ngột giảm về 0):**

* **Windows Event ID 1102:** The audit log was cleared (Nhật ký bảo mật vừa bị ai đó cố tình xóa sạch!).
* **Windows Event ID 7036 / 7045:** Dịch vụ SIEM Forwarder (SplunkForwarder) hoặc EDR Agent đột ngột chuyển trạng thái sang stopped.
* **Log Ingestion Latency:** Thời gian log lưu vào SIEM (\_indextime) trễ hơn thời gian thực tế sự kiện xảy ra (\_time) trên 10–15 phút -> Trực tiếp làm tăng **MTTD**.

**Giả lập Ticket Audit Log trên SIEM/SOAR dùng để tính SLA (MTTD, MTTA, MTTR):**

```json
{
  "ticket_id": "INC-2025-0892",
  "alert_name": "Suspicious LSASS Memory Access (Credential Dumping)",
  "severity": "Critical",
  "verdict": "True Positive",
  "timestamps": {
    "event_time": "2025-03-24T10:00:00Z",
    "alert_created_time": "2025-03-24T10:03:00Z",
    "l1_acknowledged_time": "2025-03-24T10:09:00Z",
    "l2_contained_time": "2025-03-24T10:45:00Z"
  },
  "sla_metrics_calculated": {
    "mttd_minutes": 3,
    "mtta_minutes": 6,
    "mttr_minutes": 42,
    "sla_status": "MET (All metrics within 5m / 10m / 60m SLA)"
  }
}
```

Góc nhìn SOC Manager/Analyst: Từ log trên, ta thấy MTTD = 3 phút (đạt chuẩn 5p), MTTA = 6 phút (đạt chuẩn 10p), và MTTR = 42 phút (đạt chuẩn 60p). Toàn bộ chuỗi phản ứng đã ngăn chặn kịp thời hành vi đánh cắp mật khẩu (Credential Dumping) trước khi hacker kịp di chuyển ngang!

## 4. Useful Commands / Cheatsheet <a href="#id-4-useful-commands-cheatsheet-l-nh-th-c-chi-n" id="id-4-useful-commands-cheatsheet-l-nh-th-c-chi-n"></a>

Dưới đây là các truy vấn thực chiến trên **Splunk (SPL)** mà SOC Analyst / SOC Engineer sử dụng để tự động tính toán Metrics và phát hiện độ trễ log (Ingestion Delay):

#### 1. Tính toán False Positive Rate (FPR) & Alert Escalation Rate (AER) trên Splunk <a href="#id-1-t-nh-to-n-false-positive-rate-fpr-alert-escalation-rate-aer-tr-n-splunk" id="id-1-t-nh-to-n-false-positive-rate-fpr-alert-escalation-rate-aer-tr-n-splunk"></a>

```splunk
# Thống kê tổng số Alert, tỷ lệ False Positive (FPR) và tỷ lệ Escalation (AER) trong 30 ngày qua
index=soc_alerts earliest=-30d
| stats count as total_alerts,
        count(eval(verdict="False Positive")) as fp_count,
        count(eval(escalated="true")) as esc_count
| eval FPR_percent = round((fp_count / total_alerts) * 100, 2),
       AER_percent = round((esc_count / total_alerts) * 100, 2)
| table total_alerts, fp_count, FPR_percent, esc_count, AER_percent
```

#### 2. Tính toán MTTD, MTTA, MTTR trung bình (theo phút) từ dữ liệu Ticket <a href="#id-2-t-nh-to-n-mttd-mtta-mttr-trung-b-nh-theo-ph-t-t-d-li-u-ticket" id="id-2-t-nh-to-n-mttd-mtta-mttr-trung-b-nh-theo-ph-t-t-d-li-u-ticket"></a>

```splunk
# Tính thời gian trung bình phát hiện, tiếp nhận và phản ứng để đối chiếu với SLA
index=soc_tickets verdict="True Positive" earliest=-30d
| eval mttd_min = (alert_created_epoch - event_epoch) / 60,
       mtta_min = (acknowledged_epoch - alert_created_epoch) / 60,
       mttr_min = (contained_epoch - alert_created_epoch) / 60
| stats avg(mttd_min) as Avg_MTTD,
        avg(mtta_min) as Avg_MTTA,
        avg(mttr_min) as Avg_MTTR
| eval Avg_MTTD=round(Avg_MTTD,1), Avg_MTTA=round(Avg_MTTA,1), Avg_MTTR=round(Avg_MTTR,1)
```

#### 3. Phát hiện SIEM Log Ingestion Delay (Nguyên nhân làm tăng MTTD) & Xóa Log <a href="#id-3-ph-t-hi-n-siem-log-ingestion-delay-nguy-n-nh-n-l-m-t-ng-mttd-x-a-log" id="id-3-ph-t-hi-n-siem-log-ingestion-delay-nguy-n-nh-n-l-m-t-ng-mttd-x-a-log"></a>

```splunk
# Kiểm tra xem máy chủ nào đang đẩy log về Splunk bị trễ quá 10 phút (600 giây)
index=windows_security earliest=-1h
| eval latency_sec = _indextime - _time
| stats avg(latency_sec) as avg_delay_sec by host
| where avg_delay_sec > 600
| sort - avg_delay_sec

# Phát hiện hành vi cố tình xóa Windows Security Log (Event ID 1102) gây mù hệ thống
index=windows_security EventCode=1102
| table _time, host, SubjectUserName, Message
```

