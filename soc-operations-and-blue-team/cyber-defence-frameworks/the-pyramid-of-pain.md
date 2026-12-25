# The Pyramid of Pain

## 1. Concept

**The Pyramid of Pain (Kim tự tháp Nỗi đau)** là một mô hình trong An toàn thông tin (do David Bianco đề xuất) mô tả mối quan hệ giữa **các loại chỉ báo xâm nhập (IoCs — Indicators of Compromise)** mà đội phòng thủ (SOC) dùng để phát hiện/chặn tấn công, và **mức độ "đau đớn" (chi phí, thời gian, công sức)** mà kẻ tấn công phải chịu khi bị phát hiện ở tầng đó.

Càng leo lên đỉnh kim tự tháp, việc phát hiện đòi hỏi trình độ kỹ thuật của SOC càng cao — nhưng đổi lại, kẻ tấn công sẽ càng khó né tránh và dễ phải **bỏ cuộc**.

* **Ví dụ thực tế (Bắt tên trộm chuyên nghiệp):**
  * Nếu bạn chỉ nhận diện tên trộm qua **màu áo hắn mặc hôm nay** (Hash Values), hắn chỉ mất 3 giây để thay cái áo khác.
  * Nếu bạn chặn **biển số xe máy** hắn đi (IP Address / Domain), hắn chỉ cần thuê chiếc xe khác.
  * Nhưng nếu bạn nắm thóp và chặn đứng được **cách thức phá khóa két sắt và thói quen hành nghề đặc trưng** của hắn (TTPs), hắn buộc phải đi học lại nghề từ đầu hoặc bỏ cuộc sang cướp nơi khác!

## 2. Key Mechanism <a href="#id-2-key-mechanism-c-ch-ho-t-ng" id="id-2-key-mechanism-c-ch-ho-t-ng"></a>

Kim tự tháp được chia thành **6 tầng** từ đáy lên đỉnh theo mức độ gây khó dễ tăng dần cho kẻ tấn công:

<table data-header-hidden><thead><tr><th width="131"></th><th width="139.79998779296875"></th><th></th></tr></thead><tbody><tr><td>Tầng (Từ đáy lên đỉnh)</td><td>Mức độ "Đau"</td><td>Bản chất &#x26; Lý do</td></tr><tr><td><strong>1. Hash Values</strong></td><td>⚪ <strong>Trivial</strong> (Tầm thường)</td><td>Mã băm định danh file (<strong>MD5</strong> 128-bit đã lỗi thời/dính hash collision; <strong>SHA-1</strong> 160-bit đã bị NIST cấm dùng cho chữ ký số; <strong>SHA-256</strong> thuộc họ SHA-2 là chuẩn hiện nay). Tra cứu nhanh qua VirusTotal, OPSWAT, nhưng hacker chỉ cần thêm 1 byte rác vào cuối file là Hash đổi hoàn toàn!</td></tr><tr><td><strong>2. IP Addresses</strong></td><td>🟢 <strong>Easy</strong> (Dễ né)</td><td>Chặn IP trên Firewall rất phổ biến, nhưng hacker dễ dàng đổi sang Public IP mới (VPS, Proxy, Tor) chỉ trong vài phút.</td></tr><tr><td><strong>3. Domain Names</strong></td><td>🩵 <strong>Simple</strong> (Đơn giản)</td><td>Hơi phiền hơn IP (phải mua tên miền, cấu hình DNS), nhưng nhiều nhà cung cấp DNS có API mở giúp hacker đổi tên miền rất nhanh.</td></tr><tr><td><strong>4. Network &#x26; Host Artifacts</strong></td><td>🟡 <strong>Annoying</strong> (Khó chịu)</td><td>Dấu vết đặc trưng để lại khi tấn công:<br>• <strong>Host Artifacts:</strong> Khóa Registry, tiến trình lạ, file do mã độc thả ra.<br>• <strong>Network Artifacts:</strong> Chuỗi User-Agent bất thường (RFC 2616), đường dẫn URI đặc trưng của HTTP POST tới C2.<br>Nếu SOC phát hiện tầng này, hacker phải quay lại sửa cấu hình tool.</td></tr><tr><td><strong>5. Tools</strong></td><td>🟠 <strong>Challenging</strong> (Thách thức)</td><td>Các công cụ hacker dùng (Maldocs chứa macro, Backdoor C2, custom .exe/.dll, tool bẻ khóa mật khẩu). Nếu bị chặn ở tầng này, hacker phải tốn tiền mua/tự viết tool mới hoặc học lại cách dùng tool khác.</td></tr><tr><td><strong>6. TTPs</strong> (Tactics, Techniques &#x26; Procedures)</td><td>🔴 <strong>Tough</strong> (Cực kỳ đau — ĐỈNH)</td><td>Toàn bộ hành vi và phương pháp tấn công (ánh xạ theo <strong>MITRE ATT&#x26;CK Matrix</strong> — VD: Pass-the-Hash). Nếu SOC phát hiện nhanh ở tầng TTPs, hacker chỉ còn 2 lựa chọn: <strong>nghiên cứu thiết kế lại toàn bộ quy trình tấn công</strong> hoặc <strong>bỏ cuộc tìm nạn nhân khác</strong>!</td></tr></tbody></table>

<figure><img src="../../.gitbook/assets/image (2).png" alt=""><figcaption></figcaption></figure>

## 3. Security Perspective

#### 🔴 Attacker View (Red Team) <a href="#attacker-view-red-team" id="attacker-view-red-team"></a>

Kẻ tấn công hiểu rõ điểm yếu của các đội SOC chỉ biết chặn IoC ở đáy kim tự tháp:

