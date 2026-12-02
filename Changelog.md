# Changelog — Wiki.js Fork

Ghi nhận tất cả thay đổi custom từ bản gốc Wiki.js v2. Phiên bản xếp theo thứ tự mới nhất trên cùng.

---

## [v26.12.02.1525] — 2026-12-02
### Sửa lỗi
- **Mention trong comment lúc là link lúc là chữ thường**: nguyên nhân là `server/helpers/mentionParser.js` dùng regex tham lam cho phép tên có khoảng trắng, nên `@User2 hi` bị đọc thành tên "User2 hi" (không tồn tại) và để nguyên chữ thường; chỉ khi mention nằm cuối dòng/cuối comment mới thành link. Ngoài ra sửa comment (`update`) không xử lý mention nên mất link. Parser mới thử các tiền tố theo ranh giới từ (tối đa 5 từ), tra DB một lần và lấy tên khớp dài nhất; hỗ trợ tên có dấu cách/Unicode, không phân biệt hoa thường, bỏ qua mention trong code. Mention được render bằng plugin markdown-it (HTML luôn tắt, escape tên) thay vì chèn HTML thô.
### Tính năng
- **Popup thông tin user khi click mention**: click (hoặc Enter/Space) vào `@user` trong comment mở popup gồm avatar, tên, chức danh, địa điểm, ngày tham gia. GraphQL mới `comments.mentionUser(id)` (`@auth` read:comments, rate limit 60/phút) chỉ trả `id, name, jobTitle, location, createdAt`, không trả email. User không tồn tại/Guest/không hoạt động → popup "Không tìm thấy". Hỗ trợ giao diện sáng/tối và màn hình nhỏ.
- **Siết quyền popup**: `comments.mentionUser` trả `null` cho khách/chưa đăng nhập và chỉ trả user thực sự xuất hiện trong một comment (là tác giả, được mention hoặc tên xuất hiện dạng `@tên`), để không dò danh bạ theo id. Popup bỏ kết quả cũ khi click liên tiếp và tự đóng khi cuộn trang.
- Comment cũ chưa có markup mention được render lại khi tải danh sách (không ghi DB). Không đổi schema cache trang, không cần xóa `data/cache`.
---

## [v26.12.02.1447] — 2026-12-02
### Cải tiến
- **Admin > Pages mở thẳng bài viết**: click tiêu đề bài trong `admin-pages.vue` mở URL bài viết (`/en/<path>`) ở tab mới thay vì màn hình Page Detail. Thêm nút icon bánh răng cạnh nút sửa tiêu đề để vào Page Detail khi cần. Checkbox, sửa tiêu đề/trạng thái inline và bulk action không bị ảnh hưởng.
- **Nút duyệt bài tiếng Anh**: hai nút trên thanh duyệt ở `page.vue` đổi nhãn thành "Approve" và "Reject". Các nhãn khác (dialog từ chối, lịch sử, gửi lại) giữ nguyên. Không đổi quyền/API.
---
## [v26.12.02.1236] — 2026-12-02
### Cải tiến
- **Giao diện duyệt bài (Approval UI)**: thiết kế lại trạng thái, Duyệt/Từ chối, Gửi lại, lịch sử duyệt trong page.vue. Trạng thái dạng pill (Chờ duyệt / Bị từ chối), thanh hành động bo tròn kèm lý do từ chối, nút lịch sử dạng icon, dialog từ chối và lịch sử (timeline) mới, thông báo cho Member đồng bộ style. Chỉ đổi giao diện, không đổi quyền/API.

