# Changelog — Wiki.js Fork

Ghi nhận các thay đổi custom từ bản gốc Wiki.js v2. Sắp xếp **theo ngày, mới nhất trên cùng**. Mỗi ngày là một mục, liệt kê các phiên bản (`vYY.MM.DD.HHmm`) phát hành trong ngày đó.

## Mẫu ghi một ngày

Khi thêm thay đổi mới: nếu ngày hôm nay đã có mục thì thêm phiên bản vào dòng "Phiên bản" và gộp bullet vào đúng nhóm; nếu chưa có thì tạo mục mới ngay dưới phần này.

```markdown
## 📅 YYYY-MM-DD

**Phiên bản:** `vYY.MM.DD.HHmm` (mới nhất), `vYY.MM.DD.HHmm`

> ⚠️ **Triển khai:** migration `2.5.xxx.js`; cần xóa `data/cache`; công tắc mới và giá trị mặc định (chỉ ghi khi có)

### ✨ Tính năng mới
- **Tên tính năng**: mô tả ngắn một dòng (`file/route chính`).

### 🎨 Cải tiến
- **Tên**: mô tả ngắn.
### 🐞 Sửa lỗi
- **Tên lỗi**: nguyên nhân → cách sửa.

### 📚 Tài liệu / Khác
- Mô tả ngắn.
```

Quy tắc: mỗi bullet một dòng ngắn; chi tiết file nằm ở mục "Các Tùy chỉnh Fork" trong `.kiro/steering/wiki-fork-conventions.md`; luôn nêu migration, thay đổi cache, công tắc admin (kèm mặc định), bản sửa bảo mật hoặc thay đổi hành vi mặc định trong khối `⚠️ Triển khai`.

---

## 📅 2026-12-02

**Phiên bản:** `v26.12.02.1955` (mới nhất), `v26.12.02.1906`, `v26.12.02.1859`, `v26.12.02.1825`, `v26.12.02.1525`, `v26.12.02.1447`, `v26.12.02.1236`

> ⚠️ **Triển khai:** không đổi schema cache trang, **không cần xóa `data/cache`**. `comments.mentionUser` chỉ trả dữ liệu cho người đã đăng nhập (xem mục Tính năng mới). Mục "Bài viết mới" (`v26.12.02.1825`): không migration, không đổi cache, không thêm công tắc admin. Export PDF trên image Alpine production chưa có Chromium nên có thể vẫn lỗi (cần `apk add chromium` + `PUPPETEER_EXECUTABLE_PATH`, chưa áp dụng). Trang `/recent` chỉ xét 5000 bài mới nhất trong khoảng chọn; khi chạm giới hạn này trang hiển thị cảnh báo màu cam (`truncated`) báo số lượng/số trang có thể chưa đầy đủ. Bản `v26.12.02.1955`: **migration `2.5.210.js`** chuyển mọi user còn múi giờ `America/New_York` (mặc định cũ của upstream) sang `Asia/Ho_Chi_Minh` và đổi mặc định cột `users.timezone` thành `Asia/Ho_Chi_Minh`; giá trị khác (ví dụ `Europe/London`) giữ nguyên; ai cố ý dùng New York phải đặt lại trong hồ sơ. `down()` chỉ trả lại mặc định cột, **không khôi phục được dữ liệu** các dòng đã đổi. Múi giờ nằm trong JWT nên user phải đăng nhập lại hoặc chờ token được cấp mới (sau khi khởi động lại server, token cũ được cấp mới ở request kế tiếp, rồi tải lại trang) mới thấy giờ mới. Không đổi cache, không thêm công tắc admin.

### ✨ Tính năng mới

