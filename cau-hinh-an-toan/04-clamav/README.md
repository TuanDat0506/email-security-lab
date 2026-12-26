# Tích hợp ClamAV (máy nhận)

## Cài đặt
```bash
sudo apt install clamav-daemon clamav-milter
sudo systemctl stop clamav-freshclam
sudo freshclam
sudo systemctl start clamav-freshclam
```

## Cấu hình
Trong `/etc/clamav/clamav-milter.conf`, đặt (thay dòng cũ nếu đã có):
```
MilterSocket  inet:7357@127.0.0.1
ClamdSocket   unix:/var/run/clamav/clamd.ctl
OnInfected    Reject
OnFail        Defer
```
```bash
sudo postconf -e 'smtpd_milters = inet:127.0.0.1:8891, inet:127.0.0.1:8893, inet:127.0.0.1:7357' \
  'milter_default_action = tempfail'
sudo systemctl restart clamav-daemon clamav-milter postfix
```

## Kiểm chứng
Chạy lại [demo tệp đính kèm](../../demos/02-malware-attachment/). Mong đợi log có `milter-reject` và máy gửi nhận `550 5.7.1`.

![Minh chứng](images/hinh-7-1.png)
