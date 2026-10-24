# 📖 Hướng dẫn Sử dụng Wiki.js (Bản Fork)

> Tài liệu hướng dẫn chi tiết cách sử dụng hệ thống Wiki cho **người dùng** và **quản trị viên**. Bao gồm các tính năng tùy chỉnh riêng của bản fork.

**Phiên bản:** `v26.09.12.1429`

---

## 📑 Mục lục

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
flowchart TD
    Start([Truy cập /login]) --> Choose{Chọn phương thức}
    Choose -->|Tài khoản nội bộ| Local[🔑 Local<br/>Email + Mật khẩu]
    Choose -->|Tài khoản công ty| LDAP[🏢 LDAP / Active Directory]
    LDAP --> L1{Nhập bằng gì?}
    L1 -->|AD Username| L2["VD: trinhquangvinh"]
    L1 -->|Email| L3["VD: vinh.trinh@fecredit.com.vn"]
    L2 --> Auth[Xác thực AD]
    L3 --> Auth
    Local --> AuthL[Xác thực DB nội bộ]
    Auth --> OK([✅ Vào hệ thống])
    AuthL --> OK
    style OK fill:#4caf50,color:#fff
    style Start fill:#2196f3,color:#fff
```

**Đăng nhập LDAP:** Có thể dùng **cả AD username lẫn email** — hệ thống tự tìm trong Active Directory theo cả hai trường (`sAMAccountName` và `mail`).

> 💡 Nếu quên mật khẩu tài khoản Local → bấm "Forgot your password?" (nếu admin đã bật mail).

---

## 2. Giao diện tổng quan

```mermaid
graph TB
    subgraph Layout["Bố cục trang Wiki"]
        H["🔝 Thanh header<br/>Logo + Tìm kiếm + Tạo trang + Tài khoản"]
        L["◀️ Sidebar trái<br/>Menu điều hướng<br/>(kéo giãn / thu gọn)"]
        C["📄 Nội dung chính<br/>Bài viết"]
        R["▶️ Mục lục (TOC)<br/>bên phải<br/>(kéo giãn / thu gọn)"]
        F["🔻 Footer"]
    end
    H --> C
    L --> C
    C --> R
    C --> F
    style H fill:#1976d2,color:#fff
    style C fill:#fff,color:#000
```

**Tính năng sidebar tùy chỉnh:**
- **Kéo giãn**: Rê chuột vào mép phải sidebar → kéo để thay đổi độ rộng.
- **Thu gọn**: Bấm nút mũi tên `‹` ở góc dưới sidebar → thu còn icon.
- Trạng thái được **lưu tự động** (localStorage) — lần sau mở vẫn giữ nguyên.

---

## 3. Tạo & Chỉnh sửa trang

### Quy trình Quick Create (Tạo nhanh)

```mermaid
flowchart LR
    A[Bấm nút ➕ New Page] --> B[Dialog Quick Create]
    B --> C[Nhập Title]
    C --> D[Path tự sinh<br/>từ Title]
    B --> E[Chọn thư mục<br/>ở cây bên trái]
    D --> F[Bấm Create]
    E --> F
    F --> G[Vào thẳng<br/>Visual Editor]
    G --> H[Soạn nội dung]
    H --> I[Bấm Save]
    style A fill:#1976d2,color:#fff
    style I fill:#4caf50,color:#fff
```

**Các bước:**
1. Bấm nút **➕ (New Page)** trên header.
2. Nhập **Title** — hệ thống tự sinh **Path** (bỏ dấu, viết thường, nối bằng dấu `-`).
3. Chọn thư mục lưu ở cây bên trái (hoặc để ở gốc `/`).
4. Bấm **Create** → vào thẳng Visual Editor (không qua bước chọn editor).
5. Soạn nội dung, bấm **Save**.

### Công cụ soạn thảo (Visual Editor)

Editor hỗ trợ đầy đủ: **đậm/nghiêng/gạch chân**, tiêu đề, danh sách, bảng, link, ảnh, code block, trích dẫn...

**Tính năng tùy chỉnh:**
- **Dán/kéo-thả file**: Dán ảnh trực tiếp từ clipboard, hoặc kéo-thả bất kỳ file nào vào editor.
- **Ảnh**: Căn trái / giữa / phải qua toolbar ảnh.
- **Link file**: File đính kèm hiển thị dạng **card có icon màu** (PDF đỏ, Word xanh, Excel xanh lá).
- **Xóa link nhanh**: Hover vào link → bấm nút thùng rác đỏ để xóa cả link + text.

---

## 4. Import trang từ file (TXT, DOCX, PDF)

Tính năng cho phép **tạo trang từ file có sẵn** — tự động trích xuất nội dung và ảnh.

```mermaid
flowchart TD
    A[Bấm ➕ New Page] --> B[Dialog Quick Create]
    B --> C[Bấm 'Import from File']
    C --> D[Chọn file<br/>.txt / .docx / .pdf / .md / .html]
    D --> E[Server xử lý]
    E --> F1[DOCX → HTML<br/>+ trích xuất ảnh]
    E --> F2[PDF → văn bản<br/>giữ cấu trúc]
    E --> F3[TXT → đoạn văn]
    E --> F4[MD → render HTML]
    F1 --> G[Ảnh upload thành<br/>wiki assets tự động]
    F2 --> H[Title + nội dung<br/>điền sẵn]
    F3 --> H
    F4 --> H
    G --> H
    H --> I[Bấm Create → Editor<br/>hiển thị nội dung]
    I --> J[Kiểm tra + Save]
    style A fill:#1976d2,color:#fff
    style J fill:#4caf50,color:#fff