- **Bài viết mới** (`v26.12.02.1825`): link cố định "Bài viết mới" ở đầu sidebar mở `/recent` (GraphQL `pages.recent`). Lọc theo ngày tạo: 7 ngày, 1/3/6/12 tháng, Tất cả, Tùy chọn (mặc định 3 tháng); tìm theo tiêu đề/mô tả/đường dẫn/nội dung; phân trang 10/20/50. Hiển thị tiêu đề, trạng thái, người gửi, người duyệt/từ chối, ngày viết, ngày duyệt/từ chối. Chỉ trả bài người xem được.
- **Popup thông tin user khi click mention** (`v26.12.02.1525`): click (hoặc Enter/Space) vào `@user` trong comment mở popup avatar, tên, chức danh, địa điểm, ngày tham gia. GraphQL mới `comments.mentionUser(id)` (`@auth` read:comments, rate limit 60/phút) chỉ trả `id, name, jobTitle, location, createdAt`, không trả email. User không tồn tại/Guest/không hoạt động → "Không tìm thấy". Hỗ trợ giao diện sáng/tối và màn hình nhỏ.
- **Siết quyền popup**: `mentionUser` trả `null` cho khách/chưa đăng nhập và chỉ trả user thực sự xuất hiện trong một comment (tác giả, được mention hoặc tên dạng `@tên`) để không dò danh bạ theo id. Popup bỏ kết quả cũ khi click liên tiếp và tự đóng khi cuộn trang.

### 🎨 Cải tiến

- **Admin > Pages mở thẳng bài viết** (`v26.12.02.1447`): click tiêu đề trong `admin-pages.vue` mở `/en/<path>` ở tab mới thay vì Page Detail; thêm nút bánh răng cạnh nút sửa tiêu đề để vào Page Detail. Checkbox, sửa inline và bulk action giữ nguyên.
- **Nút duyệt bài tiếng Anh**: hai nút trên thanh duyệt ở `page.vue` đổi nhãn thành "Approve" và "Reject"; các nhãn khác giữ nguyên, không đổi quyền/API.
- **Giao diện duyệt bài (Approval UI)** (`v26.12.02.1236`): thiết kế lại trong `page.vue`: trạng thái dạng pill (Chờ duyệt / Bị từ chối), thanh hành động bo tròn kèm lý do từ chối, nút lịch sử dạng icon, dialog từ chối và lịch sử (timeline) mới, thông báo cho Member đồng bộ style. Chỉ đổi giao diện, không đổi quyền/API.
- **Bài viết mới: nhãn cột và cảnh báo giới hạn** (`v26.12.02.1906`): tiêu đề cột đổi thành "Người duyệt / từ chối" và "Ngày duyệt / từ chối" nên đúng cho cả bài bị từ chối ở màn hình rộng (màn hình hẹp vẫn hiện nhãn theo trạng thái); client lấy `truncated` và hiện cảnh báo tiếng Việt khi danh sách bị cắt ở 5000 bài.
- **Bỏ nút Edit on GitHub** (`v26.12.02.1825`): gỡ nút khỏi menu bài viết trong `page.vue`.
- Comment cũ chưa có markup mention được render lại khi tải danh sách (không ghi DB).

### 🐞 Sửa lỗi

