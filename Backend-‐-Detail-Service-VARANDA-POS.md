# Backend - Detail Service VARANDA POS

## Product Management Service

### Responsibility & Business Logic
**Primary Functions:**
- CRUD operations untuk master data produk
- Management kategori, unit, dan variant produk
- Pricing management dengan discount calculation
- Barcode dan SKU management
- Stock level monitoring

**Core Models:** `Product`, `Category`, `Unit`

**Business Rules:**
- SKU dan barcode harus unique
- Support untuk product variants (size, color, etc.)
- Automatic price calculation dengan discount
- Min stock level monitoring

```python
# Price calculation logic
def get_price_after_discount(self):
    return self.price - (self.price * self.discount / Decimal("100"))
```

### Data Flow & Processing
1. **Product Creation:** Validation → SKU/barcode uniqueness check → Save dengan initial stock
2. **Price Update:** Recalculate discounted price → Update semua related transactions
3. **Stock Update:** Real-time stock adjustment → Trigger low stock alerts

### Performance Assessment
**Strengths:**
- ✅ Efficient ORM queries dengan select_related
- ✅ Indexing pada unique fields (SKU, barcode)

**Bottlenecks:**
- ⚠️ No caching untuk frequently accessed products
- ⚠️ Stock calculation dilakukan per request (real-time calculation)

### Security Review
- ✅ Model-level validation untuk required fields
- ✅ Unique constraints pada database level
- ⚠️ Tidak ada rate limiting untuk product updates
- ❌ Missing input sanitization untuk text fields

### Code Quality Evaluation
- ✅ Clean model design dengan proper relationships
- ✅ Serializer dengan read-only computed fields
- ⚠️ Business logic tersebar di model dan view
- ⚠️ Tidak ada comprehensive unit tests

---

## Inventory Management Service

### Responsibility & Business Logic
**Primary Functions:**
- Multi-warehouse stock management
- Stock movement tracking dan audit trail
- Stock transfer antar warehouse
- Stock adjustment dengan approval workflow
- Real-time stock level monitoring

**Core Models:** `Warehouse`, `Stock`, `StockMovement`, `StockTransfer`, `StockAdjustment`

**Business Rules:**
```python
# Stock constraint per warehouse
class Meta:
    constraints = [
        UniqueConstraint(fields=['product', 'warehouse'], name='uniq_product_warehouse')
    ]
```

### Data Flow & Processing
```mermaid
graph TD
    A[Stock Transaction] --> B{Movement Type}
    B -->|IN| C[Increase Stock]
    B -->|OUT| D[Decrease Stock]
    C --> E[Create Audit Record]
    D --> E
    E --> F[Update Stock Level]
```

**Complex Processing:**
1. **Stock Transfer:** Validate source warehouse stock → Create movement records → Update stock levels pada kedua warehouse
2. **Stock Adjustment:** Record old/new stock → Create approval workflow → Update stock dengan audit trail

### Performance Assessment
**Strengths:**
- ✅ Proper database constraints untuk data integrity
- ✅ Efficient queries dengan select_related

**Critical Issues:**
- 🔴 **Race Condition Risk:** Concurrent stock operations dapat menyebabkan inconsistent stock levels
- 🔴 **No Transaction Isolation:** Stock operations tidak wrapped dalam database transactions
- ⚠️ Stock calculation per request tanpa caching

### Security Review
- ✅ User tracking pada stock adjustments
- ✅ Audit trail untuk semua stock movements
- ❌ **Missing Authorization:** Tidak ada role-based access control untuk stock operations
- ❌ **No Approval Workflow:** Stock adjustments langsung applied tanpa approval

### Code Quality Evaluation
```python
# Example of business logic dalam model (good practice)
def save(self, *args, **kwargs):
    if not self.pk:
        self.old_stock = self.product.stock
        self.product.stock = self.new_stock
        self.product.save()
    super().save(*args, **kwargs)
```
- ✅ Business logic encapsulated dalam model
- ⚠️ Tidak ada exception handling untuk stock operations
- ❌ Missing validation untuk negative stock

