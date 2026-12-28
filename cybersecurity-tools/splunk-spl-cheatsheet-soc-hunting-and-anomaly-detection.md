# Splunk SPL Cheatsheet (SOC Hunting & Anomaly Detection)

## 1. Giao diện Search & Reporting & Quy tắc khi viết SPL

* **4 khu vực chính:** Search bar (nhập SPL), Time Picker (chọn khung thời gian — luôn nhớ kiểm tra đầu tiên!), Search History (lịch sử lệnh cũ), Data Summary (tổng quan hosts, sources, sourcetypes).
* **Fields Sidebar (Cột bên trái):**
  * Selected Fields: Các trường mặc định đang hiển thị.
  * Interesting Fields: Các trường Splunk tự trích xuất thêm.
  * Ký hiệu **#**: Trường dạng số (Numeric) | Ký hiệu **α**: Trường dạng chữ (Alpha-numeric).
* **Nguyên lý Pipe (|):** Các câu lệnh SPL nối tiếp nhau bằng dấu | — kết quả đầu ra của lệnh trước là đầu vào cho lệnh sau.

## 2. Toán tử tìm kiếm & Thứ tự ưu tiên (Search Operators)

<table data-header-hidden><thead><tr><th width="102.40008544921875"></th><th width="142.4000244140625"></th><th></th><th></th></tr></thead><tbody><tr><td><strong>Nhóm</strong></td><td><strong>Toán tử</strong></td><td><strong>Ví dụ SPL</strong></td><td><strong>Giải thích &#x26; Lưu ý thực chiến</strong></td></tr><tr><td><strong>Free Text</strong></td><td>(Từ khóa)</td><td><code>index=windowslogs alice</code></td><td>Tìm tự do không phân biệt HOA/thường. Dùng <code>"failed login"</code> (ngoặc kép) để tìm <strong>chính xác cụm từ</strong> hoặc thoát từ khóa logic (<code>"TO BE OR NOT TO BE"</code>).</td></tr><tr><td><strong>So sánh</strong></td><td><code>=</code>, <code>!=</code>, <code>&#x3C;</code>, <code>&#x3C;=</code>, <code>></code>, <code>>=</code></td><td><code>AccountName!=SYSTEM</code></td><td><code>!=</code> chỉ trả về các event <strong>có tồn tại trường</strong> <code>AccountName</code> và giá trị khác <code>SYSTEM</code>.</td></tr><tr><td><strong>Logic</strong></td><td><code>AND</code>, <code>OR</code>, <code>NOT</code>, <code>IN(...)</code></td><td><code>UserName IN(David, John)</code></td><td><code>AND</code> là mặc định giữa 2 điều kiện. <strong>Khác biệt <code>NOT</code> vs <code>!=</code>:</strong> <code>NOT UserName=*</code> trả về cả các event <strong>không hề có trường</strong> <code>UserName</code>.</td></tr><tr><td><strong>Wildcard &#x26; CIDR</strong></td><td><code>*</code>, /<code>subnet</code></td><td><code>status=*fail*</code><br><code>DestinationIp=172.18.0.0/16</code></td><td><code>*</code> đại diện cho chuỗi bất kỳ. Hỗ trợ lọc dải IP theo chuẩn CIDR cực tiện.</td></tr><tr><td><strong>Ngoặc đơn</strong></td><td><code>( ... )</code></td><td><code>(alice AND bob) OR charlie</code></td><td>⚠️ <strong>BẪY KINH ĐIỂN:</strong> Trong Splunk, <strong>OR chạy trước AND</strong>! Luôn bọc ngoặc đơn <code>( )</code> khi trộn <code>AND</code> với <code>OR</code>.</td></tr></tbody></table>

## 3. Lệnh Lọc, Làm sạch & Định dạng kết quả (Filtering & Structuring)

#### 1. FIELDS: Chỉ giữ lại (+) hoặc loại bỏ (-) các trường cụ thể để tăng tốc độ tìm kiếm

```splunk
index=windowslogs | fields host User SourceIp
index=windowslogs | fields - _raw
```

#### 2. DEDUP: Xóa các bản ghi trùng lặp (VD: chỉ lấy mỗi SourceIp xuất hiện 1 lần, rất hữu ích với log M365)

