# Demo 1: Giả mạo địa chỉ người gửi

## Mục tiêu
Cho thấy địa chỉ trong trường `From:` có thể khác địa chỉ ở lớp SMTP (`MAIL FROM`). Chỉ thực hiện trong lab cô lập.

| Vai trò | Địa chỉ |
|---|---|
| Người gửi thật (`MAIL FROM`) | alice@lab.test |
| Danh tính giả (`From:`) | "CEO Company" <ceo@receiver.test> |
| Người nhận | verify@receiver.test |

## Lệnh gửi thử (chạy trên máy gửi)
```bash
swaks --server 127.0.0.1 \
  --from alice@lab.test --to verify@receiver.test \
  --h-From '"CEO Company" <ceo@receiver.test>' \
  --header "Subject: Kiem thu gia mao" \
  --body "Day la email kiem thu trong lab"
```
Theo dõi log: `sudo tail -F /var/log/mail.log`

## Trước khi cấu hình an toàn
Thư được chuyển đến người nhận và hiển thị người gửi là CEO Company.

![Thực hiện gửi thư giả mạo](images/hinh-9-1.png)

![Thực hiện gửi thư giả mạo](images/hinh-9-2.png)

![Thư giả mạo](images/hinh-10-1.png)

![Thư thật](images/hinh-11-1.png)

### So sánh header
| Trường | Thư giả mạo | Thư thật |
|---|---|---|
| Return-Path | alice@lab.test | alice@lab.test |
| From | ceo@receiver.test | alice@lab.test |
| SPF | pass | pass |
| DKIM | none | pass (d=lab.test) |
| DMARC | fail | pass |

SPF vẫn `pass` vì chỉ xét tên miền của envelope (`lab.test`). DMARC `fail` vì tên miền đó không khớp với tên miền trong `From:`.

![Log Mail Server](images/hinh-12-1.png)

## Sau khi cấu hình an toàn
Làm theo [SPF, DKIM, DMARC](../../cau-hinh-an-toan/03-spf-dkim-dmarc/). Để chặn thư mạo danh `receiver.test`, tên miền này cũng phải công bố DMARC (thêm vào `/etc/dnsmasq.d/lab.conf`):
```
txt-record=_dmarc.receiver.test,"v=DMARC1; p=reject"
```
Khởi động lại `dnsmasq` rồi gửi lại thư trên. Máy nhận từ chối thư, alice nhận thư báo lỗi.

![Gửi thư giả mạo thất bại](images/hinh-13-1.png)

![Thư báo lỗi gửi về alice](images/hinh-14-1.png)

![Log sau khi cấu hình](images/hinh-15-1.png)

## Đánh giá rủi ro
| Tiêu chí | Đánh giá |
|---|---|
| Khả năng xảy ra | 4/5 |
| Mức độ ảnh hưởng | 4/5 |
| Điểm rủi ro | 16/25 (cao) |

## Giới hạn
Nếu `From:` dùng cùng tên miền `lab.test` (ví dụ ceo@lab.test) và thư gửi từ chính máy chủ hợp lệ, DMARC vẫn có thể `pass`. DMARC không xác minh từng người dùng.
