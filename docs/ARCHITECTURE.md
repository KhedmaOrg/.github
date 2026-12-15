# معمارية الباك اند

مذكرة لمن يبدأ العمل على `KhedmaOrg/backend` اليوم. كل جملة هنا مسنودة إلى ملف في الريبو، وما لم أستطع تأكيده من الكود مكتوب صريحًا في آخر الصفحة.

## في دقيقة

خدمة واحدة (.NET) على قاعدة PostgreSQL واحدة. الخدمة مقسّمة داخليًا إلى خمس وحدات، كل وحدة تملك مجالها وقاعدتها ومنطقها، والمضيف لا يعرف عنها إلا واجهة واحدة اسمها `IModule`. الشكل الآن: تسجيل دخول بالجوال، وإدارة أدمن بصلاحيات، وكتالوج ومحطات تعبئة وتسعير وطلبات — لكن الطلبات هيكل داخلي بلا واجهة عامة.

## ١. البنية: مضيف ووحدات

- المضيف: `src/Saedak.Api/Program.cs`. يسجّل الوحدات الخمس ثم يبني التطبيق: `IModule[] modules = [IdentityModule, DriversModule, OrdersModule, CatalogModule, PricingModule]`.
- العقد المشترك: `src/Saedak.SharedKernel/Modularity/IModule.cs` — ثلاث دوال فقط: `RegisterServices` و`MapEndpoints` و`InitializeAsync` (اختيارية، للهجرات والتشغيل الأولى). تعليق الملف نفسه يقول إن الغرض هو إمكانية فصل الوحدة إلى خدمة مستقلة لاحقًا دون لمس المضيف.
- الوحدات: `src/Saedak.Modules.Identity`، `...Drivers`، `...Orders`، `...Catalog`، `...Pricing`. كل وحدة تسجّل خدماتها ومساراتها بنفسها (`IdentityModule.cs`، `DriversModule.cs`، `CatalogModule.cs`، `PricingModule.cs`، `OrdersModule.cs`).
- الاتصال بين الوحدات يمر عبر عقود صغيرة في `SharedKernel`، لا عبر أنواع داخلية: `ICustomerOrderActivity` هو المثال (`src/Saedak.SharedKernel/Modularity/ICustomerOrderActivity.cs`)، وتنفّذه وحدة الطلبات لغيرها.
- الوقت: `IClock` في `SharedKernel/Time/IClock.cs`، والمضيف يسجّل `SystemClock` (`IdentityModule.cs`).

## ٢. كيف يمر الطلب

الترتيب في `src/Saedak.Api/Program.cs` هو العقد، ومن يقرأ الملف يرى المسار كاملًا:

1. `UseForwardedHeaders` — لا يثق برؤوس البروكسي إلا إذا كان `Security:TrustForwardedHeaders` مفعّلًا، حتى لا يزوّر أحد عنوان IP ويتخطى حد المعدل.
2. `UseExceptionHandler` ثم HSTS وتحويل HTTPS خارج بيئة التطوير.
3. `UseSaedakSecurityHeaders` (`src/Saedak.Api/Infrastructure/SecurityHeaders.cs`): `nosniff`، `X-Frame-Options: DENY`، `no-referrer`، وحذف `Server`.
4. `UseRateLimiter` — سياستان مسجلتان في `IdentityModule.cs`: `admin-auth-ip` (٢٠ محاولة لكل ٥ دقائق لكل IP) وحد OTP لكل IP (`Otp:MaxRequestsPerIpPerHour`، افتراضيًا ٢٠ في الساعة).
5. `UseAuthentication` ثم `UseAuthorization` — مساران مصادقة يعملان معًا: JWT للعميل، وجلسة أدمن بكوكي (التفصيل في ٤).
6. بعد ذلك فقط تُسجَّل المسارات: `app.MapHealthChecks("/health")` ثم `module.MapEndpoints(app)` لكل وحدة.

داخل المسار: نقطة النهاية تستدعي خدمة (مثل `CatalogAdmin` أو `TankersAdmin`)، والخدمة تعمل على `DbContext` الخاص بوحدتها. لا توجد طبقة Repository منفصلة.

