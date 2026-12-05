# Market Sizing

## Method

این فایل محاسبات اندازه بازار Advertio را نگه می‌دارد.

> **بازبینی 2026-12-05 (نسخه ۲):** اعداد پایه با منابع معتبر بیرونی راستی‌آزمایی و اصلاح شدند. نسخه اصلی سه خطا داشت: (۱) قاطی‌کردن پایه‌های آماری سال‌های مختلف، (۲) فرض‌های بدون منبع برای کاربران Telegram، (۳) اعمال نرخ جذب سناریوها روی کل کاربران Telegram به‌جای بازار تعریف‌شده و تبدیل «خانوار» به «MAU». در بازبینی دوم (همان روز) منبع عدد کاربران Telegram دوباره بررسی شد: عدد 6.1M از یک پنل تجاری با ارجاع‌های غیرقابل‌تأیید می‌آید و DataReportal برای کانادا اصلاً عدد Telegram منتشر نمی‌کند؛ بنابراین کاربران Telegram کانادا به‌صورت **بازه با سطح اطمینان مشخص** ارائه می‌شود، نه یک عدد نقطه‌ای. همه رفرنس‌ها با لینک در بخش References آمده‌اند.

## 1. Canada Rental Housing

Status: Corrected estimate (2026-12-05, v2) — based on Statistics Canada

### Base Population

| Metric | Value | Reference |
|---|---:|---|
| Canada population | 41.5M (برآورد 1 ژوئیه 2024) | [R1] |
| Private households | 14,978,940 (سرشماری 2021) / حدود 16.6M (برآورد 2024) | [R2] [R1] |
| Renter household share | 33.1% (سرشماری 2021) | [R2] |
| Renter households | 4,953,840 (سرشماری 2021) / حدود 5.5M (برآورد 2024) | [R2] |

نکته: عدد 17.2M قبلی به تعداد واحدهای مسکونی (Dwelling stock) نزدیک است، نه تعداد خانوار؛ حذف شد. سهم مستأجر (~33%) در نسخه قبلی درست بود، پایه‌ها نبودند.

```text
16.6M households (2024 est.) × 33.1% ≈ 5.5M renter households
```

### Telegram-Reachable Renter Market

برای کاربران Telegram در کانادا **آمار رسمی وجود ندارد**: Telegram تفکیک کشوری منتشر نمی‌کند و DataReportal در گزارش‌های Digital 2025 و Digital 2026 کانادا هیچ بخش یا عددی برای Telegram ندارد [R3]. دو منبع موجود:

| برآورد | مقدار | اطمینان |
|---|---:|---|
| سنتز دولت کانادا (FPT Seniors Forum / ESDC, 2025): سهم استفاده از Telegram از جمعیت | **~4%** (≈1.6M نفر) | متوسط — بر پایه مدل‌های دسترسی تبلیغاتی و پیمایش‌های کانادایی [R4] |
| پنل تجاری BestDataAPI (نوامبر 2026): MAU ‏6.08M و دسترسی تبلیغاتی 5.0M (نفوذ ~13–15%) | **~5–6M نفر** | پایین — نمونه کوچک (8,967 پروفایل) و برخی ارجاع‌هایش قابل تأیید نیستند [R5] |

بنابراین نفوذ Telegram به‌صورت بازه **4% تا 13%** در نظر گرفته می‌شود و سگمنت مستأجر تلگرامی یک بازه است:

```text
5.5M renter households × 4%  ≈ 220,000 households (کف بازه)
5.5M renter households × 13% ≈ 715,000 households (سقف بازه)
```

- **خانوار مستأجر تلگرامی: ~220K تا ~715K خانوار** — این بازار هدف اولیه Advertio است.
- هر عدد نقطه‌ای برای این سگمنت (از جمله 435K نسخه اصلی) بدون منبع معتبر است و نباید استفاده شود.

### In-Market Demand (تقاضای فعال ماهانه)

خانوار مستأجر هر ماه در جست‌وجوی خانه نیست. نرخ جابه‌جایی سالانه مستأجرها دو سری معتبر دارد [R6] [R7]:

