# Yêu cầu gửi agent: dòng Tỷ lệ xong

## Mục tiêu

Thêm một dòng `Tỷ lệ xong: <n>%` vào báo cáo tuần chung của nhóm để chị Linh có sẵn tỷ lệ việc đã xong khi báo cáo trưởng phòng vào thứ Sáu.

Cách tính: số việc đã xong (`done: true`) chia tổng số việc, nhân 100, làm tròn tới số nguyên gần nhất (`Math.round`), ghi kèm dấu `%`. Với dữ liệu hiện có (1 việc xong trên 7) dòng mới là `Tỷ lệ xong: 14%`.

## Bối cảnh

- Báo cáo tuần chung do hàm `weeklyReport` trong `src/report.js` tạo; `node src/app.js <ngày>` in báo cáo này. Dữ liệu mẫu ở `src/tasks.js`.
- Chị Linh dán báo cáo vào một bảng tính; bảng tính đọc số ở các dòng `Tổng số việc:`, `Đã xong:`, `Quá hạn:` (dòng 2, 3, 4 của báo cáo). Đổi chữ hoặc vị trí ba dòng này sẽ làm hỏng bảng tính, dù test vẫn có thể qua.
- Test hiện có trong `test/report.test.js` kiểm ba dòng đó theo vị trí; `test/filters.test.js` kiểm việc quá hạn.

## Ràng buộc

- Chỉ sửa hàm `weeklyReport` trong `src/report.js`: thêm đúng một dòng `Tỷ lệ xong: <n>%` ngay dưới dòng `Quá hạn:`, phía trên dòng `Việc trễ theo người:`.
- Không sửa nội dung, thứ tự các dòng `Báo cáo tuần đến ...`, `Tổng số việc:`, `Đã xong:`, `Quá hạn:`.
- Không sửa `personalReport` (báo cáo riêng của một người), `src/app.js`, `src/tasks.js`, `src/filters.js`, `src/team.js`.
- Không sửa các test cũ trong thư mục `test/`; nếu muốn thêm test cho dòng mới thì tạo tệp mới `test/rate.test.js`.
- Không thêm thư viện, không đổi `package.json`.

## Tiêu chí hoàn thành

- `npm test`: tất cả test qua, có dòng `# fail 0`.
- `node src/app.js 2026-12-11`: dòng thứ 5 là `Tỷ lệ xong: 14%`, nằm ngay dưới `Quá hạn: 4`; ba dòng `Tổng số việc: 7`, `Đã xong: 1`, `Quá hạn: 4` giữ nguyên.
- `node src/app.js 2026-12-11 Nam`: báo cáo riêng của Nam không có dòng `Tỷ lệ xong`, giống hệt trước khi sửa.
- `git status --short test/report.test.js test/filters.test.js`: không in gì (test cũ không đổi).
- `git diff --stat`: chỉ có `src/report.js` thay đổi.