- **Giờ lệch giữa user và khách** (`v26.12.02.1955`): user đăng nhập dùng múi giờ hồ sơ (mặc định upstream `America/New_York`, chưa ai chỉnh) còn khách dùng múi giờ trình duyệt nên cùng một bài hiện 01:17 và 12:17. Sửa: migration `2.5.210.js` đổi mặc định sang `Asia/Ho_Chi_Minh` (xem khối Triển khai), `server/core/auth.js` (user API) cùng mặc định; `recent-page.vue` dùng `this.$moment` như `| moment` ở các trang khác.
- **Sidebar trái che nội dung trên điện thoại** (`v26.12.02.1955`): `recent-page.vue`, `browse-page.vue`, `support-page.vue` khởi tạo `navShown: true`; khi drawer tạm (temporary) được tạo, Vuetify phát `input(true)` ở lần flush đầu và ghi đè `navShown = false` đặt trong `mounted()`. Sửa: khởi tạo `navShown: !$vuetify.breakpoint.smAndDown`, bỏ đoạn đóng trong `mounted()`. Desktop giữ nguyên.
- **Trang Bài viết mới bị trắng (môi trường dev)** (`v26.12.02.1859`): dev server phục vụ `/_assets/js/app.js` với URL cố định và cache 7 ngày, trình duyệt dùng `app.js` cũ chưa đăng ký `recent-page` nên Vue báo "Unknown custom element: <recent-page>" và không render gì. Sửa: `webpack.dev.js` thêm `?hash` vào script trong `master.pug`, `server/master.js` tắt cache `/_assets` khi chạy dev. Bản production không bị lỗi này (URL đã có `?timestamp`).
- **TOC bị đẩy mất khi bài có code block dài** (`v26.12.02.1825`): cột nội dung `page.vue` thiếu `min-width: 0` nên `<pre>` rộng làm flex-wrap đẩy cột TOC xuống cuối trang; thêm `min-width: 0`.
- **Export PDF/DOCX** (`v26.12.02.1825`): escape tiêu đề/tác giả trong PDF, thêm `<base href>` cho ảnh, tên file UTF-8 trong `Content-Disposition`, DOCX giữ code block, kiểm tra quyền xem theo trạng thái duyệt.
- **Mention trong comment lúc là link lúc là chữ thường** (`v26.12.02.1525`): `server/helpers/mentionParser.js` dùng regex tham lam cho phép tên có khoảng trắng, nên `@User2 hi` bị đọc thành tên "User2 hi" (không tồn tại); chỉ mention ở cuối dòng/comment mới thành link. Sửa `update` comment không xử lý mention nên mất link. Parser mới thử các tiền tố theo ranh giới từ (tối đa 5 từ), tra DB một lần, lấy tên khớp dài nhất; hỗ trợ tên có dấu cách/Unicode, không phân biệt hoa thường, bỏ qua mention trong code. Mention render bằng plugin markdown-it (HTML luôn tắt, escape tên) thay vì chèn HTML thô.

---

## 📅 2026-12-01

**Phiên bản:** `v26.12.01.1700`

> ⚠️ **Triển khai:** migration **`2.5.209.js`** (bảng `pageApprovalHistory`). Công tắc mới trong `/a/approval`: công tắc tổng + 5 công tắc con, **mặc định đều bật**; tắt công tắc tổng để quay về hành vi cũ.

### ✨ Tính năng mới

- **Member xem bài đang pending**: người dùng đã đăng nhập (không phải Guest) xem được bài `pending` kèm banner "Bài viết chưa hoàn chỉnh, thông tin có thể không chính xác". Bài `rejected` vẫn chỉ author/creator/người duyệt xem được.
- **Lý do reject bắt buộc**: server từ chối `reject`/`bulkReject` khi lý do rỗng hoặc chỉ có khoảng trắng; người viết thấy lý do trên bài, trong thông báo và trong lịch sử.
- **Gửi lại để duyệt**: người tạo bài `rejected` bấm "Gửi lại để duyệt" (mutation `pages.requestPending`) để về `pending`; người duyệt nhận thông báo `page_resubmitted` (in-app + email).
- **Lịch sử duyệt**: bảng `pageApprovalHistory` ghi thời gian + người thao tác + hành động (submitted, auto_approved, approved, rejected, resubmitted, set_pending, edited_pending). Xem qua dialog "Lịch sử duyệt" trên bài (approver, admin, người tạo) và khối "Nhật ký duyệt bài" ở `/a/approval`.
- **Công tắc cấu hình trong admin**: `/a/approval` có công tắc tổng và 5 công tắc con (Member xem pending, bắt buộc lý do reject, cho phép gửi lại, ghi lịch sử, thông báo khi gửi lại). Mặc định bật.

### 🎨 Cải tiến

- Refactor: logic quyền xem theo trạng thái duyệt gom vào `server/helpers/approvalConfig.js`.

---

## 📅 2026-11-06

**Phiên bản:** `v26.11.06.1152` (mới nhất), `v26.11.06.1034`, `v26.11.06.1025`, `v26.11.06.0942`, `v26.11.06.0919`

> ⚠️ **Triển khai:** migration **`2.5.207.js`** (cột `supportTicketReplies.editedAt`) và **`2.5.208.js`** (cột `isHidden`). Cài đặt mới "Người dùng được xem câu hỏi của nhau" trong `/a/support`, **mặc định "Tất cả"**. 🔒 Danh sách chung không trả mã tra cứu, người gửi, liên hệ, cờ ẩn danh, file đính kèm (xem bên dưới).