```splunk
index=windowslogs | fields EventID User Image Hostname SourceIp | dedup SourceIp
```

#### 3. RENAME: Đổi tên cột cho đẹp báo cáo SOC, hoặc làm phẳng (flatten) trường JSON lồng nhau

```splunk
index=windowslogs | rename User as Employee
index=jsondata | rename request.* as *
```

#### 4. REGEX: Lọc theo biểu thức chính quy PCRE (VD: chỉ lấy các tiến trình kết thúc bằng .exe)

```splunk
index=windowslogs | regex Image="\.exe$"
```

#### 5. TABLE, SORT, HEAD, TAIL, REVERSE: Dựng dòng thời gian (Timelining) điều tra sự cố

```splunk
index=windowslogs Hostname="Salena.Adam"
| table _time Hostname EventID Category
| reverse
```

#### Sắp xếp giảm dần (-), tăng dần (+) và lấy 20 dòng đầu/cuối

```splunk
index=windowslogs | sort - _time | head 20
index=windowslogs | tail 20
```

#### 6. HIGHLIGHT: Tô sáng từ khóa (nhớ chuyển chế độ hiển thị từ List sang Raw để thấy)

```splunk
index=windowslogs | highlight User EventID Image "Process accessed"
```

## 4. Tương quan đa nguồn dữ liệu (Subsearch & Join)

Dùng khi cần ghép thông tin từ 2 loại log khác nhau thông qua 1 trường chung (VD: ghép **Sysmon EventID `1`** lấy tiến trình với **Security EventID `4624`** lấy `LogonType` và `IpAddress` thông qua trường `LogonId`):

```splunk
# Subsearch nằm trong ngoặc vuông [ ... ] chạy trước, trả kết quả về để join vào Main Search
index=windowslogs EventID=1
| join LogonId
    [ search index=windowslogs EventID=4624
    | rename TargetLogonId as LogonId
    | fields LogonId LogonType IpAddress ]
| table _time Image User LogonType IpAddress
```

_(⚠️ Lưu ý hiệu năng: `join` chạy chậm và bị giới hạn dòng trên dữ liệu lớn. Trong môi trường Production nhiều triệu log, ưu tiên dùng `stats values(...) by LogonId` thay thế!)_

## 5. Lệnh Thống kê, Trực quan hóa & Làm giàu dữ liệu (Transforming & Enrichment) <a href="#id-5-l-nh-th-ng-k-tr-c-quan-h-a-l-m-gi-u-d-li-u-transforming-enrichment" id="id-5-l-nh-th-ng-k-tr-c-quan-h-a-l-m-gi-u-d-li-u-transforming-enrichment"></a>

### A. `top`, `rare`, `stats`, `chart`, `timechart`

#### TOP / RARE: Tìm 5 giá trị xuất hiện nhiều nhất hoặc HIẾM NHẤT (rare cực mạnh để săn mã độc/User-Agent lạ!)

```splunk
index=windowslogs | top User limit=5
index=windowslogs | rare Image limit=5
```

#### STATS: Các hàm thống kê cốt lõi (count, dc = đếm duy nhất, avg, max, min, sum, values)

```splunk
index=windowslogs | stats count by EventID | sort EventID
index=firewall | stats dc(dst_port) as unique_ports, sum(bytes_out) as total_bytes by src_ip
```

#### CHART & TIMECHART: Vẽ biểu đồ thống kê theo trường hoặc theo trục thời gian (bắt Log Spikes)

```splunk
index=windowslogs | chart count by User
index=windowslogs Image!="" | timechart span=30m count by Image limit=5
```

### B. Làm giàu & Biến đổi trường (`iplocation`, `lookup`, `eval`, `rex`)

#### 1. IPLOCATION: Tự động tra cứu Quốc gia/Thành phố (Country, City, Region) từ Public IP

```splunk
index=windowslogs | iplocation SourceIp | stats count by Country
```

#### 2. LOOKUP: Ghép dữ liệu từ file CSV ngoài (Asset/Identity Inventory) vào kết quả tìm kiếm

```splunk
index=windowslogs
| lookup user_roles.csv Hostname OUTPUT UserRole
| stats count by Hostname UserRole
```

