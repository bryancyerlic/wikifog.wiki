# Changelog — Wiki.js Fork

Ghi nhận tất cả thay đổi custom từ bản gốc Wiki.js v2.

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

## [Unreleased] — 2026-06-30

### Giao diện & UX

- **Admin Pages redesign**: Viết lại hoàn toàn giao diện trang Pages trong Admin. Layout card-based hiện đại lấy cảm hứng từ Browse Page — mỗi page hiện dạng card row với icon, title (link click vào edit), path, author, date, locale, tags, status chip. Hover highlight, select checkbox.
- **Admin Pages — inline edit**: Click pencil icon chỉnh title trực tiếp, click status chip đổi approval status (approved/pending/rejected) — không cần mở page detail.
- **Admin Pages — sort bar**: Nút toggle sort theo Title, Path, Author, Created, Updated. Mũi tên ASC/DESC rõ ràng.
- **Admin Pages — pagination cải thiện**: Component v-pagination với page numbers, chọn items per page (10/20/50/100), label "x-y of total".
- **Admin Pages — path prefix filter**: Text field filter theo path prefix (VD: `public/` chỉ hiện pages trong folder đó).
- **Admin Pages — CSV export**: Nút Export CSV xuất danh sách pages hiện tại (ID, Title, Path, Locale, Author, Status, Published, Tags, Created, Updated).

### Tính năng mới

- **Bulk Move pages**: Dialog nhập destination path → di chuyển nhiều pages cùng lúc. GraphQL mutation `bulkMove`.
- **Bulk Set Tags**: Dialog chọn tags + mode (Replace/Append) → gán tags hàng loạt cho pages đã chọn. GraphQL mutation `bulkSetTags`.
- **Author Name trong Admin Pages**: Hiện tên author trực tiếp trong danh sách pages (join users table). Sort by author name.

## [Unreleased] — 2026-06-28

### Giao diện & UX

- **Admin Sidebar thu nhỏ**: Sidebar admin có nút toggle mini-variant (thu nhỏ chỉ còn icon 68px, mở rộng 300px). State lưu localStorage. Transition mượt 0.2s.
- **Admin Pages — filter nâng cao**: Redesign filter bar kiểu Excel — dropdown buttons compact, active filter chips summary row (close từng chip), advanced panel dạng grid (Author, Tags, 4 Date pickers). Badge đếm active filters. Nút Clear All.

## [v26.08.10.1155] — 2026-08-10

### Tính năng mới

- **Bulk Convert Provider**: Nút "Convert Provider" trong Admin Users — chọn nhiều users → chọn target authentication provider (VD: LDAP) → convert. Tất cả pages/comments được giữ nguyên. System accounts (Guest/Admin) không thể convert. Token bị revoke để user phải đăng nhập lại.
- **Import Page from File**: Trong Quick Create Page dialog, nút "Import from File" cho phép upload .txt/.docx/.pdf/.md/.html → tự extract nội dung + images → tạo page trực tiếp. Images trong DOCX được upload tự động thành wiki assets.
- **System Info chi tiết**: Trang Admin System Info hiển thị CPU model/usage, RAM used/percent, Disk total/used/available với progress bars màu. Uptime. Hỗ trợ cả Windows (dev) và Linux (production).

### Sửa lỗi & Cải thiện

- **Search mở new tab**: Click kết quả search mở page trong tab mới thay vì cùng tab.
- **Production mode fix**: Dockerfile tự set `"dev": false` trong package.json → không hiện banner "DEVELOPMENT VERSION".
- **Locale cache invalidation**: Thêm build timestamp vào i18n localStorage cache key → deploy version mới tự invalidate cache cũ, không cần user xóa thủ công.
- **Backup/Restore fix**: Thêm `postgresql-client` vào Docker image, gọi `pg_dump`/`psql` trực tiếp qua network thay vì `docker exec` (fix lỗi "spawn docker ENOENT").
- **Migration safe**: Tất cả migrations fork dùng `hasTable`/`hasColumn` check trước khi tạo → không lỗi khi restore DB backup.
- **Comment replyTo fix**: Bỏ `replyTo: null` trong insert khi không reply. Migration tự drop NOT NULL constraint trên cột `replyTo`.
- **Convert Provider fix**: `providerId` dùng empty string thay vì null (fix jsonSchema validation).
- **Admin Sidebar mini icons**: Đổi `v-list-item-avatar` sang `v-list-item-icon` để hiện icons khi thu gọn.
- **Page Sidebar mini fix**: Bỏ `v-show` ẩn content + thêm CSS mini-variant hiện icons khi collapsed.

## [Unreleased] — 2026-07-07

### Giao diện & UX

