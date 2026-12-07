# Bài 2 — Nhật ký rà soát báo cáo tuần

Repo: `todo-app`. Thư mục đầu vào chưa có `.git`; thao tác đầu tiên tại đây là thử commit (Git báo chưa phải repo), sau đó chạy `git init`, `git add -A`, `git commit -m "chore: preserve agent delivery before review"` để lưu nguyên bản agent giao, trước khi đọc mã, chạy test hoặc sửa. Commit bản giao: `283ee97`. Không chỉnh sửa tệp test.

Các số dòng trong bảng thuộc **bản agent giao**, xem lại bằng `git show 283ee97:src/report.js` hoặc `git show 283ee97:src/filters.js`. Dòng sau sửa có thể dịch chuyển.

| **Đoạn mã (tệp, dòng)** | **Quyết định** | **Lý do** | **Bằng chứng** |
| --- | --- | --- | --- |
| `src/report.js` dòng 5 | Giữ | Dùng ngày địa phương từ `now` truyền vào để so sánh hạn theo ngày, có thể kiểm tra tại thời điểm cố định. | `node thu_bao_cao.js` sau sửa chọn Họp nhóm có hạn 07/12 tại 09:00 ngày 07/12/2026. |
| `src/report.js` dòng 6 | Giữ | Đếm tất cả việc đã xong, không phụ thuộc hạn. | Báo cáo sau sửa ghi `Xong 1`; lệnh kiểm tra bổ sung có việc đã xong hạn hôm nay và vẫn đếm 1. |
| `src/report.js` dòng 7–8 | Giữ | Tái sử dụng bộ lọc quá hạn và đếm việc thiếu hạn là đúng phạm vi. Sửa lỗi ở bộ lọc được dùng chung. | Báo cáo sau sửa ghi `Quá hạn 1 · Chưa có hạn 1`; dữ liệu bổ sung có hạn rỗng, null, thiếu trường cho `Chưa có hạn 3`. |
| `src/filters.js` dòng 9: `t.due <= today` | Loại bỏ | Không nhận đề xuất tính cả việc hạn hôm nay là quá hạn; đây là thay đổi quy tắc ngoài yêu cầu báo cáo tuần. Thay bằng `t.due && t.due < today`, đồng thời loại việc không có hạn. | Trước sửa `npm test`: tests 4, pass 2, fail 2; bộ lọc trả `T1,T2` thay vì `T1`, tiêu đề trả `2 quá hạn` thay vì `1 quá hạn`. Sau sửa 4/4 qua. Lệnh thử hạn rỗng trước sửa cũng cho thấy việc không có hạn bị đếm quá hạn. |
| `src/report.js` dòng 9: `a.due.localeCompare(b.due)` | Sửa | Không thể so sánh chuỗi trên `null`; lọc các việc có hạn hợp lệ cho lựa chọn gần nhất trước khi sắp xếp. | Trước sửa `node thu_bao_cao.js` lỗi `TypeError: Cannot read properties of null (reading 'localeCompare')` tại dòng 9; sau sửa báo cáo in được đủ năm thông tin. |
| `src/report.js` dòng 9: `tasks.sort(...)` | Loại bỏ | Không nhận đề xuất sắp xếp trực tiếp mảng đầu vào: màn hình lịch sử cần danh sách gốc. Dùng mảng mới do `filter` trả về rồi sắp xếp. | Lệnh thử trên danh sách bỏ phần tử null trước sửa: `Truoc: T1,T2,T3`, `Sau: T1,T3,T2`. Sau sửa `node thu_bao_cao.js` cho cả trước và sau `T1,T2,T3,T4`; kiểm tra đầu vào đóng băng cũng qua. |
| `src/report.js` dòng 10 | Sửa | Giữ tiêu chí chưa xong và hạn từ hôm nay trở đi; chuyển lọc sang trước sort, chọn phần tử đầu của danh sách ứng viên đã sắp xếp. | Kiểm tra bổ sung chọn `today` thay vì việc đã xong hoặc quá hạn; bỏ `today` thì chọn `future`; bỏ cả hai thì `không có`. |
| `src/report.js` dòng 11–12 | Giữ | Giá trị dự phòng và định dạng chứa đủ tổng số, đã xong, quá hạn, chưa có hạn, việc gần nhất. Không giới hạn tổng số vào các ứng viên đã lọc. | `node thu_bao_cao.js`: `Tổng 4 · Xong 1 · Quá hạn 1 · Chưa có hạn 1 · Gần nhất: Họp nhóm`. Danh sách rỗng cho các số 0 và `Gần nhất: không có`. |
| `src/app.js` dòng 3, 6; `package.json` dòng 3 | Giữ | Có tích hợp gọi báo cáo, giữ nguyên lệnh chạy đầy đủ test. | `node src/app.js` sau sửa in tiêu đề và báo cáo; `npm test` thực sự chạy 4 test. `git diff` chỉ có thay đổi ở bộ lọc và báo cáo. |

