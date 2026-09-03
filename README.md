# Tourism API 🏛️

## نظرة عامة | Overview

**Tourism API** هو تطبيق ويب شامل مبني على **.NET 9** يوفر منصة متكاملة لإدارة وتسويق الوجهات السياحية والرحلات والمرشدين السياحيين. يهدف المشروع لتسهيل تجربة المسافرين والسياح في اكتشاف الوجهات السياحية وحجز الرحلات والتواصل مع المرشدين السياحيين المحترفين.

A comprehensive tourism management web application built on **.NET 9** that provides an integrated platform for managing and marketing tourism destinations, trips, and tour guides. The project aims to facilitate travelers' experience in discovering tourist destinations, booking trips, and communicating with professional tour guides.

---

## ✨ المميزات الرئيسية | Key Features

### 🔐 **المصادقة والأمان | Authentication & Security**
- نظام مصادقة **JWT Token** متقدم وآمن
- تسجيل دخول عبر **Google OAuth** (المصادقة الثالثة)
- نظام إدارة الهويات **ASP.NET Identity** مع دعم الأدوار المختلفة
- معالجة آمنة للكلمات المرورية مع متطلبات قوية
- حماية من هجمات CORS مع سياسات محددة
- تحديد معدل الطلبات **Rate Limiting** لحماية الخادم

### 📍 **إدارة الوجهات السياحية | Destinations Management**
- قاعدة بيانات شاملة للوجهات السياحية والأماكن
- ربط الأماكن بالمحافظات المصرية
- تسجيل تقييمات وتصنيفات للأماكن
- دعم الصور والوصف المفصل لكل وجهة
- ساعات الزيارة والمواقع الجغرافية
- تقييمات **Google** المرتبطة بكل مكان

### 🗺️ **برامج وحزم السياحة | Tourism Programs**
- إنشاء وإدارة برامج سياحية متنوعة
- ربط البرامج بالأماكن والوجهات المختلفة
- إضافة صور ومعلومات مفصلة لكل برنامج
- نظام الحجز وإدارة حدود الحجوزات

### 👨‍💼 **إدارة المرشدين السياحيين | Tour Guides Management**
- تسجيل وإدارة ملفات المرشدين السياحيين
- نظام التقييمات للمرشدين
- ربط المرشدين بالأماكن والوجهات التي يتخصصون بها
- إدارة اللغات المختلفة التي يتحدثونها
- حد أقصى للسياح لكل مرشد
- نظام الحالة الفعالة (Active/Inactive)

### 🎫 **نظام الحجوزات والرحلات | Bookings & Trips System**
- إنشاء وإدارة الرحلات
- نظام انتهاء الحجوزات تلقائياً **Booking Expiration Service**
- استخدام **Hangfire** للمعالجة غير المتزامنة والمهام المجدولة
- مراقبة انتهاء صلاحية الحجوزات كل ساعة
- تتبع السياح والمشاركين

### 💬 **نظام التعليقات والمراجعات | Comments & Reviews**
- تعليقات المستخدمين على الأماكن والوجهات
- ردود على التعليقات (Comment Replies)
- نظام الإعجاب بالتعليقات (Likes)
- تقييمات المستخدمين للأماكن والمرشدين

### ⭐ **المفضلات | Favorites**
- إضافة وحذف الأماكس المفضلة
- حفظ الرحلات المفضلة
- تتبع المفضلات لكل مستخدم

### 📊 **نظام الاستبيانات | Surveys**
- إنشاء واستقبال الاستبيانات من المستخدمين
- جمع آراء السياح والمستخدمين

### 📧 **الاتصال والبريد الإلكتروني | Contact & Email**
- نموذج اتصل بنا
- خدمة إرسال البريد الإلكتروني **MailKit**
- إدارة تنبيهات البريد الإلكتروني

### 📄 **إدارة الملفات | File Management**
- تحميل الصور والملفات
- دعم صيغ متعددة
- إدارة السيرة الذاتية (CV) للمرشدين

### 📱 **إدارة المستخدمين المتقدمة | Advanced User Management**
- أنواع مستخدمين متعددة (سائح، مرشد سياحي، مسؤول)
- بيانات شاملة للمستخدمين (الدول، اللغات، البيانات الشخصية)
- نظام تفعيل/تعطيل الحسابات
- إدارة رموز التحقق

