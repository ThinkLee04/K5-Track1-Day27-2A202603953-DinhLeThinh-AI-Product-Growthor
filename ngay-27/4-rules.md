# Trạm 4 · Luật xử lý

Cách làm: [docs/06](../docs/06-tram-4-luat.md). Khuôn: NẾU chỉ số vượt mức · TRONG bao lâu · VÀ mẫu đủ lớn · THÌ hành động · KHÔNG THÌ điều bị cấm. Ngưỡng lấy từ `3-thresholds.md`. Phản xạ sai của sản phẩm B2C khi đèn đỏ là đổ thêm quảng cáo, nên vế KHÔNG THÌ của các luật dưới đây chặn nó ở nhiều chỗ.

## Luật 1 · L1 ⏹
- NẾU: L1 của một đợt thấp hơn 80% mốc ở cả hai lần đo W2 và W4 (mốc = W2 và W4 trung bình của 2 đợt liền trước)
- TRONG: cùng một đợt, hai lần đo liên tiếp W2 và W4; một lần thấp không đủ
- VÀ: đợt có ít nhất 1.000 người đăng ký
- THÌ: Dừng chiến dịch quảng cáo đã tạo ra đợt đó, đóng băng ngân sách mua người dùng mới cho đến khi một đợt sau đạt W4 ≥ 80% mốc, và nhắn 20 người của đợt đó đã bỏ ghi sau W1 để hỏi lý do trong tuần đầu
- KHÔNG THÌ: Không tăng ngân sách quảng cáo để bù số người đăng ký, và không gộp đợt xấu vào trung bình chung để che nó

## Luật 2 · O2
- NẾU: O2 (chi phí AI của 10% người trả tiền dùng nặng nhất) lớn hơn 95.000đ/người/tháng
- TRONG: 2 tuần liên tiếp, tính trên hóa đơn AI từng tuần
- VÀ: nhóm 10% đó có ít nhất 50 người (tức ít nhất 500 người trả tiền)
- THÌ: Áp hạn mức mềm số phút ghi mỗi tháng của gói 99.000đ ở mức người đứng ở phân vị 90 hiện tại, gửi thông báo trước 7 ngày cho nhóm vượt mức, và mở gói "dùng nhiều" giá cao hơn trong 2 tuần cho phần vượt hạn mức
- KHÔNG THÌ: Không tăng giá chung của gói 99.000đ cho mọi người, và không hạ chất lượng nhận giọng nói của toàn bộ người dùng để cắt chi phí

## Luật 3 · O3 ⏹
- NẾU: O3 (chi phí AI gói miễn phí ÷ lãi gộp người trả tiền) lớn hơn 25%
- TRONG: 2 tuần liên tiếp
- VÀ: có ít nhất 1.000 người miễn phí hoạt động trong 30 ngày
- THÌ: Dừng cho người đăng ký mới dùng 3 cuộc họp/tháng ở gói miễn phí, và giảm xuống 2 cuộc họp/tháng từ thứ Hai kế tiếp
- KHÔNG THÌ: Không xoá hẳn gói miễn phí (kích hoạt ngày đầu phụ thuộc vào bản dùng thử), và không chạy thêm quảng cáo kéo người đăng ký để mong số người trả tiền tăng theo

## Luật 4 · L2
- NẾU: L2 (kích hoạt ngày đầu) thấp hơn 80% mốc (mốc = trung bình 4 tuần liền trước)
- TRONG: 2 tuần liên tiếp
- VÀ: mỗi tuần có ít nhất 1.000 đăng ký mới
- THÌ: Rút gọn onboarding để người mới ghi được một biên bản thử 3 phút ngay màn hình đầu tiên, gỡ các bước nhập thông tin trước khi ghi, và đo lại L2 sau 2 tuần
- KHÔNG THÌ: Không mua thêm lượt cài để bù số người kích hoạt, và không dùng khuyến mãi giảm giá thay cho sửa trải nghiệm đầu

## Luật 5 · G2 ⏹
- NẾU: G2 (hoàn vốn CAC) lớn hơn 6,67 tháng
- TRONG: 2 tháng liên tiếp
- VÀ: mỗi tháng có ít nhất 100 người trả tiền mới đến từ quảng cáo
- THÌ: Dừng kênh quảng cáo có CAC cao nhất (cắt 100% ngân sách kênh đó), chuyển tối đa 50% phần ngân sách đó sang kênh có CAC thấp nhất nếu kênh đó đang có G2 ≤ 6,0 tháng, và giữ lại 50% để tránh đẩy CAC biên tăng
- KHÔNG THÌ: Không giảm giá gói 99.000đ để kéo chuyển đổi (giá thấp làm lãi gộp mỗi tháng nhỏ đi nên hoàn vốn còn dài hơn), và không nới ngưỡng 6,67 tháng

## Guardrail

- Khi đẩy L2 hoặc tỷ lệ dùng thử → trả tiền lên (onboarding, khuyến mãi, thay đổi gói), O1 không được vượt 29.000đ/người/tháng và O3 không được vượt 25%. Vượt thì thay đổi đó không tính là thắng và phải gỡ về bản trước.
- Khi cắt hạn mức gói miễn phí (Luật 3), L2 không được tụt dưới 80% mốc; tụt thì trả hạn mức về 3 cuộc họp.
