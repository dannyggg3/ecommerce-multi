# Ecommerce-Multi - Plataforma E-Commerce Multivendor Completa

## 📋 Descripción

Plataforma e-commerce multivendor profesional desarrollada en Laravel 8 (basada en 6Valley). Sistema integral que soporta múltiples vendedores, productos físicos y digitales, gestión de deliveries, wallet system, loyalty points, cupones, flash deals y 12+ pasarelas de pago. Incluye API REST con Passport/Sanctum para integración con apps móviles.

## 🚀 Tipo de Proyecto

**Marketplace E-Commerce** - Plataforma Multivendor/Multi-Seller (6Valley Architecture)

## 🛠️ Stack Tecnológico

- **Laravel 8.65+** (PHP 7.4 | 8.0+)
- **MySQL** - Base de datos relacional
- **Vue.js 2.5.17** - Frontend reactivo
- **Laravel Passport** - OAuth2 API authentication
- **Laravel Sanctum** - API token authentication
- **AWS S3** - Cloud storage
- **Firebase** - Analytics y notificaciones

## 🏗️ Arquitectura Modular MVC

```
Controllers (157 total)
├── Admin (50+)     → Gestión plataforma
├── Seller (15+)    → Dashboard vendedor
├── Customer (3)    → Cuenta cliente
├── Web (8)         → Storefront
├── API v1 (22)     → REST API v1
├── API v2 (3)      → REST API v2
└── Payment (12+)   → Gateways
    ↓
Models (54) → Eloquent ORM
    ↓
Database (103 migraciones)
```

## ✨ Características Principales

### 🛒 E-Commerce Avanzado
- Productos físicos y digitales
- Multi-variant (color, tamaño, etc.)
- Categorías jerárquicas (3 niveles)
- Brands con imágenes
- Stock management automático
- Reviews y ratings
- Wishlist

### 👔 Sistema Multivendor
- Registro y aprobación de sellers
- Dashboard con analytics
- Seller wallet con comisiones
- Shop pages personalizadas
- Productos por seller
- Earnings y payouts

### 💳 Pagos (12+ Gateways)

**Internacionales:**
- Stripe (stripe/stripe-php v7.107)
- PayPal (paypal/rest-api-sdk-php v1.14)
- Razorpay (India)
- Flutterwave (África)

**Regionales:**
- Paystack (África)
- MercadoPago (Latam)
- Paytm (India)
- SSLCommerz (Bangladesh)
- Bkash (Bangladesh)
- Fawry (Egipto)
- PayTabs (Medio Oriente)
- SenangPay (Malasia)
- LiqPay (Europa del Este)
- Paymob (Egipto)

**Offline:**
- Cash on Delivery (COD)
- Digital Wallet

### 🚚 Delivery Management
- Personal de delivery dedicado
- Asignación de entregas
- Tracking de rutas
- Dashboard para delivery

### 🎯 Marketing
- Flash Deals (tiempo limitado)
- Deal of the Day
- Cupones con límites
- Banners promocionales
- Newsletter

### 👥 Clientes
- Loyalty Points (earn/redeem)
- Customer Wallet prepago
- Múltiples direcciones
- Support tickets
- Solicitudes de reembolso
- Social login (Google, Facebook)

### 📱 API REST (2 versiones)
- API v1 con 22 endpoints
- API v2 con 3 endpoints
- Laravel Passport (OAuth2)
- Laravel Sanctum (tokens)

### 💼 Admin Features
- Dashboard con analytics
- Business settings
- Gestión de sellers, clientes, delivery
- Configuración de pagos y envíos
- Multi-currency y multi-language
- Reportes y métricas
- POS System
- File Manager

### 🔄 Operaciones
- Refund System completo
- Chat seller-customer
- SMS notifications (Nexmo/Twilio)
- Email notifications
- Maintenance mode
- Installation wizard

## 🗄️ Base de Datos (103 Migraciones)