```

**Các định dạng hỗ trợ:**

| Định dạng | Xử lý |
|-----------|-------|
| `.docx` | Chuyển sang HTML, **ảnh nhúng tự động upload** thành wiki assets |
| `.pdf` | Trích xuất văn bản, giữ cấu trúc đoạn/xuống dòng |
| `.txt` | Chuyển đoạn văn thành HTML |
| `.md` | Render Markdown → HTML (giữ heading, list, code, link) |
| `.html` | Làm sạch (sanitize) và giữ nguyên |

> 💡 Với file DOCX chứa hình ảnh, ảnh sẽ được **tự động tải lên** và hiển thị đúng trong trang mới — không cần chèn thủ công.

---

## 5. Làm việc với file đính kèm

```mermaid
flowchart TD
    A[Kéo-thả / dán file<br/>vào Editor] --> B{Loại file?}
    B -->|Ảnh| C["Chèn thẻ img<br/>(hiển thị trực tiếp)"]
    B -->|File khác| D["Chèn card đính kèm<br/>(icon + tên + dung lượng)"]
    D --> E[Người đọc bấm vào]
    E --> F{Loại xem?}
    F -->|PDF| G[Xem inline<br/>trong trình duyệt]
    F -->|DOCX| H[Render bằng mammoth.js]
    F -->|XLSX| I[Render bằng SheetJS]
    style A fill:#1976d2,color:#fff
```

**Tính năng:**
- **File Viewer**: DOCX/XLSX render trực tiếp trên trình duyệt, không cần tải về.
- **File Preview**: PDF xem inline ngay trên trang.
- **Image Lightbox**: Click vào ảnh trong bài → popup phóng to, cuộn chuột để zoom (20%–500%), `Esc` để đóng.

### Phân quyền file (File Access Control)

Admin có thể giới hạn quyền truy cập từng file:

```mermaid
flowchart LR
    A[Bấm nút 🛡️ Shield<br/>trong Editor toolbar] --> B[Panel danh sách files]
    B --> C[Chọn file]
    C --> D{Thiết lập quyền}
    D --> E[View Only<br/>chỉ xem]
    D --> F[View + Download<br/>xem và tải]
    D --> G[Tạo Share Link<br/>có thời hạn + giới hạn lượt]
    style A fill:#1976d2,color:#fff
```

> 🔗 **Share Link**: Tạo link công khai truy cập file không cần đăng nhập, có thể đặt **thời hạn** và **số lượt tải tối đa**.

---

## 6. Quy trình duyệt bài (Approval Workflow)

Bài viết có 3 trạng thái: **Pending** (chờ duyệt) → **Approved** (đã duyệt) / **Rejected** (từ chối).

```mermaid
stateDiagram-v2
    [*] --> Pending: Tạo / chỉnh sửa bài
    Pending --> Approved: Người duyệt bấm Approve
    Pending --> Rejected: Người duyệt bấm Reject<br/>(kèm lý do)
    Approved --> Pending: Admin set lại Pending
    Rejected --> Pending: Chỉnh sửa lại
    Approved --> [*]: Hiển thị công khai
    note right of Pending
        Chip trạng thái + nút
        Approve/Reject hiện
        ngay cạnh tiêu đề bài
    end note
