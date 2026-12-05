# Quản lý học viên lái xe

Web quản lý hồ sơ học viên đào tạo lái xe theo khoá học: thông tin học viên, ảnh căn cước, ảnh chân dung, giấy khám sức khoẻ, kiểm tra hồ sơ, nhập/xuất Excel, tìm kiếm nhanh.

**Công nghệ:** Next.js 16 (TypeScript) · Drizzle ORM · PostgreSQL 17 (`pg_trgm`, `btree_gin`) · Tailwind CSS.

## Phạm vi: chỉ hạng A1 và A

Ứng dụng chỉ phục vụ hai hạng mô tô A1 và A. Danh sách hạng nằm ở `ENABLED_CLASSES` trong `src/lib/labels.ts`; mọi truy vấn liệt kê và thống kê đi qua `src/lib/scope.ts`. Khoá học và học viên thuộc hạng khác vẫn nằm trong cơ sở dữ liệu nhưng không hiện ở đâu (kể cả khi mở bằng địa chỉ trực tiếp). Sát hạch chỉ tính hai phần: lý thuyết và sa hình.

## Chạy lần đầu

```bash
cp .env.example .env      # điền APP_SECRET (openssl rand -hex 32) và ADMIN_PASSWORD
npm install
npm run db:up             # PostgreSQL bằng Docker, cổng 54329
npm run db:migrate        # tạo bảng và index
npm run db:seed           # 15 hạng GPLX + tài khoản quản trị (lấy từ .env)
npm run dev               # http://localhost:3000
```

Dữ liệu thử tốc độ tìm kiếm (hạng A1, A): `npm run db:seed:demo -- 50000` (xoá: `npm run db:seed:demo -- clear`).

## Cấu trúc

| Đường dẫn | Nội dung |
| --- | --- |
| `src/db/schema.ts` | Schema (nguồn sinh migration: `npm run db:generate`) |
| `drizzle/` | Migration SQL |
| `src/lib/students.ts` | Truy vấn tìm kiếm học viên (keyset, trigram) |
| `src/lib/checks.ts` | Quy tắc kiểm tra hồ sơ |
| `src/lib/storage.ts` | Lưu tệp — hiện ghi vào `uploads/`, thay bằng S3/MinIO tại đây |
| `src/lib/auth.ts` | Phiên đăng nhập, phân quyền, nhật ký thao tác |
| `src/app/actions.ts` | Server action (khoá học, học viên, người dùng) |
| `src/app/api/` | Tìm kiếm, tải ảnh, nhập/xuất Excel |

## Phân hệ

| Phân hệ | Đường dẫn | Nội dung |
| --- | --- | --- |
| Khoá học | `/courses` | Khoá theo trạng thái, bộ lọc, thời khoá biểu, kiểm tra hồ sơ, nhập học viên từ Excel/CSV, xuất danh sách và Báo cáo I (Mẫu số 01, 02 Phụ lục II Thông tư 14/2025/TT-BXD) |
| Học viên | `/students` | Tra bằng ảnh thẻ căn cước (đọc mã QR ngay trên trình duyệt) hoặc nhập số; hồ sơ, ảnh và hợp đồng, GPLX đã có, lịch sử sát hạch và thao tác; form thêm học viên điền nhanh từ ảnh thẻ; xuất danh sách (chọn trường, Excel hoặc CSV) |
| Sát hạch | `/exams` | Kỳ sát hạch và thi tại trường, hai phần lý thuyết và sa hình, lần thi, tỷ lệ đậu; nhập kết quả từ Excel/CSV, xuất Excel |
| Báo cáo | `/reports` | Biểu đồ đăng ký mới, lưu lượng, khoá chờ khai giảng, tỷ lệ đậu, giới tính, độ tuổi, tỉnh thành |
| Người dùng | `/users` | Tài khoản, vai trò, khoá/mở khoá, đặt lại mật khẩu (chỉ quản trị) |

Các phân hệ Giáo viên, Xe, Thu chi và Liên thông với Cục Đường bộ đã được gỡ khỏi mã và cơ sở dữ liệu (migration `0006_remove_hidden_modules`). Cổng liên thông của Cục chỉ nhận các hạng ô tô nên không áp dụng cho A1, A.

## Kiểm tra và test

```bash
npx tsc --noEmit
npx eslint src scripts tests
npm test
npx next build
```

`npm test` chạy test tự động cho phần logic thuần trong `tests/` (ngày tháng, đọc CSV, khôi phục số 0 đầu, quy tắc kiểm tra hồ sơ, tính đậu/rớt). Giao diện, phân quyền và các luồng nhập/xuất hiện chưa có test tự động, phải thử tay trên trình duyệt.

## Bảo mật

- Đăng nhập sai 10 lần trong 15 phút thì tên đăng nhập đó bị tạm khoá 15 phút.
- Đổi mật khẩu hoặc khoá tài khoản làm mọi phiên đăng nhập cũ của tài khoản mất hiệu lực ngay.
- Mọi thao tác ghi kiểm tra quyền và phạm vi hạng ở máy chủ; id nhận từ trình duyệt được tra qua `src/lib/guards.ts`.
- Cơ sở dữ liệu chạy với múi giờ `Asia/Ho_Chi_Minh` cho mọi phiên kết nối.

## Lưu ý

- **Tìm kiếm:** họ tên được lưu thêm dạng không dấu (`name_search`) với index GIN trigram kết hợp `course_id`; số điện thoại tìm theo tiền tố; số căn cước tìm chính xác; `HV…` tìm theo mã. Phân trang bằng con trỏ, không dùng `OFFSET`.
- **Số căn cước** được mã hoá AES-256-GCM bằng `APP_SECRET`, kèm HMAC để tra cứu. Đổi `APP_SECRET` sau khi có dữ liệu sẽ không giải mã được.
- **Ảnh** nằm trong `uploads/` (không đưa vào git), chỉ đọc được qua `/api/files/:id` khi đã đăng nhập. Cần sao lưu thư mục này cùng với cơ sở dữ liệu.
- **Vai trò:** Quản trị (thêm quản lý người dùng), Nhân viên (thêm/sửa/xoá), Chỉ xem.
- **Hạng GPLX** (tuổi tối thiểu, thời hạn) nằm trong bảng `license_classes`; thời hạn giấy khám sức khoẻ đặt bằng `HEALTH_CERT_VALID_MONTHS`. Đối chiếu văn bản pháp luật hiện hành trước khi dùng chính thức.
# driver_managment
