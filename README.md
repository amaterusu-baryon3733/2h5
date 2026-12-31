# Dark OS v16.5 — Windows 11 OLED + ABYSS VOID + Dark AI v58 (بدون ألعاب)

حزمة موحّدة جاهزة للتشغيل أو الرفع مباشرة على **GitHub Pages**.

## ما تم دمجه وتحديثه
- **`index.html` و `dark_os.html`** — أحدث واجهة **Dark OS (Windows 11 OLED Edition)** مع دمج:
  - **Dark AI v58** (النسخة الجاهزة الكاملة داخل `./dark_ai/index.html` مع كامل الكتب `books/` وقواعد البيانات `data/`).
  - **Dark AI Pro Ultra** (الذكاء الاصطناعي المدمج داخل Dark OS نفسه بقي كما هو كـ تطبيق منفصل `Dark AI`).
  - **ABYSS VOID** (`./abyss_void.html`).
  - **مركز المحاكيات** (`./emulator_hub.html` — NES / SNES / GBA / GB / Sega / Atari / N64 / PS1 / PSP + v86).
  - **Android Launcher** (`./android_launcher.html`).
  - **متصفح Dark OS المدمج** + وحدة `darkos_modules/browser_pro.js` (من تحديث v16.5).
  - **Service Worker** موحّد (`sw.js`) و `manifest.json` محدّث بدون أي ملفات مفقودة.
- **إزالة جميع الألعاب بالكامل** مع الإبقاء على جميع المحاكيات:
  - حذف `html5_arcade.html` و `block_blast.html`.
  - حذف ألعاب `الثعبان` و `2048` و `Red Alert 2` من Dark OS والمتصفح و Speed Dial.
  - تنظيف جميع الروابط المؤدية للألعاب داخل `abyss_void.html` و `emulator_hub.html` و `android_launcher.html` و `sw.js`.

## طريقة التشغيل
ارفع محتويات المجلد على **GitHub Pages** أو شغّله عبر أي خادم محلي مثل:
```bash
python3 -m http.server 8000
```
ثم افتح `http://localhost:8000/` في المتصفح.