### 🏛️ **إدارة الأدوار والصلاحيات | Role & Permission Management**
- نظام إدارة متقدم للأدوار
- صلاحيات مختلفة حسب نوع المستخدم
- دوحة Admin للتحكم الكامل

### 📖 **التوثيق والـ API Documentation**
- توثيق شامل باستخدام **Swagger/OpenAPI**
- واجهة مستخدم تفاعلية لاختبار الـ APIs
- تجميع ملفات XML للتوثيق

### 📊 **المراقبة والتسجيل | Logging & Monitoring**
- نظام تسجيل متقدم **Serilog** مع ملفات يومية
- تسجيل جميع طلبات HTTP
- معلومات تفصيلية عن الأخطاء والاستثناءات
- معلومات الآلة ورقم الـ Thread

### 🎯 **المسح والتحقق من البيانات | Validation**
- تحقق شامل من صحة البيانات **FluentValidation**
- قواعد تحقق مخصصة لكل كيان
- رسائل خطأ واضحة ومفيدة

### 🗂️ **Mapping الكائنات | Object Mapping**
- استخدام **Mapster** لتحويل البيانات بين DTOs والنماذج
- تحسين الأداء والكفاءة

### ⚡ **التخزين المؤقت | Hybrid Caching**
- استخدام **Microsoft Hybrid Cache** لتحسين الأداء
- تخزين مؤقت ذكي للبيانات المتكررة

### 🔄 **التكامل مع خدمات خارجية | External Services Integration**
- تكامل مع منصة السياحة المصرية الخارجية
- معالجة المصادقة مع الخدمات الخارجية
- **HttpClient** مخصص مع معالجات مخصصة

### 📈 **نظام الدرجات والنقاط | Scoring System**
- تتبع درجات المستخدمين
- نقاط قائمة على الأنشطة والحجوزات

### 🌐 **دعم اللغات | Multi-Language Support**
- دعم لغات متعددة
- تخزين تفضيلات اللغة للمستخدم

---

## 🛠️ المتطلبات التقنية | Technical Requirements

### البيئة المطلوبة | Required Environment
- **.NET 9.0** SDK أو أحدث
- **SQL Server** (يدعم Local أو Cloud)
- **Visual Studio** 2022 أو Visual Studio Code

### المكتبات والحزم المستخدمة | Dependencies

```csharp
// التوثيق والـ API
- Swashbuckle.AspNetCore (v7.3.1)

// قاعدة البيانات
- Microsoft.EntityFrameworkCore (v9.0.2)
- Microsoft.EntityFrameworkCore.SqlServer (v9.0.2)
- Microsoft.EntityFrameworkCore.Tools (v9.0.2)
- Microsoft.EntityFrameworkCore.Design (v9.0.2)

// المصادقة والأمان
- Microsoft.AspNetCore.Authentication.JwtBearer (v9.0.2)
- Microsoft.AspNetCore.Authentication.Google (v9.0.0)
- Microsoft.AspNetCore.Identity.EntityFrameworkCore (v9.0.2)
- Microsoft.IdentityModel.Tokens

// المعالجة غير المتزامنة والمهام المجدولة
- Hangfire.AspNetCore (v1.8.20)
- Hangfire.Core (v1.8.20)
- Hangfire.SqlServer (v1.8.20)

// التحقق من البيانات
- FluentValidation (v11.11.0)
- FluentValidation.AspNetCore (v11.3.0)

// التحويل والـ Mapping
- Mapster (v7.4.2-pre02)
- Mapster.DependencyInjection (v1.0.1)

// البريد الإلكتروني
- MailKit (v4.12.0)

// معالجة الملفات
- EPPlus (v6.2.19)

// المراقبة والتسجيل
- Serilog.AspNetCore (v9.0.0)

// التخزين المؤقت
- Microsoft.Extensions.Caching.Hybrid (v9.0.0-preview.7.24406.2)

// المصادقة Google
- Google.Apis.Auth (v1.74.0)

// أخرى
- Microsoft.Extensions.Hosting (v9.0.5)
- Paket.Core (v9.0.2)
```

---

## 📂 هيكل المشروع | Project Structure

