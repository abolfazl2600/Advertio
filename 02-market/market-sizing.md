# Market Sizing

## Method

این فایل محاسبات اندازه بازار Advertio را نگه می‌دارد.

> **بازبینی 2026-12-05:** اعداد پایه این فایل با منابع معتبر بیرونی راستی‌آزمایی و اصلاح شدند. نسخه قبلی سه خطا داشت: (۱) قاطی‌کردن پایه‌های آماری سال‌های مختلف (جمعیت ~۲۰۲۳ با خانوار برآوردی 17.2M)، (۲) فرض‌کردن کاربران Telegram کانادا حدود نصف داده‌های جدیدتر، (۳) اعمال نرخ جذب سناریوها روی کل کاربران Telegram به‌جای بازار تعریف‌شده (خانوار مستأجر تلگرامی) و تبدیل «خانوار» به «MAU». همه اعداد اصلاح‌شده با رفرنس در بخش References آمده‌اند. اعداد قبلی برای ردیابی در Git History قابل مشاهده‌اند.

## 1. Canada Rental Housing

Status: Corrected estimate (2026-12-05) — based on Statistics Canada

### Base Population

| Metric | Value | Reference |
|---|---:|---|
| Canada population | 41.5M (برآورد 1 ژوئیه 2024) | [R1] |
| Private households | 14,978,940 (سرشماری 2021) / حدود 16.6M (برآورد 2024) | [R2] [R1] |
| Renter household share | 33.1% (سرشماری 2021) | [R2] |
| Renter households | 4,953,840 (سرشماری 2021) / حدود 5.5M (برآورد 2024) | [R2] |

نکته: عدد 17.2M قبلی به تعداد واحدهای مسکونی (Dwelling stock) نزدیک است، نه تعداد خانوار؛ به همین دلیل حذف شد. سهم مستأجر (~33%) در نسخه قبلی درست بود، پایه‌ها نبودند.

محاسبه اصلاح‌شده:

```text
16.6M households (2024 est.) × 33.1% ≈ 5.5M renter households
```

### Telegram-Reachable Renter Market

داده نوامبر 2026 کاربران فعال ماهانه Telegram در کانادا را حدود **6.1M** و دسترسی تبلیغاتی را حدود **5.0M** نشان می‌دهد [R3]. این منبع پنل تجاری با نمونه محدود است، بنابراین بازه **5 تا 6 میلیون کاربر** (نفوذ حدود 12 تا 15 درصد جمعیت) مبنا قرار می‌گیرد، نه فرض قبلی 7.5% / ‏~3M.

```text
5.5M renter households × ~13% ≈ 715,000 renter households
```

نتیجه اصلاح‌شده:

- حدود **715,000 خانوار مستأجر تلگرامی** (بازه 650,000 تا 825,000)
- معادل تقریبی **~1.6M نفر** (با متوسط اندازه خانوار ~2.3)

این بخش بازار هدف اولیه Advertio است.

### In-Market Demand (تقاضای فعال ماهانه)

خانوار مستأجر هر ماه در جست‌وجوی خانه نیست. با فرض‌های صریح و قابل بحث — حدود 20% خانوارهای مستأجر در سال جابه‌جا می‌شوند و دوره جست‌وجو ~6 هفته است:

```text
5.5M × 20% × (1.5 / 12) ≈ 137,000 households searching per month (all channels)
137,000 × ~13% ≈ 18,000 Telegram-reachable households per month (Canada-wide)
```

پس تقاضای فعال ماهانه قابل دسترس از Telegram حدود **18,000 خانوار در ماه** در کل کاناداست — این عدد مبنای برنامه‌ریزی تقاضاست، نه کل خانوارهای ثبت‌نامی.

### Rental Supply Snapshot

Source برای Rentals.ca گزارش می‌کند:

| Metric | Value |
|---|---:|
| Total rental listings | 59,128 |
| Listings under $2,000 | 38,000 |
| Share under $2,000 | 64.3% |

برداشت: تقریباً دو سوم آگهی‌های مشاهده‌شده روی یک پلتفرم در بخش مقرون‌به‌صرفه قرار دارد. این اسنپ‌شات یک پلتفرم است، نه اندازه کل بازار.

## 2. User Acquisition Scenarios

Status: Corrected scenarios (2026-12-05)

در نسخه قبلی، نرخ جذب روی «3,000,000 کل کاربر Telegram» اعمال و خروجی «MAU» اعلام می‌شد، در حالی که بازار تعریف‌شده «خانوار مستأجر تلگرامی» بود. سناریوهای اصلاح‌شده روی همان بازار تعریف‌شده (~715K خانوار) بسته شده‌اند و واحدشان در کل زنجیره «خانوار» می‌ماند:

