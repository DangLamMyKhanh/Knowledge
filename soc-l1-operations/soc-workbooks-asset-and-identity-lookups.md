# 💼 SOC Workbooks, Asset & Identity Lookups

## 1. Concept

Khi nhận một Alert báo rằng "User g.baker vừa truy cập máy chủ HQ-FINFS-02 từ IP 10.10.0.53", chuyên gia SOC L1 không thể kết luận ngay là tấn công hay hợp lệ nếu thiếu **Ngữ cảnh (Context)**. Để có ngữ cảnh và điều tra không bị sót bước, SOC dựa vào 4 công cụ tra cứu & hướng dẫn cốt lõi:

* **Identity Inventory (Danh mục Định danh):** Danh sách toàn bộ tài khoản nhân viên (User Accounts), tài khoản dịch vụ (Service/Machine Accounts) kèm chức vụ, phòng ban, quyền hạn và thông tin liên hệ.
* **Asset Inventory / Asset Lookup (Danh mục Tài sản):** Danh sách toàn bộ thiết bị IT trong tổ chức (tập trung vào Servers và Workstations), kèm chủ sở hữu, hệ điều hành, IP và mức độ quan trọng.
* **Network Diagram (Sơ đồ mạng):** Bản đồ trực quan mô tả các phân vùng mạng (Subnets), vị trí Firewall/VPN và luồng kết nối được phép giữa chúng.
* **SOC Workbook (hay Playbook / Runbook / Workflow):** Tài liệu quy trình chuẩn hóa từng bước giúp L1 điều tra và xử lý một loại mối đe dọa cụ thể một cách nhất quán, nhanh chóng và tránh sai sót.
* **Ví dụ thực tế (ELI5):** Hãy tưởng tượng bạn là cảnh sát điều tra một vụ đột nhập trong một khu văn phòng rộng lớn. Bạn sẽ cần: **Sổ danh bạ nhân viên** (Identity Inventory — biết ai làm bộ phận nào), **Danh sách phòng ban/tài sản** (Asset Inventory — biết phòng HQ-FINFS-02 là kho tiền hay nhà kho cũ), **Bản đồ tòa nhà** (Network Diagram — biết hành lang nào thông sang phòng nào), và **Sổ tay nghiệp vụ điều tra** (SOC Workbook — hướng dẫn từng bước khám nghiệm hiện trường).

**Các nguồn dữ liệu tra cứu (Lookup Sources) phổ biến trong doanh nghiệp:**

<table data-header-hidden><thead><tr><th width="117.5999755859375"></th><th width="147.199951171875"></th><th width="158.4000244140625"></th><th></th></tr></thead><tbody><tr><td>Loại dữ liệu</td><td>Nguồn lưu trữ (Solution)</td><td>Ví dụ tiêu biểu</td><td>Đặc điểm sử dụng trong SOC</td></tr><tr><td><strong>Identities</strong></td><td>Active Directory</td><td>On-prem AD, Microsoft Entra ID</td><td>Nguồn định danh cốt lõi, SOC tra cứu nhiều nhất.</td></tr><tr><td><strong>Identities</strong></td><td>SSO Providers</td><td>Okta, Google Workspace</td><td>Quản lý đăng nhập tập trung trên Cloud, rất dễ tìm kiếm.</td></tr><tr><td><strong>Identities</strong></td><td>HR Systems</td><td>BambooHR, SAP, HiBob</td><td>Chỉ chứa nhân viên thật, đầy đủ thông tin cá nhân/liên hệ.</td></tr><tr><td><strong>Assets</strong></td><td>SIEM / EDR</td><td>Elastic, CrowdStrike</td><td>Agent tự động thu thập thông tin chi tiết của các máy được giám sát.</td></tr><tr><td><strong>Assets</strong></td><td>MDM Solution</td><td>MS Intune, Jamf MDM</td><td>Chuyên dụng để quản lý thiết bị công ty (Laptop, Mobile).</td></tr><tr><td><strong>Cả hai</strong></td><td>Custom Solution</td><td>CSV, Excel Sheets, CMDB</td><td>Rất phổ biến ở các đội IT/Security tự quản lý thủ công hoặc nạp vào SIEM.</td></tr></tbody></table>