```
Tourism-API/
│
├── Controllers/              # وحدات التحكم (APIs)
│   ├── AdminController.cs
│   ├── AuthController.cs
│   ├── UserController.cs
│   ├── PlaceController.cs
│   ├── ProgramesController.cs
│   ├── TourguidController.cs
│   ├── GovernerateController.cs
│   ├── TypeOfTourismController.cs
│   ├── SurveyController.cs
│   └── ...
│
├── Services/                 # خدمات المنطق التجاري
│   ├── IServices/            # واجهات الخدمات
│   ├── AuthenticatServices.cs
│   ├── UserServices.cs
│   ├── AdminServices.cs
│   ├── PlaceService.cs
│   ├── ProgramesServices.cs
│   ├── TourguidService.cs
│   ├── GovernorateService.cs
│   ├── TypeOfTourismService.cs
│   ├── SurveyService.cs
│   ├── BookingExpirationService.cs  # خدمة انتهاء الحجوزات
│   ├── EmailService.cs
│   └── ExternalApiService.cs
│
├── model/                    # نماذج قاعدة البيانات (Entities)
│   ├── Context/              # DbContext
│   ├── User.cs               # نموذج المستخدم
│   ├── Place.cs              # نموذج الأماكن
│   ├── Program.cs            # نموذج البرامج
│   ├── Trips.cs              # نموذج الرحلات
│   ├── Governorate.cs        # نموذج المحافظات
│   ├── TypeOfTourism.cs      # نموذج أنواع السياحة
│   ├── Comment.cs            # نموذج التعليقات
│   ├── PlaceRate.cs          # نموذج تقييمات الأماكن
│   ├── Tourguid_Rate.cs      # نموذج تقييمات المرشدين
│   ├── FavoritePlace.cs      # نموذج الأماكن المفضلة
│   ├── Survey.cs             # نموذج الاستبيانات
│   ├── RefreshToken.cs       # نموذج رموز التحديث
│   ├── ContactUs.cs          # نموذج نماذج الاتصال
│   ├── User.cs               # الأدوار والصلاحيات
│   └── ...
│
├── DTO/                      # Data Transfer Objects
│   └── (نماذج نقل البيانات بين الطبقات)
│
├── Migrations/               # ترحيلات قاعدة البيانات
│   └── (ملفات تطور قاعدة البيانات)
│
├── Abstractions/             # الواجهات المشتركة
│   └── (العقود والواجهات الأساسية)
│
├── Errors/                   # معالجة الأخطاء
│   ├── GlobalExceptionHandler.cs
│   └── (معالجات الأخطاء المخصصة)
│
├── Outherize/                # المصادقة والتفويض
│   ├── HangfireAuthorizationFilter.cs
│   └── (معالجات المصادقة)
│
├── Settings/                 # إعدادات التطبيق
│   ├── JwtOptions.cs         # إعدادات JWT
│   └── RateLimiters.cs       # إعدادات تحديد المعدل
│
├── Pagnations/               # نماذج التصفيح
│   └── (نماذج التصفيح)
│
├── Views/                    # عرض البيانات (إن وجدت)
│
├── Properties/               # معلومات المشروع
│   └── launchSettings.json
│
├── wwwroot/                  # الملفات الثابتة
│   ├── images/               # الصور
│   └── files/                # الملفات
│
├── Program.cs                # نقطة البداية الرئيسية
├── Depandence.cs             # تسجيل التبعيات (Dependency Injection)
├── GlobalUsings.cs           # الـ Usings العامة
├── Tourism_Api.csproj        # ملف المشروع
├── appsettings.json          # إعدادات التطبيق الأساسية
├── appsettings.Development.json  # إعدادات التطوير
└── README.md                 # هذا الملف
```

---

## ⚙️ الإعدادات والتكوين | Configuration

