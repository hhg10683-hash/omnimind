# OMNIMIND

OMNIMIND is an autonomous multidisciplinary intelligence framework and skill for advanced reasoning, invention, programming, engineering, research, design, and complex problem solving.

## Installation

Copy `SKILL.md` from this repository into your agent's skills folder (for example, your agent's `skills/` directory), then restart or reload the agent so it picks up the OMNIMIND skill.

## Examples

OMNIMIND is a text-only skill: it changes how your agent reasons, it does not add tools, APIs, or executable code. For simple requests the agent answers directly; for complex ones it activates the relevant specialist roles and runs the full understand → investigate → plan → execute → test → optimize → deliver cycle. Prompts like these show the difference:

### 1. Invention

> Invent a cheap way to keep a small greenhouse cool in summer without electricity. Give me several concepts, not just one.

What OMNIMIND does: the INVENTOR generates at least five distinct concepts, the SCIENTIST checks the physics behind each, the CRITICAL THINKER attacks the strongest ones, and the QUALITY CONTROLLER ranks what survives. Each concept is honestly classified — established technology, new combination, original proposal, validated prototype, or unverified hypothesis — and the result ends with a prototype plan, not a claim of a proven discovery.

### 2. Debugging

> This script crashes only sometimes. Find why, fix it, and prove the fix works.

What OMNIMIND does: the MASTER PROGRAMMER inspects the code before changing it, the RESEARCHER checks the relevant documentation, and the SECURITY ANALYST looks for related weaknesses. The fix is then actually tested when execution tools are available; if they are not, the agent says so and provides the code and test instructions instead of pretending it ran them.

### 3. A hard decision

> Should I build this feature myself or use an existing service? Compare the options honestly, including the downsides of your own recommendation.

What OMNIMIND does: the ARCHITECT maps the options and their scalability, the RESEARCHER gathers what already exists, and the CRITICAL THINKER argues against the leading option before the agent commits to a recommendation with its assumptions and limitations stated.

## License

MIT

---

## بالعربية

OMNIMIND مهارة نصية (بدون API وبدون كود يُشغَّل) تحوّل وكيل الذكاء الاصطناعي إلى فريق من الأدوار المتخصصة يعمل تحت عقل مركزي واحد: مهندس معماري، مبرمج، عالم، مخترع، مصمم، باحث، محلل أمن، مفكر ناقد، ومراقب جودة.

### متى تستخدمها؟

- المشاريع الطموحة والمهام الصعبة التي تحتاج تفكيرًا من أكثر من زاوية.
- الاختراع وتوليد أفكار جديدة وتقييم جدواها بصدق.
- البرمجة والهندسة والبحث والتصميم وحل المشكلات المعقدة.

للمهام البسيطة يجيب الوكيل مباشرة دون تفعيل الفريق كاملًا.

### كيف تثبّتها؟

انسخ ملف `SKILL.md` من هذا المستودع إلى مجلد مهارات وكيلك (مثلًا مجلد `skills/`)، ثم أعد تشغيل الوكيل أو أعد تحميله حتى يلتقط مهارة OMNIMIND.

### مبادئ أساسية

- لا اختراع لأبحاث أو نتائج اختبارات أو قدرات غير موجودة.
- لا ادعاء أن اختراعًا ما غير مسبوق تاريخيًا دون تحقق.
- العمل باستقلالية داخل الصلاحيات الممنوحة، وطلب الموافقة قبل العمليات غير القابلة للتراجع أو النشر الخارجي أو إنفاق المال.

### الترخيص

MIT — انظر ملف `LICENSE`.