---

## Transaction Processing Service

### Responsibility & Business Logic
**Primary Functions:**
- Sales transaction processing
- Payment method handling (cash, transfer, credit, QRIS)
- Multi-warehouse transaction support
- Transaction item management
- Receipt generation

**Core Models:** `Transaction`, `TransactionItem`, `BankPayment`

**Payment Methods:**
```python
PAYMENT_CHOICES = (
    ('cash', 'Cash'),
    ('transfer', 'Bank Transfer'),
    ('credit', 'Credit'),
    ('qris', 'QRIS'),
)
```

### Data Flow & Processing
**Transaction Lifecycle:**
1. **Create Transaction Header** → Validate customer/warehouse → Generate invoice ID
2. **Add Transaction Items** → Validate stock availability → Calculate totals
3. **Process Payment** → Validate payment amount → Create payment records
4. **Update Inventory** → Decrease stock levels → Create stock movements
5. **Generate Receipt** → Create PDF receipt → Send to printer

**Complex Processing:**
```python
@property
def amount_due(self):
    return max(self.total - self.amount_paid, Decimal("0"))
```

### Performance Assessment
**Strengths:**
- ✅ Efficient bulk operations untuk transaction items
- ✅ Proper decimal handling untuk currency calculations

**Critical Issues:**
- 🔴 **No Atomicity:** Transaction creation tidak wrapped dalam database transaction
- 🔴 **Inventory Race Condition:** Stock updates dapat fail dengan concurrent transactions
- ⚠️ No transaction locking mechanism
- ⚠️ Receipt generation blocking (synchronous PDF creation)

### Security Review
**Major Security Flaws:**
- 🔴 **Missing Transaction Validation:** Tidak ada verification untuk transaction totals
- 🔴 **No Audit Trail:** Missing audit log untuk transaction modifications
- ❌ **Weak Authentication:** Long-lived JWT tokens (30 days)
- ❌ **No Rate Limiting:** Unlimited transaction creation per user

### Code Quality Evaluation
- ✅ Clean separation antara transaction header dan items
- ⚠️ Business logic tersebar antara models dan views
- ❌ **Error Handling:** Minimal exception handling untuk critical operations
- ❌ **Testing:** No unit tests untuk payment processing

---

## Purchase Management Service

### Responsibility & Business Logic
**Primary Functions:**
- Purchase order management
- Supplier management
- Purchase item tracking
- Purchase returns processing
- Cost price management

**Core Models:** `Purchase`, `PurchaseItem`, `Supplier`, `PurchaseReturn`

### Data Flow & Processing
**Purchase Workflow:**
1. **Create Purchase Order** → Select supplier → Add purchase items
2. **Receive Goods** → Update stock levels → Update cost prices
3. **Handle Returns** → Create return record → Adjust stock → Process refunds

### Performance Assessment
- ✅ Standard CRUD operations dengan proper relationships
- ⚠️ No bulk import untuk large purchase orders
- ⚠️ Manual purchase order numbering (potential conflicts)

### Security Review
- ✅ User tracking pada purchase returns
- ❌ **Missing Approval Workflow:** Large purchases tidak require approval
- ❌ **No Cost Validation:** Purchase prices tidak validated against market prices

### Code Quality Evaluation
- ✅ Clean model relationships
- ⚠️ Limited business logic validation
- ❌ Missing comprehensive error handling

---

## Customer & Loyalty Service

### Responsibility & Business Logic
**Primary Functions:**
- Customer data management
- Points earning system
- Points redemption management
- Customer transaction history
- Loyalty program rules

**Core Models:** `Customer`, `PointsEarningRule`, `PointsRedemptionRule`, `PointsLedger`

