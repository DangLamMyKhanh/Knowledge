# Snort (IDS/IPS) & Rule Writing Handbook

## 1. Tổng quan nhanh: IDS vs IPS & Kiến trúc Snort

<table data-header-hidden><thead><tr><th width="133.4000244140625"></th><th></th><th></th></tr></thead><tbody><tr><td>Tiêu chí</td><td>👁️ IDS (Intrusion Detection System)</td><td>🛡️ IPS (Intrusion Prevention System)</td></tr><tr><td><strong>Cơ chế</strong></td><td><strong>Thụ động (Passive):</strong> Chỉ giám sát, phát hiện và bắn Alert. Cần con người/tool khác can thiệp để chặn.</td><td><strong>Chủ động (Active / Inline):</strong> Phát hiện và <strong>tự động chặn/ngắt kết nối</strong> ngay lập tức.</td></tr><tr><td><strong>Phân loại</strong></td><td><strong>NIDS</strong> (toàn mạng/subnet), <strong>HIDS</strong> (1 máy đơn lẻ).</td><td><strong>NIPS</strong>, <strong>HIPS</strong>, <strong>WIPS</strong> (Wi-Fi), <strong>NBA</strong> (phát hiện bất thường theo hành vi - cần thời gian baselining).</td></tr><tr><td><strong>Action trong Snort</strong></td><td><code>alert</code>, <code>log</code></td><td><code>drop</code>, <code>reject</code> (cần chạy Inline với 2 card mạng trở lên).</td></tr></tbody></table>

* **3 kỹ thuật phát hiện:** Signature-Based (khớp mẫu có sẵn), Behaviour-Based (so sánh hành vi bất thường với baseline), Policy-Based (vi phạm chính sách bảo mật).
* **5 thành phần bên trong Snort:** `Packet Decoder` (thu gói tin) ➔ `Pre-processors` (chuẩn bị/sắp xếp gói tin) ➔ `Detection Engine` (áp dụng Rules) ➔ `Logging & Alerting` ➔ `Outputs & Plugins` (đẩy sang Syslog/SIEM).
* **2 file cấu hình quan trọng nhất (Linux):**
  * `/etc/snort/snort.conf` — File cấu hình tổng (khai báo biến `$HOME_NET`, `$EXTERNAL_NET`, `$RULE_PATH`, chế độ `DAQ`, plugin output và dòng `include $RULE_PATH/local.rules`).
  * `/etc/snort/rules/local.rules` — Nơi **tự viết và lưu các Rule tùy chỉnh** của mình.

## 2. Cấu trúc Snort Rule

<figure><img src="../.gitbook/assets/image.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (1).png" alt=""><figcaption></figcaption></figure>

Một Snort Rule luôn gồm 2 phần: **`[Rule Header]`** (bắt buộc) + **`(Rule Options)`** (nằm trong ngoặc đơn, cách nhau bằng dấu `;`).

```
[Action] [Protocol] [Src IP] [Src Port] [Direction] [Dst IP] [Dst Port] ( [Option1]; [Option2]; ... )
```

#### A. Rule Header (7 thành phần bắt buộc) <a href="#a-rule-header-7-th-nh-ph-n-b-t-bu-c" id="a-rule-header-7-th-nh-ph-n-b-t-bu-c"></a>

1. **Action:**
   * `alert`: Bắn cảnh báo và ghi log gói tin (IDS).
   * `log`: Chỉ ghi log gói tin.
   * `drop`: Chặn gói tin và ghi log (IPS).
   * `reject`: Chặn, ghi log và **gửi gói tin ngắt phiên (TCP Reset/ICMP Unreachable)** (IPS).
2. **Protocol:** Snort 2 chỉ hỗ trợ 4 giao thức: `tcp`, `udp`, `icmp`, `ip`. (Lưu ý: Muốn bắt HTTP, FTP, SSH thì chọn `tcp` và lọc theo Port 80, 21, 22!).
3. **IP & Port Filtering (Mẹo nhớ nhanh):**
   * `any`: Mọi IP hoặc mọi Port.
   * Dải IP (CIDR): `192.168.1.0/24` | Nhiều IP: `[192.168.1.0/24, 10.1.1.0/24]` | Loại trừ (phủ định !): `!192.168.1.0/24`.
   * Dải Port: `1:1024` (từ 1 đến 1024) | `:1024` (từ 0 đến 1024) | `1025:` (từ 1025 trở lên) | Nhiều port: `[21,23]` | Loại trừ port: `!21`.
