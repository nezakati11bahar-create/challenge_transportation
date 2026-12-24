# مترو در بحران تهران — نسخه سرویس پیوسته

برای دمو، `index.html` را مستقیم در مرورگر باز کنید یا در ریشه شاخه GitHub Pages قرار دهید. رابط بدون نصب و کلید API کار می‌کند؛ داده‌ها در HTML تعبیه شده‌اند.

در مدل، مترو پس از زمان بازگشایی روشن می‌ماند. افق ۱۲ ساعت فقط محدوده محاسبه و گزارش است. چهار ساعت ذخیره بیمارستان ثابت است. موجودی اولیه مرکز ۴۵ بسته و نرخ تجدید موجودی ۱۵ بسته در ساعت برای هر مرکز فعال، از فرض‌های قابل ویرایش‌اند. مقدار اضافه فقط تا زمان واقعی اعزام قابل مصرف است.

## اجرای Python

دو فایل Python و پوشه `data` را کنار هم بگذارید. پیش‌نیاز: Python 3.10+ و numpy، pandas، scipy>=1.11.

```bash
python metro_motorcycle_fleet.py --data-dir data --out-dir fleet --fleet-seconds 40
python metro_crisis_shortages.py --data-dir data --fleet-plan fleet/motorcycle_fleet.csv --out-dir shortages
```

برای تغییر نرخ تجدید موجودی یا افق گزارش، فایل تنظیمات را با `python metro_crisis_shortages.py --write-config assumptions.json` بسازید. همان فایل را در هر دو اجرا با `--config assumptions.json` بدهید. `horizon_min` باید دست‌کم ۴۸۰ دقیقه و مضربی از `slot_min` باشد. نرخ پایه با `default_source_restock_kits_per_hour` و نرخ یک مرکز با `source_restock_kits_per_hour` قابل تغییر است. اعداد نمایش تعاملی به ران تعبیه‌شده این نسخه مربوط‌اند؛ اجرای مدلی تازه فایل‌های CSV تازه می‌دهد.

برای بررسی تداوم پس از ساعت ۸ در `shortages/scenario_summary.csv` ستون `metro_delivered_after_8h_kits` را بخوانید. ستون `hospital_count_without_modeled_metro_chain` تعداد بیمارستان‌های بدون زنجیره قابل استفاده در مدل را نشان می‌دهد. `fleet/solver_status.json` وضعیت اثبات بهینگی را ثبت می‌کند.

اطلاعات مکانی از داده‌های آماده‌شده تیم و OpenStreetMap آمده است. حرکت سطحی روی نقشه شماتیک است.
