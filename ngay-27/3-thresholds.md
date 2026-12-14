# Trạm 3 · Ngưỡng

Cách làm: [docs/05](../docs/05-tram-3-nguong.md). **Commit và push file này TRƯỚC khi mở Khối 2** ([docs/08](../docs/08-khoi-2-so-thang-dau.md)). Coach mở lịch sử commit để kiểm.

Mỗi chỉ số trong `2-metrics.csv` một dòng, cùng `id`. Cột "Nguồn" mở đầu bằng một trong ba nhãn:

- `NGÀNH: <tên benchmark trong deck Day 27> · kiểm tra <dd/mm/yyyy>`. Không có số ngành cho chỉ số đó thì đừng bịa: chuyển sang TỰ ĐO.
- `TỰ TÍNH: xem phép tính <id>`: phép tính ghi ở mục dưới. **Ít nhất 2 ngưỡng TỰ TÍNH.**
- `TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ <dd/mm/yyyy>, dự kiến có mốc ngày <dd/mm/yyyy>`. Khi đó ô Xanh / Vàng / Đỏ ghi `chưa có mốc`. Đây là câu trả lời hợp lệ.

| id | Chỉ số | Xanh | Vàng | Đỏ | Nguồn | Lý do (một câu) |
|---|---|---|---|---|---|---|
| L1 | Độ phẳng đường giữ chân sau D30 (W4-W6) | ≤ 3% (mức giảm tương đối W4→W6) | 3%–8% | > 8% | TỰ TÍNH: xem phép tính L1 | Trần churn 5,63%/tháng quy đổi sang 2 tuần là 2,86% (≈ 3%); nếu sau D30 vẫn giảm > 8% trong 2 tuần (≈ 15,36%/tháng, gần gấp 3 lần trần churn) thì đường giữ chân chưa phẳng và không tạo được LTV. |
| L2 | Tỷ lệ kích hoạt ngày đầu (D1 Activation) | chưa có mốc | chưa có mốc | chưa có mốc | TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ 14/12/2026, dự kiến có mốc ngày 28/12/2026 | Định nghĩa mới đã siết chặt (ghi âm ≥ 5 phút và có đọc/sửa/chia sẻ) và deck Day 27 (Slide 31) ghi rõ không có chuẩn ngành nên đo đủ 2 chu kỳ và khóa cứng ngày 28/12/2026 để chốt mốc nền. |
| L3 | Tỷ lệ chi phí AI nhóm dùng nặng trên doanh thu mỗi người (run-rate tuần) | < 0,30 (< 30%) | 0,30–0,60 (30%–60%) | > 0,60 (> 60%) | TỰ TÍNH: xem phép tính L3 · NGÀNH: Bộ chỉ số B2C Slide 31 deck Day 27 · kiểm tra 14/12/2026 | Dưới 0,30 (29.700đ/tháng) sát mức AI trung bình 28.000đ của Khối 1; vượt 0,60 (59.400đ/tháng) kéo biên lãi gộp nhóm dùng nặng xuống dưới 40% và khớp mức đèn đỏ của deck Day 27. |
| O1 | Tỷ lệ dùng thử chuyển sang trả tiền (Trial-to-Paid) | > 8,5% | 5%–8,5% | < 5% | NGÀNH: RevenueCat State of Subscription Apps 2026 (03/2026, Slide 4 & 31 deck Day 27) · kiểm tra 14/12/2026 | Trung vị ngành của app có AI là 8,5% và app không AI là 5,6% theo RevenueCat 03/2026; dưới 5% nghĩa là phễu chuyển đổi đang thấp hơn mặt bằng cơ bản của thị trường. |
| O2 | Tỷ lệ chi phí AI người dùng miễn phí trên doanh thu | ≤ 11% | 11%–21% | > 21% | TỰ TÍNH: xem phép tính O2 | Mức cơ sở 5,92 tháng chỉ dư 1,01% doanh thu cho nhóm miễn phí nên ≤ 11% là biên đệm tối đa giữ hoàn vốn quanh 7 tháng; vượt 21% kéo lãi gộp ròng dưới 50.000đ khiến hoàn vốn > 8,4 tháng. |
| O3 | Tỷ lệ rời bỏ người trả tiền hằng tháng (Monthly Paid Churn) | ≤ 5,6%/tháng | 5,6%–8,5%/tháng | > 8,5%/tháng | TỰ TÍNH: xem phép tính O3 | Suy từ Khối 1: để đạt mục tiêu LTV/CAC ≥ 3 với lãi gộp cơ sở 71.000đ/tháng và CAC 420.000đ thì churn tối đa là 5,63%/tháng; vượt 8,5%/tháng làm LTV/CAC rơi xuống dưới 2 lần. |
| G1 | Tỷ số LTV trên CAC | ≥ 3,0 lần | 2,0–2,9 lần | < 2,0 lần | TỰ TÍNH: xem phép tính G1 | Mục tiêu công ty ở Khối 1 là LTV/CAC ≥ 3 lần (LTV ≥ 1.260.000đ); dưới 2,0 lần không đủ biên lợi nhuận gộp để bù chi phí cố định và duy trì tăng trưởng. |
| G2 | Thời gian hoàn vốn CAC (CAC Payback) | ≤ 6 tháng | 6–9 tháng | > 9 tháng | TỰ TÍNH: xem phép tính G2 | Mục tiêu công ty ở Khối 1 là hoàn vốn CAC ≤ 6 tháng (mức cơ sở chưa gánh free user đã là 5,92 tháng); vượt 9 tháng gây áp lực dòng tiền nặng cho app B2C thu gói tháng. |

