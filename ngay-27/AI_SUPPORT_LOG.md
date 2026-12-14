# Nhật ký hỗ trợ AI

Ghi việc nào AI làm, việc nào bạn làm, và bạn kiểm lại thế nào. Ghi cả gợi ý của AI mà bạn **từ chối** và vì sao. Không trừ điểm vì dùng AI nhiều; chỉ trừ khi khai thiếu, hoặc không kiểm lại. Không dùng AI thì thay bảng bằng dòng `Không dùng AI trong bài này.` Xem [hướng dẫn](../docs/07-tram-5-cong-va-dashboard.md#ai-log).

| Việc | AI hay bạn? | Kiểm lại thế nào |
|---|---|---|
| Chọn bài A · Keeply (B2C) và viết câu chốt loại | Claude Code viết bản đầu, người nộp đã rà soát và xác nhận | Đối chiếu ba câu ai trả tiền, ai dùng, có chạm người dùng cuối không với mô tả bài A |
| Bảng bộ chỉ số B2C ở Trạm 1 | Claude Code dựng từ đề và kiến thức chuẩn B2C; bổ sung 3 chỉ số (đăng ký mới hằng tuần, Gross Margin, WAU/MAU) | Đối chiếu danh mục chỉ số thuê bao B2C phổ biến do không có file deck Day 27 trên máy |
| Chọn 7 chỉ số, viết thẻ đèn, phân tầng | Claude Code viết; người nộp rà soát theo prompt audit 5 điểm ở `docs/04` | Chạy `scripts/kiem_nop_bai.py` (2 báo sớm, 3 vận hành, 2 kết quả, có chi phí AI); siết định nghĩa `L2` (chốt 24 giờ sau khi hết tuần) và `not_counted` của `O3` (loại chi phí AI người trả tiền khỏi tử số) |
| Phép tính TỰ TÍNH O1, O2, O3, G1, G2 | Claude Code tính | Tính lại từng bước bằng Python: 420.000 ÷ 6 = 70.000, 1.260.000 ÷ 71.000 ≈ 17,75 tháng, 71.000 ÷ 1.260.000 ≈ 5,63%, (29.000 − 19.500) ÷ 0,1 = 95.000, 1.260.000 ÷ 63.900 ≈ 19,72, 1.260.000 ÷ 53.250 ≈ 23,66 |
| Ngưỡng L1 theo mốc 2 đợt liền trước, dải 90% / 80% | Claude Code, dựa trên sai số mẫu với giả định giữ chân 30% và đợt 1.000 người | Tính lại sai số chuẩn: √(0,3 × 0,7 ÷ 1000) ≈ 1,45 điểm, hiệu hai đợt ≈ 2,05 điểm. Giả định 30% và 1.000 người là của mình, chưa có số thật |
| Gợi ý bị từ chối: lấy benchmark NGÀNH cho chuyển đổi và giữ chân | Claude Code | Từ chối vì không có deck để trích nguồn và ngày kiểm tra; không bịa số. Hai ngưỡng dùng TỰ ĐO |
| Gợi ý bị từ chối: đặt ngưỡng tuyệt đối cho L2 kích hoạt ngày đầu | Claude Code | Từ chối vì không có phép suy từ Khối 1; để "chưa có mốc" và tô XÁM |
| Thứ tự đọc Khối 2 | Claude Code | Khai thật: lúc đọc đề, Claude Code đã đọc cả `docs/08` trước khi viết ngưỡng. Ngưỡng chỉ suy từ Khối 1 và được commit (85d75ef) trước khi tô màu, nhưng không thể chứng minh là chưa bị ảnh hưởng. Coach nên xem xét điều này khi chấm 3c |
| Tô màu dashboard bằng Khối 2 | Claude Code | Tính lại: 20 ÷ 35,5 ≈ 56%, 33 ÷ 44,5 ≈ 74%, 22.500.000 ÷ 43.310.000 ≈ 52% |
| Red-team 5 luật xử lý theo prompt ở `docs/06` | Claude Code | Sửa `Luật 2` để thi hành được ngay sáng thứ Hai (áp hạn mức mềm, báo trước 7 ngày, mở gói dùng nhiều trong 2 tuần); sửa `Luật 5` giới hạn chuyển tối đa 50% ngân sách sang kênh CAC thấp nhất khi G2 ≤ 6,0 tháng để tránh đẩy CAC biên tăng |
| Gợi ý bị từ chối: thêm hoặc sửa ngưỡng `NGÀNH` trong `3-thresholds.md` sau khi đã tô màu `5-dashboard.md` | Claude Code | Từ chối để giữ nguyên vẹn thứ tự commit ngưỡng trước màu (commit `85d75ef`) và không đặt lại đích sau khi đã thấy số Khối 2 |
