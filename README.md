# OpenCode

تثبيت لـ [OpenCode](https://opencode.ai) — إيجنت البرمجة المجاني — للاستخدام من FreeMilk عبر GitHub Actions.
ما يحتاج حساب ولا مفتاح API: يستخدم النماذج المجانية (`opencode/*`) داخل OpenCode نفسه.

## الملفات

- `opencode.json` — إعداد OpenCode (النموذج الافتراضي: `opencode/big-pickle`، مجاني).
- `.github/workflows/opencode.yml` — يشغّل OpenCode على هذا الريبو.

## كيف تستخدمه

1. من GitHub: تبويب **Actions** ← **OpenCode** ← **Run workflow**.
2. اكتب في `prompt` الطلب، مثلاً: `أضف صفحة about وحدّث README`.
3. اترك `model` فارغاً للنموذج المجاني الافتراضي، أو اكتب نموذجاً مجانياً آخر مثل:
   `opencode/big-pickle`، `opencode/deepseek-v4.1-flash-free`، `opencode/iceman-free`، `opencode/tidepool-alpha-free`.
4. إذا عدّل OpenCode الملفات، يرفعها تلقائياً إلى الريبو.

من FreeMilk: اطلب في الشات «شغّل OpenCode على …» وسأشغّل الـ workflow وأقرأ النتيجة.

## من التيرمنال (اختياري)

```bash
npm install -g @opencode/cli
opencode run --auto "اشرح هذا الريبو"
```

ملاحظة: النماذج المجانية متاحة داخل OpenCode فقط؛ استدعاؤها من خارج OpenCode يحتاج حساب OpenCode Console ومفتاح API.
