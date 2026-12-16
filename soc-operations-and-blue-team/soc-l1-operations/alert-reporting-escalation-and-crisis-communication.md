# 📜 Alert Reporting, Escalation & Crisis Communication

## 1. Concept <a href="#id-1-concept-kh-i-ni-m-c-b-n" id="id-1-concept-kh-i-ni-m-c-b-n"></a>

Sau khi SOC L1 hoàn thành bước Triage, phần lớn các cảnh báo sẽ là báo động giả (**False Positive**) và được đóng ngay tại L1. Tuy nhiên, với những mối đe dọa thực sự (**True Positive**) hoặc các sự cố phức tạp, L1 cần chuyển giao sang tuyến cao hơn. Quá trình lọc và chuyển giao này gọi là **Alert Funnel (Phễu cảnh báo)**, dựa trên 3 trụ cột chính:

* **Alert Reporting (Báo cáo cảnh báo):** Ghi chép lại toàn bộ quá trình điều tra, bằng chứng (IoCs) và lý do đưa ra kết luận (Verdict) một cách chi tiết, mạch lạc.
* **Alert Escalation (Leo thang cảnh báo):** Chuyển giao cảnh báo True Positive (hoặc cảnh báo vượt quá thẩm quyền/khả năng của L1) lên **SOC L2** để điều tra chuyên sâu (DFIR) và ngăn chặn (Remediation).
* **SOC Communication (Giao tiếp trong SOC):** Trao đổi thông tin kịp thời với các đội ngũ khác (IT, HR, L2/L3, Quản lý) để xác minh thông tin hoặc xử lý các tình huống khẩn cấp (**Crisis Communication**).
* **Ví dụ thực tế (ELI5):** Hãy tưởng tượng một phòng cấp cứu bệnh viện. Y tá tiếp nhận ban đầu (**SOC L1**) kiểm tra bệnh nhân: nếu chỉ bị trầy xước nhẹ thì băng bó rồi cho về (**False Positive / L1 xử lý**). Nếu phát hiện bệnh nhân bị chấn thương nghiêm trọng (**True Positive**), y tá phải ghi nhanh hồ sơ bệnh án ghi rõ triệu chứng, huyết áp, thời gian tai nạn (**Alert Report**), đẩy thẳng vào phòng mổ cho bác sĩ phẫu thuật (**Escalation lên L2**), đồng thời gọi điện báo cho ngân hàng máu hoặc người nhà (**Communication**).

**Tại sao L1 bắt buộc phải viết Alert Report kỹ lưỡng?**

1. **Cung cấp ngữ cảnh (Context) cho L2:** Giúp L2 hiểu ngay chuyện gì đang xảy ra mà không mất thời gian điều tra lại từ con số 0.
2. **Lưu trữ hồ sơ dài hạn (Audit & Records):** Raw SIEM logs thường chỉ được lưu từ **3–12 tháng** rồi bị xóa để tiết kiệm dung lượng, trong khi các Alert Ticket/Report được lưu **vô thời hạn**.
3. **Nâng cao năng lực điều tra:** "Nếu bạn không thể giải thích đơn giản về một Alert, nghĩa là bạn chưa hiểu rõ nó." Viết báo cáo giúp L1 rèn luyện tư duy logic cực nhanh.

***

## 2. Key Mechanism

#### Bước 1: Viết báo cáo chuẩn mô hình 5 Ws (The Five Ws) <a href="#b-c-1-vi-t-b-o-c-o-chu-n-m-h-nh-5-ws-the-five-ws" id="b-c-1-vi-t-b-o-c-o-chu-n-m-h-nh-5-ws-the-five-ws"></a>

Để L2, đội DFIR hoặc IT đọc phát hiểu ngay, một Alert Report chuẩn bắt buộc phải trả lời đủ 5 câu hỏi:

* **Who (Ai):** Tài khoản user nào đã đăng nhập, chạy lệnh hoặc tải file?
* **What (Cái gì):** Hành động hoặc chuỗi sự kiện cụ thể nào đã diễn ra?
* **When (Khi nào):** Thời điểm chính xác hoạt động nghi vấn bắt đầu và kết thúc (kèm múi giờ, thường là UTC).
* **Where (Ở đâu):** Thiết bị (Hostname), địa chỉ IP nguồn/đích hoặc Website nào có liên quan?
* **Why (Tại sao — QUAN TRỌNG NHẤT):** Lý do và bằng chứng cụ thể giải thích tại sao bạn chốt Verdict là True Positive hay False Positive.

#### Bước 2: Quyết định và Thực hiện Escalation <a href="#b-c-2-quy-t-nh-v-th-c-hi-n-escalation" id="b-c-2-quy-t-nh-v-th-c-hi-n-escalation"></a>

**4 tiêu chí BẮT BUỘC phải Escalate lên L2:**

