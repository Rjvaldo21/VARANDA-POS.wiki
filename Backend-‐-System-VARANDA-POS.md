# Backend - System VARANDA POS

## 1. Overview Arsitektur Backend

### Jenis Arsitektur
- **Arsitektur:** Monolithic
- **Framework:** Django 5.2.5 dengan Django REST Framework
- **Pola Arsitektur:** Model-View-Controller (MVC) / Model-Template-View (MTV)
- **Design Pattern:** Repository Pattern melalui Django ORM, Serializer Pattern untuk API

### Karakteristik Arsitektur
- Single deployable unit dengan semua komponen dalam satu aplikasi
- Tight coupling antara semua module/service
- Shared database architecture dengan SQLite sebagai storage engine
- Centralized configuration dan dependency management

## 2. Tech Stack & Runtime Environment

### Core Technologies
- **Backend Framework:** Django 5.2.5
- **API Framework:** Django REST Framework 3.16.1
- **Authentication:** JWT menggunakan djangorestframework_simplejwt 5.5.1
- **CORS Handling:** django-cors-headers 4.7.0
- **Admin Interface:** django-jazzmin 3.0.1 (customized admin panel)

### Runtime Environment
- **Python Version:** Python 3.10+ (berdasarkan wheel files)
- **Database Engine:** SQLite3 (development/production)
- **File Storage:** Local filesystem dengan Django's FileField
- **Static Files:** Django's built-in static file handling

### Additional Libraries
```python
# Key Dependencies:
- reportlab==4.4.3      # PDF generation
- python-barcode==0.15.1 # Barcode generation
- matplotlib==3.10.5    # Chart/visualization
- pillow==11.3.0        # Image processing
- numpy==2.3.2          # Numerical operations
```

### Deployment Strategy
- **Current:** Development mode (DEBUG=True)
- **Server:** WSGI application server ready
- **Static Asset:** Local file serving
- **Media Files:** Local storage in media/ directory

## 3. Database Architecture & Data Layer

### Database Configuration
```python
DATABASES = {
    "default": {
        "ENGINE": "django.db.backends.sqlite3",
        "NAME": os.path.join(USER_DATA_PATH, "db.sqlite3"),
    }
}
```

### Database Schema Overview

#### Core Business Entities
1. **Product Management:**
   - `Product` - Master data produk dengan variants, pricing, stock
   - `Category` - Kategorisasi produk
   - `Unit` - Satuan unit (pcs, kg, liter)
   - `Supplier` - Data supplier/vendor

2. **Inventory Management:**
   - `Warehouse` - Multi-warehouse support
   - `Stock` - Stock per warehouse per product
   - `StockMovement` - Audit trail pergerakan stock
   - `StockTransfer` - Transfer antar warehouse
   - `StockAdjustment` - Adjustment manual stock

3. **Transaction System:**
   - `Transaction` - Header transaksi penjualan
   - `TransactionItem` - Detail item per transaksi
   - `Purchase` - Transaksi pembelian
   - `PurchaseItem` - Detail pembelian
   - `ProductReturn` - Return produk dari customer
   - `PurchaseReturn` - Return ke supplier

4. **Customer & Loyalty:**
   - `Customer` - Data customer
   - `PointsEarningRule` - Aturan earning poin
   - `PointsRedemptionRule` - Aturan redemption poin
   - `PointsLedger` - History transaksi poin

5. **Payment & Financial:**
   - `Bank` - Master bank untuk payment
   - `BankPayment` - Payment via bank/transfer
   - `Expense` - Data pengeluaran

6. **System Management:**
   - `StoreProfile` - Profile toko
   - `Profile` - User role management
   - `BackupUpload` - Backup file management

### Data Modeling Strengths
- ✅ Comprehensive relational design
- ✅ Proper foreign key relationships
- ✅ Audit trail dengan timestamp fields
- ✅ Constraint validation pada model level
- ✅ Signal handlers untuk business logic

### Data Layer Concerns
- ⚠️ SQLite tidak optimal untuk concurrent access
- ⚠️ Tidak ada database connection pooling
- ⚠️ Tidak ada read/write replica setup
- ⚠️ Manual backup system via file upload

## 4. API Design & Service Layer

### API Architecture
- **Style:** RESTful API
- **Serialization:** JSON menggunakan DRF Serializers
- **Endpoint Pattern:** `/api/{resource}/` dan `/api/{resource}/{id}/`
- **Versioning:** Tidak implemented (implicit v1)

