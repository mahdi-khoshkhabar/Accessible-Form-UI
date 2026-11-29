# Accessible Form UI

A clean, accessible form interface built with pure HTML and CSS. The layout includes profile fields, password visibility toggles, a circular progress indicator, and a completion checklist.

**Project reference:** [Accessible Form UI – roadmap.sh](https://roadmap.sh/projects/accessible-form-ui)

## Overview

This project implements a static, accessible form UI focused on proper labeling, focus states, and visual hierarchy. The main section contains a registration-style form with full name, email, password, and confirm-password fields. An adjacent panel shows profile completeness as a circular progress bar and a checklist of milestones. The design is fully responsive and prioritizes keyboard and screen-reader friendliness.

## Technologies Used

- HTML5
- CSS3 (custom properties, Flexbox, conic-gradient, media queries)

## Project Structure

```
.
├── index.html
└── style.css
```

## How to View / Run the Project

1. Clone or download the repository.
2. Open `index.html` in any modern web browser.
3. No build step or local server is required.

## Features

- Properly associated labels for every form control
- Visible focus styles using a custom accent color
- Password fields with overlay eye buttons (static markup)
- Circular progress bar driven by a CSS custom property and `conic-gradient`
- Checklist with completed and pending items
- Responsive layout that stacks vertically on smaller screens
- Consistent spacing and rounded input styling

## Notes

This is a **static UI** only. The form does not submit data, the eye buttons do not toggle password visibility, and the progress bar value is hard-coded. JavaScript can be added later to make the component fully interactive.

---

<div dir="rtl">

# رابط کاربری فرم دسترس‌پذیر

یک رابط فرم تمیز و دسترس‌پذیر که فقط با HTML و CSS ساخته شده است. این طرح شامل فیلدهای پروفایل، دکمه‌های نمایش رمز عبور، نشانگر پیشرفت دایره‌ای و فهرست بررسی تکمیل است.

**مرجع پروژه:** [Accessible Form UI – roadmap.sh](https://roadmap.sh/projects/accessible-form-ui)

## نمای کلی

این پروژه یک رابط فرم ایستا و دسترس‌پذیر را پیاده‌سازی می‌کند که بر روی برچسب‌گذاری صحیح، حالت‌های تمرکز و سلسله‌مراتب بصری تمرکز دارد. بخش اصلی شامل فرمی شبیه ثبت‌نام با فیلدهای نام کامل، ایمیل، رمز عبور و تأیید رمز عبور است. پنل کناری میزان تکمیل پروفایل را به صورت نوار پیشرفت دایره‌ای و فهرست نقاط عطف نمایش می‌دهد. طراحی کاملاً واکنش‌گرا است و اولویت را به کاربران صفحه‌کلید و صفحه‌خوان می‌دهد.

## فناوری‌های استفاده شده

- HTML5
- CSS3 (متغیرهای سفارشی، Flexbox، conic-gradient، media queries)

## ساختار پروژه

```
.
├── index.html
└── style.css
```

## نحوه مشاهده / اجرای پروژه

۱. مخزن را کلون یا دانلود کنید.
۲. فایل `index.html` را در هر مرورگر مدرن باز کنید.
۳. نیازی به مرحله ساخت یا سرور محلی نیست.

## ویژگی‌ها

- برچسب‌های مرتبط صحیح برای هر کنترل فرم
- استایل‌های تمرکز قابل‌مشاهده با رنگ تأکیدی سفارشی
- فیلدهای رمز عبور با دکمه‌های چشم روی‌هم‌قرار (نشانه‌گذاری ایستا)
- نوار پیشرفت دایره‌ای که با متغیر سفارشی CSS و `conic-gradient` کار می‌کند
- فهرست بررسی با موارد تکمیل‌شده و در انتظار
- چیدمان واکنش‌گرا که در صفحه‌های کوچک‌تر به صورت عمودی قرار می‌گیرد
- فاصله‌گذاری یکنواخت و استایل ورودی‌های گرد

## یادداشت‌ها

این فقط یک **رابط کاربری ایستا** است. فرم داده‌ای ارسال نمی‌کند، دکمه‌های چشم قابلیت نمایش رمز عبور را تغییر نمی‌دهند و مقدار نوار پیشرفت به صورت ثابت نوشته شده است. می‌توان در آینده جاوااسکریپت اضافه کرد تا این مؤلفه کاملاً تعاملی شود.

</div>