### ✨ Tính năng mới

- **Người dùng xem câu hỏi của nhau** (`v26.11.06.1152`): người đã đăng nhập xem được câu hỏi của mọi người ở Dashboard (tab "Tất cả câu hỏi" / "Của tôi"), trang `/support/all` (tìm kiếm, lọc danh mục/trạng thái, 15 dòng/trang) và trang chi tiết chỉ đọc `/support/q/<id>` (không có ô trả lời). Sidebar thêm mục "Tất cả câu hỏi". Query mới `support.publicTickets`, `support.publicTicket`.
- 🔒 **Riêng tư (bảo mật)**: danh sách chung KHÔNG trả mã tra cứu (mã dùng để trả lời/sửa nên là "chìa khóa"), người gửi, liên hệ, cờ ẩn danh, file đính kèm. Phản hồi chỉ hiện nhãn "Đội hỗ trợ" / "Người gửi". Khách chưa đăng nhập không xem được.
- **Admin kiểm soát hiển thị**: cài đặt trong `/a/support` → Cấu hình: Tất cả (mặc định) / Chỉ câu đã phản hồi / Tắt. Từng ticket có công tắc "Ẩn khỏi danh sách chung" (icon mắt gạch ở danh sách). Mutation `setTicketHidden`.
- **Menu Hỏi đáp & Hỗ trợ cho người dùng** (`v26.11.06.0942`): sidebar `/support` có menu riêng trên cây điều hướng wiki: Đặt câu hỏi, Dashboard, Câu hỏi của tôi (kèm số lượng), từng danh mục (kèm số lượng), Tra cứu theo mã, "Quản trị Hỏi đáp" cho staff. Trang mới `/support/dashboard` (thẻ thống kê theo trạng thái, danh mục, câu hỏi gần đây) và `/support/tickets?type=&status=` (lọc, đồng bộ URL).
- **"Câu hỏi của tôi" cho người chưa đăng nhập / ẩn danh**: mã tra cứu đã gửi hoặc đã mở lưu trong localStorage (`support-my-codes`, tối đa 50), nạp qua query public `support.ticketsByCodes` (tối đa 50 mã, mã sai bị bỏ qua). Ticket ẩn danh vẫn không gắn với tài khoản.
- **Dashboard admin Hỏi đáp** (`v26.11.06.0919`): `/a/support-dashboard` với thẻ thống kê (tổng, Mới, Đang xử lý, Đã phản hồi, Đã đóng, quá 24h chưa phản hồi, ẩn danh), thống kê theo danh mục, biểu đồ 7 ngày, danh sách câu hỏi mới nhất; click để chuyển tới danh sách đã lọc. Query `support.stats`.
- **Sidebar admin theo danh mục**: "Hỏi đáp & Hỗ trợ" thành nhóm mở rộng gồm Dashboard, Tất cả câu hỏi và từng danh mục. Danh sách lọc theo `?type=`/`?status=`, thêm ô chọn danh mục và ô tìm theo mã/tiêu đề.
- **Editor cho phản hồi**: ô trả lời (admin và người gửi) dùng editor Markdown có toolbar (đậm/nghiêng, code, khối mã, danh sách, trích dẫn, liên kết), xem trước, Ctrl+Enter để gửi. HTML thô bị escape, ảnh bị chặn.
- **Sửa phản hồi**: admin sửa phản hồi của đội hỗ trợ, người gửi (qua mã tra cứu) sửa phản hồi của mình, hiển thị "(đã chỉnh sửa)". Mutation `editReply`, `editReplyByCode`.

### 🎨 Cải tiến