**حماية مسارات الأدمن** ليست في نقطة النهاية بل في فلتر على المجموعة: كل مجموعة أدمن تضيف فلترًا يرفض الطلب بـ503 إذا لم يكن `Admin:AllowedOrigin` مضبوطًا، ويرفض أي طلب غير GET بـ403 إذا لم يطابق رأس `Origin` القيمة المضبوطة أو لم يحمل `X-Admin-CSRF: 1` (انظر `src/Saedak.Modules.Identity/Admin/AdminEndpoints.cs` و`CatalogModule.cs` و`DriversModule.cs` و`PricingModule.cs`).

## ٣. أين تعيش البيانات

قاعدة PostgreSQL واحدة، لكن كل وحدة لها مخططها وجدول تاريخ هجراتها الخاص:

| الوحدة | المخطط | DbContext | الجداول (DbSets) |
| --- | --- | --- | --- |
| Identity | `identity` | `src/Saedak.Modules.Identity/Persistence/IdentityDbContext.cs` | Users، Roles، Permissions، UserRoles، RolePermissions، OtpChallenges، RefreshSessions، AuditEvents، AdminAccounts، AdminSessions، AdminRoles، AdminRolePermissions، AdminPermissionGrants، AdminReauthTokens، AdminAuthEvents، CustomerAdminEvents |
| Orders | `orders` | `src/Saedak.Modules.Orders/Persistence/OrdersDbContext.cs` | Orders، DeliveryCodes، Events |
| Catalog | `catalog` | `src/Saedak.Modules.Catalog/Persistence/CatalogDbContext.cs` | WaterTypes، Sizes، Prices، Events |
| Pricing | `pricing` | `src/Saedak.Modules.Pricing/Persistence/PricingDbContext.cs` | Factors، Rules، Events |
| Drivers | `drivers` | `src/Saedak.Modules.Drivers/Persistence/DriversDbContext.cs` | Applications، Tankers، TankerWaterTypes، TankerStatusEvents |

- جدول الهجرات منفصل لكل وحدة: `MigrationsHistoryTable("__ef_migrations_history", "<schema>")` في كل `*Module.cs`. أي أن `dotnet ef` يُدار لكل وحدة على حدة.
- أسماء الجداول والأعمدة snake_case في كل الوحدات (`.UseSnakeCaseNamingConvention()`).
- سلسلة الاتصال تأتي من `ConnectionStrings__Default` أو من `DATABASE_URL` بصيغة `postgres://` وتُحوَّل، في `src/Saedak.Modules.Identity/Persistence/DatabaseConnection.cs`. المضيف يمرّرها لوحدة الطلبات عبر `ConnectionStrings:Orders` في `Program.cs`، والوحدات الأخرى تستدعي `DatabaseConnection.Resolve` مباشرة.
- الهجرات الموجودة الآن: ٨ في Identity (آخرها `20261201205519_AdminCustomers`)، و٣ في Drivers، و٢ في Catalog، و١ في Orders (`20261201071424_OrderFoundation`)، و١ في Pricing (`20261201111053_PricingRules`).
- تشغيل الهجرات عند الإقلاع مشروط بـ`Database__MigrateOnStartup`، ومرفوض في الإنتاج (`IdentityModule.InitializeAsync` و`OrdersModule.InitializeAsync`).

## ٤. المصادقة

### العميل (تطبيقا المستخدم والسائق)

- الدخول بكود OTP على رقم سعودي: `src/Saedak.Modules.Identity/Services/OtpService.cs`. الكود ٤ أرقام، عمره ٣ دقائق، ٥ محاولات، كود واحد حيّ لكل رقم، وحدود لكل رقم وجهاز وIP (`Options/IdentityOptions.cs`). يُخزَّن HMAC بمفتاح سري من البيئة، ولا يُسجَّل ولا يُعاد.
- بعد التحقق: توكن وصول JWT + توكن تحديث. `src/Saedak.Modules.Identity/Tokens/JwtTokenService.cs`: التوكن يحمل `sub` و`jti`، ثم claim لكل دور (`role`) ولكل صلاحية (`perm`). عمر الوصول ١٠ دقائق، والتحديث ٣٠ يومًا.
- التحديث يدور في كل استخدام: `src/Saedak.Modules.Identity/Services/SessionService.cs` يخزّن التوكن كـSHA-256 فقط، ويعتبر إعادة استخدام توكن مستعملة اختراقًا فيلغي كل جلسات المستخدم.
- إلغاء فوري للحساب: عند التحقق من أي توكن، يقرأ `JwtBearerEvents.OnTokenValidated` في `IdentityModule.cs` حالة المستخدم من القاعدة ويرفض غير النشط.
- توكنات الغرض الواحد (تسجيل، وإثبات فحص كود حديث قبل حذف الحساب) تحمل `purpose` ولا تحمل صلاحيات، فلا تصلح كتوكن وصول (`JwtTokenService.cs`).

