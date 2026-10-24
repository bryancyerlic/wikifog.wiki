# Changelog — Wiki.js Fork

Ghi nhận tất cả thay đổi custom từ bản gốc Wiki.js v2. Phiên bản xếp theo thứ tự mới nhất trên cùng.

---

## [v26.10.24.1502] — 2026-10-24

### Giao diện & UX

- **Quick Create — tree chọn thư mục**: Bỏ `open-on-click` ở cây thư mục. Giờ bấm mũi tên để mở thư mục con (không điền Path), bấm tên thư mục để chọn nơi lưu. Tách rõ 2 hành động, tránh nhầm lẫn.

### Sửa lỗi

- **Setup wizard finalize**: Sửa `visibilityGroups: null` → `[]` trong `server/setup.js` (navigation mặc định) — fix lỗi finalize thất bại khi cài đặt server mới từ đầu (schema yêu cầu array).

### Tài liệu

- Thêm `docs/HUONG-DAN-DEPLOY-CHI-TIET.md` (deploy A-Z, nhiều sơ đồ mermaid), `docs/HUONG-DAN-SU-DUNG.md` (hướng dẫn user+admin), `docs/README.md` (index tài liệu).

---

## [v26.09.12.1429] — 2026-09-12

### Sửa lỗi

- **LDAP login "reading key" (sót)**: Sửa thêm các điểm crash `.key` cho user đã convert provider (local→LDAP) có providerKey bất thường: `user.js single()` resolver thêm default guard, `processProfile` provider.info + autoEnrollGroups an toàn. LDAP callback luôn log full error + stack để chẩn đoán.
- **Export CSV toàn bộ Pages**: Export CSV giờ lấy tất cả pages khớp filter (không chỉ trang đang hiển thị).
- **Path Listing chọn icon**: Path Listing trong admin navigation có thể chọn icon như các mục khác (top-level + child), sidebar render icon custom với fallback.

---

## [v26.08.24.1442] — 2026-08-24

### Sửa lỗi

- **LDAP login "reading key" error**: Sửa lỗi một số user không đăng nhập LDAP được (lỗi `Cannot read properties of undefined (reading 'key')`). Nguyên nhân: LDAP group mapping gặp entry null/malformed. Fix: guard null entries, dùng `_.get` an toàn, wrap try/catch để group mapping không block login. Sửa typo `stategyKey`.
- **Import file images**: Sửa URL ảnh import từ `/_assets/` sai thành `/` đúng — ảnh hiển thị được. MD render sang HTML qua markdown-it. TXT/PDF giữ cấu trúc paragraph/xuống dòng tốt hơn.
- **CSV Export tiếng Việt**: Thêm UTF-8 BOM vào file CSV export → Excel hiển thị tiếng Việt đúng.
- **LDAP login bằng email**: searchFilter tự wrap OR `(|(sAMAccountName={{username}})(mail={{username}}))` — login được bằng cả AD username lẫn email.
- **Convert provider**: `processProfile` match user với providerId null/empty sau khi convert.

---

## [v26.08.10.1155] — 2026-08-10

> Phiên bản production đầu tiên — gộp toàn bộ tính năng fork đã phát triển.

### Tính năng mới — Quản lý nội dung

- **Admin Pages redesign**: Viết lại hoàn toàn giao diện trang Pages trong Admin. Layout card-based hiện đại — mỗi page hiện dạng card row với icon, title (link click vào edit), path, author, date, locale, tags, status chip. Hover highlight, select checkbox.
- **Admin Pages — inline edit**: Click pencil icon chỉnh title trực tiếp, click status chip đổi approval status (approved/pending/rejected).
- **Admin Pages — sort bar**: Sort theo Title, Path, Author, Created, Updated với mũi tên ASC/DESC.
- **Admin Pages — pagination**: Component v-pagination, chọn items per page (10/20/50/100), label "x-y of total".
- **Admin Pages — filter nâng cao**: Filter bar kiểu Excel — dropdown compact, active filter chips, advanced panel (Author, Tags, 4 Date pickers), badge đếm filter, nút Clear All. Filter theo path prefix.
- **Admin Pages — CSV export**: Xuất danh sách pages (ID, Title, Path, Locale, Author, Status, Published, Tags, Created, Updated).
- **Bulk Move pages**: Di chuyển nhiều pages cùng lúc (GraphQL `bulkMove`).
- **Bulk Set Tags**: Gán tags hàng loạt (Replace/Append) cho pages đã chọn.
- **Bulk Set Pending**: Chuyển status nhiều pages về pending.
- **Author Name**: Hiện tên author trong danh sách pages, sort theo author.
- **Soft Delete / Trash**: Xóa page → chuyển vào trash. Admin Utilities → Trash: Restore / Permanent Delete / Empty Trash.