1. Cảnh báo là dấu hiệu của một cuộc tấn công lớn cần điều tra sâu hoặc **DFIR**.
2. Cần thực hiện các hành động ngăn chặn/khắc phục (**Remediation**) như gỡ mã độc, cô lập máy trạm (Host Isolation), hoặc ép đổi mật khẩu (Password Reset).
3. Cần liên hệ với khách hàng, đối tác, ban lãnh đạo hoặc cơ quan pháp luật.
4. L1 chưa hiểu rõ hoàn toàn bản chất cảnh báo và cần sự hỗ trợ từ Senior (đặc biệt trong những tháng đầu làm việc — thà hỏi còn hơn đóng nhầm một vụ tấn công thật).

**Quy trình Escalation trên Dashboard (4 bước):**

1. Chuyển Alert sang trạng thái **In Progress** và tiến hành điều tra.
2. Viết **Alert Report** theo chuẩn 5 Ws và chọn **Verdict** (VD: True Positive).
3. **Reassign (Chuyển giao)** Alert đó cho chuyên gia **L2 đang trực ca** (L2 on shift).
4. Chủ động **Ping** (nhắn tin qua kênh chat nội bộ hoặc gọi trực tiếp nếu khẩn cấp) để L2 nhận thông báo và xử lý ngay lập tức.

#### Bước 3: Xử lý Giao tiếp Khẩn cấp (Crisis Communication) <a href="#b-c-3-x-l-giao-ti-p-kh-n-c-p-crisis-communication" id="b-c-3-x-l-giao-ti-p-kh-n-c-p-crisis-communication"></a>

| Tình huống khủng hoảng                                                       | Cách xử lý chuẩn của SOC L1                                                                                                                   |
| ---------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| **Cần Escalate Alert Critical nhưng L2 không phản hồi suốt 30 phút**         | Tra cứu danh bạ khẩn cấp (Emergency Contacts): Gọi điện trực tiếp cho **L2 ➔ L3 ➔ SOC Manager**.                                              |
| **Tài khoản Slack/Teams của nhân viên bị nghi chiếm quyền, cần xác minh**    | **TUYỆT ĐỐI KHÔNG** nhắn tin hỏi qua chính tài khoản Slack/Teams đó. Phải dùng kênh ngoài luồng (**Out-of-Band**) như gọi điện thoại di động. |
| **Bão cảnh báo (Alert Storm) ập đến cùng lúc, có nhiều Alert Critical**      | Giữ bình tĩnh, lọc và ưu tiên đúng quy trình (Severity -> Oldest first), đồng thời **báo ngay cho L2 trực ca** để điều phối nhân lực hỗ trợ.  |
| **Vài ngày sau mới phát hiện mình phân loại nhầm (đóng nhầm True Positive)** | **Báo ngay lập tức cho L2** và giải thích rõ mối nghi ngại. Kẻ tấn công có thể nằm vùng (Dwell Time) hàng tuần trước khi ra tay phá hoại.     |
| **Không thể Triage do log trên SIEM bị lỗi parse hoặc không search được**    | **Không được bỏ qua Alert.** Hãy điều tra tối đa những gì có thể và báo lỗi ngay cho L2 trực ca hoặc SOC Engineer.                            |

## 3. Security Perspective <a href="#id-3-security-perspective-g-c-nh-n-b-o-m-t-quan-tr-ng-nh-t" id="id-3-security-perspective-g-c-nh-n-b-o-m-t-quan-tr-ng-nh-t"></a>

#### 🔴 Attacker View (Red Team) <a href="#attacker-view-red-team" id="attacker-view-red-team"></a>

Kẻ tấn công không chỉ tấn công vào kỹ thuật mà còn lợi dụng trực tiếp các lỗ hổng trong **giao tiếp và báo cáo** của đội SOC:

* **Lợi dụng kênh liên lạc bị xâm nhập (In-band Communication Trap):** Nếu hacker đã chiếm được tài khoản Email/Slack/Teams của nhân viên, chúng sẽ theo dõi tin nhắn. Nếu L1 bất cẩn nhắn qua Slack hỏi: "Anh A ơi, anh có vừa đăng nhập từ IP Nga không?", hacker sẽ lập tức biết mình đã bị phát hiện — chúng có thể giả mạo nạn nhân trả lời "À anh đang bật VPN đấy" (Social Engineering) để lừa L1 đóng Alert, hoặc lập tức kích hoạt **Ransomware** phá hủy hệ thống trước khi SOC kịp cô lập.
* **Lợi dụng thời gian lưu trữ Log (Log Retention) & Dwell Time:** Hacker cố tình hoạt động cực kỳ im lặng sau khi xâm nhập (nằm vùng nhiều tuần/tháng). Nếu L1 từng bỏ sót hoặc ghi báo cáo sơ sài thiếu ngữ cảnh, đến khi vụ việc bùng phát thì raw log trên SIEM có thể đã bị ghi đè/xóa mất, khiến đội DFIR mất dấu vết.

#### 🔵 Defender View (Blue Team / SOC) <a href="#defender-view-blue-team-soc" id="defender-view-blue-team-soc"></a>

Một chuyên gia SOC chuyên nghiệp luôn tuân thủ nguyên tắc: **Out-of-Band Verification** (xác minh qua kênh độc lập) và **Defanging IoCs** (vô hiệu hóa link/IP độc hại trước khi đưa vào báo cáo để đồng đội không bấm nhầm).