### الأدمن (لوحة التحكم)

- جلسة بكوكي لا بتوكن في المتصفح: `src/Saedak.Modules.Identity/Admin/AdminAuthService.cs`. الاسم `__Host-awnak-admin`، والقيمة عشوائية ٢٥٦ بت تُخزَّن كـSHA-256، ومهلة خمول ٣٠ دقيقة وسقف ٨ ساعات.
- المخطط `AdminSession` مسجّل بجانب JWT في `IdentityModule.cs`، وسياساته: `admin-session` و`admin-active` (تشترط `password_change_required=false`) و`admin-customers-manage` وغيرها (`Admin/AdminEndpoints.cs`).
- إعادة التحقق قبل العمليات الحساسة: `POST /v1/admin/auth/reauth` يعيد توكنًا قصيرًا (`AdminReauthTokens`).
- الأدوات التشغيلية من الطرفية فقط: `src/Saedak.Modules.Identity/Admin/AdminOperator.cs` (`--admin-account create|reset|disable|grant-...`)، وكلمة المرور تُقرأ تفاعليًا لا من متغيرات البيئة.

## ٥. الأدوار والصلاحيات

**المستخدم:** الأدوار والصلاحيات في القاعدة (`Roles`، `Permissions`، `UserRoles`، `RolePermissions`)، وتُقرأ في `src/Saedak.Modules.Identity/Services/UserDirectory.cs` ثم تُوضع في التوكن. الصلاحيات المعرّفة في الكود الآن: `profile.read` و`profile.write`، والدور `customer` (`src/Saedak.Modules.Identity/Auth/PermissionAuthorization.cs`). أي سياسة جديدة تُكتب بصيغة `perm:<name>` ويبنيها `PermissionPolicyProvider` بلا تسجيل مسبق.

**الأدمن:** الصلاحيات تُحمَل كـclaim باسم `admin_permission` (`Admin/AdminEndpoints.cs`)، والسياسات تشترطها بالاسم: `drivers.review`، `tankers.manage`، `catalog.manage`، `pricing.manage`، `customers.manage` (في `DriversModule.cs`، `CatalogModule.cs`، `PricingModule.cs`، `Admin/AdminCustomers.cs`). الأدوار صفوف تُزرع بهجرات مراجَعة لا تُكتب عند الإقلاع (`Admin/AdminRoles.cs`)، والدور الوحيد المدمج `admin` يملك كل صلاحية مسموحة. في بيئات Staging/Testing/Test فقط يُمنح حساب بلا دور دورَ الأدمن تلقائيًا (`AdminRoleService.AssignDefaultRoleAsync`).

## ٦. نقاط النهاية الموجودة

| المجموعة | المسارات | الملف |
| --- | --- | --- |
| دخول العميل | `/v1/auth/otp/request`، `/otp/verify`، `/register`، `/refresh`، `/logout` | `Identity/Endpoints/AuthEndpoints.cs` |
| حساب العميل | `GET/PATCH/DELETE /v1/me`، `/v1/me/reauth/*`، `/v1/me/sessions` | نفس الملف |
| دخول الأدمن | `/v1/admin/auth/login`، `/me`، `/change-password`، `/reauth`، `/logout`، `/logout-all` | `Identity/Admin/AdminEndpoints.cs` |
| عملاء الأدمن | `/v1/admin/customers` (قراءة، إنشاء، تعديل، تعطيل، استعادة) | `Identity/Admin/AdminCustomers.cs` |
| الكتالوج | `/v1/admin/catalog/*`، وللعميل `GET /v1/catalog/water-types` | `Catalog/CatalogModule.cs` |
| مراجعة السائقين | `GET /v1/admin/driver-applications` — والموافقة والرفض ترد 503 صريحة «غير متاح بعد» | `Drivers/DriversModule.cs` |
| المحطات | `/v1/admin/tankers` (قراءة، إنشاء، استبدال، تعطيل، تفعيل) | نفس الملف |
| التسعير | `/v1/admin/pricing` (عوامل، قواعد) | `Pricing/PricingModule.cs` |
| الطلبات | لا مسارات: `OrdersModule.MapEndpoints` فارغة بقصد | `Orders/OrdersModule.cs` |
| الصحة | `GET /health` | `Program.cs` |