- **Bỏ hàng nút trùng sidebar** (`v26.11.06.1034`): `/support` không còn hàng nút Đặt câu hỏi / Dashboard / Câu hỏi của tôi / Tra cứu theo mã ở đầu trang.
- **Dashboard người dùng gọn hơn**: bỏ khối "Theo danh mục"; chỉ còn thẻ thống kê và danh sách ticket toàn chiều ngang (10 câu gần nhất, nút "Xem tất cả (N)").
- **Dashboard dạng list view** (`v26.11.06.1025`): mỗi dòng gồm tiêu đề, đoạn nội dung (tối đa 2 dòng), mã, danh mục, ngày gửi, trạng thái. Áp dụng cho `/support/dashboard` (6 câu gần nhất, ở bản này; sau đó đổi thành 10) và `/a/support-dashboard`. Thêm trường `excerpt` (tối đa 200 ký tự) vào `SupportTicket` để không phải tải toàn bộ nội dung.
- **Ô trả lời tự giãn**: ô trả lời trong admin tự tăng chiều cao (tối đa 280px rồi cuộn), nằm dưới vùng trao đổi.
- **Nút Browse by tag**: bỏ khỏi thanh header, chuyển vào menu tài khoản (avatar).

### 🐞 Sửa lỗi

- **Bài bị reject vẫn hiện "Approved by"** (`v26.11.06.0942`): `rejectPage` lưu người từ chối vào cột `approvedBy` nên giao diện luôn ghi "Approved by". Nay `page.vue` chọn nhãn theo `approvalStatus`: `rejected` → "Rejected by" (icon đỏ), `approved` → "Approved by", `pending` → ẩn. Thêm key i18n `common:page.rejectedBy`.
- **Ẩn danh triệt để** (`v26.11.06.0919`): phản hồi tiếp theo của người gửi trên ticket ẩn danh không còn lưu `authorId` dù đang đăng nhập.

---

## 📅 2026-10-30

**Phiên bản:** `v26.10.30.1547`

> ⚠️ **Triển khai:** config mới `notifyInApp` / `notifyGroups` cho Hỏi đáp (mặc định nhóm Administrators).

### ✨ Tính năng mới

- **Thông báo trong wiki cho câu hỏi hỗ trợ mới**: ngoài email, khi có câu hỏi mới hệ thống tạo thông báo (chuông) cho thành viên các nhóm được cấu hình (mặc định Administrators, chọn thêm nhóm khác được). Click thông báo → mở `/a/support?ticket=<id>` và tự bung chi tiết ticket. Type thông báo `support_new` mang `ticketId`/`ticketCode`.

### 🎨 Cải tiến

- **Hỏi đáp — nút ẩn danh**: form gửi câu hỏi thêm checkbox "Gửi ẩn danh"; khi tích thì không lưu/hiển thị danh tính người gửi, kể cả khi đang đăng nhập (trước đây user đăng nhập luôn bị gán tên).
- **Menu admin**: "Hỏi đáp & Hỗ trợ" và "Approval Email" dời lên đầu, ngay dưới Dashboard.

### 🐞 Sửa lỗi

- **Quick Create — cây chọn thư mục (sửa dứt điểm)**: bỏ `activatable` của treeview (gây tranh chấp click), click toàn dòng để chọn, so khớp theo `path` thay vì tham chiếu object (hết lệch sau lazy-load), thêm highlight + hover. Khắc phục lỗi "lúc chọn được lúc không".

---

## 📅 2026-10-29

**Phiên bản:** `v26.10.29.0908`

> ⚠️ **Triển khai:** migration **`2.5.206.js`** (bảng `supportTickets`, `supportTicketReplies`). **Đổi cache schema** của trang (thêm `approvedBy`/`approverName`/`approvedAt`, `creatorName`): cần **xóa `data/cache`** khi deploy. Kênh Hỏi đáp dùng `WIKI.config.support`.

### ✨ Tính năng mới