| Scenario | Capture of Telegram renter households | Registered households | Monthly active seekers (from registered base) |
|---|---:|---:|---:|
| محافظه‌کار (سال اول) | 1% | ~7,150 | ~180 |
| واقع‌بینانه (سال دوم) | 3% | ~21,500 | ~540 |
| خوش‌بینانه | 5% | ~35,750 | ~900 |

ستون Monthly active seekers از اعمال سهم «در بازار بودن» (~2.5% از خانوارهای ثبت‌نامی در هر ماه، بر مبنای گردش سالانه 20% و پنجره جست‌وجوی 6 هفته‌ای) به دست آمده است.

فرض قبلی «5% از کاربران آگهی می‌گذارند» حذف شد: در مسکن، آگهی‌گذار موجر است و عرضه و تقاضا دو جمعیت متفاوت‌اند؛ تعداد آگهی فعال باید جدا و از سمت عرضه (موجرها) سایز شود، نه به‌صورت درصدی از جست‌وجوگران.

سناریوهای بالا Forecast / Hypothesis هستند و نتیجه واقعی MVP محسوب نمی‌شوند.

## 3. Persian-speaking Telegram Segment in Canada

Status: Corrected estimate (2026-12-05) — based on Statistics Canada Census 2021

عدد قبلی (~400,000 کاربر فارسی‌زبان Telegram در کانادا) از نظر جمعیتی ممکن نیست و حذف شد. داده سرشماری 2021 [R2]:

| Metric | Value |
|---|---:|
| Iranian ethnic/cultural origin (کل کانادا) | 200,465 |
| Born in Iran | 182,940 |
| Farsi mother tongue | 179,425 |
| Dari mother tongue | 64,240 |
| کل فارسی‌زبان (فارسی + دری، زبان مادری) | ~244,000 نفر (شامل کودک و سالمند) |
| سهم تورنتو از تبار ایرانی | 88,915 از 200,465 ≈ 44% |

با رشد مهاجرت تا 2026 و فرض سخاوتمندانه استفاده ~80% بزرگسالان از Telegram، سقف واقع‌بینانه کاربران فارسی‌زبان Telegram در کانادا **150,000 تا 190,000 نفر** برآورد می‌شود.

این جامعه همچنان:

- نخستین Community هدف
- Wedge برای ورود به بازار
- مزیت رقابتی اولیه

است؛ فارسی دومین زبان بزرگ در میان کانال‌های Telegram منتسب به کاناداست [R4]، بنابراین قوت Wedge به بادکردن عدد نیاز ندارد.

## 4. General Jobs Canada

Status: Source-reported estimate, Telegram base corrected (2026-12-05)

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
| Telegram users in Canada | ~5.5M (نقطه میانی بازه 5 تا 6M) [R3] |
| Job seeker ratio | 3.6% (فرض Source — منبع مستقلی ندارد) |
| Estimated job seekers | ~198,000 |

```text
5,500,000 × 3.6% = 198,000
```

### General Jobs Demand Capacity

```text
198,000 × 18% ≈ 35,600
```

نتیجه اصلاح‌شده:

- ظرفیت تخمینی کاربران متقاضی General Jobs: **حدود 35,600 نفر** (با همان نسبت‌های Source، روی پایه تلگرامی اصلاح‌شده)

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

برای موارد زیر Market Size عددی کامل ارائه نشده است:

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

- **[R1]** Statistics Canada — *Canada's population estimates, second quarter 2024*, The Daily, 2024-09-25: جمعیت کانادا در 1 ژوئیه 2024 برابر 41,528,680 نفر؛ برآورد خانوارهای خصوصی 2024 حدود 16.6M.
  https://www150.statcan.gc.ca/n1/daily-quotidien/240925/dq240925a-eng.htm
- **[R2]** Statistics Canada — *Census Profile, 2021 Census of Population* (Profile table 98-316-X2021001): کل خانوارهای خصوصی 14,978,940؛ خانوارهای مستأجر 4,953,840 (33.1%)؛ تبار ایرانی 200,465؛ متولد ایران 182,940؛ زبان مادری فارسی 179,425 و دری 64,240.
  https://www12.statcan.gc.ca/census-recensement/2021/dp-pd/prof/index.cfm?Lang=E
- **[R3]** BestDataAPI — Telegram audience by country, November 2026 panel (commercial estimate, small sample): کاربران فعال ماهانه Telegram در کانادا 6.08–6.12M و دسترسی تبلیغاتی ~5.0M. به‌صورت بازه 5–6M استفاده شده است.
- **[R4]** TGScope — زبان کانال‌های Telegram منتسب به کانادا: فارسی دومین زبان بزرگ (~31% کانال‌ها).
