# SPF, DKIM, DMARC

## 1. Ký DKIM (máy gửi)
```bash
sudo apt install opendkim opendkim-tools
sudo mkdir -p /etc/opendkim/keys/lab.test
sudo opendkim-genkey -b 2048 -d lab.test -s mail -D /etc/opendkim/keys/lab.test
sudo chown -R opendkim:opendkim /etc/opendkim
```
Trong `/etc/opendkim.conf`:
```
Domain    lab.test
Selector  mail
KeyFile   /etc/opendkim/keys/lab.test/mail.private
Mode      sv
Socket    inet:8891@localhost
```
```bash
sudo postconf -e 'smtpd_milters = inet:127.0.0.1:8891' 'non_smtpd_milters = inet:127.0.0.1:8891'
sudo systemctl restart opendkim postfix
```

## 2. Bản ghi DNS (`/etc/dnsmasq.d/lab.conf` trên máy gửi)
```
txt-record=lab.test,"v=spf1 ip4:192.168.18.128 -all"
txt-record=_dmarc.lab.test,"v=DMARC1; p=reject; adkim=r; aspf=r"
txt-record=mail._domainkey.lab.test,"v=DKIM1; k=rsa; p=PHAN_1","PHAN_2"
```
Lấy khóa công khai trong `mail.txt`, chia thành các đoạn dưới 255 ký tự. Sau đó chạy `sudo systemctl restart dnsmasq`.

## 3. Kiểm tra DKIM, SPF, DMARC (máy nhận)
```bash
sudo apt install opendkim opendmarc
```
Trong `/etc/opendkim.conf`:
```
Mode    v
Socket  inet:8891@localhost
```
Trong `/etc/opendmarc.conf`:
```
AuthservID       mx.receiver.test
Socket           inet:8893@localhost
RejectFailures   true
SPFSelfValidate  true
```
```bash
sudo postconf -e 'smtpd_milters = inet:127.0.0.1:8891, inet:127.0.0.1:8893'
sudo systemctl restart opendkim opendmarc postfix
```

## Kiểm chứng
```bash
dig @192.168.18.128 TXT _dmarc.lab.test +short
sudo opendkim-testkey -d lab.test -s mail -vvv   # chạy trên máy gửi
```
Gửi thư từ alice đến verify, mở mã nguồn thư: mong đợi `spf=pass`, `dkim=pass`, `dmarc=pass`.

DMARC chỉ bảo vệ tên miền **có công bố bản ghi**, và không chặn được tên hiển thị giả hay tên miền gần giống.

![Minh chứng](images/hinh-6-1.png)

![Minh chứng](images/hinh-8-1.png)