- **Kênh Hỏi đáp & Hỗ trợ (Q&A/Support)**: gửi câu hỏi qua form `/support` (loại câu hỏi nhiều lựa chọn, tiêu đề, nội dung, hệ thống liên quan, đính kèm file ≤10MB). Hỗ trợ **gửi ẩn danh** (không điền liên hệ → không lưu/hiển thị người gửi) và **mã tra cứu** `SP-XXXXXXXX`. Trao đổi 2 chiều (staff trả lời, người gửi phản hồi tiếp). Trang admin `/a/support` quản lý ticket (lọc trạng thái, xem chi tiết, trả lời, đổi trạng thái). Email cho team khi có câu hỏi mới và cho người gửi khi được phản hồi (tùy chỉnh). Gồm models, GraphQL `support`, controller upload/download file ẩn danh, `support-page.vue`, `admin-support.vue`, `supportMailer.js`.
- **Log tác giả & người duyệt trên bài viết**: sidebar bài hiển thị **Người tạo** và **Người duyệt** + thời gian duyệt, bên cạnh "Last edited by" (`creatorName`/`approverName`/`approvedAt` thêm vào query DB, cache schema, pug view, props `page.vue`).

### 🎨 Cải tiến

- **Chỉnh màu bảng trong trình soạn thảo**: bật `TableProperties` + `TableCellProperties` cho CKEditor, đặt màu nền/viền cho bảng và từng ô, kèm bảng màu gợi ý; CSS đảm bảo màu hiển thị đúng ở editor và trang xem bài.

---

## 📅 2026-10-26

**Phiên bản:** `v26.10.26.1623`

> ⚠️ **Triển khai:** cấu hình Approval Email tại Admin → Approval Email (`/a/approval`).

### ✨ Tính năng mới

- **Email thông báo quy trình duyệt bài**: gửi theo 3 sự kiện: (1) bài mới chờ duyệt → người duyệt, CC người gửi; (2) bài được duyệt → toàn team + người gửi; (3) bài bị từ chối → người gửi. Cấu hình: bật/tắt, danh sách email người duyệt, email toàn team, bật/tắt thông báo team/người gửi. Gồm `server/helpers/approvalMailer.js`, template `approval-notification.html`, GraphQL `approval`, `admin-approval.vue`.

### 🎨 Cải tiến

- **Quick Create tree mượt hơn**: click cả dòng để chọn thư mục, highlight folder đang chọn + icon check, hiển thị "Save location", hover feedback, transition mượt.

---

## 📅 2026-10-24

**Phiên bản:** `v26.10.24.1502`

### 🎨 Cải tiến

- **Quick Create — tree chọn thư mục**: bỏ `open-on-click`. Bấm mũi tên để mở thư mục con (không điền Path), bấm tên để chọn nơi lưu.

### 🐞 Sửa lỗi

- **Setup wizard finalize**: `visibilityGroups: null` → `[]` trong `server/setup.js` (navigation mặc định); fix finalize thất bại khi cài server mới (schema yêu cầu array).

### 📚 Tài liệu / Khác

- Thêm `docs/HUONG-DAN-DEPLOY-CHI-TIET.md` (deploy A-Z, sơ đồ mermaid), `docs/HUONG-DAN-SU-DUNG.md` (user + admin), `docs/README.md` (index tài liệu).

---

## 📅 2026-09-12

**Phiên bản:** `v26.09.12.1429`

### 🐞 Sửa lỗi

- **LDAP login "reading key" (sót)**: sửa thêm các điểm crash `.key` cho user đã convert provider (local→LDAP) có providerKey bất thường: `user.js single()` thêm default guard; `processProfile` provider.info + autoEnrollGroups an toàn. LDAP callback luôn log full error + stack.
- **Export CSV toàn bộ Pages**: lấy tất cả pages khớp filter, không chỉ trang đang hiển thị.
- **Path Listing chọn icon**: Path Listing trong admin navigation chọn được icon như mục khác (top-level + child); sidebar render icon custom với fallback.

---

## 📅 2026-08-24

**Phiên bản:** `v26.08.24.1442`

### 🐞 Sửa lỗi

- **LDAP login "reading key"**: lỗi `Cannot read properties of undefined (reading 'key')` do LDAP group mapping gặp entry null/malformed. Fix: guard null, dùng `_.get`, wrap try/catch để group mapping không chặn login. Sửa typo `stategyKey`.
- **LDAP login bằng email**: searchFilter tự wrap OR `(|(sAMAccountName={{username}})(mail={{username}}))`; login được bằng cả AD username lẫn email.
- **Convert provider**: `processProfile` match user với providerId null/empty sau khi convert.
- **Import file images**: sửa URL ảnh import từ `/_assets/` sai thành `/`. MD render sang HTML qua markdown-it; TXT/PDF giữ cấu trúc paragraph/xuống dòng tốt hơn.
- **CSV Export tiếng Việt**: thêm UTF-8 BOM để Excel hiển thị đúng.