* **Hash Busting (Đổi Hash trong 1 giây):** Trước khi gửi mã độc cho từng nạn nhân, hacker chỉ cần nối thêm một chuỗi ký tự vô nghĩa vào cuối file (hoặc dùng Packer/Crypter) để tạo ra mã MD5/SHA-256 hoàn toàn mới, vô hiệu hóa mọi danh sách chặn Hash tĩnh.
* **Xoay vòng hạ tầng (Infrastructure Rotation):** Dùng các dịch vụ Cloud VPS giá rẻ, Proxy dân cư hoặc thuật toán sinh tên miền tự động (**DGA**) để né danh sách chặn IP/Domain.
* **Ngụy trang Network Artifacts:** Tùy biến profile của C2 (như Cobalt Strike Malleable C2) để giả mạo User-Agent giống hệt trình duyệt Chrome bình thường nhằm trốn tránh tầng Artifacts.

#### 🔵 Defender View (Blue Team / SOC) <a href="#defender-view-blue-team-soc" id="defender-view-blue-team-soc"></a>

Thay vì chỉ miệt mài chặn từng mã Hash hay từng IP lẻ tẻ (chạy theo đuôi hacker), một đội SOC trưởng thành luôn hướng tới việc viết Detection Rules ở **tầng Artifacts (Vàng) và tầng TTPs (Đỏ)** — phát hiện bản chất hành vi bất kể hacker có đổi file Hash hay đổi IP bao nhiêu lần!

**Dấu hiệu nhận biết & Giả lập Log ở tầng cao (Network Artifact & TTPs):**

```
# 1. Tầng Network Artifact (Proxy/Web Log): Phát hiện chuỗi User-Agent bất thường kèm HTTP POST tới đường dẫn C2
2025-03-29T10:12:04Z proxy-01 src_ip=10.30.1.25 dst_domain="cdn-update-check.xyz" method=POST uri="/api/v1/beacon.php" status=200 user_agent="Mozilla/4.0 (compatible; MSIE 6.0; Windows NT 5.1; CustomBot)"

# 2. Tầng TTPs (Windows Security Event ID 4624): Phát hiện kỹ thuật Pass-the-Hash (Logon Type 3 dùng NTLM, không dùng Kerberos)
2025-03-29T10:15:30Z EventCode=4624 Host=DC-01 LogonType=3 AuthenticationPackageName=NTLM LogonProcessName=NtLmSsp TargetUserName=Administrator SourceNetworkAddress=10.30.1.25
```

Dù kẻ tấn công có đổi IP sang server mới hay đổi mã Hash của tool Mimikatz, hành vi dùng **NTLM (LogonType=3)** đăng nhập quyền Administrator bất thường (TTP: **Pass-the-Hash**) hoặc dùng User-Agent lỗi thời (MSIE 6.0) trên mạng Windows 11 vẫn lập tức bị SIEM/EDR tóm gọn!

## 4. Useful Commands / Cheatsheet <a href="#id-4-useful-commands-cheatsheet-l-nh-th-c-chi-n" id="id-4-useful-commands-cheatsheet-l-nh-th-c-chi-n"></a>

#### 1. Thực hành kiểm tra & thấy sự "mong manh" của Hash Values (Windows PowerShell) <a href="#id-1-th-c-h-nh-ki-m-tra-th-y-s-mong-manh-c-a-hash-values-windows-powershell" id="id-1-th-c-h-nh-ki-m-tra-th-y-s-mong-manh-c-a-hash-values-windows-powershell"></a>

```powershell
# Kiểm tra mã băm MD5 và SHA256 ban đầu của file
Get-FileHash .\OpenVPN_2.5.1_I601_amd64.msi -Algorithm MD5
Get-FileHash .\OpenVPN_2.5.1_I601_amd64.msi -Algorithm SHA256

# Attacker chỉ cần nối thêm 1 chuỗi ký tự vào cuối file -> Mã Hash lập tức đổi hoàn toàn!
echo "AppendTheHash" >> .\OpenVPN_2.5.1_I601_amd64.msi
Get-FileHash .\OpenVPN_2.5.1_I601_amd64.msi -Algorithm MD5
```

#### 2. Kiểm tra Hash trên Linux CLI <a href="#id-2-ki-m-tra-hash-tr-n-linux-cli" id="id-2-ki-m-tra-hash-tr-n-linux-cli"></a>

```bash
# Lấy mã băm MD5 và SHA-256 của một file nghi vấn để tra cứu trên VirusTotal
md5sum suspicious_file.bin
sha256sum suspicious_file.bin
```

#### 3. Truy vấn Splunk (SPL) săn tìm ở tầng cao (Network Artifact & TTPs) <a href="#id-3-truy-v-n-splunk-spl-s-n-t-m-t-ng-cao-network-artifact-ttps" id="id-3-truy-v-n-splunk-spl-s-n-t-m-t-ng-cao-network-artifact-ttps"></a>

```splunk
# Tầng Network Artifact: Tìm các chuỗi User-Agent hiếm gặp (ít xuất hiện nhất) trong mạng doanh nghiệp
index=proxy_logs
| stats count by user_agent, src_ip, dst_domain
| sort + count
| head 20

# Tầng TTPs (MITRE T1550.002 - Pass-the-Hash): Phát hiện đăng nhập NTLM (LogonType 3) đáng ngờ
index=wineventlog EventCode=4624 LogonType=3 AuthenticationPackageName="NTLM" NOT TargetUserName="*$"
| table _time, host, TargetUserName, SourceNetworkAddress, LogonProcessName
```
