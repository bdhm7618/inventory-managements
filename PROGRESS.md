# 📚 رحلة تعلّم Go — مشروع Inventory Management API

> ملف بيتتبّع تقدّمنا في تعلّم Go عن طريق بناء REST API لإدارة المخزون.
> افتح الملف ده في أي جلسة جديدة عشان تعرف فين وصلنا ونكمّل من نفس النقطة.

---

## 🎯 الهدف والإعدادات

- **الطالب:** عبده — Backend engineer متخصص PHP/Laravel، بيتعلم Go.
- **المشروع:** بناء **REST API لإدارة المخزون** (Inventory Management) — يرجّع JSON زي Laravel API.
- **أسلوب الشرح:** خليط — الطالب يكتب الأجزاء الجديدة المهمة، والمدرّس يكتب المتكرر، مع المقارنة الدائمة مع Laravel، وباللغة العربية البسيطة.
- **البيئة:** Go نسخة 1.25.5 — ويندوز — بورت السيرفر 8080.
- **اسم الـ module:** `inventory`

---

## 🔑 أهم فكرة فلسفية

> **Go = "الصراحة أحسن من السحر" (Explicit over Magic).**
> عكس Laravel اللي بيعمل كل حاجة تلقائياً، في Go بتشوف كل سطر بيحصل قدامك.

---

## 🗺️ خطة المشروع الكاملة

| # | المرحلة | المفهوم الجديد في Go | الحالة |
|---|---------|---------------------|--------|
| 1 | الإعداد وأول سيرفر | Modules & `net/http` | ✅ **خلصت** |
| 2 | أول Endpoint يرجّع JSON | Handlers & encoding/json | ⬜ التالي |
| 3 | هيكلة المشروع | Packages (زي الـ namespaces) | ⬜ |
| 4 | الموديلات (Product, Category) | Structs & نمذجة البيانات | ⬜ |
| 5 | قاعدة البيانات (SQLite/Postgres) | `database/sql` (زي Eloquent بس يدوي) | ⬜ |
| 6 | الـ CRUD الكامل | Router + REST | ⬜ |
| 7 | التحقق والأخطاء | Error handling — الفلسفة مختلفة! | ⬜ |
| 8 | Middleware | Logging, Auth | ⬜ |

---

## ✅ اللي عملناه فعلاً (المرحلة 1 — خلصت والسيرفر اشتغل فعلاً في المتصفح)

1. **`go mod init inventory`** → أنشأنا ملف `go.mod` (المقابل لـ `composer.json`).
2. **كتبنا `main.go`** → أول سيرفر HTTP بيشتغل على بورت 8080، واتأكدنا إنه شغّال فعلاً في المتصفح.

### الكود الحالي (`main.go`)
```go
package main

import (
	"fmt"
	"net/http"
)

func main() {
	http.HandleFunc("/", func(w http.ResponseWriter, r *http.Request) {
		fmt.Fprintln(w, "Inventory API is running! 🚀")
	})

	fmt.Println("Server starting on http://localhost:8080")

	err := http.ListenAndServe(":8080", nil)
	if err != nil {
		fmt.Println("❌ Server failed:", err)
	}
}
```

### أوامر مهمة
```bash
go run ./cmd/api      # تشغيل السيرفر (اتغيّر بعد نقل main.go لفولدر cmd/api)
# المتصفح: http://localhost:8080
# Ctrl+C لإيقاف السيرفر
```

### الهيكل الحالي للمشروع
```
inventory/
├── go.mod              ← دايماً في الجذر (يعرّف حدود الـ module)
├── PROGRESS.md
└── cmd/
    └── api/
        └── main.go     ← نقطة الدخول
```