4. **Direction (Chiều lưu lượng):**
   * `->` : Một chiều (Từ Source sang Destination).
   * `<>` : Hai chiều (Bidirectional). (Lưu ý: Snort **KHÔNG CÓ** dấu `<-`!).

#### B. Rule Options (4 nhóm từ khóa hay dùng nhất) <a href="#b-rule-options-4-nh-m-t-kh-a-hay-d-ng-nh-t" id="b-rule-options-4-nh-m-t-kh-a-hay-d-ng-nh-t"></a>

<table data-header-hidden><thead><tr><th width="138.20001220703125"></th><th width="181.79998779296875"></th><th></th></tr></thead><tbody><tr><td>Nhóm Options</td><td>Từ khóa</td><td>Ý nghĩa &#x26; Cách dùng</td></tr><tr><td><strong>1. General</strong> (Thông tin chung)</td><td><code>msg:"...";</code></td><td>Tin nhắn hiển thị khi Alert nổ ra.</td></tr><tr><td></td><td><code>sid:1000001;</code></td><td>ID duy nhất của rule (<strong><code>&#x3C;100</code></strong>: dành riêng; <strong><code>100–999,999</code></strong>: rule có sẵn; <strong><code>>= 1,000,000</code></strong>: rule tự viết).</td></tr><tr><td></td><td><code>rev:1;</code></td><td>Phiên bản chỉnh sửa của rule (sửa rule thì tăng lên <code>rev:2;</code>).</td></tr><tr><td></td><td><code>reference:cve,CVE-XXXX;</code></td><td>Gắn mã CVE hoặc link tham chiếu giúp SOC điều tra nhanh.</td></tr><tr><td><strong>2. Payload Detection</strong> (Soi nội dung gói tin)</td><td><code>content:"...";</code></td><td>Tìm chuỗi chính xác (<strong>có phân biệt HOA/thường</strong>). Hỗ trợ cả ASCII (<code>"GET"</code>) và HEX (<code>"|47 45 54|"</code>).</td></tr><tr><td></td><td><code>nocase;</code></td><td>Bỏ phân biệt chữ HOA/thường cho <code>content</code> đứng ngay trước nó.</td></tr><tr><td></td><td><code>fast_pattern;</code></td><td>Ưu tiên tìm chuỗi <code>content</code> này trước để tăng tốc độ quét (nên dùng khi có nhiều <code>content</code>).</td></tr><tr><td><strong>3. Non-Payload</strong> (Soi Header gói tin)</td><td><code>flow:established;</code></td><td>Chỉ kiểm tra các phiên TCP đã thiết lập kết nối thành công.</td></tr><tr><td></td><td><code>flags:S;</code></td><td>Lọc cờ TCP: <code>S</code> (SYN), <code>A</code> (ACK), <code>F</code> (FIN), <code>R</code> (RST), <code>P</code> (PSH), <code>U</code> (URG).</td></tr><tr><td></td><td><code>dsize:100&#x3C;>300;</code></td><td>Lọc kích thước payload gói tin (<code>>100</code>, <code>&#x3C;100</code>, <code>100&#x3C;>300</code>).</td></tr><tr><td></td><td><code>id:123456; / sameip;</code></td><td>Lọc trường IP ID / Bắt gói tin có Source IP trùng Destination IP (dấu hiệu tấn công Land DoS).</td></tr><tr><td><strong>4. Post-Detection</strong></td><td><code>session:all;</code></td><td>Trích xuất dữ liệu người dùng từ phiên TCP sau khi khớp rule.</td></tr></tbody></table>