### Tính năng mới — Tạo & soạn thảo

- **Quick Create Page**: Dialog đơn giản (title → auto-slug path + folder tree). Bỏ editor selector + properties dialog, vào thẳng Visual Editor.
- **Import Page from File**: Upload .txt/.docx/.pdf/.md/.html → tự extract nội dung + images → tạo page trực tiếp. Images trong DOCX upload tự động thành wiki assets.
- **Auto-slug path**: Focus path field → tự sinh slug từ title (bỏ dấu, lowercase, dashes).
- **Editor: Asset link styling**: Links file hiện dạng card với icon màu (PDF đỏ, Word xanh, Excel xanh lá).
- **Editor: Delete link button**: Nút trash đỏ trong link popup — xóa link+text 1 click.
- **Editor: Code Block**: Enter giữ newlines đúng, bôi đen → wrap code block, double Enter thoát.

### Tính năng mới — File & Media

- **File Upload (mọi loại)**: Drag-drop/paste bất kỳ file vào Visual Editor. Ảnh → img, file khác → `<a class="is-asset-link">`.
- **File Viewer**: Route `/file-viewer/*` render DOCX (mammoth.js) + XLSX (SheetJS) trực tiếp trên browser.
- **File Preview**: Route `/preview/*` serve file inline. PDF render trong browser.
- **File Access Control**: Per-file permissions (View Only / View+Download) cho user/group. Toggle trong Admin Security.
- **File Permissions UI**: Nút shield trong editor toolbar → panel quản lý quyền + tạo share link.
- **Share Links**: Route `/share/:token` — truy cập file không cần login, có thời hạn + max uses.
- **Image Lightbox**: Click ảnh → popup fullscreen, scroll zoom (20%-500%), Escape đóng.
- **File Attachment Cards**: File đính kèm hiển thị card (icon màu + tên + dung lượng).
- **Filename timestamp**: Upload file thêm timestamp vào tên tránh trùng.

### Tính năng mới — Workflow & Users

- **Approval Workflow UI**: Chip status + nút Approve/Reject inline cùng dòng title. Dialog reject với reason.
- **Notification page_pending**: Thông báo khi page chuyển về pending (icon clock cam).
- **Bulk Convert Provider**: Admin Users → chọn nhiều users → convert sang provider khác (VD LDAP). Giữ nguyên pages/comments. Không convert được system accounts. Token bị revoke.
- **User Avatar Upload**: Profile upload ảnh (resize 256x256 JPEG). Hiển thị ở nav-header + comments.

### Tính năng mới — Điều hướng & Giao diện

- **Browse Folder Page**: Route `/browse/<path>` — danh sách pages trong folder, có sidebar, breadcrumbs, page cards.
- **Path Listing trên Sidebar**: Hiện như link, click navigate tới browse page. Hỗ trợ làm child trong Collapsible Group.
- **Sidebar resizable + collapsible**: Kéo giãn/thu nhỏ sidebar trái và TOC phải. Nút toggle, state lưu localStorage.
- **Admin Sidebar thu nhỏ**: Toggle mini-variant (68px ↔ 300px), state lưu localStorage.
- **System Info chi tiết**: CPU model/usage, RAM, Disk, Uptime với progress bars màu. Hỗ trợ Windows + Linux.

### Tính năng mới — Bình luận

- **Comment Code Blocks**: Line numbers, syntax highlighting 12 ngôn ngữ, theme One Dark.
- **Comment Avatars**: Hiện ảnh profile user (fallback initials).