**مبدأ الهيكلة اللي بنمشي عليه:** "الهيكل يتبع الحاجة" — نعمل الفولدر لما نحتاجه فعلاً، مش قبل كده. (الفولدرات الفاضية anti-pattern في Go.)
- `cmd/` → البرامج القابلة للتشغيل. لو فيه أكتر من برنامج، كل واحد ياخد فولدر (cmd/api, cmd/migrate).
- **مهم:** بنشغّل package (فولدر) مش ملف → `go run ./cmd/api` مش `.../main.go`. الفولدر الواحد = package واحد.

---

## 🧠 المفاهيم اللي فهمناها بعمق

### 1. `net/http`
- مكتبة **قياسية** جاية مع اللغة (مش محتاجة تثبيت)، فيها سيرفر HTTP كامل + router.
- مكوّناتها: `ServeMux` (الـ router) و `Handler` (أي حاجة بتتعامل مع request).

### 2. شرح دوال الـ handler
- `w http.ResponseWriter` → اللي بتكتب فيه **الرد** (زي `response()` في Laravel).
- `r *http.Request` → فيه بيانات **الطلب** الجاي (زي `$request` في Laravel).
- `http.HandleFunc("/", ...)` → بيربط مسار بدالة (زي `Route::get()`).

### 3. ليه بدأنا بـ `net/http` مش Gin؟
- عشان نفهم الأساس → فنفهم أي فريمورك بعدها بسهولة (زي تعلّم SQL الخام قبل Eloquent).
- Go 1.22+ بقى الـ `net/http` قوي لوحده (يدعم `GET /products/{id}` والـ path values).

### 4. ليه PHP محتاج Nginx/PHP-FPM وGo لأ؟ (فرق جوهري)
- **PHP = "يعيش ويموت" مع كل request** → مش سيرفر بذاته → محتاج طبقة برّانية (Nginx/Apache + PHP-FPM) تستنى الطلبات وتمرّرها له.
- **Go = "عايش على طول" (long-running process)** → **هو بنفسه السيرفر** عن طريق `http.ListenAndServe`.
- في production ممكن نحط Nginx قدام Go بس للتحسين (SSL, load balancing) — **مش إجباري** زي PHP.

### 5. الفريمورك (Gin/Echo/Fiber) مش سحر
- كلها طبقات رفيعة **فوق `net/http`** — مش بديلة ليه.
- بتضيف: (1) Router أذكى، (2) **Context** يجمع `w` و `r` في object واحد بدوال جاهزة، (3) Middleware chain مرتّب.
- الخطة: نكمّل بـ `net/http` طول المشروع، وفي الآخر نحوّل نفس المشروع لـ Gin عشان نشوف الفرق.

### 6. مسك الأخطاء (Error Handling) — النمط `if err != nil`
- `http.ListenAndServe` **بترجّع error**. الجزء `http.ListenAndServe(":8080", nil)` هو الضروري (السيرفر نفسه)، و `err :=` قدامه **اختياري** بس مُفضّل عشان نمسك الخطأ.
- في Laravel الفريمورك بيمسك الأخطاء تلقائياً. في Go **إنت** المسؤول — لو تجاهلت الخطأ يختفي بصمت.
- النمط `if err != nil { ... }` هو قلب Go — هنكتبه آلاف المرات.
- ملاحظة: `http.HandleFunc` **مبترجّعش** قيمة، فمينفعش نكتب `err :=` قدامها. نكتب `err :=` بس قدام الدوال اللي بترجّع قيمة.

### 7. الدوال اللي بتوقّف البرنامج (Blocking)
- `http.ListenAndServe` دالة **blocking** — البرنامج بيقف عندها ويستنى الطلبات للأبد.
- أي كود **بعدها** مش هيتنفّذ إلا لو السيرفر وقع (الدالة رجعت error).
- عشان كده رسالة `Server starting` لازم تتكتب **قبل** `ListenAndServe`.

---

## ➡️ الخطوة التالية

**المرحلة 2:** نرجّع **JSON حقيقي** (قايمة منتجات) بدل النص العادي.
- أول احتكاك مع **Structs** (زي الموديلات في Laravel).
- تحويل البيانات لـ JSON باستخدام `encoding/json`.
