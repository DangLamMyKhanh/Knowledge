# IDS/IPS Rule Writing Master Cheatsheet (Snort & Suricata)

## 1. Cấu trúc Header & Toán tử tra cứu nhanh

```
[Action] [Protocol] [Src IP] [Src Port] [Direction] [Dst IP] [Dst Port] ( [Rule Options]; )
```

<table data-header-hidden><thead><tr><th width="123.79998779296875"></th><th width="220.5999755859375"></th><th></th></tr></thead><tbody><tr><td>Thành phần</td><td>Giá trị / Cú pháp</td><td>Ghi chú thực chiến</td></tr><tr><td><strong>Action</strong></td><td><code>alert</code>, <code>log</code>, <code>pass</code>, <code>drop</code>, <code>reject</code></td><td><code>pass</code>: bỏ qua gói tin (dùng để whitelist). <code>drop</code>: chặn im lặng. <code>reject</code>: chặn + gửi TCP RST/ICMP Unreachable.</td></tr><tr><td><strong>Protocol</strong></td><td><strong>Snort 2:</strong> <code>tcp</code>, <code>udp</code>, <code>icmp</code>, <code>ip</code><br><strong>Suricata:</strong> hỗ trợ thêm <code>http</code>, <code>dns</code>, <code>tls</code>, <code>ssh</code>, <code>smb</code>, <code>ftp</code>, <code>smtp</code></td><td>Dùng giao thức tầng ứng dụng trên Suricata giúp bắt chính xác kể cả khi chạy trên cổng lạ (VD: HTTP chạy port 8080).</td></tr><tr><td><strong>Biến mạng</strong></td><td><code>$HOME_NET</code>, <code>$EXTERNAL_NET</code>, <code>$HTTP_PORTS</code>, <code>$SQL_SERVERS</code></td><td>Được định nghĩa sẵn trong <code>snort.conf</code> hoặc <code>suricata.yaml</code>. Luôn ưu tiên dùng biến thay vì gõ cứng IP.</td></tr><tr><td><strong>Lọc IP / Port</strong></td><td><code>any</code>, <code>10.0.0.0/24</code>, <code>[ip1,ip2]</code>, <code>!10.0.0.1</code>, <code>1:1024</code>, <code>:1024</code>, <code>1025:</code>, <code>[80,443,8080]</code></td><td>Dấu <code>!</code> là phủ định (loại trừ). Danh sách đặt trong ngoặc vuông <code>[...]</code>.</td></tr><tr><td><strong>Direction</strong></td><td><code>-></code> (1 chiều), <code>&#x3C;></code> (2 chiều)</td><td><strong>KHÔNG CÓ</strong> dấu <code>&#x3C;-</code> trong Snort/Suricata.</td></tr></tbody></table>

## 2. Toàn tập Rule Options  <a href="#id-2-to-n-t-p-rule-options-t-c-b-n-n-chuy-n-s-u" id="id-2-to-n-t-p-rule-options-t-c-b-n-n-chuy-n-s-u"></a>

#### A. General & Metadata Options <a href="#a-general-metadata-options" id="a-general-metadata-options"></a>

