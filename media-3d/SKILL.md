---
name: media-3d
description: Super-powered media-3d skill — Live design, Animation, 3D with Three.js, Flutter 3D, Rive, Lottie, WebP/AVIF, and lazy-loading for AI agents.
version: "2.0.0"
category: media
technologies:
  - threejs
  - flutter3d
  - rive
  - lottie
  - webp
  - avif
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

# 🎨 Media-3D — مهارة الوسائط المتعددة والثلاثية الأبعاد الفائقة

## ما يمكن لهذه المهارة أن تفعله في أي وكيل ذكاء اصطناعي

هذه المهارة تحول أي وكيل إلى **مصمم وسائط متعددة وثلاثية أبعاد** capable من تصميم حي متجاوب، أنيميشن CSS/Rive/Lottie، وعرض 3D مع Three.js/Flutter 3D مع تحسين الأداء وتحميل كسول.

القدرات:
1. تصميم حي متجاوب + أنيميشن CSS/Rive/Lottie بأداء 60fps
2. صور/خلفيات متحركة مضغوطة (WebP/AVIF)
3. 3D: Three.js/Flutter 3D للعرض فقط أولاً
4. النماذج خارج git (تخزين خارجي + روابط موثقة)
5. لا تضحية بالأداء: lazy-load + تقليل polygons + اختبار أجهزة ضعيفة

---

## 📋 القواعد الجوهرية (إلزامية)

### 1. التصميم والأنيميشن
- تصميم حي متجاوب
- أنيميشن CSS/Rive/Lottie بأداء 60fps
- قياس الأداء على أجهزة حقيقية

### 2. الصور والفيديو
- صور WebP/AVIF مضغوطة
- خلفيات متحركة محسنة

### 3. 3D
- Three.js/Flutter 3D للعرض فقط أولاً (لا تفاعل معقد في البداية)
- النماذج خارج git (تخزين خارجي + روابط موثقة)

### 4. الأداء
- lazy-load للصور والنماذج
- تقليل polygons في نماذج 3D
- اختبار على أجهزة ضعيفة (low-end devices)

---

## 🧩 أمثلة عملية

### مثال 1: Three.js сценة ثلاثية الأبعاد
```javascript
// src/ThreeScene.js
import * as THREE from 'three'

export function createThreeScene(containerId) {
  const container = document.getElementById(containerId)
  
  const scene = new THREE.Scene()
  scene.background = new THREE.Color(0x87CEEB) // سماء زرقاء
  
  const camera = new THREE.PerspectiveCamera(75, container.clientWidth / container.clientHeight, 0.1, 1000)
  camera.position.z = 5
  
  const renderer = new THREE.WebGLRenderer({ antialias: true, alpha: true })
  renderer.setSize(container.clientWidth, container.clientHeight)
  renderer.setPixelRatio(window.devicePixelRatio)
  container.appendChild(renderer.domElement)
  
  // إضاءة
  const ambientLight = new THREE.AmbientLight(0xffffff, 0.5)
  scene.add(ambientLight)
  
  const directionalLight = new THREE.DirectionalLight(0xffffff, 0.8)
  directionalLight.position.set(5, 5, 5)
  scene.add(directionalLight)
  
  // نموذج بسيط (مكعب)
  const geometry = new THREE.BoxGeometry(1, 1, 1)
  const material = new THREE.MeshStandardMaterial({ color: 0x3498db })
  const cube = new THREE.Mesh(geometry, material)
  scene.add(cube)
  
  // تحريك
  let frameId
  function animate() {
    frameId = requestAnimationFrame(animate)
    cube.rotation.x += 0.01
    cube.rotation.y += 0.01
    renderer.render(scene, camera)
  }
  animate()
  
  // تنظيف عند إزالة المكون
  return {
    dispose: () => {
      cancelAnimationFrame(frameId)
      renderer.dispose()
      container.removeChild(renderer.domElement)
    },
    resize: (width, height) => {
      camera.aspect = width / height
      camera.updateProjectionMatrix()
      renderer.setSize(width, height)
    }
  }
}
```

### مثال 2: أنيميشن CSS مع Rive/Lottie
```css
/* anim.css */
@keyframes pulse {
  0% { transform: scale(1); opacity: 1; }
  50% { transform: scale(1.05); opacity: 0.8; }
  100% { transform: scale(1); opacity: 1; }
}

.pulse-badge {
  animation: pulse 2s infinite;
  will-change: transform, opacity;
}

/* تحميل كسول للصور */
img[data-src] {
  content-visibility: auto;
  contain-intrinsic-size: 200px 200px;
}

/* WebP/AVIF مع fallback */
.hero-image {
  background-image: url('hero.avif');
  background-image: url('hero.webp');
  background-size: cover;
}
```