## Phép tính TỰ TÍNH

Mỗi ngưỡng TỰ TÍNH một mục `### <id>`. Suy ngược từ Khối 1 của bài bạn chọn (bài D: file Day 24), ghi từng bước có số, có phép toán, có dấu `=` hoặc `≈`. Tự bấm máy tính lại mọi phép tính AI đưa ra.

### L1

- Khối 1: Giá gói tháng = 99.000đ; Chi phí AI TB người trả tiền = 28.000đ; CAC = 420.000đ; Mục tiêu LTV/CAC ≥ 3.
- Từ phép tính O3, tỷ lệ rời bỏ tối đa ở giai đoạn ổn định = 5,63%/tháng.
- Quy đổi chính xác sang chu kỳ 2 tuần (từ W4 sang W6): 1 − (1 − 0,0563)^0,5 ≈ 2,86% → làm tròn đặt ngưỡng Xanh ≤ 3% (đường giữ chân đã thực sự phẳng sau D30).
- Nếu mức giảm tương đối trong 2 tuần W4→W6 vượt 8%, tốc độ rời bỏ quy đổi theo tháng = 1 − (1 − 0,08) × (1 − 0,08) = 15,36%/tháng (gần gấp 3 lần trần churn sống còn 5,63%/tháng) → đường giữ chân chưa phẳng và không thể đạt LTV/CAC ≥ 3 → đặt ngưỡng Đỏ > 8%.

### L3

- Khối 1: Giá gói tháng = 99.000đ; Chi phí AI TB người trả tiền = 28.000đ/tháng; Chi phí AI của 10% người trả tiền dùng nặng nhất = 85.000đ/tháng.
- Tỷ lệ chi phí AI trung bình chuẩn = 28.000 ÷ 99.000 ≈ 0,283 (28,3%) → đặt ngưỡng Xanh < 0,30 (tương đương < 99.000 × 0,30 = 29.700đ/tháng, khớp Slide 31 deck Day 27).
- Để nhóm dùng nặng vẫn giữ biên lãi gộp tối thiểu 40% (tức chi phí AI tối đa 60% giá bán): 99.000 × 0,60 = 59.400đ/tháng → đặt ngưỡng Đỏ > 0,60 (khớp Slide 31 deck Day 27).
- Kiểm tra số nền Khối 1: nhóm 10% dùng nặng hiện ở mức 85.000 ÷ 99.000 ≈ 0,859 (85,9%), lãi gộp chỉ còn 99.000 − 85.000 = 14.000đ/tháng → vượt xa ngưỡng Đỏ 0,60.

### O2

