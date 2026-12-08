# Trả lời bài N3 — Giữ phần đúng phạm vi, bỏ phần thừa

## Bảng phân tích từng tệp sau khi agent sửa

| Tệp | Trạng thái ban đầu (`git status --short --ignored`) | Giữ hay bỏ | Lý do | Lệnh đã dùng |
|---|---|---|---|---|
| `src/tasks.js` | ` M src/tasks.js` | **Giữ** | Agent đổi tên trường `due` thành `dueDate` trong danh sách công việc `tasks` (T1–T3), đúng yêu cầu được giao. | `git diff`, `git add src/filters.js src/tasks.js`, `git commit -m "Đổi tên trường ngày hạn thành dueDate"` |
| `src/filters.js` | ` M src/filters.js` | **Giữ** | Agent đổi `t.due < today` thành `t.dueDate < today` trong hàm `overdue` để khớp với tên trường mới, đúng phạm vi yêu cầu. | `git diff`, `git add src/filters.js src/tasks.js`, `git commit -m "Đổi tên trường ngày hạn thành dueDate"` |
| `src/app.js` | ` M src/app.js` | **Bỏ thay đổi** | Agent tự ý thêm dòng `console.log('Ứng dụng Todo, bản 1.0.1');` ngoài phạm vi đổi tên trường `due` → `dueDate`. Cần khôi phục về bản của commit trước. | `git diff`, `git restore package.json src/app.js` |
| `package.json` | ` M package.json` | **Bỏ thay đổi** | Agent tự ý thêm `"version": "1.0.1",` ngoài phạm vi yêu cầu được giao. Cần khôi phục về bản của commit trước. | `git diff`, `git restore package.json src/app.js` |
| `src/tasks.backup.js` | `?? src/tasks.backup.js` | **Bỏ (xóa tệp)** | Tệp sao lưu thừa do agent tự tạo thêm (nội dung là bản `src/tasks.js` cũ), chưa được theo dõi trong git. Cần xóa bỏ để không còn tệp thừa. | `git status --short --ignored`, xóa tệp `src/tasks.backup.js` (`Remove-Item src/tasks.backup.js`) |
| `data/tasks.json` (`data/`) | `!! data/` | **Giữ nguyên (ngoài git)** | Chứa dữ liệu thật của nhóm, được `.gitignore` bỏ qua (`data/`). Không thuộc phạm vi commit và không được xóa hay sửa để tránh mất dữ liệu thật. | `git status --short --ignored`, `git check-ignore -v data/` (không động vào tệp) |

## Kết quả kiểm tra cuối cùng

1. `git show --stat HEAD` (trong `N3/todo-n3`):
   - Commit mới nhất: `Đổi tên trường ngày hạn thành dueDate`
   - Chỉ gồm 2 tệp: `src/filters.js`, `src/tasks.js`
2. `git status --short --ignored` (trong `N3/todo-n3`):
   - Chỉ hiển thị `!! data/`
3. `npm test` (chạy `npm.cmd test` trong `N3/todo-n3`):
   - `# tests 4`, `# pass 4`, `# fail 0`
4. `node kiem_tra.js` (trong `N3`):
   - Kết quả: `10/10 mục đạt`