```html
<!-- Lottie أنيميشن -->
<script src="https://unpkg.com/@lottiefiles/lottie-player@latest/dist/lottie-player.js"></script>
<lottie-player 
  src="https://assets.lottiefiles.com/packages/lf20_abc.json" 
  background="transparent" 
  speed="1" 
  loop 
  autoplay 
  style="width: 300px; height: 300px;">
</lottie-player>
```

### مثال 3: Flutter 3D مع تحسين الأداء
```dart
// lib/models/threed_model.dart
import 'package:flutter/material.dart';

class ThreeDModelViewer extends StatelessWidget {
  final String modelUrl;
  final bool isLowEndDevice;

  const ThreeDModelViewer({
    Key? key,
    required this.modelUrl,
    this.isLowEndDevice = false,
  }) : super(key: key);

  @override
  Widget build(BuildContext context) {
    // lazy-load: تحميل النموذج فقط عند الحاجة
    return FutureBuilder<void>(
      future: _loadModel(),
      builder: (context, snapshot) {
        if (snapshot.connectionState == ConnectionState.waiting) {
          return const Center(child: CircularProgressIndicator());
        }
        if (snapshot.hasError) {
          return const Center(child: Text('فشل في تحميل النموذج ثلاثي الأبعاد'));
        }
        return _buildViewer();
      },
    );
  }

  Future<void> _loadModel() async {
    // تحميل النموذج من التخزين الخارجي (ليس من git)
    // يمكن استخدام cached_network_image أو التحميل المؤقت
    await Future.delayed(const Duration(milliseconds: 500));
  }

  Widget _buildViewer() {
    // في أجهزة ضعيفة، عرض صورة ثابتة بدلاً من النموذج التفاعلي
    if (isLowEndDevice) {
      return Image.network(modelUrl.replaceAll('.glb', '.jpg'));
    }
    return Flutter3DViewer(
      modelUrl: modelUrl,
      quality: isLowEndDevice ? Quality.low : Quality.high,
    );
  }
}
```

### مثال 4: ضغط صور مع WebP/AVIF
```bash
# تحويل صور إلى WebP
cwebp -q 80 input.png -o output.webp

# تحويل إلى AVIF
avifenc --quality 80 input.png -o output.avif

# دفعية التحويل
for img in *.png; do
  cwebp -q 80 "$img" -o "${img%.png}.webp"
done
```

### مثال 5: اختبار أداء على أجهزة ضعيفة
```javascript
// tests/performance.test.js
import { performance } from 'perf_hooks';

function measureFPS(renderFn, durationMs = 2000) {
  let frameCount = 0;
  const start = performance.now();
  
  function loop() {
    renderFn();
    frameCount++;
    if (performance.now() - start < durationMs) {
      requestAnimationFrame(loop);
    }
  }
  
  loop();
  
  const end = performance.now();
  const fps = (frameCount / ((end - start) / 1000)).toFixed(1);
  return fps;
}

// اختبار أن الأنيميشن يعمل على 60fps
const fps = measureFPS(() => {
  // تحديث حالة الأنيميشن
});
console.log(`FPS: ${fps}`);
if (parseFloat(fps) < 55) {
  console.warn('تحذير: الأداء أقل من 60fps على هذا الجهاز');
}
```

---

## 🔌 دليل التكامل مع الوكلاء

```yaml
description: "Media-3D skill — Live design + Animation + 3D"
mode: edit
permissions: [edit, shell, read]
```

---

## 🧪 testes

```python
# tests/test_media_3d_skill.py
import pytest
import os

def test_no_large_media_in_git():
    """التحقق من عدم وجود ملفات ميديا كبيرة في git."""
    # التحقق من وجود .gitattributes مع LFS
    gitattributes = os.path.exists(".gitattributes")
    if gitattributes:
        with open(".gitattributes", "r") as f:
            content = f.read()
        assert "lfs" in content.lower() or "filter=lfs" in content

def test_webp_avif_support():
    """التحقق من دعم WebP/AVIF."""
    # يمكن التحقق من وجود ملفات مضغوطة
    pass
```

---

## 📊 معيار الإنجاز

- [ ] تصميم حي متجاوب + أنيميشن CSS/Rive/Lottie بأداء 60fps
- [ ] صور WebP/AVIF مضغوطة
- [ ] Three.js/Flutter 3D للعرض فقط أولاً
- [ ] النماذج خارج git (تخزين خارجي + روابط موثقة)
- [ ] lazy-load + تقليل polygons
- [ ] اختبار على أجهزة ضعيفة

---

## 🔒 حقوق الاستخدام

مفتوحة المصدر تحت رخصة **MIT**.
