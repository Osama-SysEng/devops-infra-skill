---
name: networks-servers
description: Super-powered networks-servers skill — Linux CLI, systemd, networking, datacenter, backup, monitoring, and secrets management for AI agents.
version: "2.0.0"
category: infrastructure
technologies:
  - linux
  - systemd
  - networking
  - vlan
  - firewall
  - monitoring
agent_compatible:
  - OpenCode
  - Claude-Code
  - Cline
  - Hermes-agent
permissions_needed:
  - edit
  - shell
  - read
---

# 🌐 Networks-Servers — مهارة الشبicaciones والخوادم الفائقة

## ما يمكن لهذه المهارة أن تفعله في أي وكيل ذكاء اصطناعي

هذه المهارة تحول أي وكيل إلى **مهندس شبكات وبنية تحتية** capable من إدارة خوادم Linux، خدمات systemd، شبكات VLAN، جدران نارية، مراكز بيانات، نسخ احتياطي، ومراقبة مع إدارة أسرار آمنة.

القدرات:
1. خوادم: Linux CLI، خدمات systemd، نسخ احتياطي آلي مختبر الاستعادة، تحديثات مجدولة
2. شبكات: VLANs/فصل، جدران نارية، CCTV/أجهزة موثقة، مراقبة uptime وتنبيهات
3. مراكز بيانات/سحب خاصة: توثيق الطوبولوجيا + قدرة + تبريد/طاقة + خطة تعافي
4. Railway/Render/AWS للنماذج، خاص للإنتاج الحساس
5. أسرار الشبكة والأجهزة في خزنة، لا في مستندات مكشوفة

---

## 📋 القواعد الجوهرية (إلزامية)

### 1. الخوادم
- Linux CLI لإدارة الخوادم
- خدمات systemd للنشر والتشغيل
- نسخ احتياطي آلي مع اختبار استعادة
- تحديثات مجدولة

### 2. الشبكات
- VLANs/فصل للشبكات
- جدران نارية (firewall)
- CCTV/أجهزة موثقة
- مراقبة uptime وتنبيهات

### 3. مراكز البيانات
- توثيق الطوبولوجيا + قدرة + تبريد/طاقة + خطة تعافٍ
- Railway/Render/AWS للنماذج (التطوير/الاختبار)
- خاص للإنتاج الحساس (بنية تحتية خاصة)

### 4. الأسرار
- أسرار الشبكة والأجهزة في خزنة (Vault/مدير أسرار)، لا في مستندات مكشوفة

---

## 🧩 أمثلة عملية

### مثال 1: خدمة systemd
```ini
# /etc/systemd/system/my-app.service
[Unit]
Description=My AI Agent Backend Service
After=network.target postgresql.service redis.service
Wants=postgresql.service redis.service

[Service]
Type=exec
User=appuser
Group=appuser
WorkingDirectory=/opt/my-app
EnvironmentFile=/opt/my-app/.env
ExecStart=/usr/bin/uvicorn app.main:app --workers 4 --host 0.0.0.0 --port 8000
ExecReload=/bin/kill -HUP $MAINPID
Restart=always
RestartSec=5
StandardOutput=journal
StandardError=journal

# حدود أمان
NoNewPrivileges=true
ProtectSystem=strict
ReadWritePaths=/opt/my-app/logs /opt/my-app/data
PrivateTmp=true

[Install]
WantedBy=multi-user.target
```

### مثال 2: إعدادات جدار ناري (UFW)
```bash
# تفعيل جدار الحماية
ufw default deny incoming
ufw default allow outgoing

# السماح بـ SSH فقط من شبكات محددة
ufw allow from 10.0.0.0/8 to any port 22 proto tcp

# السماح بـ HTTP/HTTPS
ufw allow 80/tcp
ufw allow 443/tcp

# السماح بـ PostgreSQL من subnet محددة فقط
ufw allow from 10.0.1.0/24 to any port 5432 proto tcp

# تفعيل الجدار
ufw enable
```

### مثال 3: تكوين VLAN 분리
```bash
# إنشاء VLANs
ip link add link eth0 name eth0.10 type vlan id 10  # شبكة الإنتاج
ip link add link eth0 name eth0.20 type vlan id 20  # شبكة التطوير
ip link add link eth0 name eth0.30 type vlan id 30  # شبكة الإدارة

# تعيين عناوين IP
ip addr add 10.0.10.1/24 dev eth0.10
ip addr add 10.0.20.1/24 dev eth0.20
ip addr add 10.0.30.1/24 dev eth0.30

# تفعيل الواجهات
ip link set eth0.10 up
ip link set eth0.20 up
ip link set eth0.30 up

# فصل بين الشبكات (لا توجيه بين VLANs افتراضياً)
# يمكن إضافة قواعد iptables للتحكم في التواصل
```

