# Trạm 5 · Operating Dashboard

Cách làm: [docs/07](../docs/07-tram-5-cong-va-dashboard.md). Tô màu theo đúng ngưỡng đã commit ở `3-thresholds.md` (commit 85d75ef), bằng số tháng đầu ở Khối 2. Khối 2 không có hóa đơn AI, churn hay CAC thực nên các chỉ số đó để XÁM.

- Sản phẩm: Keeply (app AI ghi biên bản họp cho cá nhân)
- Loại: B2C
- Cập nhật: 14/12/2026
- ĐÈN BẬT TRƯỚC: L1 · Giữ chân tuần 4 theo đợt · hiện 20% ở đợt 3 (56% mốc 35,5%) · ĐỎ

## Chỉ số

| Tầng | id | Chỉ số | Hiện | Xanh / Vàng / Đỏ | Nguồn | Báo trước cho | Màu |
|---|---|---|---|---|---|---|---|
| BÁO SỚM | L1 | Giữ chân tuần 4 theo đợt | Đợt 3: W4 = 20%. Mốc = (37 + 34) ÷ 2 = 35,5%. 20 ÷ 35,5 ≈ 56% mốc (W2: 33 ÷ 44,5 ≈ 74%). Đợt 1 và 2 chưa có đủ 2 đợt trước nên chưa tô | ≥90% mốc / 80% đến <90% / <80% | TỰ ĐO | G1 · trễ 4–8 tuần | ĐỎ |
| BÁO SỚM | L2 | Kích hoạt ngày đầu | 4.080 ÷ 12.000 = 34%, chưa có mốc để so | chưa có mốc | TỰ ĐO | L1 · trễ 4 tuần | XÁM |
| VẬN HÀNH | O1 | Chi phí AI bình quân mỗi người trả tiền | Khối 2 không có hóa đơn AI thật | ≤28.000đ / 28.001–29.000đ / >29.000đ | TỰ TÍNH | G2 · trễ 0–1 tháng | XÁM |
| VẬN HÀNH | O2 | Chi phí AI của 10% người trả tiền dùng nặng nhất | Chưa gắn mã người dùng vào lệnh gọi mô hình | ≤85.000đ / 85.001–95.000đ / >95.000đ | TỰ TÍNH | O1 · trễ 1–2 tuần | XÁM |
| VẬN HÀNH | O3 | Gánh nặng gói miễn phí | 9.000 × 2.500 = 22.500.000đ; 610 × (99.000 − 28.000) = 43.310.000đ; 22.500.000 ÷ 43.310.000 ≈ 52% (dùng 28.000đ của Khối 1 cho người trả tiền) | ≤10% / 10–25% / >25% | TỰ TÍNH | G2 · trễ 1 tháng | ĐỎ |
| KẾT QUẢ | G1 | Churn người trả tiền hằng tháng | Tháng đầu chưa có ai tới kỳ gia hạn thứ hai | ≤5,0% / 5,0–5,63% / >5,63% | TỰ TÍNH | | XÁM |
| KẾT QUẢ | G2 | Hoàn vốn CAC (tháng) | Cần O1 thực; Khối 1 cho 5,92 tháng nhưng đó là số của đề, chưa phải số đo | ≤6,0 / 6,0–6,67 / >6,67 tháng | TỰ TÍNH | | XÁM |

## 5 luật (⏹ = luật ngừng)

1. ⏹ NẾU L1 của một đợt <80% mốc ở cả W2 và W4 TRONG cùng một đợt VÀ đợt ≥1.000 người THÌ dừng chiến dịch quảng cáo tạo ra đợt đó, đóng băng ngân sách mua người dùng mới và nhắn 20 người bỏ ghi KHÔNG THÌ tăng ngân sách quảng cáo để bù hoặc gộp đợt xấu vào trung bình.
2. NẾU O2 >95.000đ TRONG 2 tuần liên tiếp VÀ nhóm 10% ≥50 người THÌ áp hạn mức mềm phút ghi mỗi tháng của gói 99.000đ ở mức phân vị 90, báo trước 7 ngày và mở gói dùng nhiều trong 2 tuần KHÔNG THÌ tăng giá chung hay hạ chất lượng nhận giọng nói của mọi người.
3. ⏹ NẾU O3 >25% TRONG 2 tuần liên tiếp VÀ ≥1.000 người miễn phí hoạt động THÌ dừng 3 cuộc họp miễn phí, giảm còn 2 cuộc họp/tháng cho người mới KHÔNG THÌ xoá hẳn gói miễn phí hay chạy thêm quảng cáo kéo người đăng ký.
4. NẾU L2 <80% mốc 4 tuần TRONG 2 tuần liên tiếp VÀ ≥1.000 đăng ký mỗi tuần THÌ rút gọn onboarding, ghi thử 3 phút ở màn hình đầu KHÔNG THÌ mua thêm lượt cài hoặc giảm giá thay cho sửa trải nghiệm đầu.
5. ⏹ NẾU G2 >6,67 tháng TRONG 2 tháng liên tiếp VÀ ≥100 người trả tiền mới từ quảng cáo mỗi tháng THÌ dừng kênh quảng cáo có CAC cao nhất, chuyển tối đa 50% sang kênh CAC thấp nhất nếu G2 ≤6,0 tháng và giữ lại 50% KHÔNG THÌ giảm giá gói 99.000đ hay nới ngưỡng 6,67.

