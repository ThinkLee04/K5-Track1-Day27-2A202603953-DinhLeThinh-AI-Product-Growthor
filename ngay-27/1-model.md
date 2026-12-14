# Trạm 1 · Chốt mô hình và lấy bộ chỉ số

Bài đã chọn: A · Keeply. Trả lời theo thực tế hôm nay.

## Ba câu hỏi

- Ai trả tiền: Chính người cài app. Một cá nhân tự bấm thanh toán gói 99.000đ/tháng bằng thẻ của mình (qua cổng thanh toán của app store hoặc web). Không có công ty ký séc thay họ.
- Ai dùng: Cũng chính người đó. Họ mở app mỗi khi có cuộc họp cần ghi biên bản, nên người trả tiền và người dùng là một người.
- Chạm người dùng cuối: Không có trung gian. Keeply tự có app, tự có tài khoản, tự có dữ liệu sự kiện của từng người và tự gửi thông báo cho họ. App store chỉ là cổng thanh toán và phân phối, không đứng giữa Keeply và người dùng.

## Câu chốt loại

- Loại: B2C
- Câu chốt: Chúng tôi là B2C vì tiền đến từ từng cá nhân tự cài và tự trả 99.000đ/tháng, người dùng hằng ngày cũng chính là người trả tiền, và chúng tôi chạm được họ trực tiếp qua app, tài khoản và thông báo của chính mình.

## Bộ chỉ số của mô hình: đo được hay chưa

Ghi chú: bộ chỉ số B2C dưới đây được tổng hợp từ đề bài và bộ chỉ số vận hành chuẩn cho app thuê bao B2C (do không có file deck Day 27 trên máy).

| Chỉ số | Trạng thái | Số nằm ở đâu / cần gì để đo |
|---|---|---|
| Kích hoạt ngày đầu (ghi xong 1 biên bản trong 24 giờ) | Đo được hôm nay | Bảng sự kiện của app: sự kiện "biên bản hoàn tất" so với ngày đăng ký; Khối 2 |
| Đường giữ chân theo tuần của từng đợt (W0 đến W7) | Đo được hôm nay | Bảng sự kiện của app, nhóm theo tuần đăng ký; Khối 2 |
| Dùng thử → trả tiền | Đo được hôm nay | Cổng thanh toán ghép với bảng tài khoản; Khối 2 |
| Doanh thu thuê bao hằng tháng (MRR) | Đo được hôm nay | Báo cáo của cổng thanh toán |
| CAC mỗi người trả tiền | Đo được hôm nay | Chi tiêu quảng cáo ÷ người trả tiền mới từ quảng cáo; Khối 1: 420.000đ |
| Chi phí AI trung bình mỗi người trả tiền | Đo được hôm nay | Hóa đơn nhà cung cấp mô hình; Khối 1: 28.000đ/tháng |
| Chi phí AI mỗi người dùng miễn phí | Đo được hôm nay | Hóa đơn nhà cung cấp mô hình; Khối 1: 2.500đ/tháng |
| Chi phí AI của 10% người trả tiền dùng nặng nhất | Chưa đo được, làm được trong 2 tuần | Cần gắn mã người dùng vào mọi lệnh gọi mô hình để cộng chi phí theo từng tài khoản; hôm nay chỉ có con số Khối 1 (85.000đ) |
| Churn người trả tiền hằng tháng | Chưa đo được, làm được trong 2 tuần | Cần xuất báo cáo hủy/không gia hạn từ cổng thanh toán và chờ hết một chu kỳ gia hạn đầy đủ |
| Hoàn vốn CAC (tháng) | Chưa đo được, làm được trong 2 tuần | Cần chi phí AI thực tế theo tháng (hóa đơn đầy đủ) để trừ khỏi giá |
| Tỷ lệ người dùng nặng (power user) | Chưa đo được, làm được trong 2 tuần | Cần định nghĩa "nặng" (số phút ghi mỗi tháng) và tính từ log phút ghi theo tài khoản |
| LTV / CAC | Chưa biết cách đo | LTV cần tuổi thọ của người trả tiền; app chưa sống đủ lâu nên chưa có đường churn dài hạn, mọi con số hôm nay đều là phỏng đoán |
| Số đăng ký mới hằng tuần | Đo được hôm nay | Bảng tài khoản của app, đếm theo tuần lịch; Khối 2 |
| Biên lợi nhuận gộp (Gross Margin) | Chưa đo được, làm được trong 2 tuần | Cần hóa đơn AI thực tế đầy đủ theo tháng của cả người trả tiền và miễn phí để trừ khỏi doanh thu thuê bao |
| Tỷ lệ dùng lặp lại hằng tuần / tháng (WAU/MAU) | Đo được hôm nay | Bảng sự kiện của app: người có ít nhất 1 biên bản hoàn tất trong tuần chia cho trong 30 ngày |
