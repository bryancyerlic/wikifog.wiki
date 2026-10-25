# Hướng dẫn Sử dụng Wiki.js (Bản Fork)

> Tài liệu hướng dẫn chi tiết cách sử dụng hệ thống Wiki cho **người dùng** và **quản trị viên**. Bao gồm các tính năng tùy chỉnh riêng của bản fork.

**Phiên bản:** `v26.10.24.1502`

---

## Mục lục

1. [Đăng nhập](#1-đăng-nhập)
2. [Giao diện tổng quan](#2-giao-diện-tổng-quan)
3. [Tạo & Chỉnh sửa trang](#3-tạo--chỉnh-sửa-trang)
4. [Import trang từ file](#4-import-trang-từ-file-txt-docx-pdf)
5. [Làm việc với file đính kèm](#5-làm-việc-với-file-đính-kèm)
6. [Quy trình duyệt bài (Approval)](#6-quy-trình-duyệt-bài-approval-workflow)
7. [Bình luận & Mention](#7-bình-luận--mention)
8. [Tìm kiếm](#8-tìm-kiếm)
9. [Trang cá nhân & Avatar](#9-trang-cá-nhân--avatar)
10. [Hướng dẫn cho Quản trị viên](#10-hướng-dẫn-cho-quản-trị-viên)

---

## 1. Đăng nhập

Hệ thống hỗ trợ 2 phương thức đăng nhập:

```mermaid
graph TD
    Start["Truy cập trang login"] --> Choose{"Chọn phương thức"}
    Choose -->|"Tài khoản nội bộ"| Local["Local: Email và Mật khẩu"]
    Choose -->|"Tài khoản công ty"| LDAP["LDAP / Active Directory"]
    LDAP --> L1{"Nhập bằng gì"}
    L1 -->|"AD Username"| L2["VD: trinhquangvinh"]
    L1 -->|"Email"| L3["VD: vinh.trinh@fecredit.com.vn"]
    L2 --> Auth["Xác thực AD"]
    L3 --> Auth
    Local --> AuthL["Xác thực DB nội bộ"]
    Auth --> OK["Vào hệ thống"]
    AuthL --> OK
    style OK fill:#4caf50,color:#fff
    style Start fill:#2196f3,color:#fff
```

**Đăng nhập LDAP:** Có thể dùng **cả AD username lẫn email** — hệ thống tự tìm trong Active Directory theo cả hai trường (`sAMAccountName` và `mail`).

> Nếu quên mật khẩu tài khoản Local, bấm "Forgot your password?" (nếu admin đã bật mail).

---

## 2. Giao diện tổng quan

```mermaid
graph TB
    subgraph Layout["Bố cục trang Wiki"]
        H["Thanh header: Logo, Tìm kiếm, Tạo trang, Tài khoản"]
        L["Sidebar trái: Menu điều hướng (kéo giãn, thu gọn)"]
        C["Nội dung chính: Bài viết"]
        R["Mục lục TOC bên phải (kéo giãn, thu gọn)"]
        F["Footer"]
    end
    H --> C
    L --> C
    C --> R
    C --> F
    style H fill:#1976d2,color:#fff
    style C fill:#fff,color:#000
```

**Tính năng sidebar tùy chỉnh:**
- **Kéo giãn**: Rê chuột vào mép phải sidebar rồi kéo để thay đổi độ rộng.
- **Thu gọn**: Bấm nút mũi tên ở góc dưới sidebar để thu còn icon.
- Trạng thái được **lưu tự động** (localStorage), lần sau mở vẫn giữ nguyên.

---

## 3. Tạo & Chỉnh sửa trang

### Quy trình Quick Create (Tạo nhanh)

```mermaid
graph LR
    A["Bấm nút New Page"] --> B["Dialog Quick Create"]
    B --> C["Nhập Title"]
    C --> D["Path tự sinh từ Title"]
    B --> E["Chọn thư mục ở cây bên trái"]
    D --> F["Bấm Create"]
    E --> F
    F --> G["Vào thẳng Visual Editor"]
    G --> H["Soạn nội dung"]
    H --> I["Bấm Save"]
    style A fill:#1976d2,color:#fff
    style I fill:#4caf50,color:#fff
```

**Các bước:**
1. Bấm nút **New Page** trên header.
2. Nhập **Title** — hệ thống tự sinh **Path** (bỏ dấu, viết thường, nối bằng dấu gạch ngang).
3. Chọn thư mục lưu ở cây bên trái (hoặc để ở gốc).
4. Bấm **Create** để vào thẳng Visual Editor (không qua bước chọn editor).
5. Soạn nội dung, bấm **Save**.

### Công cụ soạn thảo (Visual Editor)

Editor hỗ trợ đầy đủ: **đậm, nghiêng, gạch chân**, tiêu đề, danh sách, bảng, link, ảnh, code block, trích dẫn...

**Tính năng tùy chỉnh:**
- **Dán/kéo-thả file**: Dán ảnh trực tiếp từ clipboard, hoặc kéo-thả bất kỳ file nào vào editor.
- **Ảnh**: Căn trái, giữa, phải qua toolbar ảnh.
- **Link file**: File đính kèm hiển thị dạng **card có icon màu** (PDF đỏ, Word xanh, Excel xanh lá).
- **Xóa link nhanh**: Hover vào link rồi bấm nút thùng rác đỏ để xóa cả link và text.

---

## 4. Import trang từ file (TXT, DOCX, PDF)

Tính năng cho phép **tạo trang từ file có sẵn**, tự động trích xuất nội dung và ảnh.

```mermaid
graph TD
    A["Bấm New Page"] --> B["Dialog Quick Create"]
    B --> C["Bấm Import from File"]
    C --> D["Chọn file txt, docx, pdf, md, html"]
    D --> E["Server xử lý"]
    E --> F1["DOCX sang HTML và trích xuất ảnh"]
    E --> F2["PDF sang văn bản giữ cấu trúc"]
    E --> F3["TXT sang đoạn văn"]
    E --> F4["MD render sang HTML"]
    F1 --> G["Ảnh upload thành wiki assets tự động"]
    F2 --> H["Title và nội dung điền sẵn"]
    F3 --> H
    F4 --> H
    G --> H
    H --> I["Bấm Create, Editor hiển thị nội dung"]
    I --> J["Kiểm tra và Save"]
    style A fill:#1976d2,color:#fff
    style J fill:#4caf50,color:#fff
```

**Các định dạng hỗ trợ:**

| Định dạng | Xử lý |
|-----------|-------|
| `.docx` | Chuyển sang HTML, **ảnh nhúng tự động upload** thành wiki assets |
| `.pdf` | Trích xuất văn bản, giữ cấu trúc đoạn và xuống dòng |
| `.txt` | Chuyển đoạn văn thành HTML |
| `.md` | Render Markdown sang HTML (giữ heading, list, code, link) |
| `.html` | Làm sạch (sanitize) và giữ nguyên |

> Với file DOCX chứa hình ảnh, ảnh sẽ được **tự động tải lên** và hiển thị đúng trong trang mới, không cần chèn thủ công.

---

## 5. Làm việc với file đính kèm

```mermaid
graph TD
    A["Kéo-thả hoặc dán file vào Editor"] --> B{"Loại file"}
    B -->|"Ảnh"| C["Chèn thẻ img, hiển thị trực tiếp"]
    B -->|"File khác"| D["Chèn card đính kèm: icon, tên, dung lượng"]
    D --> E["Người đọc bấm vào"]
    E --> F{"Loại xem"}
    F -->|"PDF"| G["Xem inline trong trình duyệt"]
    F -->|"DOCX"| H["Render bằng mammoth.js"]
    F -->|"XLSX"| I["Render bằng SheetJS"]
    style A fill:#1976d2,color:#fff
```

**Tính năng:**
- **File Viewer**: DOCX/XLSX render trực tiếp trên trình duyệt, không cần tải về.
- **File Preview**: PDF xem inline ngay trên trang.
- **Image Lightbox**: Click vào ảnh trong bài để popup phóng to, cuộn chuột để zoom (20% đến 500%), bấm Esc để đóng.

### Phân quyền file (File Access Control)

Admin có thể giới hạn quyền truy cập từng file:

```mermaid
graph LR
    A["Bấm nút Shield trong Editor toolbar"] --> B["Panel danh sách files"]
    B --> C["Chọn file"]
    C --> D{"Thiết lập quyền"}
    D --> E["View Only: chỉ xem"]
    D --> F["View and Download: xem và tải"]
    D --> G["Tạo Share Link có thời hạn và giới hạn lượt"]
    style A fill:#1976d2,color:#fff
```

> **Share Link**: Tạo link công khai truy cập file không cần đăng nhập, có thể đặt **thời hạn** và **số lượt tải tối đa**.

---

## 6. Quy trình duyệt bài (Approval Workflow)

Bài viết có 3 trạng thái: **Pending** (chờ duyệt), **Approved** (đã duyệt), **Rejected** (từ chối).

```mermaid
graph TD
    Create["Tạo hoặc chỉnh sửa bài"] --> Pending["Pending: chờ duyệt"]
    Pending -->|"Người duyệt bấm Approve"| Approved["Approved: đã duyệt"]
    Pending -->|"Người duyệt bấm Reject kèm lý do"| Rejected["Rejected: từ chối"]
    Approved -->|"Admin set lại"| Pending
    Rejected -->|"Chỉnh sửa lại"| Pending
    Approved --> Public["Hiển thị công khai"]
    style Pending fill:#ff9800,color:#fff
    style Approved fill:#4caf50,color:#fff
    style Rejected fill:#f44336,color:#fff
    style Public fill:#2196f3,color:#fff
```

**Cách duyệt bài:**
1. Mở bài có trạng thái **Pending** (chip màu cam cạnh tiêu đề).
2. Bấm **Approve** (duyệt) hoặc **Reject** (từ chối, nhập lý do).
3. Người tạo bài nhận **thông báo** khi trạng thái thay đổi.

**Bulk (hàng loạt) trong Admin:**
- Admin, Pages, chọn nhiều bài rồi bấm **Approve / Reject / Pending** để xử lý hàng loạt.

---

## 7. Bình luận & Mention

```mermaid
graph TD
    A["Viết bình luận"] --> B["Gõ @ kèm tên"]
    B --> C["Chọn user hoặc group từ gợi ý"]
    C --> D["Đăng bình luận"]
    D --> E["Người được tag nhận thông báo"]
    A --> F["Chèn code block 12 ngôn ngữ"]
    F --> G["Syntax highlighting và line numbers"]
    style A fill:#1976d2,color:#fff
    style E fill:#4caf50,color:#fff
```

**Tính năng bình luận:**
- **Mention (@)**: Tag user hoặc group để họ nhận thông báo. Hỗ trợ tên tiếng Việt có dấu.
- **Code block**: 12 ngôn ngữ với syntax highlighting (theme One Dark), có số dòng.
- **Avatar**: Hiện ảnh đại diện người bình luận.
- **@everyone**: Tag toàn bộ user active.

> Thông báo mention hiển thị ở biểu tượng chuông trên header. Click vào để chuyển đến đúng bình luận.

---

## 8. Tìm kiếm

```mermaid
graph LR
    A["Gõ từ khóa vào ô Search"] --> B["Kết quả hiện real-time"]
    B --> C["Click kết quả"]
    C --> D["Mở trang trong tab mới"]
    style A fill:#1976d2,color:#fff
    style D fill:#4caf50,color:#fff
```

- Gõ từ khóa vào ô tìm kiếm trên header, kết quả hiện ngay.
- Click vào kết quả để mở trang trong **tab mới** (giữ nguyên trang đang xem).

---

## 9. Trang cá nhân & Avatar

```mermaid
graph LR
    A["Menu tài khoản, chọn Profile"] --> B["Upload ảnh đại diện"]
    B --> C["Tự resize 256x256 JPEG"]
    C --> D["Hiển thị ở header và comments"]
    style A fill:#1976d2,color:#fff
```

- Vào **Profile** từ menu tài khoản (góc phải header).
- Upload ảnh đại diện, hệ thống tự resize 256x256.
- Ảnh hiển thị ở header và trong các bình luận.

---

## 10. Hướng dẫn cho Quản trị viên

### 10.1. Quản lý Pages (Admin, Pages)

```mermaid
graph TD
    A["Admin, Pages"] --> B["Danh sách dạng card"]
    B --> C1["Lọc nâng cao: Author, Tags, Date, Path, Status"]
    B --> C2["Sắp xếp: Title, Path, Author, Created, Updated"]
    B --> C3["Sửa inline: Title và Status"]
    B --> C4["Chọn nhiều rồi Bulk"]
    C4 --> D1["Bulk Move: di chuyển"]
    C4 --> D2["Bulk Set Tags: gán tag"]
    C4 --> D3["Bulk Approve, Reject, Pending"]
    B --> E["Export CSV tất cả pages khớp filter"]
    style A fill:#1976d2,color:#fff
```

**Tính năng:**
- **Lọc nâng cao**: theo Author, Tags, khoảng ngày tạo/sửa, path prefix, trạng thái.
- **Export CSV**: Xuất **toàn bộ** pages khớp filter (không chỉ trang hiển thị), hỗ trợ **tiếng Việt** (UTF-8 BOM, mở Excel đúng font).
- **Sửa inline**: Click icon bút chì sửa title, click chip đổi trạng thái, không cần mở từng bài.
- **Bulk actions**: Di chuyển, gán tag, duyệt/từ chối hàng loạt.

### 10.2. Quản lý Users (Admin, Users)

```mermaid
graph TD
    A["Admin, Users"] --> B["Danh sách users"]
    B --> C["Chọn nhiều users"]
    C --> D["Bấm Convert Provider"]
    D --> E["Chọn provider đích, VD LDAP"]
    E --> F["Convert"]
    F --> G["Pages và Comments giữ nguyên"]
    F --> H["Token bị revoke, user đăng nhập lại"]
    style A fill:#1976d2,color:#fff
    style G fill:#4caf50,color:#fff
```

**Convert Provider (Local sang LDAP):**
1. Admin, Users, chọn nhiều users.
2. Bấm **Convert Provider** rồi chọn provider đích (VD LDAP).
3. Convert, tất cả pages/comments của user được giữ nguyên.
4. User cần đăng nhập lại (bằng AD username hoặc email).

> Không thể convert tài khoản hệ thống (Guest/Administrator).

### 10.3. System Info (Admin, System Info)

Hiển thị thông tin phần cứng server theo thời gian thực:

```mermaid
graph LR
    A["System Info"] --> B["CPU: Model, số lõi, phần trăm sử dụng"]
    A --> C["RAM: Đã dùng trên Tổng và phần trăm"]
    A --> D["Disk: Dùng, Trống, Tổng và phần trăm"]
    A --> E["Uptime: Thời gian hoạt động"]
    style A fill:#1976d2,color:#fff
```

Progress bar đổi màu theo mức sử dụng: xanh (bình thường), vàng (cảnh báo), đỏ (nguy hiểm).

### 10.4. Trash / Thùng rác (Admin, Utilities, Trash)

```mermaid
graph LR
    A["Xóa page"] --> B["Chuyển vào Trash (soft delete)"]
    B --> C{"Admin xử lý"}
    C --> D["Restore: khôi phục"]
    C --> E["Permanent Delete: xóa vĩnh viễn"]
    C --> F["Empty Trash: dọn sạch"]
    style A fill:#ff9800,color:#fff
    style D fill:#4caf50,color:#fff
```

Page bị xóa chuyển vào Trash (không mất ngay), có thể **khôi phục** hoặc **xóa vĩnh viễn**.

### 10.5. Backup tự động (Admin, Utilities, Backup)

```mermaid
graph TD
    A["Bật Scheduled Backup"] --> B["Chọn lịch: 6h, 12h, daily, weekly, monthly"]
    B --> C["Job tự chạy pg_dump"]
    C --> D["Nén gzip"]
    D --> E{"Cấu hình FTP"}
    E -->|"Có"| F["Upload lên FTP server"]
    E -->|"Không"| G["Lưu local"]
    F --> H["Cleanup backup cũ, giữ N bản gần nhất"]
    G --> H
    style A fill:#1976d2,color:#fff
    style H fill:#4caf50,color:#fff
```

- **Backup thủ công**: Bấm "Create Backup" để tải file `.sql.gz` về.
- **Backup tự động**: Đặt lịch, upload FTP, tự dọn backup cũ.
- **Restore**: Upload file `.sql` hoặc `.gz` để khôi phục toàn bộ DB.

### 10.6. Cấu hình Navigation / Path Listing

```mermaid
graph LR
    A["Admin, Navigation"] --> B["Thêm item"]
    B --> C1["Link"]
    B --> C2["Header"]
    B --> C3["Divider"]
    B --> C4["Collapsible Group"]
    B --> C5["Path Listing"]
    C5 --> D["Chọn Icon, Path prefix, Sort, Max items"]
    D --> E["Tự liệt kê pages theo path trên sidebar"]
    style A fill:#1976d2,color:#fff
```

- **Path Listing**: Tự động liệt kê pages theo path prefix lên sidebar. Giờ **có thể chọn icon** riêng như các mục khác.

---

## Tóm tắt các tính năng tùy chỉnh của bản Fork

| Nhóm | Tính năng |
|------|-----------|
| **Soạn thảo** | Quick Create, Import file (txt/docx/pdf/md/html), auto-slug path |
| **File** | Upload mọi loại, File Viewer (DOCX/XLSX), Preview PDF, Image Lightbox, Access Control, Share Links |
| **Workflow** | Approval (Pending/Approved/Rejected), thông báo, bulk actions |
| **Bình luận** | Mention (@), code highlighting, avatar |
| **Admin** | Pages redesign và filter và CSV export, Convert Provider, System Info, Trash, Scheduled Backup |
| **Giao diện** | Sidebar kéo giãn/thu gọn, TOC resizable, search mở tab mới |
| **Auth** | LDAP login bằng username/email, Convert Local sang LDAP |

---

*Tài liệu hướng dẫn sử dụng Wiki.js Fork `v26.10.24.1502`. Mọi thắc mắc liên hệ quản trị viên hệ thống.*