```

**Cách duyệt bài:**
1. Mở bài có trạng thái **Pending** (chip màu cam cạnh tiêu đề).
2. Bấm **Approve** (duyệt) hoặc **Reject** (từ chối — nhập lý do).
3. Người tạo bài nhận **thông báo** khi trạng thái thay đổi.

**Bulk (hàng loạt) trong Admin:**
- Admin → Pages → chọn nhiều bài → bấm **Approve / Reject / Pending** để xử lý hàng loạt.

---

## 7. Bình luận & Mention

```mermaid
flowchart TD
    A[Viết bình luận] --> B[Gõ @ + tên]
    B --> C[Chọn user/group<br/>từ gợi ý]
    C --> D[Đăng bình luận]
    D --> E[Người được tag<br/>nhận thông báo 🔔]
    A --> F[Chèn code block<br/>12 ngôn ngữ]
    F --> G[Syntax highlighting<br/>+ line numbers]
    style A fill:#1976d2,color:#fff
    style E fill:#4caf50,color:#fff
```

**Tính năng bình luận:**
- **Mention (@)**: Tag user hoặc group → họ nhận thông báo. Hỗ trợ tên tiếng Việt có dấu.
- **Code block**: 12 ngôn ngữ với syntax highlighting (theme One Dark), có số dòng.
- **Avatar**: Hiện ảnh đại diện người bình luận.
- **@everyone**: Tag toàn bộ user active.

> 🔔 Thông báo mention hiển thị ở biểu tượng chuông trên header. Click vào → chuyển đến đúng bình luận.

---

## 8. Tìm kiếm

```mermaid
flowchart LR
    A[Gõ từ khóa<br/>vào ô Search] --> B[Kết quả hiện real-time]
    B --> C[Click kết quả]
    C --> D[Mở trang trong<br/>TAB MỚI 🔗]
    style A fill:#1976d2,color:#fff
    style D fill:#4caf50,color:#fff
```

- Gõ từ khóa vào ô tìm kiếm trên header → kết quả hiện ngay.
- Click vào kết quả → mở trang trong **tab mới** (giữ nguyên trang đang xem).

---

## 9. Trang cá nhân & Avatar

```mermaid
flowchart LR
    A[Menu tài khoản → Profile] --> B[Upload ảnh đại diện]
    B --> C[Tự resize 256x256 JPEG]
    C --> D[Hiển thị ở header<br/>+ comments]
    style A fill:#1976d2,color:#fff
```

- Vào **Profile** từ menu tài khoản (góc phải header).
- Upload ảnh đại diện → hệ thống tự resize 256×256.
- Ảnh hiển thị ở header và trong các bình luận.

---

## 10. Hướng dẫn cho Quản trị viên

### 10.1. Quản lý Pages (Admin → Pages)

```mermaid
flowchart TD
    A[Admin → Pages] --> B[Danh sách dạng card]
    B --> C1[🔍 Lọc nâng cao<br/>Author/Tags/Date/Path/Status]
    B --> C2[↕️ Sắp xếp<br/>Title/Path/Author/Created/Updated]
    B --> C3[✏️ Sửa inline<br/>Title + Status]
    B --> C4[☑️ Chọn nhiều → Bulk]
    C4 --> D1[Bulk Move<br/>di chuyển]
    C4 --> D2[Bulk Set Tags<br/>gán tag]
    C4 --> D3[Bulk Approve/Reject/Pending]
    B --> E[📤 Export CSV<br/>TẤT CẢ pages khớp filter]
    style A fill:#1976d2,color:#fff
```

**Tính năng:**
- **Lọc nâng cao**: theo Author, Tags, khoảng ngày tạo/sửa, path prefix, trạng thái.
- **Export CSV**: Xuất **toàn bộ** pages khớp filter (không chỉ trang hiển thị), hỗ trợ **tiếng Việt** (UTF-8 BOM, mở Excel đúng font).
- **Sửa inline**: Click icon bút chì sửa title, click chip đổi trạng thái — không cần mở từng bài.
- **Bulk actions**: Di chuyển, gán tag, duyệt/từ chối hàng loạt.

### 10.2. Quản lý Users (Admin → Users)

```mermaid
flowchart TD
    A[Admin → Users] --> B[Danh sách users]
    B --> C[☑️ Chọn nhiều users]
    C --> D[Bấm 'Convert Provider']
    D --> E[Chọn provider đích<br/>VD: LDAP]
    E --> F[Convert]
    F --> G[Pages/Comments<br/>GIỮ NGUYÊN]
    F --> H[Token bị revoke<br/>→ user đăng nhập lại]
    style A fill:#1976d2,color:#fff
    style G fill:#4caf50,color:#fff