**Points Calculation Logic:**
```python
def calculate_points_from_total(total: Decimal) -> int:
    try:
        rule = PointsEarningRule.objects.filter(
            is_active=True,
            min_total__lte=total
        ).order_by('-min_total').first()
        return rule.points_awarded if rule else 0
    except Exception:
        return 0
```

### Data Flow & Processing
**Points Lifecycle:**
1. **Transaction Created** → Calculate earned points → Update customer points → Create ledger entry
2. **Points Redemption** → Validate point balance → Apply discount → Update ledger

### Performance Assessment
- ✅ Efficient point calculation dengan single query
- ⚠️ Points calculation pada setiap transaction (no batching)

### Security Review
- ✅ Audit trail dengan PointsLedger
- ❌ **Missing Validation:** No validation untuk point manipulation
- ❌ **No Fraud Detection:** Missing detection untuk suspicious point activities

### Code Quality Evaluation
- ✅ Clean signal-based point earning
- ✅ Good separation of earning vs redemption rules
- ⚠️ Exception handling terlalu generic

---

## Reporting Service

### Responsibility & Business Logic
**Primary Functions:**
- Sales reports dengan multiple filters
- Financial summary reporting
- Item sales analysis
- Performance metrics
- Data export capabilities

**Core Views:** `ItemSalesReportView`, `FinanceSummaryView`, `sales_report`

### Data Flow & Processing
**Report Generation:**
```python
# Complex aggregation query example
qs = (TransactionItem.objects
    .select_related('transaction','transaction__user',
    'product','product__category','product__supplier','product__unit'))
```

### Performance Assessment
**Major Issues:**
- 🔴 **N+1 Query Problem:** Multiple database queries per report request
- 🔴 **No Caching:** Reports generated fresh setiap request
- 🔴 **Blocking Operations:** Large reports dapat block server
- ⚠️ No pagination untuk large datasets

### Security Review
- ✅ Authentication required untuk semua reports
- ❌ **No Authorization:** Semua authenticated users dapat access semua reports
- ❌ **Data Exposure:** Reports dapat expose sensitive business data

### Code Quality Evaluation
- ✅ Good use of database aggregation functions
- ⚠️ Complex filtering logic tidak well-organized
- ❌ No report caching strategy

---

## Authentication & Authorization Service

### Responsibility & Business Logic
**Primary Functions:**
- JWT token management
- User authentication
- Role-based permissions
- Session management

**Current Implementation:**
```python
SIMPLE_JWT = {
    'ACCESS_TOKEN_LIFETIME': timedelta(days=30),   # 🚨 Too long!
    'REFRESH_TOKEN_LIFETIME': timedelta(days=90),  # 🚨 Extremely long!
    'ROTATE_REFRESH_TOKENS': False,
    'BLACKLIST_AFTER_ROTATION': False,
}
```

### Security Review
**Critical Security Issues:**
- 🔴 **Insecure Token Lifetime:** 30-day access tokens adalah security risk
- 🔴 **No Token Rotation:** Refresh tokens tidak rotated
- 🔴 **No Token Blacklisting:** Compromised tokens tidak dapat di-revoke
- 🔴 **Weak Secret Key:** Hard-coded development secret key dalam source code
- 🔴 **Permissive CORS:** `CORS_ALLOW_ALL_ORIGINS = True` untuk production

### Code Quality Evaluation
- ⚠️ Basic JWT implementation without security best practices
- ❌ No comprehensive authentication tests
- ❌ Missing password policy enforcement

---

## File & Media Management Service

### Responsibility & Business Logic
**Primary Functions:**
- Logo/image upload handling
- Backup file management
- Static file serving
- Receipt PDF generation

### Performance Assessment
- ⚠️ Local file storage (tidak scalable)
- ⚠️ No CDN integration
- ⚠️ Manual file cleanup

### Security Review
- ❌ **File Upload Security:** No file type validation
- ❌ **No Size Limits:** Missing file size restrictions
- ❌ **Direct File Access:** Files dapat diakses langsung via URL