<table data-header-hidden><thead><tr><th width="113.4000244140625"></th><th width="224.79998779296875"></th><th></th></tr></thead><tbody><tr><td>Option</td><td>Cú pháp ví dụ</td><td>Giải thích</td></tr><tr><td><strong><code>msg</code></strong></td><td><code>msg:"WEB SQLi Attempt";</code></td><td>Tên cảnh báo hiển thị trên SIEM/Console.</td></tr><tr><td><strong><code>sid</code></strong></td><td><code>sid:1000001;</code></td><td>ID duy nhất không trùng lặp (<code>&#x3C;100</code>: hệ thống; <code>100–999,999</code>: hãng; <strong><code>>=1,000,000</code>: rule tự viết</strong>).</td></tr><tr><td><strong><code>rev</code></strong></td><td><code>rev:2;</code></td><td>Số phiên bản chỉnh sửa của rule (mỗi lần sửa tăng lên +1).</td></tr><tr><td><strong><code>reference</code></strong></td><td><code>reference:cve,2021-44228;</code></td><td>Link tài liệu/CVE (<code>cve</code>, <code>url</code>, <code>bugtraq</code>, <code>nessus</code>).</td></tr><tr><td><strong><code>classtype</code></strong></td><td><code>classtype:web-application-attack;</code></td><td>Gắn nhóm tấn công &#x26; độ ưu tiên mặc định (<code>attempted-admin</code>, <code>trojan-activity</code>, <code>attempted-recon</code>, <code>policy-violation</code>).</td></tr><tr><td><strong><code>priority</code></strong></td><td><code>priority:1;</code></td><td>Mức độ nghiêm trọng (<code>1</code> = High/Critical, <code>2</code> = Medium, <code>3</code> = Low).</td></tr><tr><td><strong><code>metadata</code></strong></td><td><code>metadata:mitre_tactic initial_access, mitre_technique T1190;</code></td><td>Gắn thêm nhãn (rất hay dùng để map <strong>MITRE ATT&#x26;CK</strong>).</td></tr></tbody></table>

#### B. Payload Detection & Modifiers (Soi nội dung gói tin) <a href="#b-payload-detection-modifiers-soi-n-i-dung-g-i-tin" id="b-payload-detection-modifiers-soi-n-i-dung-g-i-tin"></a>

<table data-header-hidden><thead><tr><th width="130.2000732421875"></th><th width="218.20001220703125"></th><th></th></tr></thead><tbody><tr><td><strong>Option</strong></td><td><strong>Cú pháp ví dụ</strong></td><td><strong>Giải thích</strong></td></tr><tr><td><strong><code>content</code></strong></td><td><code>content:"admin"; hoặc content:"|4D 5A|";</code></td><td>Tìm chuỗi ASCII hoặc mã HEX (kẹp giữa dấu <code>|</code>). Mặc định <strong>có phân biệt HOA/thường</strong>.</td></tr><tr><td><strong><code>nocase</code></strong></td><td><code>content:"select"; nocase;</code></td><td>Bỏ phân biệt HOA/thường cho <code>content</code> đứng ngay trước nó.</td></tr><tr><td><strong><code>fast_pattern</code></strong></td><td><code>content:"jndi:"; fast_pattern;</code></td><td>Chỉ định chuỗi hiếm nhất để IDS tìm trước ➔ <strong>tối ưu tốc độ CPU</strong>.</td></tr><tr><td><strong><code>offset</code> / <code>depth</code></strong></td><td><code>content:"GET"; offset:0; depth:4;</code></td><td>Bỏ qua <code>offset</code> byte đầu, và chỉ tìm trong <code>depth</code> byte tiếp theo tính từ đầu payload.</td></tr><tr><td><strong><code>distance</code> / <code>within</code></strong></td><td><code>content:"User-Agent"; content:"curl"; distance:0; within:30;</code></td><td><code>content</code> thứ 2 phải xuất hiện sau <code>content</code> thứ 1 ít nhất <code>distance</code> byte và nằm gọn trong <code>within</code> byte.</td></tr><tr><td><strong><code>pcre</code></strong></td><td><code>pcre:"/union\s+select/i";</code></td><td>So khớp bằng <strong>Regular Expression (Regex)</strong>. Các cờ hay dùng: <code>/i</code> (không phân biệt hoa thường), <code>/s</code> (dấu <code>.</code> khớp cả xuống dòng), <code>/m</code> (nhiều dòng).</td></tr></tbody></table>

#### C. HTTP / DNS / TLS Buffers (Khác biệt vàng giữa Snort 2 và Suricata) <a href="#c-http-dns-tls-buffers-kh-c-bi-t-v-ng-gi-a-snort-2-v-suricata" id="c-http-dns-tls-buffers-kh-c-bi-t-v-ng-gi-a-snort-2-v-suricata"></a>

Thay vì quét toàn bộ gói tin (tốn CPU & dễ False Positive), hãy chỉ định vùng cần quét:

<table data-header-hidden><thead><tr><th width="167"></th><th></th><th></th></tr></thead><tbody><tr><td><strong>Vùng dữ liệu</strong></td><td><strong>Snort 2 (Modifier đứng SAU <code>content</code>)</strong></td><td><strong>Suricata (Sticky Buffer đứng TRƯỚC <code>content</code>)</strong></td></tr><tr><td><strong>HTTP URI (URL)</strong></td><td><code>content:"/admin"; http_uri;</code></td><td><code>http.uri; content:"/admin";</code></td></tr><tr><td><strong>HTTP Method</strong></td><td><code>content:"POST"; http_method;</code></td><td><code>http.method; content:"POST";</code></td></tr><tr><td><strong>HTTP User-Agent</strong></td><td><code>content:"sqlmap"; http_header;</code></td><td><code>http.user_agent; content:"sqlmap";</code></td></tr><tr><td><strong>HTTP Body (POST data)</strong></td><td><code>content:"password="; http_client_body;</code></td><td><code>http.request_body; content:"password=";</code></td></tr><tr><td><strong>HTTP Host</strong></td><td><code>content:"evil.com"; http_header;</code></td><td><code>http.host; content:"evil.com";</code></td></tr><tr><td><strong>DNS Query</strong></td><td><em>(Phải tự lọc UDP 53 + hex)</em></td><td><code>dns.query; content:"evil.com";</code></td></tr><tr><td><strong>TLS SNI (HTTPS Domain)</strong></td><td><em>(Hạn chế trên Snort 2)</em></td><td><code>tls.sni; content:"evil.com";</code></td></tr></tbody></table>

#### D. Non-Payload, Flow, Flowbits & Thresholding (Chống bão Alert) <a href="#d-non-payload-flow-flowbits-thresholding-ch-ng-b-o-alert" id="d-non-payload-flow-flowbits-thresholding-ch-ng-b-o-alert"></a>

<table data-header-hidden><thead><tr><th width="147"></th><th width="225.39996337890625"></th><th></th></tr></thead><tbody><tr><td><strong>Option</strong></td><td><strong>Cú pháp ví dụ</strong></td><td><strong>Giải thích</strong></td></tr><tr><td><strong><code>flow</code></strong></td><td><code>flow:to_server,established;</code></td><td>Chỉ kiểm tra gói tin đi đúng chiều (<code>to_server</code> / <code>to_client</code>) trong phiên TCP đã kết nối (<code>established</code>).</td></tr><tr><td><strong><code>flags</code></strong></td><td><code>flags:S; / flags:FPU; / flags:0;</code></td><td>Lọc cờ TCP (<code>S</code>=SYN, <code>A</code>=ACK, <code>F</code>=FIN, <code>R</code>=RST, <code>P</code>=PSH, <code>U</code>=URG, <code>0</code>=NULL scan).</td></tr><tr><td><strong><code>dsize</code></strong></td><td><code>dsize:>1000;</code> / <code>dsize:100&#x3C;>300;</code></td><td>Lọc theo kích thước payload (byte).</td></tr><tr><td><strong><code>itype</code> / <code>icode</code></strong></td><td><code>itype:8; icode:0;</code></td><td>Lọc loại gói ICMP (<code>itype:8</code> = Echo Request / Ping đi; <code>itype:0</code> = Echo Reply / Ping về).</td></tr><tr><td><strong><code>sameip</code></strong></td><td><code>sameip;</code></td><td>Bắt gói tin có Source IP == Dest IP (tấn công Land DoS).</td></tr><tr><td><strong><code>detection_filter</code></strong></td><td><code>detection_filter:track by_src, count 5, seconds 60;</code></td><td>Chỉ bắn Alert khi vượt ngưỡng (VD: 5 lần trong 60s từ cùng 1 IP ➔ bắt Brute-force/Scan).</td></tr><tr><td><strong><code>threshold</code></strong></td><td><code>threshold:type limit, track by_src, count 1, seconds 60;</code></td><td><strong>Chống bão Alert:</strong> Trong 60 giây chỉ bắn tối đa 1 Alert cho cùng 1 IP dù khớp rule 100 lần.</td></tr><tr><td><strong><code>flowbits</code></strong></td><td><code>flowbits:set,is_login; flowbits:noalert;</code></td><td>Đánh dấu trạng thái giữa nhiều gói tin trong cùng 1 phiên (Rule 1 đặt cờ <code>set</code>, Rule 2 kiểm tra <code>flowbits:isset,is_login</code>; mới bắn Alert).</td></tr></tbody></table>

## 3. Thư viện Rule Thực Chiến (Theo 5 Nhóm Tấn Công Lớn) <a href="#id-3-th-vi-n-rule-th-c-chi-n-theo-5-nh-m-t-n-c-ng-l-n" id="id-3-th-vi-n-rule-th-c-chi-n-theo-5-nh-m-t-n-c-ng-l-n"></a>

### Nhóm 1: Reconnaissance & Network Scanning <a href="#nh-m-1-reconnaissance-network-scanning" id="nh-m-1-reconnaissance-network-scanning"></a>

#### 1. Nmap TCP SYN Scan (chỉ bật cờ SYN, gửi nhiều gói trong thời gian ngắn)

```
alert tcp $EXTERNAL_NET any -> $HOME_NET any (msg:"SCAN Potential TCP SYN Scan"; flags:S,12; detection_filter:track by_src, count 20, seconds 10; classtype:attempted-recon; sid:1000101; rev:1;)
```

#### 2. Nmap XMAS Scan (bật cùng lúc 3 cờ FIN + PSH + URG) & NULL Scan (không cờ nào bật)

```
alert tcp $EXTERNAL_NET any -> $HOME_NET any (msg:"SCAN Nmap XMAS Scan Detected"; flags:FPU; classtype:attempted-recon; sid:1000102; rev:1;)
alert tcp $EXTERNAL_NET any -> $HOME_NET any (msg:"SCAN Nmap NULL Scan Detected"; flags:0; classtype:attempted-recon; sid:1000103; rev:1;)
```

#### 3. ICMP Ping Sweep (chỉ bắt gói Ping Request itype:8)

```
alert icmp $EXTERNAL_NET any -> $HOME_NET any (msg:"SCAN ICMP Ping Sweep Detected"; itype:8; detection_filter:track by_src, count 10, seconds 5; classtype:attempted-recon; sid:1000104; rev:1;)
```

#### 4. Công cụ quét Web tự động qua User-Agent (SQLMap, Nikto, Gobuster, Nuclei)

```
alert tcp $EXTERNAL_NET any -> $HOME_NET $HTTP_PORTS (msg:"SCAN Web Scanner User-Agent Detected"; flow:to_server,established; content:"User-Agent|3A|"; nocase; pcre:"/User-Agent:\s*[^\r\n]*(sqlmap|nikto|gobuster|ffuf|nuclei)/i"; classtype:attempted-recon; sid:1000105; rev:1;)
```

### Nhóm 2: Web Application Attacks (OWASP Top 10)

#### 5. SQL Injection (UNION SELECT hoặc ' OR 1=1)

```
alert tcp $EXTERNAL_NET any -> $HOME_NET $HTTP_PORTS (msg:"WEB-ATTACK SQLi UNION SELECT"; flow:to_server,established; content:"union"; nocase; pcre:"/union(\s|%20|\+)+(all(\s|%20|\+)+)?select/i"; classtype:web-application-attack; sid:1000201; rev:1;)
```

#### 6. Cross-Site Scripting (XSS - thẻ \<script> hoặc onerror=)

```
alert tcp $EXTERNAL_NET any -> $HOME_NET $HTTP_PORTS (msg:"WEB-ATTACK XSS Payload Detected"; flow:to_server,established; pcre:"/(<|%3c)script|onerror(\s|%20)*=/i"; classtype:web-application-attack; sid:1000202; rev:1;)
```

#### 7. Path Traversal / LFI (../ hoặc %2e%2e%2f và /etc/passwd)

```
alert tcp $EXTERNAL_NET any -> $HOME_NET $HTTP_PORTS (msg:"WEB-ATTACK Directory Traversal / LFI"; flow:to_server,established; pcre:"/(\.\.\/|%2e%2e%2f|\.\.\\).*(\/etc\/passwd|win\.ini)/i"; classtype:web-application-attack; sid:1000203; rev:1;)
```

#### 8. Command Injection / Web Shell RCE (chạy lệnh whoami, id, cat /etc/shadow qua HTTP)

```
alert tcp $EXTERNAL_NET any -> $HOME_NET $HTTP_PORTS (msg:"WEB-ATTACK Possible OS Command Injection"; flow:to_server,established; pcre:"/(;|\||&&|`|\$\().*(whoami|\/etc\/passwd|\/bin\/bash|nc\s+-e)/i"; classtype:web-application-attack; sid:1000204; rev:1;)
```

#### 9. Log4Shell Exploitation Attempt (CVE-2021-44228: ${jndi:ldap://...})

```
alert tcp $EXTERNAL_NET any -> $HOME_NET $HTTP_PORTS (msg:"EXPLOIT Log4Shell JNDI Injection Attempt"; flow:to_server,established; content:"jndi|3A|"; nocase; fast_pattern; pcre:"/\$\{jndi:(ldap|ldaps|rmi|dns):/i"; reference:cve,2021-44228; classtype:attempted-admin; sid:1000205; rev:1;)
```

### Nhóm 3: Brute-Force & Credential Attacks

#### 10. SSH Brute-Force (>= 5 kết nối mới trong 60s từ cùng 1 IP)

```
alert tcp $EXTERNAL_NET any -> $HOME_NET 22 (msg:"BRUTE-FORCE Potential SSH Brute-Force"; flags:S; detection_filter:track by_src, count 5, seconds 60; classtype:attempted-admin; sid:1000301; rev:1;)
```

#### 11. RDP Brute-Force (Port 3389)

```
alert tcp $EXTERNAL_NET any -> $HOME_NET 3389 (msg:"BRUTE-FORCE Potential RDP Brute-Force"; flags:S; detection_filter:track by_src, count 5, seconds 60; classtype:attempted-admin; sid:1000302; rev:1;)
```

#### 12. FTP Failed Login Brute-Force (Server trả về mã '530 Login incorrect' liên tục)

```
alert tcp $HOME_NET 21 -> $EXTERNAL_NET any (msg:"BRUTE-FORCE FTP Login Failed Multiple Times"; flow:to_client,established; content:"530"; depth:3; detection_filter:track by_dst, count 5, seconds 60; classtype:attempted-user; sid:1000303; rev:1;)
```

### Nhóm 4: Malware, C2 & Reverse Shells

#### 13. Tải file thực thi Windows (.EXE / .DLL) qua HTTP (bắt Magic Bytes 'MZ' = |4D 5A|)

```
alert tcp $EXTERNAL_NET $HTTP_PORTS -> $HOME_NET any (msg:"MALWARE Windows PE Executable Downloaded via HTTP"; flow:to_client,established; content:"|4D 5A|"; content:"This program cannot be run in DOS mode"; distance:0; classtype:trojan-activity; sid:1000401; rev:1;)
```

#### 14. Tải file thực thi Linux (.ELF) qua HTTP (Magic Bytes |7F 45 4C 46|)

```
alert tcp $EXTERNAL_NET $HTTP_PORTS -> $HOME_NET any (msg:"MALWARE Linux ELF Binary Downloaded via HTTP"; flow:to_client,established; content:"|7F 45 4C 46|"; classtype:trojan-activity; sid:1000402; rev:1;)
```

#### 15. Reverse Shell không mã hóa (Cleartext Windows CMD / Linux Bash prompt đi ra ngoài)

```
alert tcp $HOME_NET any -> $EXTERNAL_NET any (msg:"MALWARE Outbound Cleartext Windows Reverse Shell"; flow:to_server,established; content:"Microsoft Windows [Version"; nocase; classtype:trojan-activity; sid:1000403; rev:1;)
alert tcp $HOME_NET any -> $EXTERNAL_NET any (msg:"MALWARE Outbound Cleartext Linux Reverse Shell"; flow:to_server,established; content:"uid=0(root)"; nocase; classtype:trojan-activity; sid:1000404; rev:1;)
```

#### 16. Suricata: Bắt truy vấn DNS tới tên miền C2 hoặc kết nối HTTPS (TLS SNI) độc hại

```
alert dns $HOME_NET any -> any 53 (msg:"C2 Suspicious Domain DNS Query"; dns.query; content:"evil-c2-domain.xyz"; nocase; classtype:trojan-activity; sid:1000405; rev:1;)
alert tls $HOME_NET any -> $EXTERNAL_NET 443 (msg:"C2 Suspicious HTTPS TLS SNI"; tls.sni; content:"evil-c2-domain.xyz"; nocase; classtype:trojan-activity; sid:1000406; rev:1;)
```

### Nhóm 5: Policy Violations & Data Exfiltration

#### 17. Phát hiện truyền mật khẩu rõ (Cleartext) qua giao thức không mã hóa (FTP / Telnet)

```
alert tcp $HOME_NET any -> $EXTERNAL_NET 21 (msg:"POLICY Cleartext FTP Password Transmitted"; flow:to_server,established; content:"PASS "; depth:5; nocase; classtype:policy-violation; sid:1000501; rev:1;)
```

#### 18. Phát hiện DNS Tunneling (Gói tin truy vấn DNS có kích thước bất thường > 120 bytes)

```
alert udp $HOME_NET any -> any 53 (msg:"EXFIL Potential DNS Tunneling (Large Query)"; dsize:>120; detection_filter:track by_src, count 10, seconds 30; classtype:policy-violation; sid:1000502; rev:1;)
```

## 4. Bảng mã HEX (Magic Bytes & Ký tự đặc biệt) cho content:"|...|"

#### FILE MAGIC BYTES (Đầu file để bắt tải mã độc/tài liệu)

```
|4D 5A|          -> Windows Executable (.exe, .dll - "MZ")
|7F 45 4C 46|    -> Linux Executable (.elf - "\x7fELF")
|50 4B 03 04|    -> File nén ZIP / Office hiện đại (.zip, .docx, .xlsx, .jar)
|25 50 44 46|    -> Tài liệu PDF ("%PDF")
|1F 8B 08|       -> File nén GZIP (.gz)
|D0 CF 11 E0|    -> File Office cũ chứa Macro (.doc, .xls)
```

#### KÝ TỰ ĐẶC BIỆT TRONG HTTP / PAYLOAD

```
20|             -> Dấu cách (Space)
|3A|             -> Dấu hai chấm (:)  -> VD: "User-Agent|3A|"
|3B|             -> Dấu chấm phẩy (;) -> Bắt buộc viết HEX vì ';' là dấu kết thúc Option trong Snort!
|22|             -> Dấu ngoặc kép (") -> Bắt buộc viết HEX vì '"' là dấu đóng mở chuỗi content!
|0D 0A|          -> Xuống dòng CRLF (\r\n trong HTTP Header)
|2E 2E 2F|       -> Chuỗi "../" (Directory Traversal)
```

## 5. Kỹ năng Rule Tuning & Giảm False Positive

1. **Dùng suppress trong file threshold.conf (Không sửa thẳng rule gốc của hãng):** Tắt cảnh báo của Rule SID 2010935 chỉ riêng cho máy quét lỗ hổng nội bộ (Vulnerability Scanner IP 10.0.0.50)  `suppress gen_id 1, sig_id 2010935, track by_src, ip 10.0.0.50`
2. **Thêm `threshold:type limit`** vào rule ồn ào để tránh ngập log SIEM (chỉ bắn 1 alert mỗi 5 phút cho mỗi IP).
3. **Siết chặt phạm vi:** Đổi `any any <> any any` thành `$EXTERNAL_NET any -> $HOME_NET $HTTP_PORTS` và luôn thêm `flow:to_server,established;`.
4. **Tối ưu hiệu năng CPU:** Nếu rule có 3 chuỗi `content` và 1 `pcre`, luôn gắn `fast_pattern;` vào chuỗi `content` dài và đặc trưng nhất (VD: `jndi:`), không gắn vào chuỗi phổ biến như `HTTP` hay `GET`.

## 6. Quy trình Test & Troubleshooting Rule trước khi đưa lên Production

#### BƯỚC 1: Kiểm tra lỗi cú pháp (Syntax Check) — BẮT BUỘC làm trước khi reload dịch vụ!

```bash
sudo snort -T -c /etc/snort/snort.conf
sudo suricata -T -c /etc/suricata/suricata.yaml -v
```

#### BƯỚC 2: Test Rule mới trên file PCAP mẫu (xem có bắn đúng Alert và không bị False Positive không)

```bash
sudo snort -c /etc/snort/rules/local.rules -q -r attack_sample.pcap -A console
sudo suricata -S /etc/suricata/rules/local.rules -r attack_sample.pcap -l ./test_logs/
```

#### BƯỚC 3: Đọc kết quả Alert nhanh từ file log của Suricata (fast.log và eve.json dùng jq)

```bash
cat ./test_logs/fast.log
cat ./test_logs/eve.json | jq 'select(.event_type=="alert") | {time: .timestamp, src: .src_ip, dst: .dest_ip, sig: .alert.signature, sid: .alert.signature_id}'
```

