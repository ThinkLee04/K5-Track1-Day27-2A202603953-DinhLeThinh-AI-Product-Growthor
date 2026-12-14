# Trạm 3 · Ngưỡng

Cách làm: [docs/05](../docs/05-tram-3-nguong.md). Commit file này trước khi tô màu `5-dashboard.md`.

Số gốc (Khối 1, bài A · Keeply): giá 99.000đ/tháng · chi phí AI trung bình mỗi người trả tiền 28.000đ/tháng · chi phí AI của 10% dùng nặng nhất 85.000đ/tháng mỗi người · chi phí AI mỗi người miễn phí 2.500đ/tháng · CAC 420.000đ · mục tiêu LTV/CAC ≥ 3 và hoàn vốn CAC ≤ 6 tháng.

Ghi chú về nguồn NGÀNH: mình không mở được deck Day 27 nên chưa trích benchmark nào và không bịa số. Ngưỡng nào chưa có số ngành thì dùng TỰ TÍNH hoặc TỰ ĐO. Nếu deck có số RevenueCat cho chuyển đổi hay giữ chân, thêm vào đây kèm ngày kiểm tra.

| id | Chỉ số | Xanh | Vàng | Đỏ | Nguồn | Lý do (một câu) |
|---|---|---|---|---|---|---|
| L1 | Giữ chân tuần 4 theo đợt | ≥90% mốc | 80% đến <90% mốc | <80% mốc | TỰ ĐO: chưa có mốc tuyệt đối, đo 2 chu kỳ từ 15/12/2026, dự kiến có mốc ngày 12/01/2027. Trong lúc chờ, mốc là W4 trung bình 2 đợt liền trước | Mình chưa biết mức giữ chân "đúng" nên so với chính các đợt trước: với đợt 1.000 người và giữ chân khoảng 30% (giả định), sai số chuẩn của hiệu hai đợt ≈ 2,05 điểm, nên lệch 10% (3 điểm, ≈1,5 sai số) là nhiễu có thể xảy ra và lệch 20% (6 điểm, ≈3 sai số) là tín hiệu thật |
| L2 | Kích hoạt ngày đầu | chưa có mốc | chưa có mốc | chưa có mốc | TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ 15/12/2026, dự kiến có mốc ngày 12/01/2027 | Chưa có kinh tế đơn vị nào cho biết kích hoạt bao nhiêu là đủ, và mình không bịa số; tháng đầu là mốc, sau đó áp dải 90% / 80% mốc như L1 |
| O1 | Chi phí AI bình quân mỗi người trả tiền | ≤28.000đ | 28.001–29.000đ | >29.000đ | TỰ TÍNH: xem phép tính O1 | 29.000đ là mức AI cao nhất còn giữ hoàn vốn CAC đúng 6 tháng; mức hiện tại 28.000đ chỉ cách trần 1.000đ nên vùng vàng hẹp là có chủ ý |
| O2 | Chi phí AI của 10% người trả tiền dùng nặng nhất | ≤85.000đ | 85.001–95.000đ | >95.000đ | TỰ TÍNH: xem phép tính O2 | 95.000đ là mức nhóm nặng có thể tăng tới trước khi trung bình O1 vượt 29.000đ; đây là đèn báo sớm của O1 |
| O3 | Gánh nặng gói miễn phí | ≤10% | 10–25% | >25% | TỰ TÍNH: xem phép tính O3 | Mỗi điểm gánh nặng gói miễn phí ăn vào lãi gộp và ép churn tối đa xuống thấp hơn; 25% đòi người trả tiền ở lại hơn 23 tháng, mình không dám đặt cược |
| G1 | Churn người trả tiền hằng tháng | ≤5,0% | 5,0–5,63% | >5,63% | TỰ TÍNH: xem phép tính G1 | 5,63% là churn tối đa để LTV/CAC còn đạt 3; xanh đặt ở 5,0% để chừa dư địa cho gánh nặng gói miễn phí (O3 xanh) |
| G2 | Hoàn vốn CAC (tháng) | ≤6,0 tháng | 6,0–6,67 tháng | >6,67 tháng | TỰ TÍNH: xem phép tính G2 | 6 tháng là mục tiêu công ty; 6,67 tháng là mức hoàn vốn tối đa mà LTV/CAC vẫn ≥ 3 khi churn đúng ở mức xanh 5,0% |

