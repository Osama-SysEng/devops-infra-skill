---
name: observability-logging
description: Super-powered observability skill — Structured JSON logging, tamper-proof audit chains, request IDs, and production logging rules for AI agents.
version: "2.0.0"
category: observability
technologies:
  - json-logging
  - contextvars
  - audit-chain
  - loki
  - grafana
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

# 📝 Observability-Logging — مهارة المراقبة والتسجيل الفائقة

## ما يمكن لهذه المهارة أن تفعله في أي وكيل ذكاء اصطناعي

هذه المهارة تحول أي وكيل إلى **مهندس مراقبة وتسجيل إنتاجي** capable من بناء تسجيل منظم JSON، سلسلة تجزئة مضادة للتلاعب، معرفات طلبات، وقواعد تسجيل إنتاجية.

القدرات:
1. السطر = JSON: timestamp + level + service + env + version + request_id + event + سياق HTTP
2. وحدة مركزية stdlib فقط: JsonFormatter + request_id عبر contextvars + get_logger + LOG_LEVEL من env
3. Middleware: يقبل X-Request-ID أو يولد UUID، يربطه بالسياق، يعيده في الرد، يسجل سطر وصول واحد
4. الأخطاء تُسجل مرة واحدة عند الحد الذي يعالجها، مع stack كامل
5. سلامة: لا أسرار/توكنز/كوكيز في السجلات، no raw request bodies، user_id/tenant_id كمعرفات فقط
6. سجل مقاوم للتلاعب: JSONL مع سلسلة تجزئة (كل سطر يحمل hash السطر السابق)
7. التجميع المركزي (Loki/Grafana) يحتاج Docker — موثّق في docs/LOGGING.md

---

## 📋 القواعد الجوهرية (إلزامية)

### 1. تنسيق السطر (الذهبية)
السطر = JSON: `timestamp` (UTC ISO-8601 ms) + `level` + `service` + `env` + `version` + `request_id` + `event` (اسم ثابت مثل `payment.failed`) + سياق HTTP (route/status/duration_ms).

### 2. وحدة المركز (stdlib فقط)
- `logging_utils.py` لكل باكند: `JsonFormatter` + `request_id` عبر `contextvars` + `get_logger(name)` + `LOG_LEVEL` من env (افتراضي info إنتاجاً، debug محلياً)
- Middleware: يقبل `X-Request-ID` أو يولد UUID، يربطه بالسياق، يعيده في الرد، ويسجل سطر وصول واحد (method/route/status/duration/user)
- الأخطاء تُسجل مرة واحدة عند الحد الذي يعالجها، مع stack كامل

### 3. السلامة (إلزامي)
- لا كلمات سر/توكنز/كوكيز/headers مصادقة في السجلات أبداً (mask أو generic)
- لا أجسام طلبات خام افتراضياً. مدخلات المستخدم حقول منظمة لا concatenation (منع حقن السجلات)
- user_id/tenant_id كمُعرّفات فقط، لا إيميلات

### 4. سجل مقاوم للتلاعب
- سجل JSONL مسطّح يُعدَّل بصمت. المضاد: سلسلة تجزئة — كل سطر يحمل `hash` السطر السابق، وأي تعديل/حذف يكسر السلسلة ويكتشفه `verify_chain()`
- الصيغة: `{timestamp, event, actor, target, outcome, request_id, details, prev, hash}` — والحساب على المحتوى بعد استبعاد `hash` نفسه
- الأسرار تُحذف قبل الكتابة (قائمة مفاتيح حمراء: token/secret/password/authorization/cookie...) — لا تُكتب ثم تُخفى
- استخدمه في طبقة الأمان لا في السجل التشغيلي: السجل التشغيلي JSON عادي للقياس، وسجل التدقيق سلسلة تجزئة للمسؤولية

### 5. التجميع المركزي
- التجميع المركزي (Loki/Grafana) يحتاج Docker — موثّق في `docs/LOGGING.md` لكل مشروع ويُفعَّل عند توفر المحرك، لا قبله
- لا OpenTelemetry حتى تستقر الأساسيات

---

## 🧩 أمثلة عملية