## 2. Key Mechanism <a href="#id-2-key-mechanism-c-ch-ho-t-ng" id="id-2-key-mechanism-c-ch-ho-t-ng"></a>

Trong một ca trực thực tế, L1 kết hợp **Lookups + Network Diagram + Workbooks** theo quy trình 3 giai đoạn chuẩn hóa:

#### Bước 1: Enrichment (Làm giàu dữ liệu qua Lookups) <a href="#b-c-1-enrichment-l-m-gi-u-d-li-u-qua-lookups" id="b-c-1-enrichment-l-m-gi-u-d-li-u-qua-lookups"></a>

Khi Alert nổ ra, L1 lập tức tra cứu:

* **Identity Lookup:** User g.baker là ai? Nếu là IT System Admin thì việc chạy PowerShell hoặc truy cập server có thể bình thường; nhưng nếu là Nhân viên Sales hoặc Tài khoản nhân viên đã nghỉ việc thì cực kỳ đáng ngờ.
* **Asset Lookup:** Máy HQ-FINFS-02 là gì? (VD: Headquarters Finance File Server 02 — máy chủ chứa dữ liệu tài chính nhạy cảm, độ ưu tiên Critical).

#### Bước 2: Tái dựng đường đi tấn công qua Network Diagram (Investigation) <a href="#b-c-2-t-i-d-ng-ng-i-t-n-c-ng-qua-network-diagram-investigation" id="b-c-2-t-i-d-ng-ng-i-t-n-c-ng-qua-network-diagram-investigation"></a>

Khi gặp cảnh báo mạng bất thường (VD: IP nội bộ 10.10.0.53 quét cổng nhiều phân vùng khác nhau), L1 đối chiếu với **Network Diagram** để dựng lại kịch bản tấn công (Attack Path):

1. Kẻ tấn công dùng Public IP 103.61.240.174 thực hiện **VPN Brute-force** vào cổng dịch vụ VPN (vpn.tryhatme.thm:10443).
2. Sau khi đăng nhập VPN thành công, hệ thống cấp cho kẻ tấn công một IP nội bộ thuộc **VPN Subnet** (10.10.0.53).
3. Từ 10.10.0.53, kẻ tấn công thử quét sang **Database Subnet** nhưng bị **Firewall chặn lại** (Deny).
4. Thấy không ăn được Database, kẻ tấn công đổi hướng sang **Office Subnet** để tìm mục tiêu dễ khai thác hơn (Pivoting).

#### Bước 3: Thực thi theo SOC Workbook (Ví dụ: Unusual Login Location Workbook) <a href="#b-c-3-th-c-thi-theo-soc-workbook-v-d-unusual-login-location-workbook" id="b-c-3-th-c-thi-theo-soc-workbook-v-d-unusual-login-location-workbook"></a>

Một Workbook chuẩn luôn chia thành 3 khối logic nối tiếp nhau để đảm bảo L1 không đưa ra Verdict khi thiếu bằng chứng:

1. **Enrichment:** Dùng Threat Intelligence (check IP) + Identity Inventory (check chức vụ, lịch đi công tác của user).
2. **Investigation:** Đối chiếu dữ liệu thu thập được với SIEM Logs (Surrounding Events) để chốt Verdict (True/False Positive).
3. **Escalation:** Liên hệ xác minh với user (Out-of-Band) hoặc Escalate ngay lên L2 nếu xác nhận xâm nhập.

## 3. Security Perspective <a href="#id-3-security-perspective-g-c-nh-n-b-o-m-t-quan-tr-ng-nh-t" id="id-3-security-perspective-g-c-nh-n-b-o-m-t-quan-tr-ng-nh-t"></a>

