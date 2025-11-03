# visalgae-yolov12

این مخزن شامل کد و نتایج پروژه‌ی YOLOv12 برای شناسایی/تحلیل جلبک‌هاست. ساختار پوشه‌ها مطابق پروژه‌ی شما (طبق اسکرین‌شات‌ها) در نظر گرفته شده:

```
.
├─ configs/            # کانفیگ‌های آموزش/ارزیابی (yaml)
├─ data/               # فایل‌های تنظیمات دیتاست (خودِ داده‌ها روی گیت نیست)
├─ examples/           # نمونه‌ها/تصاویر دمو
├─ Kaggle API/         # ❌ در گیت ایگنور می‌شود
├─ notebooks/          # نوت‌بوک‌ها
├─ runs/               # خروجی آموزش/ارزیابی (plots، گزارش‌ها)
│   └─ .../weights/    # وزن‌ها و آرتیفکت‌های حجیم (با Git LFS/ignore مدیریت می‌شود)
├─ scripts/            # اسکریپت‌های اجرا (train/val/infer/...)
├─ src/                # کد منبع (training, inference, utils, ...)
├─ .gitignore
├─ .gitattributes
└─ README.md
```

## نصب سریع
```bash
python -m venv .venv && source .venv/bin/activate   # یا .venv\Scripts\activate در ویندوز
pip install -r requirements.txt
```

## اجرا (نمونه)
```bash
# آموزش
python scripts/train.py --cfg configs/yolov12.yaml --data data/dataset.yaml --epochs 100 --img 640 --project runs/train --name exp

# ارزیابی
python scripts/val.py --weights runs/train/exp/weights/best.pt --data data/dataset.yaml

# استنتاج
python scripts/infer.py --weights runs/train/exp/weights/best.pt --source examples/images/
```

## نتایج
خروجی‌ها در `runs/` تولید می‌شوند؛ نمودارهای اصلی (مثل `results.png`, `PR_curve.png`, `F1_curve.png`, `P_curve.png`, `R_curve.png`, `confusion_matrix.png`) در گیت نگه داشته می‌شوند؛ وزن‌ها و فایل‌های حجیم با Git LFS/ignore مدیریت می‌شوند.

## نکات
- پوشه‌ی **Kaggle API/** و کلیدها/اعتبارنامه‌ها به مخزن اضافه نمی‌شوند.
- در صورت مشتق از پروژه‌ی اوپن‌سورس، مجوز (License) مناسب اضافه کنید.