- GUARDRAIL: Khi đẩy L2 hoặc chuyển đổi dùng thử → trả tiền, O1 không vượt 29.000đ và O3 không vượt 25%, vượt thì không tính là thắng; khi cắt hạn mức gói miễn phí, L2 không tụt dưới 80% mốc.
- LUẬT CHẠY ĐẦU TIÊN: Luật 1. L1 của đợt 3 ĐỎ ở cả hai lần đo: W2 = 33% (74% mốc 44,5%) và W4 = 20% (56% mốc 35,5%), đều <80%. Khối 2 không ghi cỡ từng đợt; 12.000 đăng ký trong tháng chia 3 đợt thì trung bình 4.000, vượt xa mức 1.000 (cần xác minh số thật). Luật 3 chưa chạy dù O3 ≈ 52% vì chỉ có một số cuối tháng, chưa đủ 2 tuần liên tiếp.

## Cổng 90 ngày

Ngày 30 = 14/01/2027, ngày 60 = 13/02/2027, ngày 90 = 15/03/2027 (tính từ 15/12/2026).

| Cổng | Chỉ số | Ngưỡng | Bằng chứng | Nếu trượt |
|---|---|---|---|---|
| Ngày 30 | L2 · Kích hoạt ngày đầu (cổng học: có mốc đáng tin chưa) | Có đủ 4 tuần liên tiếp, mỗi tuần ≥1.000 đăng ký, để lấy mốc L2 | Bảng `l2_theo_tuan.csv` 4 dòng trong repo, xuất từ bảng sự kiện app | FIX (một lần): gắn lại sự kiện "biên bản hoàn tất" và chạy thêm 2 tuần đo |
| Ngày 60 | L1 · Giữ chân tuần 4 theo đợt | Ít nhất 2 đợt liên tiếp đã qua W4, đều ≥80% mốc | Bảng đường giữ chân theo đợt W0 đến W4 (`cohort_w0_w4.csv`) | PIVOT kênh: dừng kênh quảng cáo của đợt thấp, chuyển sang kênh giới thiệu và cộng đồng |
| Ngày 90 | G2 · Hoàn vốn CAC | ≤6,67 tháng, tính từ CAC thực và hóa đơn AI thật của tháng 3 | Bảng CAC theo kênh và hóa đơn nhà cung cấp mô hình tháng 3 (`g2_thang3.csv`) | KILL kênh quảng cáo trả tiền hiện tại; giữ lại gói miễn phí và kênh tự nhiên |

- KILL CRITERIA: Nếu đến 15/03/2027 hoàn vốn CAC vẫn >6,67 tháng sau khi đã dùng FIX hoặc PIVOT một lần, thì dừng toàn bộ chi quảng cáo trả tiền cho Keeply.

## Chưa đo được

| Chỉ số | Cần gì để đo | Khi nào có số |
|---|---|---|
| L2 · Kích hoạt ngày đầu (mốc) | 4 tuần dữ liệu liên tiếp để có mốc trung bình | 12/01/2027 |
| O1 · Chi phí AI bình quân mỗi người trả tiền | Hóa đơn AI của tháng chia theo người trả tiền | 15/01/2027 |
| O2 · Chi phí AI của 10% dùng nặng nhất | Gắn mã người dùng vào mọi lệnh gọi mô hình rồi cộng chi phí theo tài khoản | 12/01/2027 (2 tuần để gắn mã người dùng, 2 tuần thu số) |
| G1 · Churn người trả tiền | Một chu kỳ gia hạn đầy đủ và báo cáo hủy từ cổng thanh toán | 15/01/2027 |
| G2 · Hoàn vốn CAC | O1 thực của tháng và CAC thực theo kênh | 15/01/2027 |