الطلبات موجودة ككيان ومنطق انتقالات فقط (`src/Saedak.Modules.Orders/Order.cs` و`OrderTransitions.cs`): الحالات `confirmed → assigned → en_route → arrived → pending_delivery_review → delivered`، مع قفل صف وقاعدة revision، وكود تسليم مُجزَّأ. لا واجهة عامة ولا قرار إسناد.

## ٧. الاختبارات والعقد

- اختبارات تكامل تشغّل المضيف الحقيقي: `tests/Saedak.Api.IntegrationTests` (`ApiFactory.cs`)، وتغطي الدخول، والأدمن، والصلاحيات، والكتالوج، والتسعير، والمحطات، والتقليم (`RetentionTests.cs`).
- اختبارات وحدات: `tests/Saedak.Modules.Identity.UnitTests` و`tests/Saedak.Modules.Orders.UnitTests`.
- العقد: `docs/openapi.json` يُولَّد من الكود، وعميل TypeScript في `clients/typescript` يُولَّد منه ولا يُعدَّل يدويًا (اقرأ `clients/typescript/README.md`). الصفحة التفاعلية `/swagger` موجودة خارج الإنتاج فقط (`src/Saedak.Api/Infrastructure/OpenApiSetup.cs`).

## ٨. التشغيل

- محليًا: `dotnet run --project src/Saedak.Api` مع PostgreSQL (انظر `README.md` و`.env.example`).
- Staging: `render.yaml` — خدمة Docker اسمها `awnak-api` من فرع `develop`، الخطة المجانية، الصحة على `/health`، والمتغيرات من مجموعة `awnak-staging`. لا سرّ في الريبو.
- الإنتاج: غير قائم. والكود يرفض الإقلاع في الإنتاج بدون مزوّد رسائل حقيقي (`IdentityModule.ValidateSettings`).

## ٩. ما لم أستطع تأكيده من الكود

- كيف تُطبَّق قواعد التسعير على طلب فعلي: لم أجد مسارًا يحسب عرض سعر أو يربط `PricingRule` بـ`Order`. وحدة التسعير اليوم واجهة إدارة فقط.
- هل تُشغَّل هجرات الإنتاج يدويًا أم بخطوة نشر: الكود يمنع `MigrateOnStartup` في الإنتاج فقط، ولا يوجد سكربت نشر في الريبو.
- مزوّد الرسائل: الواجهة `ISmsSender` موجودة، والمنفَّذ الوحيد هو المرسل الثابت خارج الإنتاج (`Identity/Sms/ISmsSender.cs`).
- بنية الإنتاج (نطاق، قاعدة، نسخ احتياطي): لا شيء منها في الريبو.
- حدود الخصوصية بين الوحدات وقت التشغيل: كل الوحدات تشترك في نفس قاعدة البيانات ونفس المستخدم، والفصل بالمخططات لا بصلاحيات قاعدة البيانات.

## ١٠. ابدأ من هنا

1. `src/Saedak.Api/Program.cs` — ترتيب كل شيء.
2. `src/Saedak.SharedKernel/Modularity/IModule.cs` — العقد الذي تلتزم به أي وحدة جديدة.
3. `src/Saedak.Modules.Identity/IdentityModule.cs` — أكبر وحدة، ومنها تتعلم النمط: خدمات، سياسات، حدود معدل، هجرات.
4. `src/Saedak.Modules.Identity/Endpoints/AuthEndpoints.cs` — أطول مسار يمر به المستخدم.
5. `src/Saedak.Modules.Identity/Persistence/IdentityDbContext.cs` — شكل البيانات.
6. `docs/threat-model.md` — لماذا كل حد وكل قيد موجود.
7. `docs/integration-guide.md` — كيف يستهلك فريق التطبيقات هذا العقد.
