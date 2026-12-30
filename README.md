# LAB 63 — Smart Grid & Microgrid Engineering Lab
# مختبر هندسة الشبكات الذكية والشبكات المصغّرة

**المطور مرتضى / Developer Mortada · Developer: MURTAZA**
MURTAZA ENGINEERING & TECHNOLOGY LABS

- Preview / المعاينة: https://murtaza-omr.github.io/lab-smart-grid-microgrid-engineering/
- Unified labs platform / المنصة الموحدة: https://murtaza-omr.github.io/murtaza-engineering-labs/
- Mortada Platform / منصة المطور مرتضى: https://murtaza-omr.github.io/
- Repository / المستودع: https://github.com/Murtaza-omr/lab-smart-grid-microgrid-engineering

## English

An interactive, bilingual (Arabic RTL / English) university lab that computes for real in your browser:

1. **Load & generation profile (24 h)** — labelled synthetic default (peak 850 kW, base 300 kW, residential/commercial/industrial shapes): daily energy 14,872.5 kWh, average 619.7 kW, load factor 72.9%, peak at 18:00.
2. **Microgrid dispatch (simplified educational rules — not EMS/OPF)** — PV 1100 kWp (labelled synthetic sine shape), wind 400 kW (mean capacity factor entered before clamping to [0,1]; clamping can change the actual mean), battery 1600 kWh/400 kW, diesel 250 kW, grid import/export limits, islanded mode. Defaults: PV 7,629 kWh, wind 3,072 kWh, renewable fraction 67.1%, self-sufficiency (simplified; diesel counts as local) 70.9%, import 4,322 kWh, export 545 kWh, curtailed 171.5 kWh, unmet 0, battery 1.19 cycles/day, diesel 26.3 L, CO₂ 70.5 kg.
3. **Demand response / peak shaving** — shiftable % moved from a peak window to a valley window (energy conserved), demand-charge saving at your tariff. Defaults: 291.5 kWh shifted, peak 850 → 806 kW, saving $528/month.
4. **Frequency droop & inertia (labelled simplified estimate)** — steady-state Δf = −0.080 Hz, initial RoCoF −0.100 Hz/s, crude nadir estimate −0.200 Hz for an 8 MW loss (H = 4 s, droop 4%, 200 MW responsive). Not a dynamic simulation.
5. **Feeder hosting capacity & voltage rise (labelled simplified)** — ΔV ≈ (R·P + X·Q)/V on an 11 kV, 3 km feeder: 800 kW PV raises voltage 0.72%; hosting capacity 3,315 kW (voltage-limited; thermal 3,620 kW), I²R losses 4.40 kW simplified. Current, hosting and voltage rise are on a gross-injection basis, not net of feeder load.
6. **Reliability indices** — SAIDI/SAIFI/CAIDI/ENS/availability from your interruption-events table. Defaults: SAIDI 56.2 min, SAIFI 0.480, CAIDI 1.95 h, ENS 11,232 kWh. Customer counts are integers and total customer-hours are validated against 8760 h × total customers, so availability cannot go negative.
7. **Economics (labelled simplified)** — NPV $3,216,799, simple payback 5.89 yr, LCOE-lite $0.1095/kWh at defaults. LCOE-lite = (CAPEX·CRF + OPEX + fuel + annual net grid cost) ÷ annual served energy, where net grid cost = 365×(import kWh×purchase price − export kWh×export price), so imported energy is not treated as free (one dispatch day ×365; exclusions stated in the lab).
8. **Strict hourly CSV** — `hour,load_kW[,pv_kW]` (24 rows, hours 0–23 complete/in order) or `timestamp,load_kW[,pv_kW]` (24 consecutive hourly ISO timestamps); strict rejection with line numbers (localized Arabic/English), no silent fixes, ~1 MB size cap; source labelled user CSV vs synthetic default; dispatch recomputes from your file.

A live 14-indicator dashboard with animated charts and an event log sits at the top; the hourly dispatch table (including a curtailment column) is in section 2, and Sabouna AI answers questions about your current data locally (general questions go to the Sabouna assistant endpoint; no API key is ever requested). CSV/JSON export carries units and a labelled source per row.

**Honest limits:** educational only — not grid design, protection settings or interconnection approval. Dispatch is rule-based educational dispatch (not EMS/OPF); frequency and feeder figures are simplified approximations; see `docs/MODEL_NOTES.md`.

### How to use
1. Open the preview link; the labelled synthetic default profile loads with the dashboard.
2. Edit any input in sections 1–7 — all 14 indicators, results, table and charts update instantly; invalid inputs clear their results instead of showing stale values.
3. Paste or load hourly CSV with an exact accepted header in section 8 and press “Analyze & apply CSV”; read the line-numbered errors if it is rejected.
4. Export results (CSV/JSON) or the hourly dispatch CSV from the dashboard, and ask Sabouna AI about your current values.
5. Toggle Arabic/English with the language button; the whole interface, dashboard and assistant follow.

## العربية

مختبر جامعي تفاعلي ثنائي اللغة (عربي RTL / إنجليزي) يحسب فعلياً في متصفحك:

1. **ملف الحمل والتوليد (٢٤ ساعة)** — افتراضي اصطناعي موسوم (ذروة 850 kW، قاعدة 300 kW، أشكال سكني/تجاري/صناعي): طاقة اليوم 14,872.5 kWh، متوسط 619.7 kW، عامل حمل 72.9٪، ذروة عند 18:00.
2. **إرسال الشبكة المصغّرة (قواعد تعليمية مبسّطة — ليس EMS/OPF)** — شمسي 1100 kWp (شكل جيبي اصطناعي موسوم)، رياح 400 kW، بطارية 1600 kWh/400 kW، ديزل 250 kW، حدود استيراد/تصدير ووضع جزيرة. افتراضياً: شمسي 7,629 kWh، رياح 3,072 kWh، كسر متجدد 67.1٪، اكتفاء ذاتي (مبسّط؛ الديزل يُحسب محلياً) 70.9٪، استيراد 4,322 kWh، تصدير 545 kWh، مقلَّص 171.5 kWh، غير ملبّى 0، بطارية 1.19 دورة/يوم، ديزل 26.3 L، ‏CO₂ ‏70.5 kg.
3. **الاستجابة للطلب وحلاقة الذروة** — نسبة قابلة للإزاحة من نافذة ذروة إلى وادٍ (الطاقة محفوظة)، وتوفير تعريفة طلب بتعريفتك. افتراضياً: منقول 291.5 kWh، ذروة 850 ← 806 kW، توفير 528 $/شهر.
4. **انحدار التردد والقصور (تقدير مبسّط موسوم)** — Δf مستقر −0.080 Hz، ‏RoCoF ابتدائي −0.100 Hz/s، حضيض تقديري فجّ −0.200 Hz لفقد 8 MW ‏(H = 4 s، انحدار 4٪، مستجيب 200 MW). ليس محاكاة ديناميكية.
5. **سعة استضافة المغذّي وارتفاع الجهد (مبسّط موسوم)** — ΔV ≈ (R·P + X·Q)/V على مغذٍّ 11 kV بطول 3 km: حقن 800 kW يرفع الجهد 0.72٪؛ سعة الاستضافة 3,315 kW (يحدّها الجهد؛ الحراري 3,620 kW)، خسائر I²R ‏4.40 kW مبسّطة. التيار والاستضافة وارتفاع الجهد على أساس الحقن الإجمالي لا صافياً بعد حمل المغذّي.
6. **مؤشرات الموثوقية** — SAIDI/SAIFI/CAIDI/ENS والتوافر من جدول أحداثك. افتراضياً: SAIDI ‏56.2 دقيقة، SAIFI ‏0.480، ‏CAIDI ‏1.95 h، ‏ENS ‏11,232 kWh. أعداد المشتركين أعداد صحيحة ومجموع ساعات-المشترك يُتحقق منه مقابل 8760 ساعة × إجمالي المشتركين فلا يصبح التوافر سالباً.
7. **الاقتصاد (مبسّط موسوم)** — NPV ‏$3,216,799، استرداد بسيط 5.89 سنة، LCOE-lite ‏$0.1095/kWh افتراضياً. LCOE-lite = (CAPEX·CRF + OPEX + الوقود + كلفة الشبكة الصافية السنوية) ÷ الطاقة الملبّاة سنوياً، وكلفة الشبكة الصافية = 365×(طاقة الاستيراد×سعر الشراء − طاقة التصدير×سعر التصدير) فلا تُحسب الطاقة المستوردة مجانية (يوم إرسال ×365؛ الاستبعادات مذكورة بالمختبر).
8. **CSV ساعي صارم** — `hour,load_kW[,pv_kW]` ‏(24 صفاً، ساعات 0–23 كاملة مرتبة) أو `timestamp,load_kW[,pv_kW]` ‏(24 طابع ISO ساعي متتالٍ)؛ رفض صارم بأرقام أسطر (أخطاء معرّبة/مترجمة) بلا إصلاح صامت وحد حجم ~1 ميغابايت؛ المصدر موسوم CSV مستخدم مقابل افتراضي اصطناعي؛ الإرسال يُعاد حسابه من ملفك.

لوحة 14 مؤشراً حية برسوم متحركة وسجل أحداث في الصدارة؛ جدول الإرسال الساعي (مع عمود تقليص) في القسم 2، وصابونة AI تجيب عن بياناتك الحالية محلياً (الأسئلة العامة تذهب لنقطة مساعد صابونة؛ لا يُطلب مفتاح API أبداً). تصدير CSV/JSON يحمل الوحدات ومصدراً موسوماً لكل صف.

**حدود صريحة:** تعليمي فقط — ليس تصميم شبكة ولا إعدادات حماية ولا موافقة ربط. الإرسال بقواعد تعليمية (ليس EMS/OPF)؛ أرقام التردد والمغذّي تقريبات مبسّطة؛ راجع `docs/MODEL_NOTES.md`.

### طريقة الاستخدام
1. افتح رابط المعاينة؛ يُحمَّل الملف الاصطناعي الافتراضي الموسوم مع اللوحة.
2. عدّل أي مدخل بالأقسام 1–7 — تتحدث المؤشرات الـ14 والنتائج والجدول والرسوم فوراً؛ المدخل غير الصالح يفرّغ نتائجه بدل عرض قيم قديمة.
3. الصق أو حمّل CSV ساعياً بترويسة مقبولة دقيقة في القسم 8 واضغط «تحليل وتطبيق CSV»؛ واقرأ أخطاء أرقام الأسطر إن رُفض.
4. صدّر النتائج (CSV/JSON) أو الإرسال الساعي CSV من اللوحة، واسأل صابونة AI عن قيمك الحالية.
5. بدّل العربية/الإنجليزية بزر اللغة؛ تتبعه الواجهة واللوحة والمساعد كاملة.

## Contact / التواصل

- Instagram: [@hd34](https://instagram.com/hd34)
- Phone: [+17633422732](tel:+17633422732) · [+447576061496](tel:+447576061496)

**المطور مرتضى / Developer Mortada** · Developer: MURTAZA · MURTAZA ENGINEERING & TECHNOLOGY LABS

License: MIT (see `LICENSE`). Educational only — not grid design, protection settings or interconnection approval.