---
## [v26.12.01.1700] — 2026-12-01
### Tính năng mới
- **Member xem bài đang pending**: Người dùng đã đăng nhập (không phải Guest) xem được bài `pending`, kèm banner cảnh báo "Bài viết chưa hoàn chỉnh, thông tin có thể không chính xác". Bài `rejected` vẫn chỉ author/creator/người duyệt xem được.
- **Lý do reject bắt buộc**: Server từ chối `reject`/`bulkReject` khi lý do rỗng hoặc chỉ có khoảng trắng; người viết bài thấy lý do trên bài, trong thông báo và trong lịch sử.
- **Gửi lại để duyệt**: Người tạo bài `rejected` bấm "Gửi lại để duyệt" (mutation `pages.requestPending`) để chuyển về `pending`; người duyệt nhận thông báo `page_resubmitted` (in-app + email).
- **Lịch sử duyệt**: Bảng `pageApprovalHistory` (migration `2.5.209.js`) ghi thời gian + người thao tác + hành động (submitted, auto_approved, approved, rejected, resubmitted, set_pending, edited_pending). Xem qua dialog "Lịch sử duyệt" trên bài (approver, admin, người tạo) và khối "Nhật ký duyệt bài" ở `/a/approval`.
- **Công tắc cấu hình trong admin**: `/a/approval` thêm công tắc tổng và 5 công tắc con (Member xem pending, bắt buộc lý do reject, cho phép gửi lại, ghi lịch sử, thông báo khi gửi lại). Mặc định bật; tắt công tắc tổng để quay về hành vi cũ.
- **Refactor**: Logic quyền xem theo trạng thái duyệt gom vào `server/helpers/approvalConfig.js`.
---
## [v26.11.06.1152] — 2026-11-06

### Tính năng mới

- **Người dùng xem câu hỏi của nhau**: Người đã đăng nhập xem được câu hỏi của mọi người ở Dashboard (tab "Tất cả câu hỏi" / "Của tôi"), trang mới `/support/all` (tìm kiếm, lọc theo danh mục và trạng thái, phân trang 15 dòng) và trang xem chi tiết chỉ đọc `/support/q/<id>` (câu hỏi + trao đổi, không có ô trả lời). Sidebar thêm mục "Tất cả câu hỏi".
- **Riêng tư**: Danh sách chung KHÔNG trả về mã tra cứu (mã này dùng để trả lời/sửa phản hồi nên là "chìa khóa"), người gửi, thông tin liên hệ, cờ ẩn danh và file đính kèm. Phản hồi chỉ hiện nhãn chung "Đội hỗ trợ" / "Người gửi". Khách chưa đăng nhập không xem được. Query mới `support.publicTickets`, `support.publicTicket`.
- **Admin kiểm soát hiển thị**: Cài đặt "Người dùng được xem câu hỏi của nhau" trong `/a/support` → Cấu hình: Tất cả (mặc định) / Chỉ câu đã được phản hồi / Tắt. Từng ticket có thể "Ẩn khỏi danh sách chung" (công tắc trong chi tiết ticket, biểu tượng mắt gạch ở danh sách). Thêm migration `2.5.208.js` (cột `isHidden`) và mutation `setTicketHidden`.

---

## [v26.11.06.1034] — 2026-11-06

### Giao diện & UX

- **Bỏ hàng nút trùng sidebar**: Trang `/support` không còn hàng nút Đặt câu hỏi / Dashboard / Câu hỏi của tôi / Tra cứu theo mã ở đầu trang (đã có trong menu sidebar).
- **Dashboard người dùng gọn hơn**: Bỏ khối "Theo danh mục" (đã có trong sidebar). Dashboard gồm thẻ thống kê và danh sách ticket rộng toàn chiều ngang (10 câu gần nhất, nút "Xem tất cả (N)" khi còn nhiều hơn).

---

## [v26.11.06.1025] — 2026-11-06

### Giao diện & UX

- **Dashboard hiển thị câu hỏi gần đây dạng list view**: Mỗi dòng gồm tiêu đề, một đoạn nội dung (tối đa 2 dòng), mã câu hỏi, danh mục, ngày gửi và trạng thái. Áp dụng cho Dashboard người dùng (`/support/dashboard`, 6 câu gần nhất, thêm nút "Xem tất cả") và Dashboard admin (`/a/support-dashboard`). Thêm trường `excerpt` (nội dung rút gọn một dòng, tối đa 200 ký tự) vào `SupportTicket` để không phải tải toàn bộ nội dung.

---

## [v26.11.06.0942] — 2026-11-06

### Tính năng mới