- Khối 1: Giá gói tháng = 99.000đ; Chi phí AI TB người trả tiền = 28.000đ/tháng; Chi phí AI mỗi người miễn phí = 2.500đ/tháng; CAC = 420.000đ; Mục tiêu hoàn vốn ≤ 6 tháng.
- Lãi gộp mỗi người trả tiền trước khi gánh nhóm miễn phí = 99.000 − 28.000 = 71.000đ/tháng.
- Để hoàn vốn đúng 6 tháng không giảm CAC, lãi gộp ròng tối thiểu = 420.000 ÷ 6 = 70.000đ/tháng → chỉ còn dư đúng 71.000 − 70.000 = 1.000đ/người trả tiền (1.000 ÷ 99.000 ≈ 1,01% doanh thu).
- Chấp nhận biên đệm 1 tháng (hoàn vốn ≤ 7 tháng trong lúc tối ưu CAC/chuyển đổi): lãi gộp ròng tối thiểu = 420.000 ÷ 7 = 60.000đ/tháng → chi phí AI miễn phí tối đa = 71.000 − 60.000 = 11.000đ/người trả tiền → 11.000 ÷ 99.000 ≈ 11,1% doanh thu (tương đương 11.000 ÷ 2.500 = 4,4 người miễn phí/1 người trả tiền) → đặt ngưỡng Xanh ≤ 11%.
- Nếu chi phí AI miễn phí phân bổ vượt 21.000đ/người trả tiền (21.000 ÷ 99.000 ≈ 21,2% doanh thu), lãi gộp ròng tụt xuống 71.000 − 21.000 = 50.000đ/tháng và thời gian hoàn vốn = 420.000 ÷ 50.000 = 8,4 tháng → đặt ngưỡng Đỏ > 21%.

### O3

- Khối 1: Giá gói tháng = 99.000đ; Chi phí AI TB người trả tiền = 28.000đ/tháng; CAC = 420.000đ; Mục tiêu LTV/CAC ≥ 3.
- Lãi gộp cơ sở mỗi người trả tiền/tháng = 99.000 − 28.000 = 71.000đ.
- Để đạt LTV/CAC ≥ 3: LTV tối thiểu = 3 × 420.000 = 1.260.000đ.
- Thời gian ở lại trung bình tối thiểu = 1.260.000 ÷ 71.000 ≈ 17,75 tháng.
- Tỷ lệ rời bỏ hằng tháng tối đa = 1 ÷ 17,75 ≈ 5,63%/tháng → đặt ngưỡng Xanh ≤ 5,6%/tháng (ghi chú: nếu tính thêm phần gánh AI miễn phí 10.900đ thì trần churn thực tế còn chặt hơn, 60.100 ÷ 1.260.000 ≈ 4,77%/tháng).
- Ngưỡng nguy hiểm khi LTV/CAC < 2 (LTV < 2 × 420.000 = 840.000đ): thời gian ở lại < 840.000 ÷ 71.000 ≈ 11,83 tháng → tỷ lệ rời bỏ > 1 ÷ 11,83 ≈ 8,45%/tháng → đặt ngưỡng Đỏ > 8,5%/tháng.

### G1

- Khối 1: CAC = 420.000đ; Mục tiêu công ty LTV/CAC ≥ 3.
- Mức Xanh: LTV ≥ 3 × 420.000 = 1.260.000đ → LTV/CAC ≥ 3,0 lần.
- Mức Đỏ: LTV < 2 × 420.000 = 840.000đ → LTV/CAC < 2,0 lần (biên lợi nhuận gộp không đủ bù chi phí cố định và rủi ro tăng CAC).

### G2

- Khối 1: Giá gói tháng = 99.000đ; Chi phí AI TB người trả tiền = 28.000đ/tháng; CAC = 420.000đ; Mục tiêu hoàn vốn CAC ≤ 6 tháng.
- Ngay cả khi chưa gánh chi phí AI nhóm miễn phí, thời gian hoàn vốn cơ sở = 420.000 ÷ (99.000 − 28.000) = 420.000 ÷ 71.000 ≈ 5,92 tháng → đặt ngưỡng Xanh ≤ 6 tháng.
- Nếu thời gian hoàn vốn vượt 9 tháng (gấp 1,5 lần mục tiêu 6 tháng, tương đương lãi gộp ròng < 420.000 ÷ 9 ≈ 46.667đ/tháng) → dòng tiền thu hồi quá chậm cho app B2C gói tháng → đặt ngưỡng Đỏ > 9 tháng.