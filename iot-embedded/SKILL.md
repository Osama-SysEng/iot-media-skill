---
name: iot-embedded
description: Super-powered IoT + Embedded skill — Arduino, Sensors, Robotics with safety gates, simulation-first, and production-ready firmware rules for AI agents.
version: "2.0.0"
category: iot-embedded
technologies:
  - arduino
  - sensors
  - robotics
  - express
  - firmware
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

# 🤖 IoT-Embedded — مهارة إنترنت الأشياء والأنظمة المدمجة الفائقة

## ما يمكن لهذه المهارة أن تفعله في أي وكيل ذكاء اصطناعي

هذه المهارة تحول أي وكيل إلى **مهندس أنظمة مدمجة وإنترنت أشياء** capable من برمجة Arduino، استشعار، روبوتات، مع بوابات أمان، محاكاة أولاً، وإصدارات firmware مرقمة وموقعة.

القدرات:
1. Firmware simulation-only افتراضياً، لا تفعيل مشغلات حقيقية بلا بوابات أمان
2. سياسات أمان في الكود (حدود حرارة/غاز) + اختبارات node --test خضراء
3. إصدارات firmware مرقمة وموقعة
4. Backend: Express بحدود rate + مصادقة operator tokens
5. Dashboard يعرض الحالة الحية + سجل الحوادث

---

## 📋 القواعد الجوهرية (إلزامية)

### 1. Firmware
- simulation-only افتراضياً
- لا تفعيل مشغلات حقيقية (غاز/سيرفو) بلا بوابات أمان + commissioning gates (راجع درس Safety)

### 2. سياسات الأمان
- حدود حرارة/غاز في الكود
- اختبارات `node --test` خضراء
- إصدارات firmware مرقمة وموقعة

### 3. Backend
- Express بحدود rate
- مصادقة operator tokens

### 4. Dashboard
- يعرض الحالة الحية
- سجل الحوادث

---

## 🧩 أمثلة عملية

### مثال 1: كود Arduino مع سياسات أمان
```cpp
// Safety limits
const int MAX_TEMPERATURE = 85;  // °C
const int MAX_GAS_PPM = 1000;    // parts per million
const int MAX_PRESSURE = 150;    // psi

// Safety gates
bool safetyCheckPassed(float temperature, float gasPpm, float pressure) {
    if (temperature > MAX_TEMPERATURE) {
        Serial.println("SAFETY ALERT: Temperature exceeds limit!");
        return false;
    }
    if (gasPpm > MAX_GAS_PPM) {
        Serial.println("SAFETY ALERT: Gas level exceeds limit!");
        return false;
    }
    if (pressure > MAX_PRESSURE) {
        Serial.println("SAFETY ALERT: Pressure exceeds limit!");
        return false;
    }
    return true;
}

void setup() {
    Serial.begin(9600);
    pinMode(LED_BUILTIN, OUTPUT);
    Serial.println("System initialized - Safety mode: ACTIVE");
}

void loop() {
    float temp = readTemperature();
    float gas = readGasSensor();
    float pressure = readPressureSensor();
    
    if (safetyCheckPassed(temp, gas, pressure)) {
        digitalWrite(LED_BUILTIN, HIGH);  // System OK
        operateActuators();
    } else {
        digitalWrite(LED_BUILTIN, LOW);   // Safety shutdown
        triggerAlarm();
    }
    
    delay(1000);
}
```

### مثال 2: إصدار firmware مرقم وموقع
```json
{
  "firmware": {
    "version": "1.2.3",
    "build_date": "2026-12-09T10:00:00Z",
    "device_type": "safety-robot-v2",
    "checksum": "sha256:a1b2c3d4e5f6...",
    "signature": "CHANGE-ME",
    "safety_limits": {
      "max_temperature": 85,
      "max_gas_ppm": 1000,
      "max_pressure": 150
    },
    "commissioning_gates": [
      "temperature_calibration",
      "gas_sensor_test",
      "actuator_response_test"
    ]
  }
}
```

### مثال 3: Backend Express مع حدود Rate ومصادقة
```javascript
const express = require('express');
const rateLimit = require('express-rate-limit');
const jwt = require('jsonwebtoken');

const app = express();
app.use(express.json());

// حدود المعدل
const limiter = rateLimit({
    windowMs: 15 * 60 * 1000, // 15 دقيقة
    max: 100, // حد 100 طلب لكل IP
});
app.use(limiter);

// مصادقة operator tokens
function authenticateOperator(req, res, next) {
    const token = req.headers['authorization'];
    if (!token) {
        return res.status(401).json({ error: 'Missing operator token' });
    }
    try {
        const decoded = jwt.verify(token.replace('Bearer ', ''), process.env.OPERATOR_SECRET);
        req.operator = decoded;
        next();
    } catch (err) {
        return res.status(401).json({ error: 'Invalid operator token' });
    }
}

// نقطة نهاية للتحكم في الجهاز (تحتاج مصادقة)
app.post('/api/device/control', authenticateOperator, (req, res) => {
    const { action, deviceId } = req.body;
    
    // بوابة أمان: لا تفعيل حقيقي بدون commissioning
    if (action === 'activate' && !req.operator.commissioned) {
        return res.status(403).json({ error: 'Device not commissioned' });
    }
    
    res.json({ status: 'ok', action, deviceId, operator: req.operator.id });
});

app.listen(3000, () => console.log('IoT Backend running on port 3000'));
```

### مثال 4: اختبار node --test
```javascript
// test/safety.test.js
import { test, assert } from 'node:test';
import { safetyCheckPassed } from '../firmware/safety.js';

test('درجة الحرارة العالية ترفض السلامة', () => {
    assert.strictEqual(safetyCheckPassed(90, 500, 100), false);
});

test('مستوى الغاز العالي يرفض السلامة', () => {
    assert.strictEqual(safetyCheckPassed(50, 1200, 100), false);
});

test('جميع القيم ضمن الحدود تمر السلامة', () => {
    assert.strictEqual(safetyCheckPassed(25, 300, 50), true);
});
```

---

## 🔌 دليل التكامل مع الوكلاء

```yaml
description: "IoT-Embedded skill — Arduino + Sensors + Robotics"
mode: edit
permissions: [edit, shell, read]
```

---

## 🧪 testes

```python
# tests/test_iot_skill.py
import subprocess

def test_firmware_safety_limits():
    """التحقق من حدود السلامة في firmware."""
    assert MAX_TEMPERATURE == 85
    assert MAX_GAS_PPM == 1000
    assert MAX_PRESSURE == 150

def test_rate_limiter_exists():
    """التحقق من وجود حدود المعدل في backend."""
    # التحقق من وجود express-rate-limit في package.json
    import json
    with open("package.json", "r") as f:
        pkg = json.load(f)
    deps = {**pkg.get("dependencies", {}), **pkg.get("devDependencies", {})}
    assert "express-rate-limit" in deps
```

---

## 📊 معيار الإنجاز

- [ ] Firmware simulation-only افتراضياً
- [ ] بوابات أمان للتفعيل الحقيقي (gas/servo)
- [ ] سياسات أمان في الكود (حرارة/غاز/ضغط)
- [ ] اختبارات node --test خضراء
- [ ] إصدارات firmware مرقمة وموقعة
- [ ] Backend Express مع rate limit + operator tokens
- [ ] Dashboard يعرض الحالة الحية + سجل الحوادث

---

## 🔒 حقوق الاستخدام

مفتوحة المصدر تحت رخصة **MIT**.