### 🗄️ اتصال قاعدة البيانات | Database Connection
قم بتحديث `appsettings.json` مع بيانات قاعدة البيانات الخاصة بك:

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server = YOUR_SERVER ; Database = YOUR_DATABASE ; Integrated Security = SSPI ; TrustServerCertificate = True"
  }
}
```

### 🔐 JWT Settings
تكوين رمز JWT في `appsettings.json`:

```json
{
  "JwtOptions": {
    "Key": "J7MfAb4WcAIMkkigVtIepIILOVJEjacB",
    "Issuer": "tourism_api",
    "Audience": "tourism_api_users",
    "ExpirationMinutes": 60
  }
}
```

### 🔑 Google OAuth
أضف بيانات Google OAuth:

```json
{
  "Google": {
    "ClientId": "YOUR_GOOGLE_CLIENT_ID",
    "ClientSecret": "YOUR_GOOGLE_CLIENT_SECRET"
  }
}
```

### 📊 Serilog Logging
تكوين التسجيل:

```json
{
  "Serilog": {
    "MinimumLevel": {
      "Default": "Information"
    },
    "WriteTo": [
      { "Name": "Console" },
      {
        "Name": "File",
        "Args": {
          "path": "D:\\Logs\\log-.txt",
          "rollingInterval": "Day"
        }
      }
    ]
  }
}
```

---

## 🚀 البدء السريع | Quick Start

### 1. استنساخ المستودع
```bash
git clone https://github.com/Ahmed-Shendy/Tourism-API.git
cd Tourism-API
```

### 2. استعادة الحزم
```bash
dotnet restore
```

### 3. إنشاء قاعدة البيانات
```bash
# إذا كان Database First
Scaffold-DbContext 'Server = DESKTOP-GNTBPMJ ; Database = Tourism ; Integrated Security = SSPI ; TrustServerCertificate = True' Microsoft.EntityFrameworkCore.SqlServer

# أو تطبيق الترحيلات
dotnet ef database update
```

### 4. تشغيل التطبيق
```bash
dotnet run
```

### 5. الوصول للواجهات
- **Swagger API Documentation**: https://localhost:7214/swagger
- **Hangfire Dashboard**: https://localhost:7214/hangfire

---

## 📡 نقاط النهاية الرئيسية | Main API Endpoints

### 🔐 المصادقة | Authentication
- `POST /api/Auth/register` - تسجيل مستخدم جديد
- `POST /api/Auth/login` - تسجيل الدخول
- `POST /api/Auth/refresh-token` - تحديث الرمز
- `POST /api/Auth/signin-google` - تسجيل الدخول عبر Google

### 👤 المستخدمون | Users
- `GET /api/User` - الحصول على قائمة المستخدمين
- `GET /api/User/{id}` - الحصول على بيانات المستخدم
- `PUT /api/User/{id}` - تحديث بيانات المستخدم
- `DELETE /api/User/{id}` - حذف مستخدم

### 📍 الأماكن | Places
- `GET /api/Place` - الحصول على قائمة الأماكس
- `GET /api/Place/{id}` - الحصول على بيانات مكان
- `POST /api/Place` - إضافة مكان جديد
- `PUT /api/Place/{id}` - تحديث مكان
- `DELETE /api/Place/{id}` - حذف مكان

### 🗺️ البرامج | Programs
- `GET /api/Programes` - الحصول على البرامج
- `GET /api/Programes/{id}` - الحصول على برنامج
- `POST /api/Programes` - إضافة برنامج
- `PUT /api/Programes/{id}` - تحديث برنامج
- `DELETE /api/Programes/{id}` - حذف برنامج

### 👨‍💼 المرشدون السياحيون | Tour Guides
- `GET /api/Tourguid` - الحصول على المرشدين
- `GET /api/Tourguid/{id}` - الحصول على بيانات المرشد
- `POST /api/Tourguid` - إضافة مرشد جديد
- `PUT /api/Tourguid/{id}` - تحديث بيانات المرشد
- `DELETE /api/Tourguid/{id}` - حذف مرشد

### 📊 المحافظات | Governorates
- `GET /api/Governorate` - قائمة المحافظات
- `GET /api/Governorate/{id}` - بيانات المحافظة

### 💬 التعليقات | Comments
- `POST /api/Comment` - إضافة تعليق
- `GET /api/Comment/{placeId}` - الحصول على تعليقات المكان
- `DELETE /api/Comment/{id}` - حذف تعليق

### ⭐ المفضلات | Favorites
- `POST /api/Favorite` - إضافة للمفضلات
- `GET /api/Favorite` - الحصول على المفضلات
- `DELETE /api/Favorite/{id}` - حذف من المفضلات

### 📊 الاستبيانات | Surveys
- `POST /api/Survey` - إنشاء استبيان
- `GET /api/Survey` - الحصول على الاستبيانات

### 📧 الاتصال | Contact
- `POST /api/Contact` - إرسال نموذج اتصال

---

## 🗄️ نموذج البيانات | Database Schema

### العلاقات الرئيسية | Main Relationships

```
User (المستخدم)
├── RefreshToken (رموز التحديث)
├── Comment (التعليقات)
├── PlaceRate (تقييمات الأماكس)
├── Tourguid_Rate (تقييمات المرشدين)
├── FavoritePlace (الأماكس المفضلة)
├── TourguidAndPlaces (ربط المرشدين بالأماكس)
└── ContactUs (نماذج الاتصال)

