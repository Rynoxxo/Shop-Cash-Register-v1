# Shop-Cash-Register

## English

**Small Shop Cash Register - v1** is a college project that demonstrates a simple, interactive console cash register. The program lets a cashier add items, review the current item count and subtotal, print an invoice, or exit without printing one.

### Project status

The behavior documented here is based on the Python source provided with the project. The current repository contains only this README; the Python source is not included in the repository yet.

### Requirements

- Python 3.10 or later (the program uses `match`/`case`).
- No third-party packages are required.
- Git to clone the repository.

### Setup and run

Clone the repository:

```bash
git clone https://github.com/Rynoxxo/Shop-Cash-Register.git
cd Shop-Cash-Register
```

Save the provided Python source in this folder, then run it with Python. Replace `your_script.py` with the actual filename you saved; that file is not currently in the repository.

```bash
python your_script.py
```

### Using the register

Use the interactive menu to add an item, print the invoice, or exit without an invoice. When adding an item, enter a non-empty name, a positive-integer unit price in Toman, and a positive-integer quantity. The program validates item names, prices, quantities, and menu choices.

For example, an item entry could be:

```text
Item name: Notebook
Unit price (Toman): 120000
Quantity: 2
```

The register shows the current item count and subtotal. On invoice printing, it applies one discount tier to the subtotal:

- Less than 500,000 Toman: no discount.
- From 500,000 to less than 2,000,000 Toman: 5% discount.
- 2,000,000 Toman or more: 10% discount.

Then it adds 10% tax to the discounted amount, shows the subtotal, discount, tax, and final total, and exits.

Example: a 600,000 Toman subtotal receives a 30,000 Toman discount; 10% tax on the resulting 570,000 Toman is 57,000 Toman, for a 627,000 Toman final total.

### Contributing

When contributing, keep this README in sync with the source's actual behavior. Document any added runtime requirements and setup or usage changes.

---

## فارسی

**Small Shop Cash Register - v1** یک پروژه‌ی دانشگاهی برای نمایش یک صندوق فروشگاهی ساده و تعاملی در محیط کنسول است. کاربر می‌تواند کالا اضافه کند، تعداد فعلی کالاها و جمع جزء را ببیند، فاکتور چاپ کند یا بدون چاپ فاکتور خارج شود.

### وضعیت پروژه

رفتار توضیح‌داده‌شده در این فایل بر اساس کد پایتون ارائه‌شده همراه پروژه است. مخزن فعلی فقط همین README را دارد و فایل کد پایتون هنوز در مخزن قرار نگرفته است.

### پیش‌نیازها

- Python نسخه‌ی ۳٫۱۰ یا جدیدتر (برنامه از `match`/`case` استفاده می‌کند).
- به بسته‌ی شخص ثالث نیازی نیست.
- برای دریافت مخزن به Git نیاز دارید.

### دریافت و اجرا

مخزن را دریافت کنید:

```bash
git clone https://github.com/Rynoxxo/Shop-Cash-Register.git
cd Shop-Cash-Register
```

فایل پایتون ارائه‌شده را در این پوشه ذخیره و با Python اجرا کنید. `your_script.py` را با نام واقعی فایلی که ذخیره کرده‌اید جایگزین کنید؛ این فایل در حال حاضر داخل مخزن نیست.

```bash
python your_script.py
```

### استفاده از صندوق

از منوی تعاملی برای افزودن کالا، چاپ فاکتور یا خروج بدون فاکتور استفاده کنید. هنگام افزودن کالا، نامی غیرخالی، قیمت واحدِ عدد صحیحِ مثبت به تومان و تعدادِ عدد صحیحِ مثبت وارد کنید. برنامه نام کالا، قیمت، تعداد و انتخاب‌های منو را اعتبارسنجی می‌کند.

نمونه‌ی ورود اطلاعات یک کالا:

```text
نام کالا: دفتر
قیمت واحد (تومان): 120000
تعداد: 2
```

صندوق تعداد فعلی کالاها و جمع جزء را نمایش می‌دهد. هنگام چاپ فاکتور، یکی از این تخفیف‌ها روی جمع جزء اعمال می‌شود:

- کمتر از ۵۰۰٬۰۰۰ تومان: بدون تخفیف.
- از ۵۰۰٬۰۰۰ تا کمتر از ۲٬۰۰۰٬۰۰۰ تومان: ۵٪ تخفیف.
- ۲٬۰۰۰٬۰۰۰ تومان یا بیشتر: ۱۰٪ تخفیف.

سپس ۱۰٪ مالیات به مبلغ پس از تخفیف اضافه می‌شود. فاکتور جمع جزء، تخفیف، مالیات و مبلغ نهایی را نشان می‌دهد و برنامه خارج می‌شود.

نمونه: برای جمع جزء ۶۰۰٬۰۰۰ تومان، تخفیف ۳۰٬۰۰۰ تومان است؛ مالیات ۱۰٪ از مبلغ ۵۷۰٬۰۰۰ تومان پس از تخفیف، ۵۷٬۰۰۰ تومان می‌شود و مبلغ نهایی ۶۲۷٬۰۰۰ تومان خواهد بود.

### مشارکت

هنگام مشارکت، این README را با رفتار واقعی کد هماهنگ نگه دارید و هر پیش‌نیاز، تغییر راه‌اندازی یا تغییر در نحوه‌ی استفاده را مستند کنید.



written by **Amirali Kabiri**