```

**Convert Provider (Local → LDAP):**
1. Admin → Users → chọn nhiều users.
2. Bấm **Convert Provider** → chọn provider đích (VD LDAP).
3. Convert → tất cả pages/comments của user được giữ nguyên.
4. User cần đăng nhập lại (bằng AD username hoặc email).

> ⚠️ Không thể convert tài khoản hệ thống (Guest/Administrator).

### 10.3. System Info (Admin → System Info)

Hiển thị thông tin phần cứng server theo thời gian thực:

```mermaid
graph LR
    A[System Info] --> B["🖥️ CPU<br/>Model + số lõi + % sử dụng"]
    A --> C["💾 RAM<br/>Đã dùng / Tổng + %"]
    A --> D["🗄️ Disk<br/>Dùng / Trống / Tổng + %"]
    A --> E["⏱️ Uptime<br/>Thời gian hoạt động"]
    style A fill:#1976d2,color:#fff
```

Progress bar đổi màu theo mức sử dụng: 🟢 bình thường → 🟡 cảnh báo → 🔴 nguy hiểm.

### 10.4. Trash / Thùng rác (Admin → Utilities → Trash)

```mermaid
flowchart LR
    A[Xóa page] --> B[Chuyển vào Trash<br/>soft delete]
    B --> C{Admin xử lý}
    C --> D[♻️ Restore<br/>khôi phục]
    C --> E[🗑️ Permanent Delete<br/>xóa vĩnh viễn]
    C --> F[🧹 Empty Trash<br/>dọn sạch]
    style A fill:#ff9800,color:#fff
    style D fill:#4caf50,color:#fff
```

Page bị xóa chuyển vào Trash (không mất ngay) → có thể **khôi phục** hoặc **xóa vĩnh viễn**.

### 10.5. Backup tự động (Admin → Utilities → Backup)

```mermaid
flowchart TD
    A[Bật Scheduled Backup] --> B[Chọn lịch<br/>6h/12h/daily/weekly/monthly]
    B --> C[Job tự chạy pg_dump]
    C --> D[Nén gzip]
    D --> E{Cấu hình FTP?}
    E -->|Có| F[Upload lên FTP server]
    E -->|Không| G[Lưu local]
    F --> H[Cleanup backup cũ<br/>giữ N bản gần nhất]
    G --> H
    style A fill:#1976d2,color:#fff
    style H fill:#4caf50,color:#fff
```

- **Backup thủ công**: Bấm "Create Backup" → tải file `.sql.gz` về.
- **Backup tự động**: Đặt lịch, upload FTP, tự dọn backup cũ.
- **Restore**: Upload file `.sql` hoặc `.gz` → khôi phục toàn bộ DB.

### 10.6. Cấu hình Navigation / Path Listing

```mermaid
flowchart LR
    A[Admin → Navigation] --> B[Thêm item]
    B --> C1[Link]
    B --> C2[Header]
    B --> C3[Divider]
    B --> C4[Collapsible Group]
    B --> C5[Path Listing]
    C5 --> D[Chọn Icon 🎨<br/>+ Path prefix<br/>+ Sort + Max items]
    D --> E[Tự liệt kê pages<br/>theo path trên sidebar]
    style A fill:#1976d2,color:#fff
```

- **Path Listing**: Tự động liệt kê pages theo path prefix lên sidebar. Giờ **có thể chọn icon** riêng như các mục khác.

---

## 📌 Tóm tắt các tính năng tùy chỉnh của bản Fork

| Nhóm | Tính năng |
|------|-----------|
| **Soạn thảo** | Quick Create, Import file (txt/docx/pdf/md/html), auto-slug path |
| **File** | Upload mọi loại, File Viewer (DOCX/XLSX), Preview PDF, Image Lightbox, Access Control, Share Links |
| **Workflow** | Approval (Pending/Approved/Rejected), thông báo, bulk actions |
| **Bình luận** | Mention (@), code highlighting, avatar |
| **Admin** | Pages redesign + filter + CSV export, Convert Provider, System Info, Trash, Scheduled Backup |
| **Giao diện** | Sidebar kéo giãn/thu gọn, TOC resizable, search mở tab mới |
| **Auth** | LDAP login bằng username/email, Convert Local→LDAP |

---

*Tài liệu hướng dẫn sử dụng Wiki.js Fork `v26.09.12.1429`. Mọi thắc mắc liên hệ quản trị viên hệ thống.*