### مثال 1: وحدة التسجيل المنظم (stdlib فقط)
```python
# app/core/logging_utils.py
import json
import logging
import sys
import uuid
from contextvars import ContextVar
from datetime import datetime, timezone
from typing import Any, Dict, Optional

# معرف الطلب عبر contextvars (آمن للخيوط والـ async)
request_id_var: ContextVar[Optional[str]] = ContextVar("request_id", default=None)

class JsonFormatter(logging.Formatter):
    """منسق سجلات JSON منظم."""
    
    def format(self, record: logging.LogRecord) -> str:
        log_entry = {
            "timestamp": datetime.now(timezone.utc).isoformat(timespec="milliseconds"),
            "level": record.levelname,
            "service": getattr(record, "service", "unknown"),
            "env": getattr(record, "env", "development"),
            "version": getattr(record, "version", "2.0.0"),
            "request_id": request_id_var.get() or "system",
            "event": getattr(record, "event", record.getMessage()),
            "logger": record.name,
            "module": record.module,
            "line": record.lineno,
        }
        
        # إضافة سياق HTTP إذا توفّر
        if hasattr(record, "route"):
            log_entry["route"] = record.route
        if hasattr(record, "status"):
            log_entry["status"] = record.status
        if hasattr(record, "duration_ms"):
            log_entry["duration_ms"] = record.duration_ms
        if hasattr(record, "user_id"):
            log_entry["user_id"] = record.user_id
        
        # إضافة الاستثناء إذا توفّر
        if record.exc_info:
            log_entry["exception"] = self.formatException(record.exc_info)
        
        return json.dumps(log_entry, ensure_ascii=False, separators=(",", ":"))

def get_logger(name: str, service: str = "app", env: str = "development", version: str = "2.0.0") -> logging.Logger:
    """إنشاء مسجل مع تنسيق JSON."""
    logger = logging.getLogger(name)
    logger.setLevel(logging.INFO)
    
    if not logger.handlers:
        handler = logging.StreamHandler(sys.stdout)
        handler.setFormatter(JsonFormatter())
        logger.addHandler(handler)
        logger.propagate = False
    
    # إضافة سمات افتراضية
    logger.service = service
    logger.env = env
    logger.version = version
    
    return logger

def set_request_id(request_id: Optional[str] = None) -> str:
        """تعيين معرف الطلب للسياق الحالي."""
        if request_id is None:
            request_id = str(uuid.uuid4())
        request_id_var.set(request_id)
        return request_id

def get_request_id() -> Optional[str]:
    """الحصول على معرف الطلب الحالي."""
    return request_id_var.get()
```

### مثال 2: Middleware ل FastAPI مع معرف الطلب
```python
# app/middleware/request_id.py
import uuid
from fastapi import Request, Response
from starlette.middleware.base import BaseHTTPMiddleware
from app.core.logging_utils import set_request_id, get_logger, request_id_var
import time

logger = get_logger("middleware", service="api", env="production", version="2.0.0")

class RequestIDMiddleware(BaseHTTPMiddleware):
    """وسيط لإضافة معرف طلب لكل طلب وتسجيل سجل الوصول."""
    
    async def dispatch(self, request: Request, call_next):
        # قبول X-Request-ID أو توليد UUID جديد
        request_id = request.headers.get("X-Request-ID") or str(uuid.uuid4())
        set_request_id(request_id)
        
        start_time = time.time()
        
        try:
            response = await call_next(request)
            duration_ms = round((time.time() - start_time) * 1000, 2)
            
            # تسجيل سطر وصول واحد
            logger.info(
                "request.completed",
                extra={
                    "event": "http.request",
                    "route": request.url.path,
                    "method": request.method,
                    "status": response.status_code,
                    "duration_ms": duration_ms,
                    "user_id": getattr(request.state, "user_id", None),
                },
            )
            
            # إعادة معرف الطلب في رأس الرد
            response.headers["X-Request-ID"] = request_id
            return response
            
        except Exception as exc:
            duration_ms = round((time.time() - start_time) * 1000, 2)
            logger.error(
                "request.failed",
                extra={
                    "event": "http.error",
                    "route": request.url.path,
                    "method": request.method,
                    "duration_ms": duration_ms,
                    "exc_info": True,
                },
            )
            raise
```