## 3. Một số Rule Mẫu & Cách Đọc Alert <a href="#id-3-kho-rule-m-u-th-c-chi-n-c-ch-c-alert" id="id-3-kho-rule-m-u-th-c-chi-n-c-ch-c-alert"></a>

#### Các mẫu Rule chuẩn (Lưu vào /etc/snort/rules/local.rules) <a href="#c-c-m-u-rule-chu-n-l-u-v-o-etc-snort-rules-local-rules" id="c-c-m-u-rule-chu-n-l-u-v-o-etc-snort-rules-local-rules"></a>

```
# 1. Bắt mọi gói tin ICMP (Ping) hai chiều
alert icmp any any <> any any (msg:"ICMP Packet Found"; sid:1000001; rev:1;)

# 2. Bắt lưu lượng FTP (21) hoặc Telnet (23) đi vào mạng nội bộ
alert tcp $EXTERNAL_NET any -> $HOME_NET [21,23] (msg:"FTP or Telnet Activity Detected"; sid:1000002; rev:1;)

# 3. Bắt hành vi quét cổng TCP SYN Scan (chỉ bật cờ SYN)
alert tcp $EXTERNAL_NET any -> $HOME_NET any (msg:"Possible TCP SYN Scan"; flags:S; sid:1000003; rev:1;)

# 4. Bắt yêu cầu HTTP GET chứa chữ "www" (dùng fast_pattern tối ưu + nocase)
alert tcp any any -> any 80 (msg:"HTTP GET Request Found"; content:"GET"; fast_pattern; nocase; content:"www"; sid:1000004; rev:1;)

# 5. Bắt tấn công Directory Traversal (../ viết bằng mã HEX |2E 2E 2F|) — Chuẩn thực chiến Web IDS!
alert tcp $EXTERNAL_NET any -> $HOME_NET $HTTP_PORTS (msg:"Directory Traversal Attempt!"; flow:established; nocase; content:"HTTP"; fast_pattern; content:"|2E 2E 2F|"; content:"/.."; session:all; reference:cve,CVE-XXXX; sid:1000005; rev:1;)

# 6. Chặn trực tiếp gói tin trong chế độ IPS (đổi action 'alert' -> 'drop' hoặc 'reject')
drop icmp any any <> any any (msg:"ICMP Traffic Blocked by IPS"; sid:1000006; rev:1;)
```

#### Ví dụ đầu ra Alert của Snort (-A fast / -A console) <a href="#v-d-u-ra-alert-c-a-snort-a-fast-a-console" id="v-d-u-ra-alert-c-a-snort-a-fast-a-console"></a>

```
04/02-14:22:10.512340  [**] [1:1000005:1] Directory Traversal Attempt! [**] [Priority: 0] {TCP} 192.168.1.56:54321 -> 10.10.0.15:80
```

Cách đọc nhanh: `[Thời gian]` ➔ `[1 : SID 1000005 : Rev 1]` ➔ `[Thông báo msg]` ➔ `{Giao thức}` ➔ `Source IP:Port` -> `Dest IP:Port`.

## 4. Snort CLI Cheatsheet (4 Chế độ vận hành) <a href="#id-4-snort-cli-cheatsheet-4-ch-v-n-h-nh" id="id-4-snort-cli-cheatsheet-4-ch-v-n-h-nh"></a>

#### 0. Lệnh hệ thống & Kiểm tra cấu hình (Global Commands) <a href="#id-0-l-nh-h-th-ng-ki-m-tra-c-u-h-nh-global-commands" id="id-0-l-nh-h-th-ng-ki-m-tra-c-u-h-nh-global-commands"></a>

```bash
# Kiểm tra phiên bản Snort
snort -V

# Kiểm tra cú pháp file cấu hình & rules (BẮT BUỘC chạy trước khi triển khai!)
sudo snort -c /etc/snort/snort.conf -T

# Chạy ở chế độ im lặng (ẩn banner dài dòng khởi động) và chỉ định card mạng eth0
sudo snort -q -i eth0
```

#### 1. Sniffer Mode (Bắt gói tin trực tiếp như tcpdump) <a href="#id-1-sniffer-mode-b-t-g-i-tin-tr-c-ti-p-nh-tcpdump" id="id-1-sniffer-mode-b-t-g-i-tin-tr-c-ti-p-nh-tcpdump"></a>