#### 🔴 Attacker View (Red Team) <a href="#attacker-view-red-team" id="attacker-view-red-team"></a>

Kẻ tấn công luôn tìm cách khai thác các "điểm mù" trong việc quản lý Tài sản, Định danh và Quy hoạch mạng của doanh nghiệp:

* **Shadow IT / Unmanaged Assets:** Tấn công vào các máy chủ cũ, máy test bị quên không cập nhật vào Asset Inventory và không cài EDR Agent, khiến SOC hoàn toàn "mù" thông tin khi máy đó bị chiếm quyền.
* **Abusing Dormant / Service Accounts:** Chiếm dụng tài khoản của nhân viên đã nghỉ việc (nhưng IT quên khóa trên AD) hoặc các Service Account có đặc quyền cao (svc\_backup) để trà trộn vào hoạt động bình thường.
* **Internal Reconnaissance & Pivoting:** Sau khi vượt qua vòng ngoài (như chiếm được VPN), attacker dùng các công cụ như Nmap, NetExec (CrackMapExec), BloodHound để dò tìm các Subnet lân cận, vẽ lại sơ đồ mạng nội bộ và tìm đường đi vòng qua các rule của Firewall.

#### 🔵 Defender View (Blue Team / SOC) <a href="#defender-view-blue-team-soc" id="defender-view-blue-team-soc"></a>

Khi có đầy đủ **Asset/Identity Inventory** và **Network Diagram**, SOC L1 có thể nhận diện ngay hành vi dò quét nội bộ (Internal Recon / Lateral Movement) thông qua **Firewall Logs** và **VPN Logs**.

**Dấu hiệu nhận biết điển hình (VPN Compromise ➔ Internal Subnet Scanning):**

* Một IP thuộc **VPN Subnet** (10.10.0.53) đột ngột gửi hàng loạt kết nối tới nhiều cổng quản trị/CSDL (3306, 1433, 445, 3389) trên nhiều máy chủ ở các Subnet khác nhau trong thời gian ngắn.
* Xuất hiện nhiều log ACTION=DENY hoặc DROP liên tiếp trên Internal Firewall hướng tới phân vùng nhạy cảm (Database Subnet).

**Giả lập Firewall & VPN Logs trên SIEM (Kịch bản tấn công từ VPN Subnet):**

```
# 1. VPN Log: Đăng nhập thành công sau chuỗi Brute-force, cấp phát IP 10.10.0.53 thuộc VPN Subnet
2025-03-23T02:14:05Z vpn-gw-01 SSLVPN: action=login_success user="r.lund" src_ip=103.61.240.174 dst_port=10443 assigned_ip=10.10.0.53

# 2. Internal Firewall Log: 10.10.0.53 quét sang Database Subnet (10.20.0.0/24) -> Bị Firewall CHẶN
2025-03-23T02:15:12Z fw-core-01 TRAFFIC: action=DENY src_ip=10.10.0.53 src_zone=VPN_SUBNET dst_ip=10.20.0.10 dst_port=1433 dst_zone=DB_SUBNET proto=TCP
2025-03-23T02:15:13Z fw-core-01 TRAFFIC: action=DENY src_ip=10.10.0.53 src_zone=VPN_SUBNET dst_ip=10.20.0.11 dst_port=3306 dst_zone=DB_SUBNET proto=TCP

# 3. Internal Firewall Log: Đổi hướng sang Office Subnet (10.30.0.0/24) quét cổng SMB (445) & RDP (3389) -> ĐƯỢC PHÉP ĐI QUA!
2025-03-23T02:16:01Z fw-core-01 TRAFFIC: action=ALLOW src_ip=10.10.0.53 src_zone=VPN_SUBNET dst_ip=10.30.0.45 dst_port=445 dst_zone=OFFICE_SUBNET proto=TCP
2025-03-23T02:16:02Z fw-core-01 TRAFFIC: action=ALLOW src_ip=10.10.0.53 src_zone=VPN_SUBNET dst_ip=10.30.0.46 dst_port=3389 dst_zone=OFFICE_SUBNET proto=TCP
```

