# Marketing KPIs

این فایل داده‌های Acquisition، CAC، Audience size و Market-entry metrics را از Source Document ثبت می‌کند. اعداد Market sizing و Scenario از Result واقعی Advertio تفکیک شده‌اند.

> **بازبینی 2026-12-05 (نسخه ۲):** اعداد Audience و Market sizing این فایل با منابع معتبر اصلاح شدند. برای کاربران Telegram کانادا آمار رسمی وجود ندارد و اعداد به‌صورت بازه ارائه می‌شوند. داده‌های واقعی کمپین و MVP دست‌نخورده‌اند. جزئیات و رفرنس‌ها: [Market Sizing](../02-market/market-sizing.md).

## Initial acquisition channels

در Phase اول، Source کانال‌های اصلی Acquisition را این موارد می‌داند:
- Telegram Communities
- Referral Link
- Organic Search
- Telegram Ads

در بخش Acquisition مربوط به Telegram نیز آمده است:
- Telegram Group
- Direct link to Mini App
- انتشار Listingها در Channel
- Notifications

## Real advertising data — 4 campaigns

Status: Source-reported actual campaign data

| Metric | Source value |
|---|---:|
| Total advertising cost | 426,760,000 تومان |
| CAD equivalent stated in Source | 3,185 CAD |
| Acquired channel members | 62 |
| Acquisition cost per channel member stated in Source | 6,883 تومان |
| CAD equivalent per member stated in Source | 0.051 CAD |

> ⚠️ Source Conflict
>
> اعداد همین بخش از نظر محاسباتی با یکدیگر سازگار نیستند.
>
> 426,760,000 تومان ÷ 62 ≈ 6,883,226 تومان برای هر عضو است، نه 6,883 تومان.
>
> همچنین 3,185 CAD ÷ 62 ≈ 51.37 CAD برای هر عضو است، نه 0.051 CAD.
>
> هیچ عددی اصلاح یا حذف نشده است؛ Source نیازمند بررسی Business/Finance است.

## CAC definition

Source:
- CAC = مجموع هزینه جذب، ثبت‌نام و تبدیل User به Active + Paying state.

Full CAC formula در Source:

```text
Full CAC
= actual member acquisition cost
+ operational costs
+ adjustment based on conversion rate
```

اما Full CAC واقعی نهایی محاسبه نشده است.

## Initial MVP audience / acquisition result

MVP چهارماهه:
- Telegram channel members: 272
- Direct listing requests: 38
- Paying users: 2

Source می‌گوید Audience اولیه احتمالاً Warm Audience بوده، چون بخشی از Advertising هدفمند بوده است.

جزئیات Result در [MVP Results](./mvp-results.md).

## Canada Telegram audience estimate

Status: Corrected estimate (2026-12-05, v2)

- Telegram users in Canada: ~1,600,000–6,100,000 (بازه منابع؛ آمار رسمی کشوری برای Telegram وجود ندارد و DataReportal برای کانادا عدد Telegram منتشر نمی‌کند — کف بازه: سنتز دولت کانادا ~4% جمعیت؛ سقف: پنل تجاری BestDataAPI نوامبر 2026، اطمینان پایین)
- Estimated Persian-speaking Telegram users in Canada: سقف واقع‌بینانه ~150,000–190,000 (سرشماری 2021: کل فارسی‌زبانان کانادا از نظر زبان مادری ~244,000 نفر؛ تبار ایرانی با رشد IRCC تا پایان 2025 ~241K ناخالص؛ عدد قبلی ~400,000 از نظر جمعیتی ممکن نبود و اصلاح شد)
- این جامعه فارسی‌زبان به‌عنوان نخستین Community هدف و مزیت ورود به Market مطرح شده است.

## Rental market sizing — Canada

Status: Corrected estimate (2026-12-05, v2) — Statistics Canada

| Metric | Corrected value |
|---|---:|
| Canada population | ~41.5M (برآورد 1 ژوئیه 2024) |
| Households | 14.98M (سرشماری 2021) / ~16.6M (برآورد 2024) |
| Renter households | 33.1% |
| Approx. renter households | 4.95M (2021) / ~5.5M (2024) |
| Telegram penetration used in analysis | 4% تا 13% (بازه منابع، بدون آمار رسمی) |
| Telegram renter households | ~220K تا ~715K |
| Estimated people represented | ~0.5M تا ~1.6M |
| Rentals.ca listings | 59,128 |
| Listings under $2,000 | ~38,000 |
| Share under $2,000 | 64.3% |

Source نتیجه می‌گیرد حدود دو سوم Rental supply بررسی‌شده در affordable segment زیر $2,000 قرار دارد.

## User-acquisition scenarios

Status: Corrected scenario (2026-12-05, v2) / Not validated result

سناریوهای قبلی (5%/7.5%/10% از کل 3M کاربر Telegram = ‏150K/225K/300K MAU) به دلیل عوض‌شدن مخرج محاسبه (Denominator Switch) حذف شدند. سناریوهای اصلاح‌شده روی بازار تعریف‌شده (220K تا 715K خانوار مستأجر تلگرامی) بسته شده‌اند و جست‌وجوگر فعال ماهانه از نرخ جابه‌جایی سالانه مستأجر (10% CHS تا 20% سرشماری 2021) می‌آید:

| Scenario | Capture | Registered households | Monthly active seekers |
|---|---:|---:|---:|
| محافظه‌کار (سال اول) | 1% | ~2,200 – 7,150 | ~20 – 120 |
| واقع‌بینانه (سال دوم) | 3% | ~6,600 – 21,500 | ~55 – 360 |
| خوش‌بینانه | 5% | ~11,000 – 35,750 | ~90 – 600 |

فرض قبلی Listing creation rate ‏(5% از MAU) حذف شد؛ عرضه (موجر) و تقاضا (مستأجر) باید جدا سایز شوند.

## General Jobs market sizing — Canada

Status: Source estimate, Telegram base corrected (2026-12-05, v2)

### General-job share
- Job Bank: 12,578 General از 63,119 = 19.9%
- Kijiji: 11,321 General از 68,292 = 16.6%
- Average General share used by Source: ~18%

### Audience calculation
- Telegram users in Canada: ~1,600,000–6,100,000 (بازه منابع؛ آمار رسمی وجود ندارد)
- Job-seeker ratio: 3.6%
- 1.6M–6.1M × 3.6% = ~58,000–220,000 job seekers
- × 18% = ~10,000–40,000 General Jobs users

## Existing community validation

Status: Market validation evidence in Source

| Area | Community | Members |
|---|---|---:|
| Toronto Rental | RentToronto | 34,000 |
| Toronto Rental | Toronto_Rental | 21,000 |
| Iran–Canada Passenger Cargo | BarVaMosaferi | 7,000 |
| Iran–Germany Passenger Cargo | hilfenChat | 12,000 |

این اعداد Community size هستند، نه Advertio users یا Conversion results.

## Marketing KPI gaps

> اطلاعات کافی برای این بخش در Source Document فعلی وجود ندارد.

Source مقدار واقعی این Metricها را ارائه نکرده است:
- CTR
- CPC
- CPM
- CAC تا Paying User
- Organic acquisition share
- Referral conversion rate
- Channel-level conversion
- ROAS
- Payback period