## Phép tính TỰ TÍNH

### O1

Lãi gộp mỗi người trả tiền mỗi tháng hiện tại = 99.000 − 28.000 = 71.000đ.
Hoàn vốn hiện tại = 420.000 ÷ 71.000 ≈ 5,92 tháng (đạt, nhưng chỉ cách mục tiêu 0,08 tháng).
Để hoàn vốn ≤ 6 tháng, lãi gộp mỗi tháng phải ≥ 420.000 ÷ 6 = 70.000đ.
Chi phí AI tối đa = 99.000 − 70.000 = 29.000đ. Vậy đỏ khi O1 > 29.000đ.

### O2

Nhóm nặng = 10% người trả tiền, 90% còn lại là nhóm thường. Gọi x là chi phí AI trung bình của nhóm thường.
Hiện tại: 0,1 × 85.000 + 0,9 × x = 28.000, nên 8.500 + 0,9x = 28.000, vậy x = 19.500 ÷ 0,9 ≈ 21.667đ.
Giữ nhóm thường ở 21.667đ, trần trung bình là 29.000đ (từ phép tính O1): 0,1 × h + 19.500 = 29.000.
h = (29.000 − 19.500) ÷ 0,1 = 95.000đ. Vậy đỏ khi nhóm nặng > 95.000đ; xanh ≤ 85.000đ là mức Khối 1 hiện tại.
Kiểm tra: nếu nhóm nặng dùng gấp ba (255.000đ), trung bình = 0,1 × 255.000 + 19.500 = 45.000đ, lãi gộp 54.000đ, hoàn vốn = 420.000 ÷ 54.000 ≈ 7,78 tháng, nên chỉ số này đỏ trước khi lãi gộp kịp xấu.

### O3

Lãi gộp mỗi người trả tiền (M) = 71.000đ. LTV/CAC ≥ 3 nên LTV ≥ 3 × 420.000 = 1.260.000đ.
Gọi F là chi phí gói miễn phí tính trên mỗi người trả tiền mỗi tháng. LTV = (M − F) ÷ churn, nên tuổi thọ cần có = 1.260.000 ÷ (M − F).
Xanh, F = 10% × 71.000 = 7.100đ: M − F = 63.900đ; tuổi thọ ≥ 1.260.000 ÷ 63.900 ≈ 19,72 tháng; churn tối đa = 1 ÷ 19,72 ≈ 5,07%. Vẫn không thấp hơn xanh của G1 (5,0%).
Đỏ, F = 25% × 71.000 = 17.750đ: M − F = 53.250đ; tuổi thọ ≥ 1.260.000 ÷ 53.250 ≈ 23,66 tháng; churn tối đa = 1 ÷ 23,66 ≈ 4,23%. Mình coi mức giữ người trả tiền gần 24 tháng là quá lạc quan với app thuê bao dùng cho cá nhân (giả định của mình), nên đỏ từ 25%.

### G1

LTV/CAC ≥ 3 nên LTV ≥ 1.260.000đ (như O3).
Tuổi thọ tối thiểu = 1.260.000 ÷ 71.000 ≈ 17,75 tháng.
Churn tối đa = 71.000 ÷ 1.260.000 ≈ 5,63% mỗi tháng. Vậy đỏ khi churn > 5,63%.
Xanh ≤ 5,0%: tuổi thọ 1 ÷ 0,05 = 20 tháng, dư khoảng 12% so với 17,75 tháng để chừa chỗ cho gánh nặng gói miễn phí (xem O3).

### G2

Với churn đúng ở mức xanh 5,0%, tuổi thọ = 20 tháng.
LTV/CAC = (20 × M) ÷ CAC ≥ 3, nên CAC ÷ M ≤ 20 ÷ 3 ≈ 6,67 tháng (CAC ÷ M chính là thời gian hoàn vốn).
Vậy đỏ khi hoàn vốn > 6,67 tháng. Xanh ≤ 6,0 tháng là mục tiêu công ty trong Khối 1.