```bash
# Hiển thị header TCP/IP cơ bản (-v) trên card mạng eth0
sudo snort -v -i eth0

# Hiển thị đầy đủ: Link-layer header (-e) + Payload (-d) + Verbose (-v)
sudo snort -dev

# Hiển thị toàn bộ chi tiết gói tin ở dạng HEX (-X) và chỉ bắt đúng 10 gói tin rồi dừng (-n 10)
sudo snort -X -n 10
```

#### 2. Packet Logger Mode (Ghi & Đọc lại file Log) <a href="#id-2-packet-logger-mode-ghi-c-l-i-file-log" id="id-2-packet-logger-mode-ghi-c-l-i-file-log"></a>

Lưu ý quyền sở hữu: Chạy `sudo snort` sẽ tạo file log thuộc quyền `root`. Nếu muốn mở bằng user thường, chạy `sudo chown $USER -R /duong/dan/log`.

```bash
# Ghi log dạng nhị phân (tcpdump format) vào thư mục hiện tại (-l .) — Mặc định lưu ở /var/log/snort
sudo snort -dev -l .

# Ghi log dạng văn bản dễ đọc bằng mắt thường (-K ASCII)
sudo snort -dev -l . -K ASCII

# Đọc lại file log nhị phân (-r) và lọc bằng bộ lọc BPF (chỉ xem gói tin DNS UDP port 53)
sudo snort -v -r snort.log 'udp and port 53'
```

#### 3. IDS / IPS Mode (Phát hiện & Ngăn chặn theo Rule) <a href="#id-3-ids-ips-mode-ph-t-hi-n-ng-n-ch-n-theo-rule" id="id-3-ids-ips-mode-ph-t-hi-n-ng-n-ch-n-theo-rule"></a>

```bash
# Chạy IDS xuất cảnh báo nhanh trực tiếp ra màn hình (-A console) hoặc kèm HEX/Text (-A cmg)
sudo snort -c /etc/snort/snort.conf -q -A console
sudo snort -c /etc/snort/snort.conf -q -A cmg

# Chạy IDS xuất cảnh báo ra file log: ngắn gọn (-A fast), đầy đủ (-A full), hoặc tắt alert (-A none)
sudo snort -c /etc/snort/snort.conf -A fast
sudo snort -c /etc/snort/snort.conf -A full

# Test nhanh chỉ dùng 1 file rule duy nhất (không cần snort.conf)
sudo snort -c /etc/snort/rules/local.rules -A console

# Chạy ngầm (-D) hoặc tắt ghi log gói tin (-N)
sudo snort -c /etc/snort/snort.conf -D

# Chạy chế độ IPS (Inline) chặn gói tin bằng module afpacket (yêu cầu tối thiểu 2 interface eth0:eth1)
sudo snort -c /etc/snort/snort.conf -q -Q --daq afpacket -i eth0:eth1 -A console
```

#### 4. PCAP Investigation Mode (Quét file PCAP bằng Snort Rules) <a href="#id-4-pcap-investigation-mode-qu-t-file-pcap-b-ng-snort-rules-r-t-hay-d-ng-khi-i-u-tra-soc" id="id-4-pcap-investigation-mode-qu-t-file-pcap-b-ng-snort-rules-r-t-hay-d-ng-khi-i-u-tra-soc"></a>

```bash
# Quét 1 file PCAP duy nhất với bộ rule và in cảnh báo ra màn hình
sudo snort -c /etc/snort/snort.conf -q -r icmp-test.pcap -A console

# Quét nhiều file PCAP cùng lúc và hiển thị tên file đang quét (--pcap-show) để biết Alert thuộc file nào
sudo snort -c /etc/snort/snort.conf -q --pcap-list="icmp-test.pcap http2.pcap" -A console --pcap-show

# Quét toàn bộ file PCAP nằm trong một thư mục
sudo snort -c /etc/snort/snort.conf -q --pcap-dir=/home/pcap-folder -A console
```

