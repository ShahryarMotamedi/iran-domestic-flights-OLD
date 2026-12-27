# Iran Domestic Flight Routes Dataset

**A structured dataset of domestic airport connections in Iran**

[English](#english) | [فارسی](#فارسی)

---

## English

### Overview

This dataset contains records of domestic flight routes between airports in Iran. It provides a structured representation of origin and destination airports and can be used as a starting point for studying the topology and connectivity of Iran's domestic air transportation network.

The dataset was compiled from information available on online flight search and ticket booking platforms.

### Dataset Information

| Property | Description |
|---|---|
| Dataset | Iran Domestic Flight Routes |
| Filename | `IRAN_DOMESTIC_FLIGHTS_1405-09-20.csv` |
| Reference date | 1405-09-20 (11 December 2026) |
| Format | CSV |
| Scope | Domestic airport routes in Iran |
| Language | Persian airport names, IATA codes |

### Columns

| Column | Description |
|---|---|
| `record_id` | Unique record identifier |
| `origin_iata` | IATA code of the origin airport |
| `origin_airport_fa` | Persian name of the origin airport |
| `destination_iata` | IATA code of the destination airport |
| `destination_airport_fa` | Persian name of the destination airport |

### Potential Applications

- Modeling domestic air transportation as a graph.
- Airport connectivity and network topology analysis.
- Identifying highly connected airports and potential hubs.
- Visualizing direct connections between airports.
- Studying network structure and connectivity patterns.

### Data Scope and Limitations

- Each record represents a listed origin-destination route.
- The dataset describes route connectivity, not flight frequency.
- It does not contain airline names, ticket prices, schedules, or seat availability.
- The presence of a route in one direction should not automatically be interpreted as confirmation of the reverse route.
- The dataset should not be assumed to represent every domestic flight connection in Iran.

For weighted network analysis, additional verified flight-frequency data is required.

### Usage

Load the dataset using Python and Pandas:

```python
import pandas as pd

df = pd.read_csv(
    "IRAN_DOMESTIC_FLIGHTS_1405-09-20.csv"
)

print(df.head())
print(df.info())
```

### Citation

If you use this dataset in research or other work, please cite the dataset and include its reference date:

**Iran Domestic Flight Routes Dataset, reference date: 1405-09-20 (11 December 2026).**

---

## فارسی

### معرفی

این مجموعه داده شامل اطلاعات مسیرهای پروازی داخلی میان فرودگاه‌های ایران است. داده‌ها با ساختاری منظم از فرودگاه مبدأ، فرودگاه مقصد و کدهای شناسایی آن‌ها تهیه شده‌اند و می‌توانند به‌عنوان مبنایی برای بررسی ساختار و میزان اتصال شبکه حمل‌ونقل هوایی داخلی کشور مورد استفاده قرار گیرند.

اطلاعات این مجموعه از داده‌های در دسترس در وب‌سایت‌های جست‌وجو و فروش آنلاین بلیت هواپیما گردآوری شده است.

### مشخصات مجموعه داده

| ویژگی | توضیحات |
|---|---|
| نام | مسیرهای پروازی داخلی ایران |
| نام فایل | `IRAN_DOMESTIC_FLIGHTS_1405-09-20.csv` |
| تاریخ مرجع | ۱۴۰۵/۰۹/۲۰ |
| قالب فایل | CSV |
| محدوده | مسیرهای پروازی داخلی ایران |
| زبان | نام فارسی فرودگاه‌ها به همراه کدهای IATA |

### توضیح ستون‌ها

| نام ستون | توضیحات |
|---|---|
| `record_id` | شناسه هر رکورد |
| `origin_iata` | کد IATA فرودگاه مبدأ |
| `origin_airport_fa` | نام فارسی فرودگاه مبدأ |
| `destination_iata` | کد IATA فرودگاه مقصد |
| `destination_airport_fa` | نام فارسی فرودگاه مقصد |

### کاربردهای احتمالی

- مدل‌سازی شبکه پروازهای داخلی با استفاده از نظریه گراف.
- بررسی ساختار توپولوژیک و میزان اتصال فرودگاه‌ها.
- شناسایی فرودگاه‌های دارای اتصالات بیشتر و گره‌های مهم شبکه.
- ترسیم و نمایش ارتباط مستقیم میان فرودگاه‌ها.
- بررسی ساختار و الگوهای ارتباطی شبکه حمل‌ونقل هوایی.

### محدوده و محدودیت‌های داده

- هر رکورد نشان‌دهنده یک مسیر ثبت‌شده از مبدأ به مقصد است.
- این مجموعه داده صرفاً اطلاعات مربوط به ارتباط مسیرها را ارائه می‌کند و شامل تعداد پروازها نیست.
- نام شرکت‌های هواپیمایی، قیمت بلیت، برنامه زمانی پروازها و ظرفیت صندلی‌ها در این فایل وجود ندارد.
- ثبت یک مسیر در یک جهت لزوماً به معنای وجود مسیر معکوس نیست.
- نباید فرض کرد که این مجموعه داده تمام مسیرهای پروازی داخلی ایران را پوشش می‌دهد.

برای انجام تحلیل‌های وزن‌دار شبکه، لازم است اطلاعات معتبر مربوط به تعداد پروازها نیز در اختیار باشد.

### نحوه استفاده

برای خواندن فایل در Python می‌توان از کتابخانه Pandas استفاده کرد:

```python
import pandas as pd

df = pd.read_csv(
    "IRAN_DOMESTIC_FLIGHTS_1405-09-20.csv"
)

print(df.head())
print(df.info())
```

### نحوه ارجاع

در صورت استفاده از این مجموعه داده در پژوهش یا سایر فعالیت‌ها، نام مجموعه و تاریخ مرجع آن را ذکر کنید:

**مجموعه داده مسیرهای پروازی داخلی ایران، تاریخ مرجع: ۱۴۰۵/۰۹/۲۰.**