- **Menu Hỏi đáp & Hỗ trợ cho người dùng**: Sidebar trang `/support` có menu riêng phía trên cây điều hướng wiki: Đặt câu hỏi, Dashboard, Câu hỏi của tôi (kèm số lượng), từng danh mục (kèm số lượng), Tra cứu theo mã, và "Quản trị Hỏi đáp" cho staff. Trang mới `/support/dashboard` (thẻ thống kê theo trạng thái, theo danh mục, câu hỏi gần đây) và `/support/tickets?type=&status=` (lọc theo danh mục/trạng thái, đồng bộ lên URL). Chỉ hiển thị câu hỏi của chính người dùng.
- **"Câu hỏi của tôi" cho cả người chưa đăng nhập / câu hỏi ẩn danh**: mã tra cứu của các câu hỏi đã gửi hoặc đã mở xem được lưu trong localStorage của trình duyệt (`support-my-codes`, tối đa 50) rồi nạp qua query mới `support.ticketsByCodes` (public, tối đa 50 mã, mã sai bị bỏ qua). Ticket ẩn danh vẫn không gắn với tài khoản.

### Sửa lỗi

- **Bài bị reject vẫn hiện "Approved by"**: `rejectPage` lưu người từ chối vào cột `approvedBy` nên giao diện luôn ghi "Approved by". Nay thẻ tác giả ở `page.vue` chọn nhãn theo `approvalStatus`: `rejected` → "Rejected by" (icon đỏ), `approved` → "Approved by", `pending` → không hiển thị. Thêm key i18n `common:page.rejectedBy`.

---

## [v26.11.06.0919] — 2026-11-06

### Tính năng mới

- **Dashboard Hỏi đáp & Hỗ trợ**: Trang `/a/support-dashboard` với thẻ thống kê (tổng, Mới, Đang xử lý, Đã phản hồi, Đã đóng, quá 24h chưa phản hồi, ẩn danh), thống kê theo danh mục, biểu đồ 7 ngày gần đây, danh sách câu hỏi mới nhất. Click thẻ/danh mục/câu hỏi để chuyển thẳng tới danh sách đã lọc hoặc mở ticket. Thêm query `support.stats`.
- **Sidebar admin theo danh mục**: Mục "Hỏi đáp & Hỗ trợ" thành nhóm mở rộng gồm Dashboard, Tất cả câu hỏi và từng danh mục (Thông tin, Quy trình, Hướng dẫn, ...). Danh sách câu hỏi lọc theo `?type=` và `?status=` trên URL, có thêm ô chọn danh mục và ô tìm theo mã/tiêu đề.
- **Editor cho phản hồi**: Ô trả lời (admin và người gửi) dùng editor Markdown có toolbar (in đậm/nghiêng, code, khối mã, danh sách, trích dẫn, liên kết), xem trước, Ctrl+Enter để gửi. Phản hồi hiển thị đã render Markdown (HTML thô bị escape, ảnh bị chặn).
- **Sửa phản hồi**: Admin sửa được phản hồi của đội hỗ trợ, người gửi (qua mã tra cứu) sửa được phản hồi của chính mình, hiển thị "(đã chỉnh sửa)". Thêm migration `2.5.207.js` (cột `editedAt`), mutation `editReply`, `editReplyByCode`.

### Giao diện & UX

- **Ô trả lời tự giãn**: Ô trả lời trong admin tự tăng chiều cao theo số dòng (tối đa 280px rồi cuộn), nằm dưới vùng trao đổi thay vì cạnh nút.
- **Nút Browse by tag**: Bỏ khỏi thanh header, chuyển vào menu tài khoản (avatar).

### Sửa lỗi

- **Ẩn danh triệt để**: Phản hồi tiếp theo của người gửi trên ticket ẩn danh không còn lưu `authorId` dù đang đăng nhập.

---

## [v26.10.30.1547] — 2026-10-30

### Tính năng mới