- سرشماری 2021: ‏**19.9%** مستأجرها در یک سال قبل جابه‌جا شده بودند؛ در سطح خانوار هم «حدود یک‌پنجم خانوارهای مستأجر» مستأجر تازه‌اند.
- پیمایش مسکن کانادا (CHS): ‏**12.3%** (2021) و **10.0%** (2022) خانوارهای مستأجر در 12 ماه گذشته جابه‌جا شدند.

جریان ماهانه خانوارهای وارد بازار اجاره (همه کانال‌ها):

```text
5.5M × 10% ÷ 12 ≈ 46,000 households/month (کف، CHS)
5.5M × 20% ÷ 12 ≈ 92,000 households/month (سقف، Census)
```

سهم قابل دسترس از Telegram (نفوذ 4% تا 13%):

```text
≈ 2,000 تا 12,000 households/month (Canada-wide)
```

درباره «مدت زمان جست‌وجو» (مثلاً فرض 6 هفته) هیچ منبع معتبر ملی پیدا نشد؛ بنابراین موجودی لحظه‌ای جست‌وجوگران محاسبه نمی‌شود و فقط **جریان ماهانه** گزارش می‌شود.

### Rental Supply Snapshot

Source برای Rentals.ca گزارش می‌کند:

| Metric | Value |
|---|---:|
| Total rental listings | 59,128 |
| Listings under $2,000 | 38,000 |
| Share under $2,000 | 64.3% |

این اسنپ‌شات یک پلتفرم است، نه اندازه کل بازار.

## 2. User Acquisition Scenarios

Status: Corrected scenarios (2026-12-05, v2)

**خطای نسخه اصلی (Denominator Switch):** بازار «435 هزار خانوار مستأجر تلگرامی» تعریف شده بود، ولی نرخ جذب روی «3,000,000 کل کاربر Telegram» اعمال و خروجی «MAU» اعلام می‌شد (5% × 3M = 150K). هم مخرج عوض شده بود، هم واحد (خانوار → کاربر فعال ماهانه)، هم آدم‌های خارج از بازار (مالک‌ها و غیرجست‌وجوگران) داخل بازار حساب شده بودند.

سناریوهای اصلاح‌شده روی همان سگمنت تعریف‌شده بسته می‌شوند، واحد در کل زنجیره «خانوار» می‌ماند، و چون خود سگمنت بازه است (220K تا 715K)، خروجی هم بازه است. «جست‌وجوگر فعال ماهانه» از جریان جابه‌جایی سالانه (10 تا 20%) روی پایه ثبت‌نامی به دست می‌آید:

| Scenario | Capture | Registered households | Monthly active seekers (flow) |
|---|---:|---:|---:|
| محافظه‌کار (سال اول) | 1% | ~2,200 – 7,150 | ~20 – 120 |
| واقع‌بینانه (سال دوم) | 3% | ~6,600 – 21,500 | ~55 – 360 |
| خوش‌بینانه | 5% | ~11,000 – 35,750 | ~90 – 600 |

فرض قبلی «5% از کاربران آگهی می‌گذارند» حذف شد: در مسکن، آگهی‌گذار موجر است و عرضه و تقاضا دو جمعیت متفاوت‌اند؛ تعداد آگهی فعال باید جدا و از سمت عرضه سایز شود.

سناریوها Forecast / Hypothesis هستند و نتیجه واقعی MVP محسوب نمی‌شوند.

## 3. Persian-speaking Telegram Segment in Canada

Status: Corrected estimate (2026-12-05, v2) — Statistics Canada Census 2021 + IRCC

عدد قبلی (~400,000 کاربر فارسی‌زبان Telegram در کانادا) از نظر جمعیتی ممکن نیست و حذف شد. ارقام سرشماری 2021 [R2] [R8]:

| Metric | Value |
|---|---:|
| Iranian ethnic/cultural origin (کل کانادا) | 200,465 |
| Born in Iran | 182,940 |
| Farsi mother tongue | 179,425 |
| Dari mother tongue | 64,240 |
| کل فارسی‌زبان (فارسی + دری، زبان مادری) | ~244,000 نفر (شامل کودک و سالمند) |
| سهم تورنتو (CMA) از تبار ایرانی | 88,915 از 200,465 ≈ 44% |

