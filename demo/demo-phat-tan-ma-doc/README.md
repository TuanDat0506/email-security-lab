# Demo 2: Phát tán tệp đính kèm độc hại qua email

## Mục tiêu
Kiểm tra khả năng phát hiện và chặn tệp đính kèm của Mail Server nhận, trước và sau khi tích hợp ClamAV.

Demo dùng **tệp kiểm thử EICAR**, không phải mã độc thật. Chỉ thực hiện trong lab cô lập, không dùng mã độc thật.

## Chuẩn bị
- Hai Mail Server đã dựng theo [hướng dẫn môi trường](../../setup/README.md).
- Trên máy gửi, tải `eicar.com.txt` từ [trang chính thức của EICAR](https://www.eicar.org/download-anti-malware-testfile/). Kho lưu trữ này không chứa tệp đó.

## Lệnh gửi thử (chạy trên máy gửi)
```bash
swaks --server 127.0.0.1 \
  --from alice@lab.test --to verify@receiver.test \
  --header "Subject: Kiem thu EICAR" \
  --body "Email kiem thu" \
  --attach @eicar.com.txt
```

Theo dõi log trên cả hai máy:
```bash
sudo tail -f /var/log/mail.log
```

## Trước khi cấu hình an toàn
Máy nhận chưa bật quét mã độc. Máy gửi ký DKIM rồi chuyển thư, máy nhận trả `250 Ok`, thư có tệp EICAR xuất hiện trong Thunderbird.

![Gửi thư kèm EICAR](images/01-gui-eicar-truoc.png)
![Log máy gửi](images/02-log-may-gui-truoc.png)
![Log máy nhận](images/03-log-may-nhan-truoc.png)
![Người nhận thấy thư](images/04-nhan-duoc-eicar.png)

## Sau khi cấu hình an toàn
Bật ClamAV theo [hardening/04-clamav](../../hardening/04-clamav/), rồi gửi lại đúng thư trên.

Máy nhận ghi `milter-reject`, máy gửi nhận phản hồi `550 5.7.1 Command rejected`. Người gửi nhận thư báo lỗi, người nhận không thấy thư.

![Thư báo lỗi](images/05-thu-bao-loi-sau.png)
![Log máy gửi sau cấu hình](images/06-log-may-gui-sau.png)
![Log máy nhận sau cấu hình](images/07-log-may-nhan-sau.png)

## Đánh giá rủi ro
| Tiêu chí | Đánh giá |
|---|---|
| Khả năng xảy ra | 4/5 |
| Mức độ ảnh hưởng | 5/5 |
| Điểm rủi ro | 20/25 (rất cao) |

## Giới hạn
Kết quả cho thấy hệ thống nhận diện được mẫu EICAR, không chứng minh chặn được mọi loại mã độc.
