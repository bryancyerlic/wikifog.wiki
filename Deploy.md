# 🚀 Hướng dẫn Deploy Wiki.js Fork lên Oracle Linux (Chi tiết)

> Tài liệu hướng dẫn triển khai đầy đủ từ A-Z: chuẩn bị môi trường, backup, chuyển image, deploy, cấu hình auto-start và xử lý sự cố. Phù hợp cho môi trường **offline/air-gapped** có proxy.

**Phiên bản image hiện tại:** `wiki-fork:v26.09.12.1429`

---

## 📑 Mục lục

1. [Tổng quan kiến trúc](#1-tổng-quan-kiến-trúc)
2. [Sơ đồ quy trình deploy](#2-sơ-đồ-quy-trình-deploy)
3. [Yêu cầu hệ thống](#3-yêu-cầu-hệ-thống)
4. [Chuẩn bị file cần chuyển](#4-chuẩn-bị-file-cần-chuyển)
5. [Quy trình deploy từng bước](#5-quy-trình-deploy-từng-bước)
6. [Cấu hình tự khởi động (systemd)](#6-cấu-hình-tự-khởi-động-systemd)
7. [Nâng cấp phiên bản mới](#7-nâng-cấp-phiên-bản-mới)
8. [Xử lý sự cố (Troubleshooting)](#8-xử-lý-sự-cố)
9. [Phụ lục: Lệnh copy-paste nhanh](#9-phụ-lục-lệnh-copy-paste-nhanh)

---

## 1. Tổng quan kiến trúc

Hệ thống gồm **3 container** chạy trong cùng một Docker network (`wikinet`):

```mermaid
graph TB
    subgraph Browser["👤 Người dùng"]
        U[Trình duyệt web]
    end

    subgraph Server["🖥️ Oracle Linux Server"]
        subgraph Net["Docker Network: wikinet"]
            W["📦 Container: wiki<br/>(wiki-fork image)<br/>Node.js + Express<br/>Port 3000/3443"]
            DB["🗄️ Container: db<br/>(postgres:15)<br/>Port 5432"]
            UC["🔄 Container: wiki-update-companion<br/>(tùy chọn)"]
        end
        VOL[("💾 Volume: pgdata<br/>Dữ liệu PostgreSQL")]
        SEC["🔐 /etc/wiki/.db-secret<br/>Mật khẩu DB"]
    end

    U -->|"HTTP :80 / HTTPS :443"| W
    W -->|"Kết nối DB :5432"| DB
    DB -.->|"Lưu dữ liệu"| VOL
    W -.->|"Đọc secret"| SEC
    DB -.->|"Đọc secret"| SEC

    style W fill:#1976d2,color:#fff
    style DB fill:#336791,color:#fff
    style VOL fill:#f9a825,color:#000
    style SEC fill:#c62828,color:#fff
```

**Các thành phần:**

| Thành phần | Vai trò |
|------------|---------|
| `wiki` | Ứng dụng Wiki.js (bản fork tùy chỉnh) — xử lý web, GraphQL, auth, LDAP |
| `db` | Cơ sở dữ liệu PostgreSQL 15 — lưu pages, users, comments, assets |
| `pgdata` | Docker volume — giữ dữ liệu DB tồn tại qua các lần restart container |
| `.db-secret` | File chứa mật khẩu DB (mount read-only vào cả 2 container) |
| `wikinet` | Mạng nội bộ để `wiki` giao tiếp với `db` qua hostname |

---

## 2. Sơ đồ quy trình deploy

```mermaid
flowchart TD
    Start([Bắt đầu]) --> A[Backup DB từ server cũ<br/>pg_dump]
    A --> B[Export image từ máy dev<br/>docker save]
    B --> C[Chuyển files lên Oracle Linux<br/>scp]
    C --> D[Load images<br/>docker load]
    D --> E{Server đã có<br/>hạ tầng chưa?}
    E -->|Chưa| F[Tạo network + volume<br/>+ db-secret]
    E -->|Rồi| G[Dừng container cũ]
    F --> H[Tạo & start container db]
    G --> H
    H --> I[Restore database<br/>psql]
    I --> J[Tạo & start container wiki]
    J --> K{Logs OK?<br/>Listening on 3000}
    K -->|Lỗi| L[Xem Troubleshooting]
    L --> J
    K -->|OK| M[Kiểm tra truy cập web]
    M --> N[Cấu hình auto-start<br/>systemd]
    N --> End([Hoàn tất ✅])

    style Start fill:#4caf50,color:#fff
    style End fill:#4caf50,color:#fff
    style L fill:#ff9800,color:#fff
    style K fill:#2196f3,color:#fff
    style E fill:#2196f3,color:#fff
```

---

## 3. Yêu cầu hệ thống

| Hạng mục | Yêu cầu |
|----------|---------|
| Hệ điều hành | Oracle Linux 8/9 (hoặc RHEL/CentOS tương đương) |
| Container runtime | Docker hoặc Podman (có alias `docker`) |
| RAM | Tối thiểu 2 GB (khuyến nghị 4 GB) |
| Ổ đĩa | Tối thiểu 10 GB trống |
| Mạng | Proxy nội bộ nếu air-gapped (VD: `http://10.30.112.96:8081`) |
| Quyền | User có quyền chạy `docker`/`podman` |

**Kiểm tra nhanh:**

```bash
docker version        # Kiểm tra Docker/Podman đã cài
df -h /               # Kiểm tra dung lượng đĩa
free -h               # Kiểm tra RAM
```

---

## 4. Chuẩn bị file cần chuyển

Từ máy dev, bạn cần chuẩn bị **3 file** sau để chuyển sang Oracle Linux:

| File | Dung lượng | Cách tạo |
|------|-----------|----------|
| `wiki-fork-v26.09.12.1429.tar` | ~324 MB | `docker save wiki-fork:v26.09.12.1429 -o ...` |
| `postgres-15.tar` | ~156 MB | `docker save postgres:15 -o ...` |
| `wiki-backup.sql` | Tùy dữ liệu | `pg_dump` từ server cũ |

**Export image trên máy dev (Windows):**

```powershell
docker save wiki-fork:v26.09.12.1429 -o D:\wiki-fork-v26.09.12.1429.tar
docker save postgres:15 -o D:\postgres-15.tar
```

---

## 5. Quy trình deploy từng bước

### Bước 1️⃣ — Backup Database (trên server CŨ đang chạy)

> ⚠️ **Quan trọng:** Chạy `pg_dump` từ container **`db`** (PostgreSQL), KHÔNG phải container `wiki`. Container `wiki` không có sẵn `pg_dump`.

```bash
# Kiểm tra tên container DB
docker ps -a | grep -i postgres

# Backup toàn bộ database
docker exec db pg_dump -U wiki -d wiki > ~/wiki-backup.sql

# Xác nhận file có dữ liệu
ls -lh ~/wiki-backup.sql
```

```mermaid
sequenceDiagram
    participant Admin as 👤 Admin
    participant Host as 🖥️ Server cũ
    participant DB as 🗄️ Container db
    Admin->>Host: docker exec db pg_dump
    Host->>DB: Kết nối PostgreSQL
    DB-->>Host: Dump toàn bộ schema + data
    Host-->>Admin: wiki-backup.sql ✅
```

---

### Bước 2️⃣ — Chuyển files lên Oracle Linux

```bash
scp wiki-fork-v26.09.12.1429.tar sysremote@<IP-ORACLE>:/home/sysremote/
scp postgres-15.tar                sysremote@<IP-ORACLE>:/home/sysremote/
scp wiki-backup.sql                sysremote@<IP-ORACLE>:/home/sysremote/
```

> 💡 Nếu dùng Windows, có thể dùng **WinSCP** hoặc **FileZilla** thay cho lệnh `scp`.

---

### Bước 3️⃣ — Load Docker Images

```bash
ssh sysremote@<IP-ORACLE>

# Load PostgreSQL image
docker load -i /home/sysremote/postgres-15.tar

# Load Wiki.js fork image
docker load -i /home/sysremote/wiki-fork-v26.09.12.1429.tar

# Xác nhận images đã load
docker images
# postgres     15                ...   633MB
# wiki-fork    v26.09.12.1429    ...   324MB
```

---

### Bước 4️⃣ — Dừng containers cũ (nếu đang chạy)

```bash
docker stop wiki 2>/dev/null
docker stop db   2>/dev/null
docker rm wiki   2>/dev/null
docker rm db     2>/dev/null
```

> ℹ️ `2>/dev/null` để bỏ qua lỗi nếu container chưa tồn tại.

---

### Bước 5️⃣ — Tạo hạ tầng (chỉ lần đầu)

```bash
# Tạo network
docker network create wikinet 2>/dev/null

# Tạo volume mới (nếu DB bị lỗi, xóa volume cũ trước)
docker volume rm pgdata 2>/dev/null
docker volume create pgdata

# Tạo thư mục config + file secret
sudo mkdir -p /etc/wiki
sudo chown -R sysremote:sysremote /etc/wiki

# Nhập mật khẩu DB (phải GIỐNG server cũ để restore khớp)
vi /etc/wiki/.db-secret
```

> 🔐 File `.db-secret` chứa đúng 1 dòng mật khẩu, không có khoảng trắng/xuống dòng thừa.

---

### Bước 6️⃣ — Tạo & Khởi động Container PostgreSQL

```bash
docker create --name=db \
  -e POSTGRES_DB=wiki \
  -e POSTGRES_USER=wiki \
  -e POSTGRES_PASSWORD_FILE=/etc/wiki/.db-secret \
  -v /etc/wiki/.db-secret:/etc/wiki/.db-secret:ro \
  -v pgdata:/var/lib/postgresql/data \
  --restart=unless-stopped \
  -h db \
  --network=wikinet \
  postgres:15

docker start db

# Đợi DB sẵn sàng (5-10 giây) rồi kiểm tra
sleep 10
docker logs db | tail -20
```

> ✅ Thấy dòng `database system is ready to accept connections` là DB đã sẵn sàng.

---

### Bước 7️⃣ — Restore Database

```bash
docker exec -i db psql -U wiki -d wiki < /home/sysremote/wiki-backup.sql
```

**Nếu gặp lỗi `relation already exists`** (DB mới init đã có schema trống):

```bash
# Drop và tạo lại DB sạch
docker exec db psql -U wiki -d postgres -c "DROP DATABASE wiki;"
docker exec db psql -U wiki -d postgres -c "CREATE DATABASE wiki OWNER wiki;"

# Restore lại
docker exec -i db psql -U wiki -d wiki < /home/sysremote/wiki-backup.sql
```

**Xác nhận dữ liệu đã restore:**

```bash
docker exec -it db psql -U wiki -d wiki -c "SELECT COUNT(*) FROM pages;"
docker exec -it db psql -U wiki -d wiki -c "SELECT COUNT(*) FROM users;"
```

---

### Bước 8️⃣ — Tạo & Khởi động Container Wiki.js

```bash
docker create --name=wiki \
  --network=wikinet \
  -p 80:3000 \
  -p 443:3443 \
  -h wiki \
  --restart=unless-stopped \
  -e DB_TYPE=postgres \
  -e DB_HOST=db \
  -e DB_PORT=5432 \
  -e DB_USER=wiki \
  -e DB_NAME=wiki \
  -e DB_PASS_FILE=/etc/wiki/.db-secret \
  -e UPGRADE_CHECK=false \
  -e TELEMETRY=false \
  -e UPGRADE_COMPANION=0 \
  -e HTTP_PROXY=http://10.30.112.96:8081 \
  -e HTTPS_PROXY=http://10.30.112.96:8081 \
  -e GLOBAL_AGENT_HTTP_PROXY=http://10.30.112.96:8081 \
  -e NODE_TLS_REJECT_UNAUTHORIZED=0 \
  -v /etc/wiki/.db-secret:/etc/wiki/.db-secret:ro \
  wiki-fork:v26.09.12.1429

docker start wiki
docker logs wiki -f
```

> ✅ Chờ thấy `HTTP Server: Listening on port 3000` → nhấn `Ctrl+C` để thoát xem logs.

**Giải thích các biến môi trường quan trọng:**

| Biến | Ý nghĩa |
|------|---------|
| `DB_PASS_FILE` | Đọc mật khẩu DB từ file thay vì truyền trực tiếp |
| `UPGRADE_CHECK=false` | Tắt kiểm tra cập nhật (phù hợp offline) |
| `TELEMETRY=false` | Tắt gửi dữ liệu thống kê |
| `HTTP_PROXY/HTTPS_PROXY` | Proxy nội bộ cho các kết nối ra ngoài (LDAP, OAuth...) |
| `NODE_TLS_REJECT_UNAUTHORIZED=0` | Bỏ qua kiểm tra SSL (nếu proxy dùng cert nội bộ) |

---

### Bước 9️⃣ — Kiểm tra sau deploy

```mermaid
flowchart LR
    A[Truy cập http://IP:80] --> B{Trang load?}
    B -->|Không| T1[Kiểm tra logs wiki]
    B -->|Có| C{Icons + favicon<br/>hiển thị?}
    C -->|Không| T2[Hard refresh Ctrl+Shift+R]
    C -->|Có| D{Login được?}
    D -->|Không| T3[Kiểm tra DB + auth]
    D -->|Có| E[✅ Deploy thành công]

    style E fill:#4caf50,color:#fff
    style T1 fill:#ff9800,color:#fff
    style T2 fill:#ff9800,color:#fff
    style T3 fill:#ff9800,color:#fff
```

**Checklist:**

- [ ] Truy cập `http://<IP-ORACLE>:80` — trang load bình thường
- [ ] Không có banner đỏ "DEVELOPMENT VERSION"
- [ ] Footer hiển thị `v26.09.12.1429`
- [ ] Favicon + icons hiển thị đầy đủ
- [ ] Đăng nhập được (Local + LDAP)
- [ ] Pages/Users/Comments đầy đủ từ backup
- [ ] Nếu icons lỗi: Hard refresh `Ctrl+Shift+R` hoặc mở Incognito

---

## 6. Cấu hình tự khởi động (systemd)

Để containers tự chạy lại khi server reboot:

```bash
# Tạo systemd unit files
podman generate systemd --new --name db   --files
podman generate systemd --new --name wiki --files

# Di chuyển vào thư mục user systemd
mkdir -p ~/.config/systemd/user
mv ~/container-db.service   ~/.config/systemd/user/
mv ~/container-wiki.service ~/.config/systemd/user/

# Kích hoạt
systemctl --user daemon-reload
systemctl --user enable --now container-db.service
systemctl --user enable --now container-wiki.service

# Cho phép chạy service khi user chưa login (quan trọng!)
loginctl enable-linger sysremote
```

```mermaid
flowchart TD
    R[🔌 Server reboot] --> S[systemd user services khởi động]
    S --> D1[container-db.service]
    S --> W1[container-wiki.service]
    D1 --> D2[Container db chạy]
    W1 --> W2[Container wiki chạy]
    D2 --> OK[✅ Wiki tự động online]
    W2 --> OK
    style OK fill:#4caf50,color:#fff
    style R fill:#9c27b0,color:#fff
```

---

## 7. Nâng cấp phiên bản mới

Khi có image version mới (VD `v26.XX.XX.XXXX`), quy trình nâng cấp **giữ nguyên dữ liệu**:

```mermaid
flowchart LR
    A[Chuyển image mới<br/>scp] --> B[docker load image mới]
    B --> C[Stop + rm container wiki cũ]
    C --> D[Tạo container wiki<br/>với tag mới]
    D --> E[docker start wiki]
    E --> F{Logs OK?}
    F -->|OK| G[✅ Nâng cấp xong]
    F -->|Lỗi| H[Rollback về image cũ]
    style G fill:#4caf50,color:#fff
    style H fill:#f44336,color:#fff
```

```bash
# 1. Chuyển + load image mới
scp wiki-fork-vNEW.tar sysremote@<IP>:/home/sysremote/
docker load -i /home/sysremote/wiki-fork-vNEW.tar

# 2. Thay container wiki (DB và volume giữ nguyên!)
docker stop wiki && docker rm wiki
docker create --name=wiki ... wiki-fork:vNEW   # giữ nguyên các -e / -v / -p
docker start wiki && docker logs wiki -f
```

> ⚠️ **Chỉ thay container `wiki`** — KHÔNG đụng vào container `db` và volume `pgdata`. Migration DB tự chạy khi wiki khởi động.

**Rollback (nếu lỗi):**

```bash
docker stop wiki && docker rm wiki
docker create --name=wiki ... wiki-fork:<version-cũ>
docker start wiki
```

---

## 8. Xử lý sự cố

### ❌ `pg_dump: executable file not found`

**Nguyên nhân:** Chạy nhầm vào container `wiki` (chỉ có Node.js).

```bash
# ĐÚNG: chạy vào container db
docker exec db pg_dump -U wiki -d wiki > ~/backup.sql
```

---

### ❌ Migration lỗi `relation already exists`

Fork đã xử lý bằng `hasTable` check. Nếu vẫn lỗi:

```bash
docker exec -it db psql -U wiki -d wiki -c "SELECT * FROM migrations_lock;"
docker exec -it db psql -U wiki -d wiki -c "UPDATE migrations_lock SET is_locked = 0;"
docker restart wiki
```

---

### ❌ Icons / Favicon không hiển thị

```bash
# 1. Kiểm tra container đúng image
docker inspect wiki --format='{{.Config.Image}}'
# Phải là: wiki-fork:v26.09.12.1429

# 2. Test asset có serve được không
curl -I http://localhost:80/_assets/favicon.ico
```

Nếu vẫn lỗi → **Hard refresh** trình duyệt (`Ctrl+Shift+R`) hoặc mở **Incognito**.

---

### ❌ Wiki không khởi động — lỗi kết nối DB

```bash
# Kiểm tra db đang chạy
docker ps | grep db

# Kiểm tra cả 2 cùng network wikinet
docker inspect wiki --format='{{json .NetworkSettings.Networks}}'
docker inspect db   --format='{{json .NetworkSettings.Networks}}'
```

---

### ❌ LDAP login lỗi `Cannot read properties of undefined (reading 'key')`

Fork `v26.09.12.1429` đã fix + bật log chi tiết. Xem log để chẩn đoán:

```bash
docker logs wiki | grep "LDAP LOGIN ERROR"
```

Log sẽ hiện user nào lỗi kèm stack trace chính xác.

---

### ❌ Restore lỗi `database wiki does not exist`

```bash
docker exec db psql -U wiki -d postgres -c "CREATE DATABASE wiki OWNER wiki;"
docker exec -i db psql -U wiki -d wiki < /home/sysremote/wiki-backup.sql
```

---

### ❌ Container restart liên tục

```bash
# Xem lý do crash
docker logs wiki --tail 50

# Kiểm tra tài nguyên
docker stats --no-stream
```

---

## 9. Phụ lục: Lệnh copy-paste nhanh

```bash
# ===== TRÊN SERVER CŨ (backup) =====
docker exec db pg_dump -U wiki -d wiki > ~/wiki-backup.sql

# ===== CHUYỂN FILES (từ máy dev) =====
scp wiki-fork-v26.09.12.1429.tar sysremote@ORACLE:/home/sysremote/
scp postgres-15.tar              sysremote@ORACLE:/home/sysremote/
scp wiki-backup.sql              sysremote@ORACLE:/home/sysremote/

# ===== TRÊN ORACLE LINUX =====
# Load images
docker load -i /home/sysremote/postgres-15.tar
docker load -i /home/sysremote/wiki-fork-v26.09.12.1429.tar

# Dọn cũ + tạo hạ tầng
docker stop wiki db 2>/dev/null; docker rm wiki db 2>/dev/null
docker volume rm pgdata 2>/dev/null; docker volume create pgdata
docker network create wikinet 2>/dev/null

# DB
docker create --name=db -e POSTGRES_DB=wiki -e POSTGRES_USER=wiki -e POSTGRES_PASSWORD_FILE=/etc/wiki/.db-secret -v /etc/wiki/.db-secret:/etc/wiki/.db-secret:ro -v pgdata:/var/lib/postgresql/data --restart=unless-stopped -h db --network=wikinet postgres:15
docker start db
sleep 10

# Restore
docker exec -i db psql -U wiki -d wiki < /home/sysremote/wiki-backup.sql

# Wiki
docker create --name=wiki --network=wikinet -p 80:3000 -p 443:3443 -h wiki --restart=unless-stopped -e DB_TYPE=postgres -e DB_HOST=db -e DB_PORT=5432 -e DB_USER=wiki -e DB_NAME=wiki -e DB_PASS_FILE=/etc/wiki/.db-secret -e UPGRADE_CHECK=false -e TELEMETRY=false -e UPGRADE_COMPANION=0 -e HTTP_PROXY=http://10.30.112.96:8081 -e HTTPS_PROXY=http://10.30.112.96:8081 -e GLOBAL_AGENT_HTTP_PROXY=http://10.30.112.96:8081 -e NODE_TLS_REJECT_UNAUTHORIZED=0 -v /etc/wiki/.db-secret:/etc/wiki/.db-secret:ro wiki-fork:v26.09.12.1429
docker start wiki
docker logs wiki -f
```

---

*Tài liệu này mô tả quy trình deploy cho Wiki.js Fork `v26.09.12.1429`. Khi có phiên bản mới, thay thế tên image/tar tương ứng.*