- **Thông báo trong wiki cho câu hỏi hỗ trợ mới**: Ngoài email, khi có câu hỏi mới ở kênh Hỏi đáp & Hỗ trợ, hệ thống tạo thông báo (chuông) trong wiki cho thành viên các nhóm được cấu hình (mặc định Administrators, chọn thêm nhóm khác được). Click thông báo → mở thẳng trang admin Hỏi đáp và tự động bung chi tiết ticket đó (`/a/support?ticket=<id>`). Thêm config `notifyInApp`/`notifyGroups`, type thông báo `support_new` mang `ticketId`/`ticketCode`.

### Giao diện & UX

- **Hỏi đáp & Hỗ trợ — nút ẩn danh**: Form gửi câu hỏi thêm checkbox "Gửi ẩn danh" — khi tích thì không lưu/không hiển thị danh tính người gửi, kể cả khi đang đăng nhập (trước đây user đăng nhập luôn bị gán tên).
- **Menu admin**: Dời "Hỏi đáp & Hỗ trợ" và "Approval Email" lên đầu, ngay dưới Dashboard.
- **Quick Create — cây chọn thư mục mượt hơn (sửa dứt điểm)**: Bỏ `activatable` của treeview (gây tranh chấp click), click toàn bộ dòng để chọn, so khớp theo `path` thay vì tham chiếu object (hết lệch sau lazy-load), highlight + hover mượt. Khắc phục lỗi "lúc chọn được lúc không".

---

## [v26.10.29.0908] — 2026-10-29

### Tính năng mới

- **Kênh Hỏi đáp & Hỗ trợ (Q&A/Support)**: Kênh tiếp nhận và trả lời câu hỏi hoàn toàn trong wiki. Người dùng gửi câu hỏi qua form `/support` (loại câu hỏi nhiều lựa chọn, tiêu đề, nội dung chi tiết, hệ thống liên quan, đính kèm file ≤10MB). Hỗ trợ **gửi ẩn danh** (không điền liên hệ → không lưu/không hiển thị người gửi), kèm **mã tra cứu** (SP-XXXXXXXX) để theo dõi lại. Luồng trao đổi 2 chiều (staff trả lời, người gửi phản hồi tiếp). Trang admin `/a/support` quản lý toàn bộ ticket (lọc trạng thái, xem chi tiết, trả lời, đổi trạng thái). Gửi email cho team khi có câu hỏi mới và cho người gửi khi được phản hồi (tùy chỉnh). Thêm migration `2.5.206.js` (bảng `supportTickets`, `supportTicketReplies`), models, GraphQL `support` query/mutation, controller upload/download file ẩn danh, `support-page.vue`, `admin-support.vue`, `supportMailer.js`.
- **Hiển thị log tác giả & người duyệt trên bài viết**: Sidebar bài viết hiển thị thêm **Người tạo** (creator) và **Người duyệt** (approver) + thời gian duyệt, bên cạnh "Last edited by". Dữ liệu `creatorName`/`approverName`/`approvedAt` được thêm vào query DB, cache schema, pug view và props `page.vue`.

### Giao diện & UX

- **Chỉnh màu bảng trong trình soạn thảo**: Bật `TableProperties` + `TableCellProperties` cho CKEditor — cho phép đặt màu nền và màu viền cho cả bảng lẫn từng ô, kèm bảng màu gợi ý. CSS đảm bảo màu người dùng chọn hiển thị đúng cả trong editor lẫn trang xem bài.

---

## [v26.10.26.1623] — 2026-10-26

### Tính năng mới

- **Email thông báo quy trình duyệt bài**: Hệ thống tự gửi email theo 3 sự kiện: (1) bài mới chờ duyệt → gửi người duyệt, CC người gửi; (2) bài được duyệt → gửi toàn team + người gửi; (3) bài bị từ chối → gửi người gửi. Cấu hình tùy chỉnh tại Admin → Approval Email (bật/tắt, danh sách email người duyệt, email toàn team, bật/tắt thông báo team/người gửi). Thêm `server/helpers/approvalMailer.js`, template `approval-notification.html`, GraphQL `approval` query/mutation, trang `admin-approval.vue`.

### Giao diện & UX

- **Quick Create tree mượt hơn**: Click toàn bộ row để chọn thư mục (không chỉ text), highlight folder đang chọn + icon check, hiển thị "Save location" rõ ràng, hover feedback, transition mượt.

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