#### 3. EVAL: Tạo trường mới, tính toán toán học, đổi mã số thành chữ dễ đọc bằng case()

```splunk
index=windowslogs
| eval LogonTypeDesc = case(LogonType==2, "Interactive", LogonType==3, "Network Logon", LogonType==5, "Service", LogonType==10, "RDP", true(), "Other")
| stats count by LogonType LogonTypeDesc
```

#### 4. REX (Bonus thực chiến): Tự trích xuất trường mới bằng Regex khi log chưa được parse sẵn

```splunk
index=web_logs | rex field=_raw "user=(?<extracted_user>[a-zA-Z0-9._-]+)" | stats count by extracted_user
```

## 6. Phát hiện bất thường nâng cao (Anomaly Detection — Outliers & Z-Score)

Kết hợp **`eventstats`** (thống kê nhưng **giữ nguyên từng dòng raw event**) + **`eval`** + **`where`** (lọc mạnh hơn search, hỗ trợ so sánh giữa các trường và phân biệt HOA/thường):

#### A. Phát hiện đăng nhập VPN từ Quốc gia bất thường (Outliers by Country)

```splunk
# Tìm các cặp (user, src_country) chiếm tỷ lệ < 10% (0.1) tổng số lần đăng nhập của user đó
index=vpnlogs
| eventstats count as logins_by_user by user
| eventstats count as logins_by_user_country by user src_country
| eval country_freq = logins_by_user_country / logins_by_user
| where country_freq < 0.1
| table _time user src_ip src_country country_freq
```

#### B. Phát hiện đăng nhập sai khung giờ thói quen (Outliers by Hour — Z-Score > 3)

```splunk
# Tính giờ đăng nhập trung bình (typical_hour) và độ lệch chuẩn (stdev_hour) của từng user.
# Nếu zscore > 3 -> Giờ đăng nhập lệch bất thường gấp 3 lần thói quen bình thường!
index=vpnlogs
| eval hour = tonumber(strftime(_time, "%H")) + tonumber(strftime(_time, "%M"))/60
| eventstats avg(hour) as typical_hour stdev(hour) as stdev_hour by user
| eval zscore = abs(hour - typical_hour) / stdev_hour
| where zscore > 3
| eval hour=round(hour, 2), typical_hour=round(typical_hour, 2), stdev_hour=round(stdev_hour, 2), zscore=round(zscore, 2)
| sort - zscore
| table _time user src_ip src_country hour typical_hour stdev_hour zscore
```

_(Ghi chú nâng cao: Với các bài toán như **Impossible Travel** hay Machine Learning trong Splunk MLTK, SOC kết hợp thêm `iplocation`, `lookup` và các lệnh `fit` / `apply`.)_

## 7. Kho SPL Threat Hunting Thực Chiến

#### 0. Cú pháp lọc cơ bản chuẩn SOC (kết hợp index + sourcetype + host + Wildcard)

```splunk
index=wineventlog sourcetype="WinEventLog:Security" host="WEB-SRV-*" (EventCode=4624 OR EventCode=4625)
```

#### 1. Phát hiện Brute-Force (4625) dẫn tới Đăng nhập thành công (4624) từ cùng 1 IP

```splunk
index=windowslogs EventID IN (4624, 4625)
| stats count(eval(EventID=4625)) as failed, count(eval(EventID=4624)) as success by AccountName, SourceIp
| where failed >= 10 AND success >= 1
```

#### 2. Săn tiến trình Office (Word/Excel) sinh ra PowerShell/CMD (MITRE T1566 / T1059)

```splunk
index=windowslogs EventID=1 ParentImage IN ("*winword.exe", "*excel.exe", "*outlook.exe") Image IN ("*powershell.exe", "*cmd.exe", "*wscript.exe")
| table _time Hostname User ParentImage Image CommandLine
```

#### 3. Phát hiện PowerShell bị làm rối (EncodedCommand / Hidden Window)

```splunk
index=windowslogs EventID=1 Image="*powershell.exe" (CommandLine="*-enc*" OR CommandLine="*-EncodedCommand*" OR CommandLine="*-w hidden*")
| table _time Hostname User CommandLine
```

#### 4. Phát hiện Cài đặt bền bỉ (Persistence): Tạo Scheduled Task (4698) hoặc Windows Service mới (7045)

