# معمارية فلاتر السوبر (Super Flutter Architecture)

مهارة لـ Claude Code و Codex تخلي الـ agent يبني تطبيقات Flutter بهيكل واحد ثابت: Clean Architecture و SOLID و Clean Code، مع Bloc للمشاريع الكبيرة و Provider للمتوسطة.

English: [README.md](README.md)

<p align="center">
<img src="images/cover.ar.png" alt="هيكل المجلدات في السكل: مجلد lib/src وفيه core و features و localization و routing، وكل ميزة مقسمة إلى data و domain و presentation، ومجلد test بنفس تقسيم lib" width="100%">
</p>

وش تغطي، وكله في ملف واحد [SKILL.md](SKILL.md):

- **الهيكل:** تقسيم `lib` و `test` كامل، وقواعد الطبقات، ومتى تختار Bloc ومتى Provider
- **الكود الأساسي:** نظام التصميم، وحقن الاعتماديات بـ get_it، و Dio client، والأخطاء توصل للواجهة على شكل `Result` و `Failure`
- **ميزة كاملة كمثال:** domain و data و presentation، بنسخة Bloc ونسخة Provider
- **التنقل واللغات:** ‏GoRouter، وملفات ARB عربي وإنجليزي مع gen-l10n
- **الاختبارات والمراجعة:** قوالب اختبارات مرتبة حسب الأولوية، والأخطاء الشائعة، وقوائم مراجعة

> [!WARNING]
> **إخلاء مسؤولية.** معمارية فلاتر السوبر مقدّمة **"كما هو" وبدون أي ضمان**. المطوّر والمساهمين **مو مسؤولين** عن أي ضرر، ولا عن ضياع البيانات، ولا عن أي خسارة بسبب استخدام المشروع أو عدم القدرة على استخدامه. استخدامك له على مسؤوليتك.

## التشغيل

انسخ المستودع لمجلد المهارات حق الأداة اللي تستخدمها.

‏Claude Code:

```bash
git clone https://github.com/Makintoshz/super_flutter_architecture.git ~/.claude/skills/super-flutter-architecture-en
```

‏Codex:

```bash
git clone https://github.com/Makintoshz/super_flutter_architecture.git ~/.agents/skills/super-flutter-architecture-en
```

بعدها افتح مشروع Flutter واكتب طلبك بعد الأمر:

```text
/super-flutter-architecture-en
ضيف ميزة الطلبات بـ Bloc واكتب اختباراتها
```

في Codex اكتب <code dir="ltr">$super-flutter-architecture-en</code> بدل <code dir="ltr">/super-flutter-architecture-en</code>.

للتحديث شغّل `git pull` داخل مجلد المهارة.

## الرخصة

حقوق النشر (c) 2026 Makintoshz. مرخّص تحت [GNU Affero General Public License v3.0](LICENSE) (AGPL-3.0). المشروع مقدّم كما هو وبدون ضمان، شوف إخلاء المسؤولية فوق.

## ادعمني

إذا المشروع فادك، تقدر تدعمه من هنا:

- **Bitcoin (BTC):** `bc1qzygngwzmvtm8ec3lufxn38p5le37yncst0ptme`
- **Ethereum (ETH):** `0xf657Bc52bb3eFC44276f521aa947229c92A22651`
- **USDT (TRON / TRC20):** `TSnDYLQnwF9uBwj1p9N1chL8EYbwgWjRhS`
- **PayPal:** https://www.paypal.com/ncp/payment/TMERR4EV3MGXG
- **Ko-fi:** https://ko-fi.com/makintoshz
