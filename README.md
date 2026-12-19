# مخطّط مسار المسيّرة الواعي بالتضاريس والخلوص | Drone Terrain Route & Clearance Planner

**المبرمج مرتضى / Programmer Mortada** — هندسة طائرات مسيّرة | Drone Engineering

▶️ **المعاينة الحية | Live preview:** https://murtaza-omr.github.io/drone-terrain-route-planner/
📦 **المستودع | Repository:** https://github.com/Murtaza-omr/drone-terrain-route-planner
🏠 **منصة المبرمج مرتضى | Mortada Platform:** https://murtaza-omr.github.io/

## العربية

مشروع حقيقي بالكامل، لا محاكاة: تدخل نقاط مسار مسيّرتك الحقيقية، فيجلب المشروع ارتفاعات الأرض الفعلية من نموذج **Copernicus DEM GLO-90** عبر **Open-Meteo Elevation API** على طول كل رجل (عيّنات بتباعد تختاره)، ثم يحسب:

- لوحة تحكم حية بـ8 مؤشرات: المسافة، الزمن، عدد عيّنات التضاريس، أعلى تضاريس، أدنى خلوص، الصعود الكلي، الطاقة التقديرية ونسبة البطارية، وحكم **Go / No-Go**.
- ملف تضاريس وخلوص مرسوم من البيانات الحقيقية مع مناطق الخطر بالأحمر ونقطة أدنى خلوص نابضة.
- وضعان للارتفاع: **تتبّع التضاريس** (AGL ثابت) و**MSL ثابت** (يكشف خطر الاصطدام بالمرتفعات).
- فحوص سلامة: خلوص دون حدّك، كسر احتياطي البطارية، تجاوز حد 120م الشائع، عيّنات مفقودة من النموذج (تُستبعد ولا تُخترع).
- استيراد GPX، رجل عودة RTH اختيارية، خريطة إسقاط إحداثي متحركة، جدول أرجل (مسافة/اتجاه/أعلى تضاريس/أدنى خلوص).
- تصدير CSV للعيّنات وJSON للملخص وGPX بارتفاعات الطيران MSL، وحفظ المسار والإعدادات على جهازك.
- عند تعذّر الجلب الحي: ارتفاعات يدوية كعمود رابع لكل نقطة، مع تنبيه صادق أن ما بين النقاط غير مفحوص.
- ثنائي اللغة عربي RTL / إنجليزي LTR، ومساعد **صابونة AI** 🔴 داخل المشروع يجيب عن أسئلة المشروع وبيانات مسارك الحالية محلياً، والأسئلة العامة عبر موقع صابونة.

**حدود صادقة:** النموذج سطحي بدقة 90م (بيانات 2010–2015 تقريباً): المباني والأشجار ملساء ومخفّضة فيه، والأبراج الرفيعة وخطوط الكهرباء والمباني الجديدة غالباً مفقودة — أضف هامش أمان. الخلوص مفحوص عند نقاط العيّنات فقط. الطاقة تقدير من قدرتك المدخلة × الزمن الأفقي، لا قياس من الطائرة ولا يشمل الريح والصعود. تحقق دائماً من المجال الجوي والقانون المحلي وتصريح الطيران.

### طريقة الاستخدام
1. اكتب نقاطك سطراً لكل نقطة: `الاسم, خط العرض, خط الطول` (أو استورد GPX، أو جرّب أمثلة بغداد/أربيل/السليمانية).
2. اضبط ارتفاع AGL ووضع الارتفاع وحد الخلوص الآمن والسرعة والقدرة والبطارية والاحتياطي وتباعد العيّنات.
3. اضغط **«جلب التضاريس وتحليل المسار»**.
4. راجع لوحة التحكم وملف التضاريس وفحوص السلامة وجدول الأرجل.
5. صدّر CSV/JSON/GPX أو احفظ المسار لجلستك القادمة.

## English

A fully real project, no simulation: enter your drone's real waypoints and the planner fetches actual ground elevations from the **Copernicus DEM GLO-90** via the **Open-Meteo Elevation API** along every leg (at a sample spacing you choose), then computes:

- A live dashboard with 8 indicators: distance, flight time, terrain sample count, highest terrain, minimum clearance, total climb, estimated energy and battery %, and a **Go / No-Go** verdict.
- A terrain & clearance profile drawn from the real data, with danger zones in red and a pulsing minimum-clearance point.
- Two altitude modes: **terrain-following** (constant AGL) and **constant MSL** (exposes collision risk over high ground).
- Safety checks: clearance below your limit, battery reserve breach, exceeding the common 120 m limit, DEM-missing samples (excluded, never invented).
- GPX import, optional return-to-home leg, animated coordinate-projection route map, and a leg table (distance / bearing / max terrain / min clearance).
- CSV sample export, JSON summary export, GPX export with flight MSL altitudes, and on-device saving of route and settings.
- If the live fetch fails: manual elevations as a 4th column per waypoint, with an honest warning that terrain between waypoints is unchecked.
- Fully bilingual Arabic RTL / English LTR, with the **Sabouna AI** 🔴 assistant inside answering project and current-route questions locally, and general questions via the Sabouna site.

**Honest limits:** the DEM is a 90 m surface model (data ~2010–2015): buildings and trees are smoothed and understated in it, and thin towers, power lines and newer buildings are usually missed — add your own safety margin. Clearance is checked at sample points only. Energy is an estimate from your entered power × horizontal time, not a measurement, and excludes wind and climb. Always check airspace, local law and flight permits.

### How to use
1. Write waypoints one per line: `name, latitude, longitude` (or import GPX, or try the Baghdad / Erbil / Sulaymaniyah samples).
2. Set AGL, altitude mode, safe clearance limit, speed, power, battery, reserve and sample spacing.
3. Press **“Fetch terrain & analyze”**.
4. Review the dashboard, terrain profile, safety checks and leg table.
5. Export CSV/JSON/GPX or save the route for your next session.

## التواصل | Contact

- Instagram: [@hd34](https://instagram.com/hd34)
- Phone / WhatsApp: [+17633422732](tel:+17633422732) · [+447576061496](tel:+447576061496)

**المبرمج مرتضى / Programmer Mortada**