```spl
index=windowslogs EventID IN (4698, 7045)
| table _time Hostname EventID User TaskName ServiceName ImagePath
```

#### 5. Phát hiện Xóa Event Log phi tang chứng cứ (Event ID 104 / 1102)

```splunk
index=windowslogs EventID IN (104, 1102)
| table _time Hostname EventID User Message
```

#### 6. Phát hiện Quét Web / Tấn công SQLi, LFI trên Web Access Logs

```splunk
index=web_logs
| regex uri_query="(?i)(union.*select|\.\./|/etc/passwd|<script|whoami)"
| stats count, values(status) as http_codes by clientip, uri_path
| sort - count
```

#### 7. Theo dõi tạo tiến trình mới trên Windows Security Log (Event ID 4688)

```splunk
index=wineventlog sourcetype="WinEventLog:Security" EventCode=4688
| table _time, host, Account_Name, Creator_Process_Name, New_Process_Name, Process_Command_Line
| sort - _time
```

#### 8. Lọc Web Log theo mã lỗi 4xx (quét thư mục/404, 403, 401) và 5xx (lỗi server/dấu hiệu khai thác SQLi/RCE)

```splunk
index=web_logs sourcetype="access_combined" (status>=400 AND status<600)
| stats count by clientip, status, uri_path
| sort - count
```

**Bảng nhớ nhanh 5 Windows Event ID:**

<table data-header-hidden><thead><tr><th width="101.4000244140625"></th><th width="206.79998779296875"></th><th></th></tr></thead><tbody><tr><td><strong>Event ID</strong></td><td><strong>Ý nghĩa</strong></td><td><strong>Khi nào đáng ngờ?</strong></td></tr><tr><td><strong><code>4624</code></strong></td><td>Đăng nhập thành công</td><td><code>LogonType=10</code> (RDP) hoặc <code>LogonType=3</code> (Network) từ IP lạ / ngoài giờ hành chính.</td></tr><tr><td><strong><code>4625</code></strong></td><td>Đăng nhập thất bại</td><td>Lặp lại liên tục nhiều lần trong thời gian ngắn (Brute-force / Password Spraying).</td></tr><tr><td><strong><code>4688</code></strong></td><td>Tạo tiến trình mới (Process Creation)</td><td>Tiến trình lạ (<code>whoami</code>, <code>powershell -enc</code>, <code>cmd</code>, <code>vssadmin</code>) chạy từ user thường hoặc web service (<code>w3wp.exe</code>).</td></tr><tr><td><strong><code>4698</code> / <code>7045</code></strong></td><td>Tạo Scheduled Task / Windows Service mới</td><td>Dấu hiệu kẻ tấn công cài <strong>Persistence</strong> (duy trì quyền truy cập).</td></tr><tr><td><strong><code>1102</code> / <code>104</code></strong></td><td>Xóa Security Log / System Log</td><td>Dấu hiệu kẻ tấn công <strong>xóa dấu vết</strong> (Defense Evasion).</td></tr></tbody></table>

## 8. 5 Lỗi kinh điển người mới hay mắc khi dùng Splunk

1. **Quên chỉnh `Time Picker`:** Tìm mãi không ra log chỉ vì để mặc định "`Last 24 hours`" trong khi log sự cố từ tuần trước (hoặc bài lab từ năm 2022).
2. **Quên ngoặc đơn khi dùng `AND` + `OR`:** `A AND B OR C` bị Splunk hiểu là `A AND (B OR C)`. Luôn viết rõ `(A AND B) OR C`.
3. **Nhầm `!=` với `NOT`:** `field!=value` sẽ bỏ qua các dòng không chứa trường field, còn `NOT field=value` sẽ lấy cả các dòng không có trường đó.
4. **Nhầm tính phân biệt HOA/thường:** Lệnh `search` mặc định **không** phân biệt HOA/thường, nhưng lệnh `where` và `regex` **CÓ** phân biệt HOA/thường!
5. **Lạm dụng `join` trên tập log lớn:** `join` mặc định chỉ xử lý tối đa 50.000 dòng ở subsearch và dễ bị cắt cụt dữ liệu (truncation) ➔ luôn ưu tiên `stats` khi tương quan dữ liệu lớn.

