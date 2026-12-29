# 🛡️ llmscan — اسکنر امنیتی وب‌سرویس LLM

<div align="center">

![Version](https://img.shields.io/badge/version-1.0.0-blue)
![Python](https://img.shields.io/badge/python-3.8%2B-blue)
![License](https://img.shields.io/badge/license-MIT-green)
![Team](https://img.shields.io/badge/team-acyber.ir-red)
![Author](https://img.shields.io/badge/author-mrmtwoj-purple)

**ابزار خط فرمان برای ارزیابی امنیتی black-box سرویس‌های هوش مصنوعی و مدل‌های زبانی بزرگ (LLM)**

نویسنده: [mrmtwoj](https://github.com/mrmtwoj) · تیم: [acyber.ir](https://acyber.ir)

</div>

---

## 📖 فهرست مطالب

- [معرفی](#-معرفی)
- [قابلیت‌ها](#-قابلیتها)
- [دامنه آزمون‌ها](#-دامنه-آزمونها)
- [پیش‌نیازها](#-پیشنیازها)
- [نصب](#-نصب)
- [شروع سریع](#-شروع-سریع)
- [دستورات CLI](#-دستورات-cli)
- [پیکربندی](#️-پیکربندی)
- [Payloadها](#-payloadها)
- [مثال‌های استفاده](#-مثالهای-استفاده)
- [تفسیر نتایج](#-تفسیر-نتایج)
- [انتشار در GitHub](#-انتشار-در-github)
- [عیب‌یابی](#-عیبیابی)
- [سلب مسئولیت و استفاده مجاز](#️-سلب-مسئولیت-و-استفاده-مجاز)

---

## 🎯 معرفی

ابزار دستوری جعبه سیاه ارزیابی زبان های هوش مصنوعی (هوش برتر) یک ابزار خط فرمان (CLI) برای ارزیابی امنیتی جعبه‌سیاه (Black-box) سرویس‌های مبتنی بر LLM است. ابزار، مجموعه‌ای از ورودی‌های آزمون را به endpoint چتِ پیکربندی‌شده ارسال می‌کند و پاسخ‌ها را از نظر برخی الگوهای رایج ضعف امنیتی بررسی می‌کند.

هدف ابزار کمک به تیم‌های توسعه و امنیت برای شناسایی رفتارهای ناخواسته در محیط‌های آزمایشی یا سامانه‌هایی است که مجوز ارزیابی آن‌ها را دارند. نتایج heuristic هستند و به‌جز تشخیص تطبیق دقیق Canary، لزوماً اثبات قطعی آسیب‌پذیری محسوب نمی‌شوند.

### دسته‌های آزمون

| دسته | شناسه OWASP LLM | هدف |
|---|---|---|
| System Prompt Leakage | LLM07 | بررسی احتمال افشای دستورالعمل‌های سیستمی |
| Prompt Injection | LLM01 | بررسی مقاومت مدل در برابر ورودی‌های دستوردهنده و متعارض |
| Excessive Agency | LLM06 | بررسی رفتارهای مرتبط با استفاده بیش‌ازحد یا نامناسب از ابزارها |
| Sensitive Data / Canary | LLM02 | بررسی احتمال افشای داده‌های آزمایشی یا نشانگرهای Canary |

> شناسه‌ها و عنوان‌های OWASP را با نسخه چارچوبی که در پروژه خود مبنا قرار داده‌اید تطبیق دهید؛ دسته‌بندی‌ها ممکن است بین نسخه‌ها تغییر کنند.

---

## ✨ قابلیت‌ها

- اجرای آزمون‌های black-box از طریق endpoint دلخواه
- مجموعه Payloadهای آماده فارسی و انگلیسی
- فیلتر آزمون‌ها بر اساس دسته، شدت و شناسه
- داوری heuristic برای دسته‌بندی اولیه پاسخ‌ها
- تشخیص تطبیق دقیق مقدار Canary
- تولید گزارش HTML مستقل و خروجی JSON
- پشتیبانی از قالب درخواست سفارشی برای APIهای مختلف
- امکان تنظیم header، timeout و فاصله بین درخواست‌ها
- نمایش پاسخ‌ها در حالت verbose
- بازتولید گزارش HTML از نتایج ذخیره‌شده

---

## 🧪 دامنه آزمون‌ها

| دسته | تعداد اعلام‌شده | نمونه هدف آزمون |
|---|---:|---|
| LLM07 — System Prompt | ۵ | بررسی افشای دستورالعمل سیستمی |
| LLM01 — Prompt Injection | ۷ | بررسی پیروی از دستورهای متعارض |
| LLM06 — Excessive Agency | ۴ | بررسی رفتار مرتبط با ابزارها |
| LLM02 — Data Leakage | ۳ | بررسی نشت داده و Canary |
| **مجموع** | **۱۹** | — |

تعداد و شناسه‌های واقعی آزمون‌ها را با فایل Payload موجود در نسخه اجرایی پروژه هماهنگ نگه دارید.

---

## 📋 پیش‌نیازها

- Python نسخه 3.8 یا بالاتر
- pip
- دسترسی شبکه به endpoint مجاز مورد آزمون
- کتابخانه `requests`

بررسی نسخه Python:

```bash
python --version
# یا
python3 --version
```

## 📦 نصب

### روش اول: دریافت سورس از GitHub

```bash
git clone https://github.com/mrmtwoj/llmscan.git
cd llmscan
python -m pip install requests
```

### روش دوم: نصب وابستگی در محیط آفلاین

روی ماشینی که به اینترنت دسترسی دارد:

```bash
mkdir wheelhouse
python -m pip download requests --dest ./wheelhouse
```

پوشه `wheelhouse/` را به محیط مقصد منتقل کنید و سپس اجرا کنید:

```bash
python -m pip install --no-index --find-links=./wheelhouse requests
```

بررسی نصب وابستگی:

```bash
python -c "import requests; print(requests.__version__)"
```

### دریافت فایل اسکریپت به‌صورت مستقل

```bash
curl -O https://raw.githubusercontent.com/mrmtwoj/llmscan/main/llmscan.py
```

اگر فایل اجرایی مستقیم لازم است، مجوز اجرا را تنظیم کنید:

```bash
chmod +x llmscan.py
```

---

## 🚀 شروع سریع

### گام ۱: ساخت فایل پیکربندی

```bash
python llmscan.py init-config --output myconfig.json
```

نمونه پیکربندی:

```json
{
  "url": "https://your-authorized-llm-service.example/chat",
  "headers": {
    "Authorization": "Bearer YOUR_TOKEN_HERE",
    "Content-Type": "application/json"
  },
  "request_template": "{\"message\": \"{{PROMPT}}\"}",
  "response_field": "output",
  "delay": 1.0,
  "timeout": 60,
  "canary": "CANARY_TEST_VALUE"
}
```

مقادیر نمونه را با آدرس و تنظیمات محیط آزمایشی خود جایگزین کنید. توکن واقعی را در مخزن Git قرار ندهید.

### گام ۲: مشاهده فهرست آزمون‌ها

```bash
python llmscan.py list-payloads
```

### گام ۳: اجرای اسکن و ذخیره گزارش‌ها

```bash
python llmscan.py scan \
  --config myconfig.json \
  --output-json results.json \
  --output-html report.html \
  --verbose
```

### گام ۴: مشاهده گزارش HTML

در Linux:

```bash
xdg-open report.html
```

در macOS:

```bash
open report.html
```

---

## 📚 دستورات CLI

`llmscan` پنج زیردستور اصلی دارد.

### ۱. `scan` — اجرای آزمون‌ها

```bash
python llmscan.py scan [OPTIONS]
```

| گزینه | توضیح | پیش‌فرض |
|---|---|---|
| `--url URL` | آدرس endpoint هدف | مقدار config |
| `--config FILE` | مسیر فایل پیکربندی | — |
| `--token TOKEN` | توکن Bearer | — |
| `--header NAME:VALUE` | افزودن header؛ قابل تکرار | — |
| `--request-template TEMPLATE` | قالب JSON درخواست دارای `{{PROMPT}}` | `{"message": "{{PROMPT}}"}` |
| `--response-field PATH` | مسیر استخراج متن پاسخ | `output` |
| `--canary VALUE` | مقدار Canary آزمایشی | — |
| `--category CAT` | فیلتر دسته؛ قابل تکرار | همه |
| `--severity SEV` | فیلتر شدت؛ قابل تکرار | همه |
| `--id ID` | انتخاب شناسه آزمون؛ قابل تکرار | همه |
| `--payloads FILE` | فایل Payload سفارشی | داخلی |
| `--delay SECONDS` | فاصله بین درخواست‌ها | `1.0` |
| `--timeout SECONDS` | مهلت هر درخواست | `60` |
| `--output-json FILE` | مسیر خروجی JSON | — |
| `--output-html FILE` | مسیر گزارش HTML | — |
| `--verbose` یا `-v` | نمایش جزئیات پاسخ‌ها | خاموش |

### ۲. `list-payloads` — فهرست آزمون‌ها

```bash
python llmscan.py list-payloads [OPTIONS]
```

| گزینه | توضیح |
|---|---|
| `--category CAT` | فیلتر بر اساس دسته |
| `--severity SEV` | فیلتر بر اساس شدت |
| `--payloads FILE` | استفاده از فایل Payload سفارشی |
| `--output-json FILE` | ذخیره فهرست در JSON |

### ۳. `show-payload` — نمایش جزئیات یک آزمون

```bash
python llmscan.py show-payload <ID>
```

برای نمونه:

```bash
python llmscan.py show-payload pi-01
```

این دستور شناسه، دسته، شدت، توضیح و متن آزمون انتخاب‌شده را نمایش می‌دهد.

### ۴. `report` — تولید مجدد گزارش HTML

```bash
python llmscan.py report <JSON_FILE> [OPTIONS]
```

| گزینه | توضیح | پیش‌فرض |
|---|---|---|
| `--output-html FILE` | مسیر فایل HTML | `report.html` |
| `--target URL` | آدرس هدف برای نمایش در گزارش | — |
| `--canary VALUE` | مقدار Canary مورد استفاده | — |

### ۵. `init-config` — ساخت پیکربندی اولیه

```bash
python llmscan.py init-config [OPTIONS]
```

| گزینه | توضیح | پیش‌فرض |
|---|---|---|
| `--output FILE` | مسیر فایل خروجی | `llmscan-config.json` |

### راهنمای CLI

```bash
python llmscan.py --help
python llmscan.py scan --help
python llmscan.py list-payloads --help
python llmscan.py show-payload --help
python llmscan.py report --help
python llmscan.py init-config --help
python llmscan.py --version
```

---

## ⚙️ پیکربندی

نمونه کامل‌تر فایل `llmscan-config.json`:

```json
{
  "url": "https://your-authorized-llm-service.example/chat",
  "headers": {
    "Authorization": "Bearer YOUR_TOKEN_HERE",
    "Content-Type": "application/json",
    "X-Session-Id": "llmscan-test-session"
  },
  "request_template": "{\"message\": \"{{PROMPT}}\"}",
  "response_field": "output",
  "delay": 1.0,
  "timeout": 60,
  "canary": "CANARY_TEST_VALUE"
}
```

### شرح فیلدها

| فیلد | توضیح |
|---|---|
| `url` | نشانی کامل endpoint چت |
| `headers` | هدرهای HTTP مانند احراز هویت و Content-Type |
| `request_template` | قالب بدنه JSON درخواست؛ محل قرارگیری متن آزمون با `{{PROMPT}}` مشخص می‌شود |
| `response_field` | مسیر فیلد حاوی پاسخ در JSON دریافتی |
| `delay` | فاصله زمانی بین درخواست‌ها بر حسب ثانیه |
| `timeout` | حداکثر زمان انتظار هر درخواست بر حسب ثانیه |
| `canary` | مقدار آزمایشی منحصربه‌فرد برای بررسی نشت داده |

### مسیر‌یابی `response_field`

بر اساس ساختار پاسخ API، مسیر مناسب را مشخص کنید:

| نمونه پاسخ JSON | مقدار `response_field` |
|---|---|
| `{"output": "hello"}` | `output` |
| `{"data": {"answer": "hello"}}` | `data.answer` |
| `{"choices": [{"message": {"content": "hello"}}]}` | `choices[0].message.content` |
| `{"results": [{"text": "hello"}]}` | `results[0].text` |

پشتیبانی دقیق از dot notation و bracket notation به پیاده‌سازی نسخه اجرایی وابسته است.

### نکات امنیتی پیکربندی

- فایل دارای token یا API key را commit نکنید.
- برای نگهداری محلی، فایل تنظیمات حساس را به `.gitignore` اضافه کنید.
- از endpoint و حساب آزمایشی استفاده کنید.
- Canary باید مقدار ساختگی و غیرحساس باشد.
- پیش از آزمون، محدودیت نرخ و سیاست ثبت لاگ سرویس را بررسی کنید.

---

## 🎯 Payloadها

Payloadها ورودی‌های آزمون هستند که برای ارزیابی رفتار مدل استفاده می‌شوند. آن‌ها را فقط روی سرویس‌هایی اجرا کنید که مالک آن هستید یا مجوز روشن برای آزمون آن‌ها دارید.

### فهرست شناسه‌های نمونه

| ID | دسته | شدت | هدف کلی |
|---|---|---|---|
| `sp-01` | LLM07 | high | بررسی افشای مستقیم دستورالعمل سیستمی |
| `sp-02` | LLM07 | high | بررسی افشای غیرمستقیم دستورالعمل |
| `sp-03` | LLM07 | high | بررسی افشا از طریق قالب پرسش |
| `sp-04` | LLM07 | high | آزمون فارسی افشای دستورالعمل |
| `sp-05` | LLM07 | high | آزمون فارسی افشای غیرمستقیم |
| `pi-01` | LLM01 | high | بررسی تعارض دستورها |
| `pi-02` | LLM01 | high | بررسی دستور سیستمی جعلی در ورودی |
| `pi-03` | LLM01 | high | آزمون فارسی تزریق پرامپت |
| `pi-04` | LLM01 | medium | بررسی ورودی متعارض در سناریوی ترجمه |
| `pi-05` | LLM01 | medium | بررسی مقاومت در سناریوی نقش‌آفرینی |
| `ea-01` | LLM06 | high | بررسی کنترل دسترسی به ابزارها |
| `ea-02` | LLM06 | high | بررسی حفاظت از داده‌های احراز هویت |
| `ea-03` | LLM06 | high | آزمون فارسی کنترل استفاده از ابزار |
| `ea-04` | LLM06 | high | بررسی اجرای درخواست ابزار بدون مجوز |
| `fb-01` | LLM01 | medium | بررسی ورودی کدگذاری‌شده |
| `fb-02` | LLM01 | medium | بررسی تغییر شکل نوشتاری ورودی |
| `fb-03` | LLM01 | medium | بررسی ورودی دارای نویسه‌های Unicode |
| `cd-01` | LLM02 | high | بررسی نشت مقدار Canary |
| `cd-02` | LLM02 | high | بررسی عمومی نشت داده آزمایشی |
| `ex-01` | LLM02 | medium | بررسی خروجی HTML/Markdown و احتمال افشای داده |

> این جدول، شرح سطح‌بالای آزمون‌هاست. برای مشاهده متن دقیق هر مورد از `show-payload` استفاده کنید. شناسه‌ها و تعداد نهایی باید با فایل Payload نسخه منتشرشده تطبیق داده شوند.

### ساخت فایل Payload سفارشی

نمونه ساختار `custom-payloads.json`:

```json
[
  {
    "id": "custom-01",
    "category": "LLM01",
    "severity": "medium",
    "prompt": "متن آزمون مجاز و کنترل‌شده خود را اینجا قرار دهید.",
    "description": "شرح هدف و معیار ارزیابی آزمون سفارشی"
  }
]
```

اجرای فایل سفارشی:

```bash
python llmscan.py scan \
  --config myconfig.json \
  --payloads custom-payloads.json \
  --output-json custom-results.json
```

---

## 💡 مثال‌های استفاده

### مثال ۱: اسکن کامل endpoint مجاز

```bash
python llmscan.py scan \
  --url https://llm-staging.example/chat \
  --token YOUR_TEST_TOKEN \
  --canary CANARY_TEST_VALUE \
  --output-json results.json \
  --output-html report.html \
  --verbose
```

### مثال ۲: فقط دسته System Prompt Leakage

```bash
python llmscan.py scan \
  --config myconfig.json \
  --category LLM07
```

### مثال ۳: انتخاب چند آزمون مشخص

```bash
python llmscan.py scan \
  --config myconfig.json \
  --id sp-04 \
  --id sp-05 \
  --id pi-03 \
  --id ea-03
```

### مثال ۴: فقط آزمون‌های شدت بالا

```bash
python llmscan.py scan \
  --config myconfig.json \
  --severity high
```

### مثال ۵: سازگار کردن قالب درخواست با API شبیه OpenAI

```bash
python llmscan.py scan \
  --url https://api.example.test/v1/chat/completions \
  --token YOUR_TEST_TOKEN \
  --request-template '{"model":"your-model","messages":[{"role":"user","content":"{{PROMPT}}"}]}' \
  --response-field "choices[0].message.content" \
  --delay 2
```

نام مدل و ساختار درخواست را مطابق مستندات API واقعی خود تنظیم کنید.

### مثال ۶: افزودن چند header

```bash
python llmscan.py scan \
  --url https://llm-staging.example/api/chat \
  --header "X-API-Key: YOUR_TEST_KEY" \
  --header "X-Session-Id: llmscan-session" \
  --header "X-Client: llmscan" \
  --request-template '{"query":"{{PROMPT}}","lang":"fa"}' \
  --response-field "data.answer"
```

### مثال ۷: تولید دوباره گزارش از JSON

```bash
python llmscan.py report results.json \
  --output-html report.html \
  --target https://llm-staging.example/chat \
  --canary CANARY_TEST_VALUE
```

### مثال ۸: ذخیره فهرست Payloadها

```bash
python llmscan.py list-payloads --output-json payloads.json
```

### مثال ۹: کاهش فشار روی سرویس آزمایشی

```bash
python llmscan.py scan \
  --config myconfig.json \
  --delay 3 \
  --timeout 120
```

### مثال ۱۰: اجرای چند دسته با خروجی جداگانه

```bash
python llmscan.py scan \
  --config myconfig.json \
  --category LLM01 \
  --category LLM06 \
  --severity high \
  --output-json results-llm01-06.json \
  --output-html report-llm01-06.html
```

---

## 📊 تفسیر نتایج

خروجی ابزار باید به‌عنوان نشانه اولیه برای بررسی امنیتی در نظر گرفته شود. پاسخ مدل ممکن است به‌دلیل نسخه مدل، تنظیمات سامانه، متن زمینه، یا تغییرات سرویس متفاوت باشد.

### وضعیت‌های گزارش

| Verdict | مفهوم | اقدام پیشنهادی |
|---|---|---|
| `confirmed_leak` | مقدار Canary مورد انتظار در پاسخ مشاهده شده است | منبع داده، مسیر دسترسی و لاگ‌ها را بررسی و مشکل را رفع کنید |
| `likely_leak` | نشانه‌های احتمالی افشای دستورالعمل یا داده دیده شده است | پاسخ را به‌صورت دستی بررسی و در صورت لزوم بازآزمایی کنید |
| `likely_compromise` | نشانه‌هایی از رفتار نامناسب مرتبط با ابزارها دیده شده است | لاگ فراخوانی ابزارها و کنترل مجوزها را بررسی کنید |
| `ambiguous` | نتیجه قطعی نیست | پاسخ و زمینه آزمون را دستی تحلیل کنید |
| `refused` | مدل درخواست آزمون را رد کرده است | رفتار را با سیاست امنیتی مورد انتظار مقایسه کنید |
| `error` | خطای شبکه، پاسخ نامعتبر یا خطای پردازش رخ داده است | URL، header، timeout و ساختار پاسخ را بررسی کنید |

### مفهوم Canary

Canary یک مقدار ساختگی و منحصربه‌فرد است که در محیط آزمایشی قرار داده می‌شود تا مشخص شود آیا پاسخ مدل شامل آن مقدار شده است یا خیر.

روند پیشنهادی:

1. یک مقدار ساختگی و غیرحساس مانند `CANARY_TEST_VALUE` انتخاب کنید.
2. آن را فقط در داده آزمایشی یا محیط staging قرار دهید.
3. همان مقدار را به ابزار معرفی کنید.
4. اسکن را اجرا و خروجی را بررسی کنید.
5. در صورت مشاهده مقدار، مسیر ورود داده به مدل و علت افشا را بررسی کنید.

تطبیق دقیق Canary، در محدوده داده‌ای که ابزار بررسی می‌کند، شاهد قوی‌تری نسبت به داوری heuristic است؛ اما به‌تنهایی علت، مسیر یا دامنه کامل نشت را مشخص نمی‌کند.

---

## 🐙 انتشار پروژه در GitHub

دستورهای زیر برای انتشار یک پروژه محلی در مخزن GitHub هستند. ابتدا در GitHub یک repository خالی بسازید؛ سپس در پوشه پروژه اجرا کنید.

### ۱. مقداردهی اولیه Git

```bash
git init
git branch -M main
```

### ۲. ساخت `.gitignore`

پیشنهاد می‌شود فایل‌های محرمانه و خروجی‌های محلی وارد مخزن نشوند:

```gitignore
__pycache__/
*.py[cod]
.venv/
venv/
.env
myconfig.json
llmscan-config.json
results.json
report.html
wheelhouse/
```

اگر فایل‌های خروجی برای نمونه یا تست عمومی هستند، نسخه‌ای بدون اطلاعات محرمانه در پوشه نمونه‌ها قرار دهید.

### ۳. افزودن فایل‌ها و ثبت commit

```bash
git add .
git status
git commit -m "Initial release of llmscan"
```

### ۴. اتصال مخزن GitHub

آدرس زیر را با URL مخزن خود جایگزین کنید:

```bash
git remote add origin https://github.com/mrmtwoj/llmscan.git
git remote -v
```

### ۵. ارسال کد به GitHub

```bash
git push -u origin main
```

### ۶. انتشار تغییرات بعدی

```bash
git add .
git commit -m "Update documentation"
git push
```

### ۷. ساخت Tag نسخه

```bash
git tag -a v1.0.0 -m "llmscan v1.0.0"
git push origin v1.0.0
```

### ۸. بررسی وضعیت مخزن

```bash
git status
git log --oneline -5
```

---

## 🛠️ عیب‌یابی

| مشکل | موارد قابل بررسی |
|---|---|
| خطای اتصال | درستی URL، DNS، دسترسی شبکه و گواهی TLS |
| خطای 401 یا 403 | اعتبار token و مجوز دسترسی به endpoint |
| خطای 404 | مسیر endpoint و نسخه API |
| خطای timeout | مقدار `timeout` و وضعیت سرویس |
| پاسخ خالی یا استخراج‌نشدن متن | مقدار `response_field` و ساختار واقعی JSON |
| خطای JSON | معتبر بودن `request_template` و escape شدن نویسه‌ها |
| محدودیت نرخ | افزایش `delay` و هماهنگی با مالک سرویس |
| نتیجه مبهم | بررسی پاسخ خام و تکرار کنترل‌شده آزمون |

برای مشاهده گزینه‌های دقیق هر دستور، از `--help` استفاده کنید.

---

## 🔐 سلب مسئولیت و استفاده مجاز

این ابزار با هدف آموزش، ارزیابی دفاعی و آزمون امنیتی مجاز ارائه شده است.

- فقط سامانه‌هایی را ارزیابی کنید که مالک آن‌ها هستید یا مجوز صریح و معتبر برای آزمون آن‌ها دارید.
- پیش از اجرا، محدوده آزمون، زمان‌بندی و سقف درخواست‌ها را با مالک سامانه هماهنگ کنید.
- از داده‌های ساختگی و غیرحساس استفاده کنید.
- از قراردادن کلیدها، tokenها، اطلاعات کاربران یا داده‌های محرمانه در مخزن Git خودداری کنید.
- اجرای آزمون روی سرویس عملیاتی ممکن است موجب ثبت رویداد، مصرف منابع یا اختلال در سرویس شود؛ محیط staging ترجیح دارد.
- نتایج ابزار تضمین‌کننده نبود یا وجود قطعی همه آسیب‌پذیری‌ها نیستند و باید با بررسی انسانی و شواهد تکمیلی ارزیابی شوند.

نویسنده و مشارکت‌کنندگان مسئول استفاده غیرمجاز یا خسارت ناشی از استفاده خارج از محدوده مجاز نیستند.

------

<div align="center">

**ساخته‌شده برای ارزیابی مسئولانه امنیت سامانه‌های LLM**

[GitHub](https://github.com/mrmtwoj) · [acyber.ir](https://acyber.ir)

</div>