Phân tích của L1: Kết hợp **Identity Lookup** (User r.lund là nhân viên Marketing, không có lý do gì quét cổng Database 1433/3306 lúc 2 giờ sáng) + **Network Diagram** (IP 10.10.0.53 từ VPN đang quét ngang sang DB và Office Subnet) ➔ Chốt ngay **True Positive**, theo Workbook lập tức **Escalate cho L2** để ngắt kết nối VPN (10.10.0.53), khóa tài khoản r.lund và rà soát các máy trong Office Subnet (10.30.0.45, 10.30.0.46).

## 4. Useful Commands / Cheatsheet <a href="#id-4-useful-commands-cheatsheet-l-nh-th-c-chi-n" id="id-4-useful-commands-cheatsheet-l-nh-th-c-chi-n"></a>

#### 1. Tra cứu Identity & Asset nhanh trên Active Directory (Windows PowerShell) <a href="#id-1-tra-c-u-identity-asset-nhanh-tr-n-active-directory-windows-powershell" id="id-1-tra-c-u-identity-asset-nhanh-tr-n-active-directory-windows-powershell"></a>

```powershell
# Tra cứu thông tin chi tiết của một User (Phòng ban, Chức vụ, Trạng thái, Lần đổi mật khẩu cuối)
Get-ADUser -Identity "g.baker" -Properties Department, Title, EmailAddress, Enabled, LastLogonDate

# Kiểm tra User này thuộc các nhóm quyền (Groups) nào (VD: có phải Domain Admins không?)
Get-ADPrincipalGroupMembership -Identity "g.baker" | Select-Object Name

# Tra cứu thông tin một máy trạm/máy chủ trong Asset Inventory của AD
Get-ADComputer -Identity "HQ-FINFS-02" -Properties OperatingSystem, IPv4Address, Description, LastLogonDate
```

#### 2. Tra cứu thông tin Subnet & Phân giải tên miền (Linux CLI) <a href="#id-2-tra-c-u-th-ng-tin-subnet-ph-n-gi-i-t-n-mi-n-linux-cli" id="id-2-tra-c-u-th-ng-tin-subnet-ph-n-gi-i-t-n-mi-n-linux-cli"></a>

```bash
# Kiểm tra một IP thuộc Subnet nào và dải mạng bao nhiêu (cần cài ipcalc)
ipcalc 10.10.0.53/24

# Phân giải ngược từ IP nội bộ ra Hostname (Reverse DNS Lookup) để đối chiếu với Asset Inventory
nslookup 10.30.0.45
```

#### 3. Truy vấn SIEM (Splunk SPL) kết hợp Lookup Table & Phát hiện quét Subnet <a href="#id-3-truy-v-n-siem-splunk-spl-k-t-h-p-lookup-table-ph-t-hi-n-qu-t-subnet" id="id-3-truy-v-n-siem-splunk-spl-k-t-h-p-lookup-table-ph-t-hi-n-qu-t-subnet"></a>

```splunk
# Dùng file CSV Asset/Identity Lookup có sẵn trong Splunk để làm giàu dữ liệu Alert
index=firewall src_ip="10.10.0.53"
| lookup asset_inventory.csv ip AS dst_ip OUTPUT hostname, owner, criticality
| table _time, action, src_ip, dst_ip, hostname, criticality, dst_port

# Phát hiện hành vi quét cổng (Port/Subnet Scan) từ VPN Subnet sang các phân vùng nội bộ
index=firewall src_zone="VPN_SUBNET"
| stats dc(dst_ip) as unique_targets, dc(dst_port) as unique_ports, values(action) as actions by src_ip, dst_zone
| where unique_targets > 5 OR unique_ports > 10
```

