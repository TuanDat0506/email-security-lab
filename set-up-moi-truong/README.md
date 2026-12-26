# Dựng môi trường thực nghiệm

Tài liệu này hướng dẫn dựng hai Mail Server và Email Client, **chưa gồm** các cấu hình bảo vệ (xem `../hardening/`). Chỉ thực hiện trong mạng lab cô lập.

## 1. Mô hình

| Máy | Hostname | IP | Tên miền thư | Tài khoản |
|---|---|---|---|---|
| Mail Server gửi | mail.lab.test | 192.168.18.128 | lab.test | alice |
| Mail Server nhận | mx.receiver.test | 192.168.18.129 | receiver.test | verify |

Luồng thư: Client gửi → Mail Server gửi → Mail Server nhận → Client nhận

Yêu cầu: hai máy ảo Ubuntu 26.04 cùng mạng, IP tĩnh, có Internet khi cài đặt; máy Client có Thunderbird. Nếu IP của bạn khác, hãy thay ở mọi bước.

## 2. Cài gói (cả hai máy)

```bash
sudo apt update
sudo apt install postfix dovecot-core dovecot-imapd dnsutils swaks
```

Khi Postfix hỏi kiểu cấu hình, chọn **Internet Site**.

Đặt hostname:

```bash
sudo hostnamectl set-hostname mail.lab.test      # máy gửi
sudo hostnamectl set-hostname mx.receiver.test   # máy nhận
```

Tạo tài khoản:

```bash
sudo adduser alice    # máy gửi
sudo adduser verify   # máy nhận
```

## 3. DNS nội bộ (cài trên máy gửi)

```bash
sudo apt install dnsmasq
```

Tạo `/etc/dnsmasq.d/lab.conf`:

```
listen-address=127.0.0.1,192.168.18.128
bind-interfaces
address=/mail.lab.test/192.168.18.128
address=/mx.receiver.test/192.168.18.129
mx-host=lab.test,mail.lab.test,10
mx-host=receiver.test,mx.receiver.test,10
```

```bash
sudo systemctl restart dnsmasq
```

Trên cả hai máy ảo và máy Client, đặt DNS server là `192.168.18.128`.

## 4. Postfix

Máy gửi:

```bash
sudo postconf -e 'myhostname = mail.lab.test' 'mydomain = lab.test'
```

Máy nhận:

```bash
sudo postconf -e 'myhostname = mx.receiver.test' 'mydomain = receiver.test'
```

Cả hai máy:

```bash
sudo postconf -e 'myorigin = $mydomain' \
  'mydestination = $myhostname, $mydomain, localhost' \
  'inet_interfaces = all' \
  'inet_protocols = ipv4' \
  'mynetworks = 127.0.0.0/8' \
  'home_mailbox = Maildir/' \
  'smtpd_sasl_type = dovecot' \
  'smtpd_sasl_path = private/auth'

# Cổng 587 cho Client gửi thư (bắt buộc TLS và xác thực)
sudo postconf -M 'submission/inet=submission inet n - y - - smtpd'
sudo postconf -P 'submission/inet/smtpd_sasl_auth_enable=yes' \
  'submission/inet/smtpd_tls_security_level=encrypt' \
  'submission/inet/smtpd_relay_restrictions=permit_sasl_authenticated,reject'
```

## 5. Dovecot (cả hai máy)

Cú pháp dưới đây dành cho Dovecot 2.4. Tạo `/etc/dovecot/conf.d/99-lab.conf`:

```
mail_driver = maildir
mail_path = ~/Maildir
mail_inbox_path =

service auth {
  unix_listener /var/spool/postfix/private/auth {
    mode = 0660
    user = postfix
    group = postfix
  }
}
```

```bash
sudo systemctl restart dovecot postfix
```

## 6. Thunderbird

| Mục | Client gửi | Client nhận |
|---|---|---|
| Địa chỉ | alice@lab.test | verify@receiver.test |
| IMAP | mail.lab.test, cổng 993, SSL/TLS | mx.receiver.test, cổng 993, SSL/TLS |
| SMTP | mail.lab.test, cổng 587, STARTTLS | mx.receiver.test, cổng 587, STARTTLS |
| Tên đăng nhập | alice | verify |

Lab dùng chứng chỉ tự ký nên Thunderbird sẽ cảnh báo; chỉ chấp nhận ngoại lệ trong môi trường lab.

## 7. Kiểm tra

```bash
dig @192.168.18.128 MX receiver.test +short
sudo postfix check
sudo ss -lntp | grep -E ':(25|587|993)\b'
```

Gửi thư thử từ máy gửi:

```bash
swaks --server 127.0.0.1 --from alice@lab.test --to verify@receiver.test
sudo tail -n 30 /var/log/mail.log
```

Đạt yêu cầu khi log báo `status=sent` và thư xuất hiện trong hộp thư của `verify`.