### مثال 4: سكربت نسخ احتياطي مع اختبار استعادة
```bash
#!/bin/bash
# backup.sh

set -euo pipefail

BACKUP_DIR="/backups"
DATE=$(date +%Y%m%d_%H%M%S)
DB_NAME="myapp_db"
RETENTION_DAYS=30

# إنشاء نسخة احتياطية لقاعدة البيانات
pg_dump -h localhost -U postgres -d "$DB_NAME" | gzip > "$BACKUP_DIR/${DB_NAME}_${DATE}.sql.gz"

# نسخ ملفات التكوين
tar -czf "$BACKUP_DIR/config_${DATE}.tar.gz" /etc/my-app /opt/my-app/.env

# حذف النسخ الأقدم من فترة الاحتفاظ
find "$BACKUP_DIR" -name "*.sql.gz" -mtime +$RETENTION_DAYS -delete
find "$BACKUP_DIR" -name "*.tar.gz" -mtime +$RETENTION_DAYS -delete

# اختبار الاستعادة (اختياري - يمكن تشغيله بشكل منفصل)
# gunzip -c "$BACKUP_DIR/${DB_NAME}_${DATE}.sql.gz" | psql -h localhost -U postgres -d test_restore

echo "Backup completed: ${DATE}"
```

### مثال 5: مراقبة uptime مع systemd timer
```ini
# /etc/systemd/system/monitor.timer
[Unit]
Description=Run uptime monitoring every 5 minutes

[Timer]
OnCalendar=*:0/5
Persistent=true

[Install]
WantedBy=timers.target
```

```ini
# /etc/systemd/system/monitor.service
[Unit]
Description=Uptime monitoring script

[Service]
Type=oneshot
ExecStart=/usr/local/bin/monitor-uptime.sh
```

```bash
#!/bin/bash
# /usr/local/bin/monitor-uptime.sh
UPTIME=$(uptime -p)
LOAD=$(cat /proc/loadavg | awk '{print $1}')
MEMORY_FREE=$(free -m | awk '/Mem:/ {print $4}')

# إرسال التنبيه إذا كان التحميل عالياً أو الذاكرة منخفضة
if (( $(echo "$LOAD > 4.0" | bc -l) )); then
    systemd-cat -p warning <<< "High load detected: $LOAD"
fi

if [ "$MEMORY_FREE" -lt 500 ]; then
    systemd-cat -p warning <<< "Low memory: ${MEMORY_FREE}MB free"
fi

systemd-cat -p info <<< "System status: $UPTIME, Load: $LOAD, Free RAM: ${MEMORY_FREE}MB"
```

---

## 🔌 دليل التكامل مع الوكلاء

```yaml
description: "Networks-Servers skill — Linux + systemd + Networking + Datacenter"
mode: edit
permissions: [edit, shell, read]
```

---

## 🧪 testes

```python
# tests/test_networks_skill.py
import pytest
import os

def test_systemd_service_exists():
    """التحقق من وجود ملف خدمة systemd."""
    service_path = "/etc/systemd/system/my-app.service"
    # في بيئة التطوير، التحقق من وجود ملف القالب
    assert os.path.exists("deploy/my-app.service") or os.path.exists(service_path)

def test_firewall_rules_documented():
    """التحقق من توثيق قواعد الجدار الناري."""
    assert os.path.exists("docs/firewall.md") or os.path.exists("SECURITY.md")
```

---

## 📊 معيار الإنجاز

- [ ] خدمات systemd للنشر والتشغيل
- [ ] نسخ احتياطي آلي مع اختبار استعادة
- [ ] تحديثات مجدولة
- [ ] VLANs/فصل للشبكات
- [ ] جدران نارية مع قواعد موثقة
- [ ] مراقبة uptime وتنبيهات
- [ ] توثيق الطوبولوجيا + قدرة + تبريد/طاقة + خطة تعافٍ
- [ ] أسرار في خزنة لا في مستندات مكشوفة

---

## 🔒 حقوق الاستخدام

مفتوحة المصدر تحت رخصة **MIT**.