**Dấu hiệu nhận biết điển hình (Tài khoản Slack/SSO bị chiếm quyền - Impossible Travel):**

* **Log nguồn:** Azure AD / Entra ID Sign-in Logs hoặc Okta System Logs.
* **Chỉ báo bất thường:** Cùng một tài khoản (m.nguyen@corp.local) đăng nhập thành công từ TP.HCM (Việt Nam) lúc 08:15 UTC và chỉ 20 phút sau (08:35 UTC) lại đăng nhập thành công từ Frankfurt (Đức) kèm cảnh báo thay đổi MFA hoặc User-Agent lạ.

**Giả lập dòng Log bất thường trên SIEM (Entra ID / SSO Log):**

```json
{
  "timestamp": "2025-03-22T08:35:14Z",
  "event_type": "UserLoggedIn",
  "status": "Success",
  "user_principal_name": "m.nguyen@corp.local",
  "application": "Slack Enterprise",
  "source_ip": "91.214.124.88",
  "geo_location": "Frankfurt, Germany",
  "user_agent": "Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36",
  "risk_detail": "ImpossibleTravelDetected (Previous login: Ho Chi Minh City, VN at 08:15:02Z)"
}
```

Hành động chuẩn của L1:

1. **Không nhắn Slack** cho m.nguyen để hỏi! Thay vào đó, tra cứu số điện thoại của nhân viên này trong HR/AD (Identity Inventory) và gọi điện trực tiếp xác minh.
2. Nhân viên xác nhận **không hề** đi công tác Đức và cũng không dùng VPN/Linux.
3. Chốt **True Positive**, vô hiệu hóa (defang) IP độc hại thành 91.214.124\[.]88, viết báo cáo 5 Ws đầy đủ và **Escalate ngay lập tức cho L2** để thu hồi phiên đăng nhập (Revoke Session Tokens) và reset mật khẩu.

## 4. Useful Commands <a href="#id-4-useful-commands-cheatsheet-l-nh-th-c-chi-n" id="id-4-useful-commands-cheatsheet-l-nh-th-c-chi-n"></a>

#### 1. Mẫu Báo Cáo Escalation chuẩn 5 Ws cho SOC L1 <a href="#id-1-m-u-b-o-c-o-escalation-chu-n-5-ws-cho-soc-l1-copy-d-ng-ngay" id="id-1-m-u-b-o-c-o-escalation-chu-n-5-ws-cho-soc-l1-copy-d-ng-ngay"></a>

```markdown
# [ESCALATION] Alert: Impossible Travel - Suspected Account Compromise

- **Verdict:** True Positive (High/Critical)
- **Who:** m.nguyen@corp.local (Sales Department - Standard User)
- **What:** Đăng nhập thành công bất thường vào ứng dụng Slack Enterprise từ vị trí địa lý không hợp lệ (Impossible Travel) và hệ điều hành lạ (Linux, trong khi máy công ty là Windows).
- **When:** 2025-03-22 08:35:14 UTC (chỉ 20 phút sau lần đăng nhập hợp lệ tại Việt Nam lúc 08:15:02 UTC).
- **Where:** 
  - Source IP: 91.214.124[.]88 (Frankfurt, Germany - AbuseIPDB Confidence Score: 85% Malicious)
  - Target App: Slack Enterprise
- **Why (Bằng chứng & Xác minh):** 
  1. Đã gọi điện thoại trực tiếp (Out-of-Band) xác minh với user m.nguyen -> User xác nhận KHÔNG sử dụng VPN và KHÔNG thực hiện đăng nhập này.
  2. IP nguồn 91.214.124[.]88 bị đánh dấu là Proxy/Hosting độc hại trên VirusTotal (4/90 vendors).
- **Recommended Actions for L2:** Revoke active Slack/SSO sessions, ép đổi mật khẩu, kiểm tra Audit Log xem attacker đã tải file nội bộ hoặc nhắn tin phishing cho đồng nghiệp hay chưa.
```

#### 2. Các lệnh CLI hỗ trợ Enrichment & Defang IoC trước khi viết Report <a href="#id-2-c-c-l-nh-cli-h-tr-enrichment-defang-ioc-tr-c-khi-vi-t-report" id="id-2-c-c-l-nh-cli-h-tr-enrichment-defang-ioc-tr-c-khi-vi-t-report"></a>

```bash
# Kiểm tra nhanh thông tin quốc gia, nhà mạng (ASN/ISP) của IP nghi vấn qua ipinfo.io
curl -s https://ipinfo.io/91.214.124.88

# Tra cứu thông tin chủ sở hữu dải IP bằng lệnh whois
whois 91.214.124.88 | grep -iE "NetName|OrgName|Country"

# Defang (vô hiệu hóa) hàng loạt IP/Domain từ file iocs.txt để chèn an toàn vào Report (tránh click nhầm)
sed 's/\./[.]/g; s/http/hxxp/g' iocs.txt

# Tính mã băm SHA-256 của file nghi vấn để đính kèm làm bằng chứng (IoC) trong báo cáo
sha256sum suspicious_invoice.pdf
```