---

## 📅 2026-08-10

**Phiên bản:** `v26.08.10.1155` — phiên bản production đầu tiên, gộp toàn bộ tính năng fork đã phát triển.

> ⚠️ **Triển khai:** migrations **`2.5.200.js`** (bảng `commentMentions`, `notifications`, cột `replyTo` của comments), **`2.5.201.js`** (bảng `commentReactions`), **`2.5.204.js`** (bảng `assetPermissions`, `assetShareLinks`), **`2.5.205.js`** (`isDeleted`, `deletedAt`, `deletedBy` trong `pages`). Mọi migration fork dùng `hasTable`/`hasColumn` nên không lỗi khi restore DB backup. Cache i18n localStorage có build timestamp (deploy mới tự invalidate) và giảm từ 24h xuống 1h. Dockerfile tự set `"dev": false`; thêm `postgresql-client` vào image.
>
> **Cấu hình:** port 4001 (dev) / 80 (production); PostgreSQL 15; Node.js v24 (nvm); logo mặc định `/_assets/svg/logo-wikijs.svg` (local, không cần internet); locale chỉ dùng `en`; footer version `vYY.MM.DD.HHmm` cập nhật mỗi lần deploy.

### ✨ Tính năng mới

**Quản lý nội dung**

- **Admin Pages redesign**: giao diện card-based; mỗi page là một card row (icon, title, path, author, date, locale, tags, status chip), hover highlight, checkbox chọn.
- **Inline edit**: pencil icon sửa title trực tiếp; click status chip đổi approval status (approved/pending/rejected).
- **Sort bar & pagination**: sort theo Title, Path, Author, Created, Updated (ASC/DESC); `v-pagination`, 10/20/50/100 dòng/trang, label "x-y of total".
- **Filter nâng cao**: dropdown compact, chip filter đang bật, panel nâng cao (Author, Tags, 4 date picker), badge đếm filter, nút Clear All, lọc theo path prefix.
- **CSV export**: ID, Title, Path, Locale, Author, Status, Published, Tags, Created, Updated.
- **Bulk action**: Move (`bulkMove`), Set Tags (Replace/Append), Set Pending.
- **Author Name**: hiện tên author trong danh sách pages, sort theo author.
- **Soft Delete / Trash**: xóa page → vào trash; Admin Utilities → Trash: Restore / Permanent Delete / Empty Trash.

**Tạo & soạn thảo**

- **Quick Create Page**: dialog đơn giản (title → auto-slug path + folder tree), bỏ editor selector + properties dialog, vào thẳng Visual Editor.
- **Import Page from File**: upload .txt/.docx/.pdf/.md/.html → extract nội dung + ảnh → tạo page; ảnh trong DOCX thành wiki assets.
- **Auto-slug path**: focus path field → sinh slug từ title (bỏ dấu, lowercase, dashes).
- **Editor**: asset link dạng card có icon màu (PDF đỏ, Word xanh, Excel xanh lá); nút trash đỏ trong link popup xóa link+text 1 click; Code Block giữ newline, bôi đen để wrap, double Enter để thoát.

**File & Media**

- **File Upload (mọi loại)**: drag-drop/paste vào Visual Editor; ảnh → img, file khác → `<a class="is-asset-link">`; thêm timestamp vào tên file tránh trùng.
- **File Viewer / Preview**: `/file-viewer/*` render DOCX (mammoth.js) + XLSX (SheetJS) trên browser; `/preview/*` serve inline (PDF render trong browser).
- **File Access Control**: quyền per-file (View Only / View+Download) cho user/group, bật/tắt trong Admin Security. Nút shield trong toolbar editor mở panel quản lý quyền + tạo share link.
- **Share Links**: `/share/:token`, truy cập không cần login, có thời hạn + max uses.
- **Image Lightbox**: click ảnh → popup fullscreen, scroll zoom 20%-500%, Escape đóng.
- **File Attachment Cards**: card file đính kèm (icon màu + tên + dung lượng).

