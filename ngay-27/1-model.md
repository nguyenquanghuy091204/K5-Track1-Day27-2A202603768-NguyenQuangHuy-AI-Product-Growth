# Trạm 1 · Chốt mô hình và lấy bộ chỉ số

Cách làm: [docs/03](../docs/03-tram-1-mo-hinh.md). Trả lời theo **thực tế hôm nay**, không theo kế hoạch năm sau. Giữ nguyên chữ trước dấu `:` để script đọc được.

## Ba câu hỏi

- Ai trả tiền: Người dùng cá nhân tự thanh toán trực tiếp gói thuê bao 99.000đ/tháng trên app (không có doanh nghiệp ký hợp đồng hay đối tác trung gian chia doanh thu).
- Ai dùng: Chính người dùng cá nhân đó tự cài và mở app để ghi âm, tạo biên bản cuộc họp hằng ngày hoặc hằng tuần; người trả tiền và người dùng là cùng một người.
- Chạm người dùng cuối: Không có trung gian vì Keeply phân phối trực tiếp tới người dùng cá nhân; đội ngũ chạm trực tiếp người dùng cuối qua giao diện app Keeply, dữ liệu sự kiện trong app, cổng thanh toán và thương hiệu Keeply.

## Câu chốt loại

- Loại: B2C
- Câu chốt: Chúng tôi là B2C vì tiền đến trực tiếp từ người dùng cá nhân tự trả gói 99.000đ/tháng, người dùng thật cũng chính là người trả tiền mở app ghi biên bản họp, và chúng tôi không qua bên trung gian nên chạm trực tiếp người dùng cuối qua app Keeply, dữ liệu sử dụng và cổng thanh toán.

## Bộ chỉ số của mô hình: đo được hay chưa

Chép **mọi** chỉ số trong slide "Bộ chỉ số B2C / B2B / B2B2C" của deck Day 27 (trên LMS), đúng bộ của loại bạn vừa chốt. Thêm dòng nếu cần. Cột "Trạng thái" chỉ dùng một trong ba cụm:

- `Đo được hôm nay`: cột 3 ghi số nằm ở đâu (bảng nào, báo cáo nào, Khối 1 hay Khối 2);
- `Chưa đo được, làm được trong 2 tuần`: cột 3 ghi cần gì;
- `Chưa biết cách đo`: cột 3 ghi vì sao. Ô này ghi thật, không giấu.

| Chỉ số | Trạng thái | Số nằm ở đâu / cần gì để đo |
|---|---|---|
| Sau 30 ngày, tỷ lệ người ở lại đã ngừng rơi chưa | Đo được hôm nay | Bảng sự kiện (event log) trong app Keeply nhóm theo đợt đăng ký (cohort theo tuần), đếm % tài khoản còn ghi ít nhất 1 biên bản họp sau ngày thứ 30 |
| % người mới làm được một việc có ích ngay ngày đầu | Đo được hôm nay | Bảng sự kiện của app Keeply, ghép sự kiện tạo tài khoản mới với sự kiện hoàn tất biên bản họp đầu tiên trong ngày đầu đăng ký |
| Tiền AI của nhóm dùng nặng ÷ doanh thu mỗi người | Chưa đo được, làm được trong 2 tuần | Khối 1 của đề đã có số nền tổng (85.000đ ÷ 99.000đ), nhưng để theo dõi tự động hằng tuần cần gắn mã người dùng vào hóa đơn/log gọi API mô hình AI rồi ghép với bảng thuê bao trả phí |
| % người dùng thử chuyển sang trả tiền | Đo được hôm nay | Bảng giao dịch của cổng thanh toán (Stripe / App Store / Google Play) ghép với danh sách tài khoản mới đăng ký gói miễn phí trong app |
| Sau 12 tháng còn bao nhiêu người trả tiền | Chưa biết cách đo | Keeply mới vận hành ở giai đoạn đầu và bán gói tháng (chưa đủ 12 tháng lịch sử vận hành), nên hiện chưa có cách đo trực tiếp tỷ lệ giữ chân sau 12 tháng trên dữ liệu thật |
| LTV / CAC · thời gian hoàn vốn (Day 24) | Chưa đo được, làm được trong 2 tuần | Khối 1 đã có giá 99.000đ, chi phí AI TB 28.000đ và CAC 420.000đ, nhưng cần xuất thêm báo cáo tỷ lệ hủy gói tháng thực tế từ cổng thanh toán và chi phí quảng cáo từ trình quản lý quảng cáo để tính LTV/CAC thực |