### Tính năng mới — Backup

- **Scheduled Backup + FTP**: Job tự backup DB theo lịch (6h/12h/daily/weekly/monthly). Upload FTP. Admin UI config. Cleanup backup cũ.
- **Backup/Restore via Docker**: `pg_dump`/`psql` chạy qua `docker exec`.

### Sửa lỗi & Cải thiện

- **Search mở new tab**: Click kết quả search mở page trong tab mới.
- **Production mode fix**: Dockerfile tự set `"dev": false` → không hiện banner "DEVELOPMENT VERSION".
- **Locale cache invalidation**: Thêm build timestamp vào i18n localStorage cache key → deploy version mới tự invalidate cache.
- **Backup/Restore fix**: Thêm `postgresql-client` vào Docker image, gọi `pg_dump`/`psql` trực tiếp qua network (fix "spawn docker ENOENT").
- **Migration safe**: Tất cả migrations fork dùng `hasTable`/`hasColumn` check → không lỗi khi restore DB backup.
- **Comment replyTo fix**: Bỏ `replyTo: null` khi không reply. Migration tự drop NOT NULL constraint.
- **Convert Provider fix**: `providerId` dùng empty string thay vì null (fix jsonSchema validation).
- **Admin Sidebar mini icons**: Đổi `v-list-item-avatar` → `v-list-item-icon` để hiện icons khi thu gọn.
- **Page Sidebar mini fix**: Bỏ `v-show` ẩn content + CSS mini-variant hiện icons khi collapsed.
- **Access Denied pages**: Dùng template `unauthorized.pug` với message `viewFile`/`downloadFile`.
- **Export PDF/DOCX fix**: Dùng `getPageFromDb()` để lấy authorName đúng.
- **sharp module**: Cài `sharp` cho Windows x64.
- **favicon.ico missing**: Webpack dev thêm `copySync` client/static trước `emptyDirSync`.
- **Path Listing không hiện**: Fix `getTree()` dùng cache khi `cache=false`. Fix path prefix strip leading `/`.
- **Navigation pathListingConfig validation**: JSON schema cho phép `null` type.
- **Approval cache**: Clear page cache khi approve/reject/setPending.
- **CKEditor strip HTML**: Attachment card dùng `<a>` tag đơn giản (CKEditor preserve được).
- **Bulk Move pages fix**: Append page filename vào destination (tránh collision). Giữ `localeCode` gốc khi move.
- **localeCode empty**: Thêm filter `andWhereNot('pages.localeCode', '')` + fallback `'en'`.
- **Default logo offline**: Đổi external URL sang local file để hoạt động offline.
- **Locale cache giảm**: Client localStorage cache i18n từ 24h xuống 1h.

### Database Migrations

- `2.5.200.js`: Bảng `commentMentions`, `notifications`, cột `replyTo` cho comments
- `2.5.201.js`: Bảng `commentReactions`
- `2.5.204.js`: Bảng `assetPermissions` + `assetShareLinks`
- `2.5.205.js`: Thêm `isDeleted`, `deletedAt`, `deletedBy` vào bảng `pages`

### Cấu hình

- Port: 4001 (dev) / 80 (production)
- Database: PostgreSQL 15
- Node.js: v24 (nvm)
- Logo mặc định: `/_assets/svg/logo-wikijs.svg` (local, không cần internet)
- Locale: chỉ dùng `en`
- Footer version: `vYY.MM.DD.HHmm` (cập nhật mỗi lần deploy)

### Tài liệu

- `docs/MIGRATION-GUIDE.md` — Hướng dẫn migrate từ Wiki.js stable sang fork
- `docs/DEPLOY-ORACLE-LINUX-OFFLINE.md` — Deploy lên Oracle Linux không có internet
- `docs/CONVERT-USERS-LOCAL-TO-LDAP.md` — Chuyển users từ Local sang LDAP

---

## Ghi chú phát triển

- Mỗi khi có thay đổi mới → cập nhật file này
- Comment trong code viết tiếng Anh
- Tên biến/hàm/class tiếng Anh
- File `.md` viết tiếng Việt