**54 Modelos principales:**
- User, Seller, Admin, DeliveryMan
- Product, Category, Brand
- Order, OrderDetail, OrderTransaction
- Cart, Wishlist
- Coupon, FlashDeal, DealOfTheDay
- Review, CustomerWallet, LoyaltyPointTransaction
- DeliveryZipCode, ShippingMethod
- SupportTicket, Refund, RefundRequest
- BusinessSetting, Currency, SoftCredentials
- ChatSeller, CustomerConversation
- Banner, Notification
- y más...

## 🔧 Instalación

```bash
# 1. Clonar
git clone https://github.com/dannyggg3/ecommerce-multi.git
cd ecommerce-multi

# 2. Dependencias
composer install
npm install && npm run dev

# 3. Configurar
cp .env.example .env
php artisan key:generate

# 4. Base de datos
php artisan migrate --seed

# 5. Passport (API)
php artisan passport:install

# 6. Storage
php artisan storage:link

# 7. Ejecutar
php artisan serve
```

## 🔌 API Endpoints

**Autenticación:**
- `POST /api/v1/auth/register`
- `POST /api/v1/auth/login`

**Productos:**
- `GET /api/v1/products/latest`
- `GET /api/v1/products/{id}`
- `GET /api/v1/categories`

**Órdenes:**
- `POST /api/v1/customer/order/place`
- `GET /api/v1/customer/order/list`

**Seller API:**
- `GET /api/v1/seller/products`
- `POST /api/v1/seller/product/upload`

## 💻 Uso

### Acceso al Sistema

- **Admin:** `/admin`
- **Seller:** `/seller`
- **Customer:** `/`
- **Delivery:** `/delivery-man`

### Configurar Stripe

```bash
# .env
STRIPE_KEY=pk_live_...
STRIPE_SECRET=sk_live_...
```

### Configurar AWS S3

```bash
AWS_ACCESS_KEY_ID=
AWS_SECRET_ACCESS_KEY=
AWS_DEFAULT_REGION=us-east-1
AWS_BUCKET=
```

## 📊 Estadísticas

| Métrica | Valor |
|---------|-------|
| Models | 54 |
| Controllers | 157 |
| Migrations | 103 |
| API Endpoints | 40+ |
| Payment Gateways | 12+ |
| Countries Supported | Global |

## 🔒 Seguridad

- ✅ Laravel Passport (OAuth2)
- ✅ Sanctum (API tokens)
- ✅ Multi-guard authentication
- ✅ CORS middleware
- ✅ CSRF protection
- ✅ Email verification
- ✅ Password reset con tokens
- ✅ Social login seguro

**Recomendaciones:**
- [ ] Rate limiting en API
- [ ] 2FA para admin/sellers
- [ ] Auditoría de logs
- [ ] Encriptación de datos sensibles

## 📈 Mejoras Futuras

- Actualizar a Laravel 10+
- GraphQL API
- WebSockets para chat real-time
- Progressive Web App (PWA)
- Machine Learning recomendaciones
- Multi-warehouse
- Dropshipping integration
- Subscription products

## 🛠️ Troubleshooting

| Problema | Solución |
|----------|----------|
| Error Passport | `php artisan passport:install --force` |
| S3 upload fail | Verificar AWS credentials |
| PDF no genera | Instalar mpdf/dompdf |
| SMS no envía | Configurar Nexmo/Twilio |

## 📚 Referencias

- [Laravel 8 Docs](https://laravel.com/docs/8.x)
- [Laravel Passport](https://laravel.com/docs/8.x/passport)
- [Stripe API](https://stripe.com/docs/api)
- [AWS S3 Laravel](https://laravel.com/docs/8.x/filesystem#s3-driver-configuration)

## 📄 Licencia

MIT - Proyecto parte del portafolio de dannyggg3

## 👤 Autor

**dannyggg3** - [@dannyggg3](https://github.com/dannyggg3)

---

⭐ Plataforma e-commerce multivendor enterprise-ready con 12+ gateways de pago, API REST y gestión completa de delivery