### Authentication & Authorization
```python
REST_FRAMEWORK = {
    'DEFAULT_AUTHENTICATION_CLASSES': (
        'rest_framework_simplejwt.authentication.JWTAuthentication',
    )
}

SIMPLE_JWT = {
    'ACCESS_TOKEN_LIFETIME': timedelta(days=30),   # Token valid 30 hari
    'REFRESH_TOKEN_LIFETIME': timedelta(days=90),  # Refresh token 90 hari
    'ROTATE_REFRESH_TOKENS': False,
    'BLACKLIST_AFTER_ROTATION': False,
    'AUTH_HEADER_TYPES': ('Bearer',),
}
```

### Core API Endpoints
```python
# Main API Routes
/api/token/                    # JWT authentication
/api/token/refresh/            # Token refresh
/api/products/                 # Product CRUD
/api/transactions/             # Sales transactions
/api/purchases/                # Purchase management
/api/customers/                # Customer management
/api/stock-adjustments/        # Stock management
/api/warehouses/               # Warehouse management
/api/reports/                  # Reporting endpoints
```

### Middleware Stack
```python
MIDDLEWARE = [
    'django.middleware.security.SecurityMiddleware',
    'corsheaders.middleware.CorsMiddleware',           # CORS handling
    'django.contrib.sessions.middleware.SessionMiddleware',
    'django.middleware.common.CommonMiddleware',
    'django.middleware.csrf.CsrfViewMiddleware',       # CSRF protection
    'django.contrib.auth.middleware.AuthenticationMiddleware',
    'django.contrib.messages.middleware.MessageMiddleware',
    'django.middleware.clickjacking.XFrameOptionsMiddleware',
]
```

### CORS Configuration
- **Current:** `CORS_ALLOW_ALL_ORIGINS = True` (Development setting)
- **Security Risk:** Permissive CORS untuk semua origins

## 5. External Integrations & Dependencies

### Third-Party Services
1. **PDF Generation:** ReportLab untuk receipt/report generation
2. **Barcode Generation:** python-barcode untuk barcode printing
3. **Image Processing:** Pillow untuk logo/image handling
4. **Chart Generation:** matplotlib untuk reporting charts

### File Storage Integration
- **Media Files:** Local filesystem storage
- **Backup System:** Manual JSON backup dengan file upload
- **Logo Management:** Dynamic file upload dengan cleanup

### Missing Integrations
- ❌ Payment gateway integration
- ❌ Email notification system
- ❌ SMS/WhatsApp notification
- ❌ Cloud storage integration
- ❌ External API monitoring
- ❌ Analytics/tracking integration

## 6. Infrastructure & Deployment

### Current Infrastructure
```python
# Development Configuration
DEBUG = True
ALLOWED_HOSTS = ['127.0.0.1', 'localhost']
SECRET_KEY = 'django-insecure-m0=0#%y=k853=nu+%$#_e6me_r%b0!tkr6m&q1z-t=b)a!a_z9'
```

### Deployment Readiness
- ✅ WSGI application server compatible
- ✅ Static file configuration
- ✅ Media file handling
- ⚠️ Hard-coded development settings
- ⚠️ Insecure secret key in source code
- ⚠️ No environment variable configuration

### Security Configuration
```python
# Security Headers - Basic Implementation
'django.middleware.security.SecurityMiddleware',
'django.middleware.clickjacking.XFrameOptionsMiddleware',
'django.middleware.csrf.CsrfViewMiddleware',
```

### Missing Infrastructure Elements
- ❌ Environment-based configuration
- ❌ Logging configuration
- ❌ Monitoring dan health checks
- ❌ Database migration strategy
- ❌ Auto-scaling capabilities
- ❌ Load balancer configuration
- ❌ SSL/TLS termination
- ❌ CDN integration
- ❌ Caching layer (Redis/Memcached)

### Resource Management
- **Database:** Single SQLite file dengan auto-path creation
- **Media Storage:** Local directory dengan manual cleanup
- **Backup Strategy:** Manual JSON export/import
- **Log Management:** Default Django logging (tidak configured)

## Summary

VARANDA POS menggunakan arsitektur monolithic Django dengan design yang solid untuk aplikasi POS ukuran kecil-menengah. System memiliki data model yang comprehensive dan API design yang standar, namun masih dalam tahap development dengan beberapa security dan scalability concerns yang perlu diaddress sebelum production deployment.

**Key Strengths:**
- Comprehensive business logic implementation
- Well-structured Django application
- Complete POS feature set (sales, purchase, inventory, customer management)
- Multi-warehouse support

**Key Concerns:**
- Development-only configuration
- SQLite limitations untuk concurrent users
- Security configurations tidak production-ready
- Tidak ada monitoring/logging strategy
- Manual backup system