- **Sidebar resizable + collapsible**: Kéo giãn/thu nhỏ sidebar trái và TOC phải bằng handle. Nút toggle ẩn/hiện. State lưu localStorage.
- **Image Lightbox**: Click ảnh trong bài viết → popup fullscreen, scroll zoom in/out (20%-500%), Escape đóng.
- **File Attachment Cards**: File đính kèm hiển thị dạng card đẹp (icon màu theo loại file + tên + dung lượng). Click → mở file trực tiếp.
- **Approval Workflow UI**: Chip status (Pending/Rejected) + nút Approve/Reject inline cùng dòng title. Dialog reject với reason. Toàn bộ text tiếng Anh.
- **Quick Create Page**: Dialog đơn giản (title → auto-slug path + folder tree bên trái). Bỏ editor selector + properties dialog. Vào thẳng Visual Editor.
- **Browse Folder Page**: Route `/browse/<path>` hiển thị danh sách pages trong folder — có sidebar, breadcrumbs, page cards.
- **Path Listing trên Sidebar**: Hiện như link đơn giản, click navigate tới browse page. Hỗ trợ thêm Path Listing làm child item trong Collapsible Group.
- **Editor: Asset link styling**: Links file trong editor hiện dạng card với icon màu (PDF đỏ, Word xanh, Excel xanh lá).
- **Editor: Delete link button**: MutationObserver inject nút trash (đỏ) vào link popup — xóa toàn bộ link+text 1 click.
- **Editor: Code Block improvements**: Enter giữ newlines đúng, bôi đen text → wrap code block, double Enter thoát.
- **Access Denied pages**: Dùng template `unauthorized.pug` có sẵn với message `viewFile`/`downloadFile`.
- **Locale cache giảm**: Client localStorage cache i18n từ 24h xuống 1h.
- **Port đổi**: Web server chạy port 4001.

### Tính năng mới

- **File Upload (mọi loại)**: Drag-drop/paste bất kỳ file (PDF, DOCX, XLSX, TXT...) vào Visual Editor. Ảnh → img tag, file khác → `<a class="is-asset-link">`.
- **File Viewer**: Route `/file-viewer/*` render DOCX (mammoth.js) + XLSX (SheetJS) trực tiếp trên browser. Toolbar hiện tên file + Download (ẩn nếu chỉ view permission).
- **File Preview**: Route `/preview/*` serve file inline (bypass X-Frame-Options). PDF render trong browser.
- **File Access Control**: Per-file permissions (View Only / View+Download) cho user/group cụ thể. Toggle on/off trong Admin Security. Share links có thời hạn + max uses.
- **File Permissions UI**: Nút shield trong editor toolbar → panel hiện tất cả files + permissions. Click file → dialog quản lý quyền + tạo share link.
- **Share Links**: Route `/share/:token` — public access file không cần login. Validate expiry/maxUses. Trang expired đẹp.
- **Scheduled Backup + FTP**: Job tự động backup DB theo lịch (6h/12h/daily/weekly/monthly/yearly). Upload lên FTP server. Admin UI config. Cleanup backups cũ.
- **Backup/Restore via Docker**: `pg_dump`/`psql` chạy qua `docker exec` — không cần tools trên host Windows.
- **Soft Delete / Trash**: Xóa page → chuyển vào trash (isDeleted flag). Admin Utilities → Trash: Restore/Permanent Delete/Empty Trash.
- **Bulk Set Pending**: Admin Pages → chọn pages → nút Pending chuyển status về pending.
- **Notification page_pending**: Thông báo khi page chuyển về pending (icon clock cam).
- **User Avatar Upload**: Profile page upload ảnh (resize 256x256 JPEG via sharp). Hiển thị ở nav-header + comments.
- **Export PDF/DOCX fix**: Dùng `getPageFromDb()` để lấy authorName đúng.
- **Auto-slug path**: Focus path field trong Properties → tự sinh slug từ title (bỏ dấu, lowercase, dashes).
- **Filename timestamp**: Upload file thêm timestamp vào tên (`file_1782112718662.xlsx`) tránh trùng.
- **Comment Code Blocks**: Line numbers, syntax highlighting (12 ngôn ngữ), format đẹp One Dark theme.
- **Comment Avatars**: Hiện ảnh profile user trong comments (fallback initials).

### Fixes

- **sharp module**: Cài `sharp` cho Windows x64.
- **favicon.ico missing**: Webpack dev config `emptyDirSync` xóa assets → thêm `copySync` client/static trước.
- **Path Listing không hiện**: Fix `getTree()` dùng cache khi `cache=false`. Fix path prefix strip leading `/`.
- **Navigation pathListingConfig validation**: JSON schema cho phép `null` type.
- **Approval cache**: Clear page cache khi approve/reject/setPending.
- **Connection pool exhaustion**: Do nhiều hot-reload → restart DB container fix.
- **CKEditor strip HTML**: Attachment card dùng `<a>` tag đơn giản thay vì complex div (CKEditor preserve được).
- **Bulk Move pages**: Fix append page filename vào destination (tránh path collision). Fix giữ `localeCode` gốc khi move (không set NULL).
- **localeCode empty**: Thêm filter `andWhereNot('pages.localeCode', '')` + fallback `'en'` cho pages bị corrupt.
- **Default logo offline**: Đổi từ external URL sang local file để hoạt động offline.
- **Comment code block Enter**: Fix Enter key trong `<pre>` insert `\n` đúng (walk parent chain thủ công).
- **Comment selection to code block**: Bôi đen text → wrap code block giữ newlines (clone DOM fragment).

### Database Migrations

- `2.5.204.js`: Tạo bảng `assetPermissions` + `assetShareLinks`
- `2.5.205.js`: Thêm `isDeleted`, `deletedAt`, `deletedBy` vào bảng `pages`

### Cấu hình

- Port: 4001 (config.yml) — production dùng port 80
- Docker DB: PostgreSQL 15 via docker-compose.dev.yml
- Node.js: v24 (nvm)
- Package: basic-ftp (cho scheduled backup)
- Logo mặc định: `/_assets/svg/logo-wikijs.svg` (local, không cần internet)
- Locale: chỉ dùng `en` — hardcode trong tất cả operations
- Footer version: `vYY.MM.DD.HHmm` (cập nhật mỗi lần deploy)