### مثال 3: سجل مقاوم للتلاعب (Audit Chain)
```python
# app/core/audit_chain.py
import json
import hashlib
from datetime import datetime, timezone
from typing import Any, Dict, List, Optional
from pathlib import Path

# قائمة مفاتيح حمراء يجب حذفها قبل الكتابة
REDACT_KEYS = {"token", "secret", "password", "authorization", "cookie", "api_key"}

def redact_sensitive(data: Dict[str, Any]) -> Dict[str, Any]:
    """حذف القيم الحساسة قبل الكتابة في السجل."""
    redacted = {}
    for key, value in data.items():
        if any(redact_key in key.lower() for redact_key in REDACT_KEYS):
            redacted[key] = "***REDACTED***"
        elif isinstance(value, dict):
            redacted[key] = redact_sensitive(value)
        else:
            redacted[key] = value
    return redacted

class AuditChain:
    """سجل تدقيق مقاوم للتلاعب مع سلسلة تجزئة."""
    
    def __init__(self, log_path: str = "logs/audit.jsonl"):
        self.log_path = Path(log_path)
        self.log_path.parent.mkdir(parents=True, exist_ok=True)
        self.prev_hash = self._load_last_hash()
    
    def _load_last_hash(self) -> str:
        """تحميل hash السطر الأخير من السجل الموجود."""
        if not self.log_path.exists():
            return "0" * 64  # hash البداية
        
        last_line = None
        with open(self.log_path, "r", encoding="utf-8") as f:
            for line in f:
                line = line.strip()
                if line:
                    last_line = line
        
        if last_line:
            try:
                entry = json.loads(last_line)
                return entry.get("hash", "0" * 64)
            except json.JSONDecodeError:
                return "0" * 64
        
        return "0" * 64
    
    def _compute_hash(self, entry: Dict[str, Any], prev_hash: str) -> str:
        """حساب hash للسجل."""
        # إنشاء نسخة بدون حقل hash للحساب
        entry_copy = {k: v for k, v in entry.items() if k != "hash"}
        entry_copy["prev"] = prev_hash
        content = json.dumps(entry_copy, sort_keys=True, ensure_ascii=False, separators=(",", ":"))
        return hashlib.sha256(content.encode("utf-8")).hexdigest()
    
    def write_entry(self, event: str, actor: str, target: str, outcome: str, details: Dict[str, Any] = None, request_id: str = None):
        """كتابة إدخال في سجل التدقيق."""
        timestamp = datetime.now(timezone.utc).isoformat(timespec="milliseconds")
        
        # حذف البيانات الحساسة
        safe_details = redact_sensitive(details or {})
        
        entry = {
            "timestamp": timestamp,
            "event": event,
            "actor": actor,
            "target": target,
            "outcome": outcome,
            "request_id": request_id or "system",
            "details": safe_details,
            "prev": self.prev_hash,
        }
        
        entry["hash"] = self._compute_hash(entry, self.prev_hash)
        self.prev_hash = entry["hash"]
        
        with open(self.log_path, "a", encoding="utf-8") as f:
            f.write(json.dumps(entry, ensure_ascii=False, separators=(",", ":")) + "\n")
        
        return entry
    
    def verify_chain(self) -> bool:
        """التحقق من سلامة سلسلة التجزئة."""
        if not self.log_path.exists():
            return True
        
        prev_hash = "0" * 64
        
        with open(self.log_path, "r", encoding="utf-8") as f:
            for line_num, line in enumerate(f, 1):
                line = line.strip()
                if not line:
                    continue
                
                try:
                    entry = json.loads(line)
                except json.JSONDecodeError:
                    print(f"⚠️  سطر تالف في السطر {line_num}")
                    return False
                
                # التحقق من prev
                if entry.get("prev") != prev_hash:
                    print(f"⚠️  انقطاع في السلسلة في السطر {line_num}: prev غير متطابق")
                    return False
                
                # إعادة حساب hash والتحقق
                entry_copy = {k: v for k, v in entry.items() if k != "hash"}
                entry_copy["prev"] = prev_hash
                content = json.dumps(entry_copy, sort_keys=True, ensure_ascii=False, separators=(",", ":"))
                expected_hash = hashlib.sha256(content.encode("utf-8")).hexdigest()
                
                if entry.get("hash") != expected_hash:
                    print(f"⚠️  تلاعب مكتشف في السطر {line_num}: hash غير متطابق")
                    return False
                
                prev_hash = entry.get("hash", "")
        
        print("✅ سلسلة التدقيق سليمة — لا تلاعب مكتشف")
        return True

# استخدام
audit = AuditChain()
audit.write_entry(
    event="payment.failed",
    actor="user_123",
    target="order_456",
    outcome="failure",
    details={"amount": 99.99, "currency": "USD", "reason": "insufficient_funds"},
    request_id="req-789",
)
audit.verify_chain()
```

### مثال 4: تكوين Loki/Grafana (عندما يكون Docker متاحاً)
```yaml
# docker-compose.logging.yml
version: "3.8"

services:
  loki:
    image: grafana/loki:2.9
    ports:
      - "3100:3100"
    command: -config.file=/etc/loki/local-config.yaml
    volumes:
      - ./loki-config.yaml:/etc/loki/local-config.yaml:ro

  grafana:
    image: grafana/grafana:10.0
    ports:
      - "3000:3000"
    environment:
      - GF_SECURITY_ADMIN_PASSWORD=CHANGE-ME
    volumes:
      - grafana_data:/var/lib/grafana
    depends_on:
      - loki

volumes:
  grafana_data:
```