Place (الأماكس)
├── Comment (التعليقات)
├── TripsPlaces (الأماكس في الرحلات)
├── TourguidAndPlaces (المرشدين في المكان)
├── Type_of_Tourism_Places (أنواع السياحة)
└── PlaceRate (التقييمات)

Program (البرامج)
├── ProgramsPhoto (صور البرنامج)
├── Trips (الرحلات)
└── User (المستخدمين المشاركين)

Trips (الرحلات)
├── TripsPlaces (الأماكس)
└── User (المستخدمين/الحاجزين)

Governorate (المحافظات)
└── Place (الأماكس)

TypeOfTourism (أنواع السياحة)
└── Type_of_Tourism_Places (ربط بالأماكس)
```

---

## 🔧 ميزات التطوير | Development Features

### 📱 Postman Collection
يمكنك استخدام مجموعة Postman الجاهزة:
https://www.postman.com/navigation-operator-81563993/workspace/egyption-guid/collection/39744177-a9127de0-eba9-4104-bf37-36377f3f3ef4

### 📖 Swagger Documentation
الوثائق التفاعلية متاحة على:
https://localhost:7214/swagger

### 🎛️ Hangfire Dashboard
لوحة معالجة المهام المجدولة:
https://localhost:7214/hangfire

### 🌐 الموقع الأمامي | Frontend
الموقع الأمامي مستضاف على:
https://egypt-guide-graduation-project.netlify.app/

---

## 🧪 الاختبار | Testing

### اختبار الـ APIs باستخدام cURL
```bash
# تسجيل مستخدم جديد
curl -X POST https://localhost:7214/api/Auth/register \
  -H "Content-Type: application/json" \
  -d '{"email":"test@example.com","password":"Test@123","name":"Test User"}'

# تسجيل الدخول
curl -X POST https://localhost:7214/api/Auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"test@example.com","password":"Test@123"}'
```

---

## 📊 الأداء والتحسينات | Performance & Optimizations

- ✅ **Hybrid Caching** للبيانات الثابتة
- ✅ **Rate Limiting** لحماية الخادم
- ✅ **Async/Await** لجميع العمليات
- ✅ **Hangfire** للمهام المجدولة بكفاءة
- ✅ **Entity Framework Core** للأداء العالية
- ✅ **Serilog** للتسجيل الفعال
- ✅ **Mapster** للتحويل السريع

---

## 🐛 معالجة الأخطاء | Error Handling

يستخدم التطبيق نظام معالجة أخطاء عام يوفر:
- رسائل خطأ واضحة ومفيدة
- أكواد حالة HTTP صحيحة
- تسجيل كامل للأخطاء
- معلومات تتبع الأخطاء

---

## 🔄 التحديثات والصيانة | Updates & Maintenance

- تحديثات منتظمة للمكتبات
- إصلاح الأخطاء والمشاكل
- تحسين الأداء المستمر
- إضافة ميزات جديدة

---

## 👥 المساهمة | Contributing

يرجى اتباع معايير الترميز والممارسات الفضلى:
1. اقسم branch جديد من `master`
2. قم بإجراء التغييرات
3. أرسل Pull Request مع شرح واضح

---

## 📄 الترخيص | License

هذا المشروع مفتوح المصدر ومتاح للاستخدام الحر.

---

## 📞 التواصل | Contact

- **المطور**: Ahmed Shendy
- **البريد الإلكتروني**: contact through GitHub
- **GitHub**: https://github.com/Ahmed-Shendy

---

## 🙏 شكر وتقدير | Acknowledgments

شكر خاص لجميع المساهمين والداعمين للمشروع.

---

## 📝 ملاحظات مهمة | Important Notes

- تأكد من تحديث `appsettings.json` ببيانات الاتصال الصحيحة
- استخدم HTTPS في الإنتاج
- قم بتأمين JWT Secret Key
- راجع الأمان قبل النشر في الإنتاج
- قم بحفظ نسخ احتياطية من قاعدة البيانات بانتظام

---

**آخر تحديث**: 30 مايو 2026 | Last Updated: May 30, 2026

**الإصدار**: v1.0 | Version: v1.0
