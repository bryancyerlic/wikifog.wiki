1. Backup database (chạy một lần)
bash

mkdir -p ~/backup
docker exec db pg_dump -U wiki -d wiki --format=plain --clean --if-exists \
  | gzip > ~/backup/wiki-db-$(date +%Y%m%d_%H%M%S).sql.gz
Không dùng -t với docker exec khi pipe, vì sẽ làm hỏng file. Kiểm tra file sau khi backup:

bash

ls -lh ~/backup/
gunzip -t ~/backup/wiki-db-*.sql.gz && echo "File OK"
zcat ~/backup/wiki-db-*.sql.gz | grep -c "^CREATE TABLE"    # phải ra một số > 0
2. Backup file đính kèm của Hỏi đáp
File đính kèm lưu trên đĩa tại /wiki/data/support-uploads trong container wiki, không nằm trong DB nên pg_dump không lấy được.

bash

docker cp wiki:/wiki/data/support-uploads ~/backup/support-uploads-$(date +%Y%m%d) \
  || echo "Chưa có file đính kèm nào"
3. Backup tự động hằng ngày (giữ 7 bản)
Tạo file ~/backup-wiki.sh:

bash

#!/bin/bash
set -o pipefail
BACKUP_DIR=/home/sysremote/backup
mkdir -p "$BACKUP_DIR"
TS=$(date +%Y%m%d_%H%M%S)

# Ghi ra file tạm, chỉ đổi tên khi dump thành công để không để lại bản lỗi
if docker exec db pg_dump -U wiki -d wiki --format=plain --clean --if-exists | gzip > "$BACKUP_DIR/.tmp.sql.gz"; then
  mv "$BACKUP_DIR/.tmp.sql.gz" "$BACKUP_DIR/wiki-db-$TS.sql.gz"
else
  rm -f "$BACKUP_DIR/.tmp.sql.gz"
  echo "$(date) BACKUP FAILED" >> "$BACKUP_DIR/backup.log"
  exit 1
fi

# Giữ 7 bản mới nhất
ls -t "$BACKUP_DIR"/wiki-db-*.sql.gz | tail -n +8 | xargs -r rm -f
Cấp quyền và đặt lịch 2 giờ sáng mỗi ngày:

bash

chmod +x ~/backup-wiki.sh
(crontab -l 2>/dev/null; echo "0 2 * * * /home/sysremote/backup-wiki.sh") | crontab -
4. Restore khi cần
bash

gunzip -c ~/backup/wiki-db-XXXX.sql.gz | docker exec -i db psql -U wiki -d wiki
docker restart wiki
Bạn nên thử restore ít nhất một lần trên máy khác để chắc bản backup dùng được.

Cảnh báo về file đính kèm khi nâng cấp image
Theo tài liệu deploy, container wiki hiện chỉ mount file .db-secret chứ không có volume cho /wiki/data. Khi bạn xóa container để chạy image mới, thư mục support-uploads sẽ mất theo. Bản đang chạy trên production là v26.10.24.1502, chưa có tính năng Hỏi đáp, nên hiện chưa có file đính kèm nào để mất. Tuy vậy, từ lần deploy này bạn nên thêm một dòng volume vào lệnh docker create:

bash

docker create --name=wiki \
  ... (giữ nguyên các tham số hiện tại) ...
  -v wikidata:/wiki/data \
  wiki-fork:v26.11.06.1034
Dùng named volume gắn vào /wiki/data là cách an toàn nhất, vì thư mục này trong image đã thuộc user node. Nếu chỉ mount /wiki/data/support-uploads, thư mục sẽ thuộc root và upload sẽ lỗi quyền. Sau khi gắn volume, các lần nâng cấp sau giữ nguyên file đính kèm.