**Workflow & Users**

- **Approval Workflow UI**: chip status + nút Approve/Reject inline cùng dòng title; dialog reject có lý do.
- **Notification page_pending**: thông báo khi page về pending (icon clock cam).
- **Bulk Convert Provider**: Admin Users → chọn nhiều user → convert provider (VD LDAP); giữ pages/comments, revoke token; không convert system accounts.
- **User Avatar Upload**: upload ảnh profile (resize 256x256 JPEG), hiển thị ở nav-header + comments.

**Điều hướng & Giao diện**

- **Browse Folder Page**: `/browse/<path>`: danh sách pages trong folder, có sidebar, breadcrumbs, page cards.
- **Path Listing trên Sidebar**: hiện như link tới browse page; làm child được trong Collapsible Group.
- **Sidebar resizable + collapsible**: kéo giãn/thu nhỏ sidebar trái và TOC phải, nút toggle, lưu localStorage.
- **Admin Sidebar thu nhỏ**: mini-variant 68px ↔ 300px, lưu localStorage.
- **System Info chi tiết**: CPU model/usage, RAM, Disk, Uptime với progress bar màu; Windows + Linux.

**Bình luận**

- **Comment Code Blocks**: line numbers, syntax highlighting 12 ngôn ngữ, theme One Dark.
- **Comment Avatars**: ảnh profile user (fallback initials).

**Backup**

- **Scheduled Backup + FTP**: job tự backup DB theo lịch (6h/12h/daily/weekly/monthly), upload FTP, admin UI config, dọn backup cũ.
- **Backup/Restore via Docker**: `pg_dump`/`psql` chạy qua `docker exec`.

### 🐞 Sửa lỗi & Cải thiện

- **Backup/Restore**: thêm `postgresql-client` vào image, gọi `pg_dump`/`psql` qua network (fix "spawn docker ENOENT").
- **Production mode**: Dockerfile set `"dev": false` → không còn banner "DEVELOPMENT VERSION".
- **Locale cache**: thêm build timestamp vào key cache i18n → deploy mới tự invalidate; cache giảm 24h → 1h.
- **Comment replyTo**: bỏ `replyTo: null` khi không reply; migration tự drop NOT NULL.
- **Convert Provider**: `providerId` dùng chuỗi rỗng thay null (fix jsonSchema validation).
- **Sidebar mini**: admin đổi `v-list-item-avatar` → `v-list-item-icon` để hiện icon khi thu gọn; page sidebar bỏ `v-show` ẩn content + CSS mini-variant hiện icon khi collapsed.
- **Access Denied**: dùng template `unauthorized.pug` với message `viewFile`/`downloadFile`.
- **Export PDF/DOCX**: dùng `getPageFromDb()` để lấy đúng authorName.
- **sharp**: cài `sharp` cho Windows x64.
- **favicon.ico**: webpack dev `copySync` client/static trước `emptyDirSync`.
- **Path Listing không hiện**: `getTree()` không dùng cache khi `cache=false`; path prefix strip `/` đầu.
- **Navigation pathListingConfig**: JSON schema cho phép type `null`.
- **Approval cache**: clear page cache khi approve/reject/setPending.
- **CKEditor strip HTML**: attachment card dùng `<a>` đơn giản (CKEditor giữ được).
- **Bulk Move pages**: append filename vào destination (tránh collision), giữ `localeCode` gốc khi move.
- **localeCode rỗng**: filter `andWhereNot('pages.localeCode', '')` + fallback `'en'`.
- **Default logo offline**: đổi URL ngoài sang file local.

### 📚 Tài liệu

- `docs/MIGRATION-GUIDE.md` (migrate từ Wiki.js stable sang fork), `docs/DEPLOY-ORACLE-LINUX-OFFLINE.md` (deploy Oracle Linux không internet), `docs/CONVERT-USERS-LOCAL-TO-LDAP.md` (chuyển user Local → LDAP).
