# Kích hoạt STARTTLS

## Cấu hình
Trên máy gửi (máy nhận làm tương tự, đổi thành `mx.receiver.test`):
```bash
H=mail.lab.test
sudo openssl req -x509 -newkey rsa:2048 -nodes -days 365 \
  -keyout /etc/ssl/private/$H.key -out /etc/ssl/certs/$H.crt \
  -subj "/CN=$H" -addext "subjectAltName=DNS:$H"
sudo postconf -e "smtpd_tls_cert_file=/etc/ssl/certs/$H.crt" \
  "smtpd_tls_key_file=/etc/ssl/private/$H.key" \
  'smtpd_tls_security_level=may' 'smtp_tls_security_level=may'
sudo systemctl restart postfix
```
Không đưa file `.key` lên kho lưu trữ.

## Kiểm chứng
Sao chép file `.crt` sang máy kiểm tra rồi chạy:
```bash
openssl s_client -starttls smtp -connect mail.lab.test:25 \
  -verify_hostname mail.lab.test -CAfile mail.lab.test.crt
```
Kết quả mong đợi: `Verify return code: 0 (ok)`.

Mức `may` chỉ mã hóa khi bên kia hỗ trợ, không bắt buộc TLS.

![Minh chứng](images/hinh-5-1.png)
