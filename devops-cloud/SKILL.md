---
name: devops-cloud
description: Super-powered DevOps skill — Docker + CI/CD + Deploy + Edge with stateless design, idempotency, and production deployment rules for AI agents.
version: "2.0.0"
category: devops
technologies:
  - docker
  - ci-cd
  - kubernetes
  - ci
  - edge
  - postgresql
  - redis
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

# 🚀 DevOps-Cloud — مهارة DevOps والسحابة الفائقة

## ما يمكن لهذه المهارة أن تفعله في أي وكيل ذكاء اصطناعي

هذه المهارة تحول أي وكيل إلى **مهندس DevOps محترف** capable من بناء أنظمة حاويات Docker، خطوط CI/CD، نشر إنتاجي، وتصميم للحافة (Edge) مع تصميم Stateless وتطابق idempotency.

القدرات:
1. Dockerfiles احترافية مع HEALTHCHECK و WORKDIR الصحيح
2. .dockerignore يمنع الملفات غير المرغوب فيها
3. CI لكل مشروع مع pytest و collect-only للخدمات المتعددة
4. تصميم للضغط: stateless + Postgres/Redis خارجية + idempotency عبر DB
5. منطق حرج يعمل offline أولاً، والمزامنة لاحقة (Edge)

---

## 📋 القواعد الجوهرية (إلزامية)

### 1. Dockerfile
- WORKDIR جذر الباكند + `CMD uvicorn app.main:app --workers 4`
- HEALTHCHECK على مسار موجود فعلياً (تحقق من main.py)

### 2. .dockerignore
يمنع: `__pycache__/*.pyc/.git/.env/node_modules/.pytest_cache`

### 3. CI لكل مشروع
- تثبيت المتطلبات + pytest (أو collect-only للـ multi-service)
- لا CI يفشل على main

### 4. التصميم للضغط
- stateless + Postgres/Redis خارجية
- idempotency عبر DB لا الذاكرة (راجع درس Fleet store)

### 5. Edge
- منطق حرج يعمل offline أولاً، والمزامنة لاحقة

---

## 🧩 أمثلة عملية

### مثال 1: Dockerfile Produktions
```dockerfile
FROM python:3.14-slim

WORKDIR /app

RUN pip install --no-cache-dir --upgrade pip

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 8000

HEALTHCHECK --interval=30s --timeout=10s --start-period=5s --retries=3 \
  CMD curl -f http://localhost:8000/health || exit 1

CMD ["uvicorn", "app.main:app", "--workers", "4", "--host", "0.0.0.0", "--port", "8000"]
```

### مثال 2: .dockerignore
```
__pycache__/
*.pyc
*.pyo
*.pyd
.git/
.gitignore
.env
.env.example
.env.production
node_modules/
.npm/
.pytest_cache/
.coverage
htmlcov/
.tox/
.venv/
venv/
.idea/
.vscode/
*.log
.DS_Store
```

### مثال 3: GitHub Actions CI
```yaml
# .github/workflows/ci.yml
name: CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:15
        env:
          POSTGRES_PASSWORD: postgres
        options: >-
          --health-cmd "pg_isready -U postgres"
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5
      redis:
        image: redis:7
        options: >-
          --health-cmd "redis-cli ping"
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5

    steps:
      - uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.14"

      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          pip install -r requirements.txt
          pip install pytest pytest-asyncio ruff

      - name: Run ruff check
        run: ruff check .

      - name: Run ruff format
        run: ruff format --check .

      - name: Run pytest
        env:
          DATABASE_URL: postgresql://postgres:postgres@localhost:5432/test
          REDIS_URL: redis://localhost:6379/0
        run: pytest

  collect-only:
    runs-on: ubuntu-latest
    needs: test
    if: github.event_name == 'push' && github.ref == 'refs/heads/main'
    steps:
      - uses: actions/checkout@v4
      - name: Collect tests only (multi-service)
        run: pytest --collect-only -q
```

---

## 🔌 دليل التكامل مع الوكلاء

```yaml
description: "DevOps-Cloud skill — Docker + CI/CD + Deploy + Edge"
mode: edit
permissions: [edit, shell, read]
```

---

## 🧪 testes

```python
# tests/test_devops_skill.py
import subprocess
import os

def test_dockerfile_exists():
    """التحقق من وجود Dockerfile."""
    assert os.path.exists("Dockerfile")

def test_dockerignore_exists():
    """التحقق من وجود .dockerignore."""
    assert os.path.exists(".dockerignore")

def test_healthcheck_in_dockerfile():
    """التحقق من وجود HEALTHCHECK في Dockerfile."""
    with open("Dockerfile", "r") as f:
        content = f.read()
    assert "HEALTHCHECK" in content
```

---

## 📊 معيار الإنجاز

- [ ] Dockerfile مع WORKDIR جذر الباكند + CMD uvicorn + HEALTHCHECK
- [ ] .dockerignore يمنع __pycache__/*.pyc/.git/.env/node_modules/.pytest_cache
- [ ] CI يعمل مع pytest (أو collect-only للـ multi-service)
- [ ] لا CI يفشل على main
- [ ] تصميم stateless + Postgres/Redis خارجية
- [ ] idempotency عبر DB لا الذاكرة
- [ ] منطق Edge يعمل offline أولاً

---

## 🔒 حقوق الاستخدام

مفتوحة المصدر تحت رخصة **MIT**.