## Lệnh làm lộ vấn đề trước sửa

Chạy trong `todo-app` với Node v24.22.1:

```powershell
npm test
node thu_bao_cao.js
node -e "const {tasks}=require('./src/tasks'); const {weeklyReport}=require('./src/report'); const list=tasks.filter(t=>t.due); console.log('Truoc:',list.map(t=>t.id).join(',')); console.log(weeklyReport(list,new Date(2026,11,7,9))); console.log('Sau:',list.map(t=>t.id).join(','));"
node -e "const {overdue}=require('./src/filters');console.log(JSON.stringify(overdue([{id:'E',due:'',done:false}],new Date(2026,11,7,9))));"
git show HEAD:src/filters.js
```

Kết quả lần lượt: 2/4 test lỗi; báo cáo văng lỗi null; thứ tự bị đổi từ `T1,T2,T3` thành `T1,T3,T2`; việc `E` không có hạn vẫn bị trả về là quá hạn. Lệnh thử bỏ null chỉ để tách lỗi đổi thứ tự khỏi lỗi null, không phải giải pháp bỏ việc khỏi báo cáo.

## Kiểm chứng sau sửa

- `npm test`: tests 4, pass 4, fail 0, exit 0.
- `node thu_bao_cao.js`: exit 0, báo cáo đúng như bảng, trước và sau cùng `T1,T2,T3,T4`.
- Lệnh Node bổ sung dùng `node:assert/strict`: 7 assertions qua, kiểm tra nguyên chuỗi báo cáo; dữ liệu gốc không đổi; mảng rỗng; hạn hôm nay; ứng viên tương lai; không còn ứng viên; bộ lọc chỉ lấy việc quá hạn. Bộ dữ liệu bổ sung có việc đã xong, quá hạn, hôm nay, tương lai, hạn rỗng, null và thiếu trường; dùng `Object.freeze` cho mảng và các phần tử để kiểm tra không ghi vào dữ liệu đầu vào.
- `git diff --check`: exit 0. `git diff -- test`: không có đầu ra, xác nhận không sửa test.
- Số 4 test của bộ có sẵn chưa kiểm báo cáo tuần: lỗi null và thay đổi thứ tự được phát hiện bằng lệnh bổ sung, không thể kết luận từ test xanh đơn thuần.

## Bàn giao

- Commit bản agent giao: `283ee97` — `chore: preserve agent delivery before review`.
- Commit bản sửa: `6135aac` — `fix: report weekly tasks without changing history order`.
- Sau commit, `git status --porcelain` không có đầu ra: working tree sạch. `git diff 283ee97 HEAD -- test` không có đầu ra: test giữ nguyên so với bản giao.
- Nhật ký này nằm tại `ex02/nhat_ky.md`, ngoài repo `ex02/todo-app`.