---

## 🔌 دليل التكامل مع الوكلاء

```yaml
description: "Observability-Logging skill — Structured JSON logging + audit chain"
mode: edit
permissions: [edit, shell, read]
```

---

## 🧪 testes

```python
# tests/test_observability_skill.py
import pytest
import json
import hashlib
from app.core.logging_utils import get_logger, set_request_id, JsonFormatter
from app.core.audit_chain import AuditChain, redact_sensitive

def test_json_log_format():
    """التحقق من تنسيق السجل JSON."""
    logger = get_logger("test", service="test-service", env="test", version="1.0.0")
    
    # التقاط الإخراج
    import io
    stream = io.StringIO()
    handler = logging.StreamHandler(stream)
    handler.setFormatter(JsonFormatter())
    logger.addHandler(handler)
    logger.setLevel(logging.INFO)
    
    set_request_id("req-test-123")
    logger.info("test.event", extra={"event": "test.event", "route": "/api/test"})
    
    output = stream.getvalue().strip()
    log_entry = json.loads(output)
    
    assert log_entry["level"] == "INFO"
    assert log_entry["service"] == "test-service"
    assert log_entry["request_id"] == "req-test-123"
    assert log_entry["event"] == "test.event"
    assert "timestamp" in log_entry

def test_redact_sensitive():
    """التحقق من حذف البيانات الحساسة."""
    data = {
        "username": "osama",
        "password": "secret123",
        "api_key": "sk-123456",
        "token": "abc123",
        "public_info": "visible",
    }
    redacted = redact_sensitive(data)
    
    assert redacted["username"] == "osama"
    assert redacted["password"] == "***REDACTED***"
    assert redacted["api_key"] == "***REDACTED***"
    assert redacted["token"] == "***REDACTED***"
    assert redacted["public_info"] == "visible"

def test_audit_chain_integrity():
    """التحقق من سلامة سلسلة التدقيق."""
    import tempfile
    import os
    
    with tempfile.NamedTemporaryFile(mode="w", suffix=".jsonl", delete=False) as f:
        temp_path = f.name
    
    try:
        audit = AuditChain(log_path=temp_path)
        audit.write_entry("test.event", "actor1", "target1", "success", {"key": "value"}, "req-1")
        audit.write_entry("test.event2", "actor2", "target2", "failure", {"key": "value2"}, "req-2")
        
        assert audit.verify_chain() == True
    finally:
        os.unlink(temp_path)

def test_audit_chain_tamper_detection():
    """التحقق من اكتشاف التلاعب في سلسلة التدقيق."""
    import tempfile
    import os
    
    with tempfile.NamedTemporaryFile(mode="w", suffix=".jsonl", delete=False) as f:
        temp_path = f.name
    
    try:
        audit = AuditChain(log_path=temp_path)
        audit.write_entry("test.event", "actor1", "target1", "success", {}, "req-1")
        
        # تعديل السجل يدوياً (محاكاة التلاعب)
        with open(temp_path, "r") as f:
            lines = f.readlines()
        
        # تعديل 내용 السطر الأول
        import json
        entry = json.loads(lines[0])
        entry["outcome"] = "tampered"
        lines[0] = json.dumps(entry, ensure_ascii=False) + "\n"
        
        with open(temp_path, "w") as f:
            f.writelines(lines)
        
        # التحقق يجب أن يفشل
        assert audit.verify_chain() == False
    finally:
        os.unlink(temp_path)
```

---

## 📊 معيار الإنجاز

- [ ] السطر = JSON مع timestamp + level + service + env + version + request_id + event + سياق HTTP
- [ ] وحدة مركزية stdlib فقط: JsonFormatter + request_id عبر contextvars + get_logger + LOG_LEVEL من env
- [ ] Middleware يقبل X-Request-ID أو يولد UUID، يربطه بالسياق، يعيده في الرد
- [ ] الأخطاء تُسجل مرة واحدة مع stack كامل
- [ ] لا أسرار/توكنز/كوكيز في السجلات (mask أو generic)
- [ ] لا أجسام طلبات خام افتراضياً
- [ ] user_id/tenant_id كمعرفات فقط
- [ ] سجل مقاوم للتلاعب مع سلسلة تجزئة (verify_chain())
- [ ] الأسرار تُحذف قبل الكتابة (قائمة مفاتيح حمراء)

---

## 🔒 حقوق الاستخدام

مفتوحة المصدر تحت رخصة **MIT**.
