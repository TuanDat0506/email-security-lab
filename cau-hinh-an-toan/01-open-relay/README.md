# Đóng Open Relay

## Cấu hình (cả hai máy)
```bash
sudo postconf -e 'mynetworks = 127.0.0.0/8' \
  'smtpd_relay_restrictions = permit_mynetworks, permit_sasl_authenticated, reject_unauth_destination'
sudo systemctl restart postfix
```

## Kiểm chứng
Chạy từ một máy **không thuộc** `mynetworks`, không gửi nội dung thư:
```bash
swaks --server mail.lab.test --from test@lab.test --to test@example.com --quit-after RCPT
```
Kết quả mong đợi: `Relay access denied`.

![Minh chứng](images/hinh-4-1.png)