رشد 2021 تا 2026 از داده IRCC (مقیمان دائم جدید با تابعیت ایران) [R9]: ‏2022: ‏11,110 — ‏2023: ‏10,690 — ‏2024: ‏11,145 — ‏2025: ‏7,435 (جمع 2022 تا 2025: ‏40,380) و ژانویه تا سپتامبر 2026: ‏8,680.

```text
200,465 (2021) + 40,380 (PRs 2022–2025) ≈ 240,845 gross by end-2025
+ 8,680 (Jan–Sep 2026) ≈ 249,525 gross
```

این جمع یک **کف/سقف تقریبی شفاف** است، نه آمار رسمی: مرگ‌ومیر و مهاجرت خروجی را کم نمی‌کند، تبدیل وضعیت موقت‌به‌دائم را دوباره می‌شمارد، و در عوض ده‌ها هزار مقیم موقت ایرانی حاضر (دانشجو و نیروی کار؛ جریان سالانه مجوز تحصیل ~9.5K تا 15K) و فرزندان کانادایی‌زاده را ندارد.

سقف کاربران فارسی‌زبان Telegram: با فرض صریح (نه آمار) که ~80% این جمعیت بزرگسال‌اند و ~80% بزرگسالان از Telegram استفاده می‌کنند، سقف واقع‌بینانه **~150,000 تا 190,000 نفر** است. عدد 400,000 یعنی 2.1 تا 2.7 برابر این سقف.

این جامعه همچنان نخستین Community هدف و Wedge ورود است؛ فارسی با **31% (52 از 170 کانال)** دومین زبان بزرگ کانال‌های Telegram منتسب به کاناداست [R10] — نمونه TGScope کوچک است و این عدد سهم کانال‌هاست، نه سهم کاربران.

## 4. General Jobs Canada

Status: Source-reported ratios, Telegram base corrected as range (2026-12-05, v2)

### General Jobs Share of Job Listings

#### Job Bank

```text
12,578 General / 63,119 Total = 19.9%
```

#### Kijiji

```text
11,321 General / 68,292 Total = 16.6%
```

میانگین سهم General Jobs: **حدود 18%**

### Job Seeker User Base

| Metric | Value |
|---|---:|
| Telegram users in Canada | ~1.6M تا ~6.1M (بازه منابع [R4] [R5]) |
| Job seeker ratio | 3.6% (فرض Source — منبع مستقلی ندارد) |
| Estimated job seekers | ~58,000 تا ~220,000 |

### General Jobs Demand Capacity

```text
58,000 × 18% ≈ 10,000  تا  220,000 × 18% ≈ 40,000
```

- ظرفیت تخمینی متقاضی General Jobs: **حدود 10K تا 40K نفر** (بازه، به دلیل بازه‌بودن پایه Telegram)

## 5. Existing Community Signals

Status: Source-reported observed community size

| حوزه | Community | Members |
|---|---|---:|
| اجاره خانه تورنتو | RentToronto | 34,000 |
| اجاره خانه تورنتو | Toronto_Rental | 21,000 |
| ارسال بار ایران کانادا | BarVaMosaferi | 7,000 |
| ارسال بار ایران آلمان | hilfenChat | 12,000 |

این اعداد نشانه رفتار موجود کاربران در Communityها هستند و به‌تنهایی معادل MAU، مشتری پرداخت‌کننده یا Market Size نهایی Advertio نیستند.

برای شواهد واقعی MVP، See [Market Validation](./market-validation.md).

## 6. What Is Not Sized

- Services
- Social & Events
- Human Matching
- Passenger Cargo در سطح کل بازار (سایزینگ جداگانه پایین‌به‌بالا لازم دارد)
- Germany
- Italy
- WhatsApp-based market
- Premium Business Accounts
- Business Landing Pages

## References

- **[R1]** Statistics Canada — *Canada's population estimates, second quarter 2024*, The Daily, 2024-09-25 (جمعیت 1 ژوئیه 2024: ‏41,528,680؛ برآورد خانوار خصوصی 2024 حدود 16.6M).
  https://www150.statcan.gc.ca/n1/daily-quotidien/240925/dq240925a-eng.htm
