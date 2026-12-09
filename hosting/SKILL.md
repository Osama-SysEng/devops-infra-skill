---
name: hosting
description: Super-powered hosting skill — Deployment, Cloudflare, VPS, Docker Compose, TLS, CORS, health checks, and backup for AI agents.
version: "2.0.0"
category: hosting
technologies:
  - cloudflare
  - vps
  - docker-compose
  - tls
  - lets-encrypt
  - cors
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

# 🌍 Hosting — مهارة الاستضافة والنشر الفائقة

## ما يمكن لهذه المهارة أن تفعله في أي وكيل ذكاء اصطناعي

هذه المهارة تحول أي وكيل إلى **مهندس نشر واستضافة** capable من نشر التطبيقات على VPS، Docker Compose، Cloudflare، Vercel، مع TLS، نسخ احتياطي، ومراقبة.

القدرات:
1. التطوير/العرض: Cloudflare Quick Tunnel للنطاق المحلي + Vercel للواجهات الثابتة
2. الإنتاج: VPS + Docker Compose + نطاق + TLS (Let's Encrypt) + نسخ احتياطي مختبر الاستعادة
3. named Tunnel للروابط الثابتة (يتطلب حساب Cloudflare + دومين)
4. CORS: أصول صريحة + regex لمعاينات Vercel فقط
5. TrustProxies خلف الأنفاق + rate-limit لكل خدمة
6. مراقبة: فحوص /health + تنبيه توقف + سجلات مركزية
7. اللابتوب ليس إنتاجاً (النوم = التوقف)

---

## 📋 القواعد الجوهرية (إلزامية)

### 1. التطوير/العرض
- Cloudflare Quick Tunnel للنطاق المحلي (+ `127.0.0.1` لا `localhost`)
- الواجهات الثابتة على Vercel مع `NEXT_PUBLIC_*` وقت البناء + redeploy بعد أي متغير

### 2. الإنتاج
- VPS + Docker Compose + نطاق + TLS (Let's Encrypt)
- نسخ احتياطي مختبر الاستعادة
- أسرار من مدير أسرار، لا ملفات

### 3. named Tunnel
- للروابط الثابتة (يتطلب حساب Cloudflare + دومين)
- حدود Quick (200 طلب، بلا SSE)

### 4. CORS
- أصول صريحة + regex لمعاينات Vercel فقط
- TrustProxies خلف الأنفاق
- rate-limit لكل خدمة

### 5. المراقبة
- فحوص `/health` + تنبيه توقف + سجلات مركزية
- اللابتوب ليس إنتاجاً (النوم = التوقف)

---

## 🧩 أمثلة عملية

### مثال 1: Docker Compose للإنتاج
```yaml
# docker-compose.yml
version: "3.8"

services:
  app:
    build: .
    ports:
      - "8000:8000"
    environment:
      - DATABASE_URL=postgresql://user:password@db:5432/appdb
      - REDIS_URL=redis://redis:6379/0
      - SECRET_KEY=${SECRET_KEY}
      - ENV=production
    depends_on:
      - db
      - redis
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8000/health"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 10s
    networks:
      - app-network

  db:
    image: postgres:15
    environment:
      - POSTGRES_USER=user
      - POSTGRES_PASSWORD=${DB_PASSWORD}
      - POSTGRES_DB=appdb
    volumes:
      - postgres_data:/var/lib/postgresql/data
    restart: unless-stopped
    networks:
      - app-network

  redis:
    image: redis:7-alpine
    restart: unless-stopped
    networks:
      - app-network

  nginx:
    image: nginx:alpine
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx.conf:/etc/nginx/conf.d/default.conf:ro
      - ./certbot/conf:/etc/letsencrypt:ro
    depends_on:
      - app
    restart: unless-stopped
    networks:
      - app-network

volumes:
  postgres_data:

networks:
  app-network:
    driver: bridge
```

### مثال 2: إعداد nginx مع TLS (Let's Encrypt)
```nginx
# nginx.conf
server {
    listen 80;
    server_name api.example.com;
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl http2;
    server_name api.example.com;

    ssl_certificate /etc/letsencrypt/live/api.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/api.example.com/privkey.pem;
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers HIGH:!aNULL:!MD5;

    location / {
        proxy_pass http://app:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        
        # CORS
        add_header 'Access-Control-Allow-Origin' 'https://app.example.com' always;
        add_header 'Access-Control-Allow-Methods' 'GET, POST, PUT, DELETE, OPTIONS' always;
        add_header 'Access-Control-Allow-Headers' 'DNT,User-Agent,X-Requested-With,If-Modified-Since,Cache-Control,Content-Type,Range,Authorization' always;
        add_header 'Access-Control-Allow-Credentials' 'true' always;
        
        if ($request_method = 'OPTIONS') {
            add_header 'Access-Control-Allow-Origin' 'https://app.example.com' always;
            add_header 'Access-Control-Allow-Methods' 'GET, POST, PUT, DELETE, OPTIONS' always;
            add_header 'Access-Control-Allow-Headers' 'DNT,User-Agent,X-Requested-With,If-Modified-Since,Cache-Control,Content-Type,Range,Authorization' always;
            add_header 'Access-Control-Max-Age' 1728000;
            add_header 'Content-Type' 'text/plain; charset=utf-8';
            add_header 'Content-Length' 0;
            return 204;
        }
    }

    location /health {
        proxy_pass http://app:8000/health;
        access_log off;
    }
}
```

### مثال 3: Cloudflare Quick Tunnel
```bash
# تشغيل النفق للتطوير المحلي
cloudflared tunnel --url http://localhost:8000

# الإخراج سيعطي نطاقاً مثل: https://abc123.cloudflarequicktech.com
# يمكن استخدام هذا النطاق للعروض التوضيحية المؤقتة
```

### مثال 4: named Tunnel للروابط الثابتة
```bash
# إنشاء النفق الدائم
cloudflared tunnel create my-app-tunnel

# تعيين النطاق
cloudflared tunnel route dns my-app-tunnel api.example.com

# تشغيل النفق
cloudflared tunnel run my-app-tunnel
```

### مثال 5: فحص الصحة (Health Check)
```python
# app/main.py - Endpoint /health
from fastapi import FastAPI
from fastapi.responses import JSONResponse
import time

app = FastAPI()

START_TIME = time.time()

@app.get("/health")
async def health_check():
    """فحص صحة الخدمة لمراقبة الإنتاج."""
    uptime = time.time() - START_TIME
    return JSONResponse(
        status_code=200,
        content={
            "status": "healthy",
            "uptime_seconds": round(uptime, 2),
            "timestamp": time.time(),
            "service": "my-app",
            "version": "2.0.0",
        },
    )
```

### مثال 6: Copilot: إعداد Vercel للواجهة الثابتة
```json
// vercel.json
{
  "version": 2,
  "builds": [
    {
      "src": "package.json",
      "use": "@vercel/static-build",
      "config": {
        "distDir": "dist"
      }
    }
  ],
  "routes": [
    {
      "src": "/(.*)",
      "dest": "/index.html"
    }
  ],
  "env": {
    "NEXT_PUBLIC_API_URL": "@next_public_api_url"
  }
}
```

---

## 🔌 دليل التكامل مع الوكلاء

```yaml
description: "Hosting skill — Deployment + Cloudflare + VPS + Docker Compose"
mode: edit
permissions: [edit, shell, read]
```

---

## 🧪 testes

```python
# tests/test_hosting_skill.py
import pytest
import os

def test_docker_compose_exists():
    """التحقق من وجود docker-compose للإنتاج."""
    assert os.path.exists("docker-compose.yml")

def test_health_endpoint():
    """التحقق من وجود Endpoint /health."""
    # يمكن اختبار هذا عبر تشغيل التطبيق والطلب على /health
    pass

def test_nginx_config_exists():
    """التحقق من وجود إعداد nginx."""
    assert os.path.exists("nginx.conf") or os.path.exists("deploy/nginx.conf")
```

---

## 📊 معيار الإنجاز

- [ ] Docker Compose للإنتاج مع app, db, redis, nginx
- [ ] TLS مع Let's Encrypt
- [ ] نسخ احتياطي مختبر الاستعادة
- [ ] أسرار من مدير أسرار، لا ملفات
- [ ] CORS مع أصول صريحة
- [ ] rate-limit لكل خدمة
- [ ] فحص /health + تنبيه توقف + سجلات مركزية
- [ ] Cloudflare Quick Tunnel للتطوير
- [ ] named Tunnel للروابط الثابتة (اختياري)

---

## 🔒 حقوق الاستخدام

مفتوحة المصدر تحت رخصة **MIT**.