- **[R2]** Statistics Canada — *Census Profile, 2021 Census of Population* (98-316-X2021001): خانوار خصوصی 14,978,940؛ خانوار مستأجر 4,953,840 (33.1%)؛ تبار ایرانی 200,465؛ متولد ایران 182,940؛ زبان مادری فارسی 179,425 و دری 64,240.
  https://www12.statcan.gc.ca/census-recensement/2021/dp-pd/prof/index.cfm?Lang=E
- **[R3]** DataReportal — *Digital 2025: Canada* و *Digital 2026: Canada*: هیچ‌کدام بخش یا رقم دسترسی تبلیغاتی برای Telegram ندارند (Telegram تفکیک کشوری منتشر نمی‌کند).
  https://datareportal.com/reports/digital-2025-canada — https://datareportal.com/reports/digital-2026-canada
- **[R4]** Government of Canada / FPT Seniors Forum (ESDC) — *Policy Options to Encourage the Safe and Effective Use of Social Media by Seniors*, 2025: استفاده از Telegram ≈ ‏4% جمعیت کانادا.
  https://www.canada.ca/en/employment-social-development/corporate/seniors-forum-federal-provincial-territorial/reports-publications/safe-effective-social-media-seniors.html
- **[R5]** BestDataAPI — Telegram audience by country, November 2026 panel: MAU کانادا 6.08M، دسترسی تبلیغاتی 5.0M. **اطمینان پایین:** پنل تجاری با نمونه 8,967 پروفایل؛ برخی ارجاع‌هایش (از جمله نسبت‌دادن سری به DataReportal) قابل تأیید نیست. فقط به‌عنوان سقف بازه استفاده شده.
  https://bestdataapi.com/data/daily/2026-11-18/telegram-canada/audience/
- **[R6]** Statistics Canada — *Renters' shelter costs by duration of tenancy*, Economic and Social Reports, 2025-08-27: ‏19.9% مستأجرها در یک سال پیش از سرشماری 2021 جابه‌جا شده بودند؛ و *A tale of two renters*, Census in Brief 98-200-X2021016, 2023-10-04: حدود یک‌پنجم خانوارهای مستأجر، مستأجر تازه‌اند.
  https://www150.statcan.gc.ca/n1/pub/36-28-0001/2025008/article/00003-eng.htm — https://www12.statcan.gc.ca/census-recensement/2021/as-sa/98-200-X/2021016/98-200-x2021016-eng.cfm
- **[R7]** CMHC — *Towards Understanding the Magnitude of Evictions in Canada*, July 2025 (بر پایه CHS): جابه‌جایی خانوار مستأجر در 12 ماه گذشته: ‏12.3% (2021) و 10.0% (2022).
  https://assets.cmhc-schl.gc.ca/sites/cmhc/professional/housing-markets-data-and-research/housing-research/research-reports/2025/towards-understanding-magnitude-evictions-en.pdf
- **[R8]** Statistics Canada — *Focus on Geography Series, 2021 Census* (Immigration) و جدول زبان مادری 98-10-0182-01.
  https://www12.statcan.gc.ca/census-recensement/2021/as-sa/fogs-spg/page.cfm?lang=E&topic=9&dguid=2021A000011124 — https://www150.statcan.gc.ca/t1/tbl1/en/tv.action?pid=9810018201
- **[R9]** IRCC — *Permanent Residents – Monthly IRCC Updates*, Open Government dataset (updated 2026-11-17): مقیمان دائم جدید با تابعیت ایران به تفکیک سال.
  https://open.canada.ca/data/en/dataset/f7e5498e-0ad8-4417-85c9-9b8aff9b9eda
- **[R10]** TGScope — *Telegram Channels in Canada* (snapshot 2026-11-15): زبان کانال‌های منتسب به کانادا: انگلیسی 41% (70)، فارسی 31% (52 از 170)، روسی 13%، فرانسوی 6%.
  https://tgscope.io/telegram-channels-by-country/canada
