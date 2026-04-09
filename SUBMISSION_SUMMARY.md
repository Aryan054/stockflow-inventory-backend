# StockFlow Backend Engineering Case Study - Complete Solution
## Candidate Submission Document

**Submission Date:** [Current Date]  
**Total Time:** ~90 minutes  
**Company:** StockFlow - B2B Inventory Management Platform

---

## Executive Summary

This document contains my complete solutions for all three parts of the Backend Engineering case study. I've focused on:
- Production-ready code with comprehensive error handling
- Database design that scales with business growth
- Clear documentation of assumptions and trade-offs
- Identification of missing requirements and ambiguities

---

## Part 1: Code Review & Debugging

### Issues Identified (7 Major Categories)

#### 1. **Input Validation** (Critical)
- **Problem:** No validation of required fields or data types
- **Impact:** Invalid data enters database, causing runtime errors and data corruption
- **Example:** Negative prices, empty SKUs, invalid warehouse IDs

#### 2. **Error Handling** (Critical)
- **Problem:** No try-except blocks, no rollback mechanism
- **Impact:** Unhandled exceptions crash the API; partial data persists on failures
- **Example:** If inventory creation fails, orphaned product remains in database

#### 3. **Database Transaction Issues** (Critical)
- **Problem:** Two separate commits create race condition
- **Impact:** Data inconsistency - product without inventory or vice versa
- **Fix:** Single atomic transaction with rollback on any failure

#### 4. **Business Logic Gaps** (High)
- **Problem:** SKU uniqueness not enforced at application level
- **Impact:** Duplicate SKUs cause inventory tracking errors
- **Missing:** Warehouse existence validation, price format validation

#### 5. **Security Vulnerabilities** (High)
- **Problem:** No authentication/authorization checks
- **Impact:** Any user can create products for any company
- **Missing:** Input sanitization, rate limiting, audit logging

#### 6. **Missing Features** (Medium)
- **Problem:** No audit trail, no timestamps, no soft delete
- **Impact:** Can't track who did what or recover from mistakes
- **Need:** created_at, updated_at, created_by, audit logs

#### 7. **Code Quality** (Medium)
- **Problem:** No logging, no comments, poor error messages
- **Impact:** Difficult to debug production issues
- **Fix:** Comprehensive logging, meaningful error responses

### Corrected Implementation

Key improvements in my solution:
```python
# 1. Comprehensive input validation
validate_sku(data['sku'])  # Format + uniqueness
validate_price(data['price'])  # Positive decimal with 2 decimal places
validate_quantity(data['initial_quantity'])  # Non-negative integer

# 2. Atomic transactions
db.session.flush()  # Get product.id without committing
# ... create inventory ...
db.session.commit()  # Single commit for both

# 3. Proper error handling with rollback
except IntegrityError as e:
    db.session.rollback()
    # ... specific error handling ...

# 4. Audit logging
audit_log = AuditLog(action='CREATE_PRODUCT', user_id=current_user.id)
```

**Full implementation:** See `part1_code_review.py`

---

## Part 2: Database Design

### Schema Overview

Designed comprehensive schema with **16 core tables** covering:
- Multi-tenancy (companies, users)
- Inventory management (products, inventory, movements)
- Supplier relationships
- Sales tracking and analytics
- Audit and compliance

### Key Design Decisions

#### 1. **Multi-Tenancy Architecture**
- Every major table has `company_id` for data isolation
- Enables SaaS model with shared infrastructure
- Row-level security can be added for additional safety

#### 2. **Inventory Tracking Strategy**
- **inventory table:** Current snapshot (single source of truth)
- **inventory_movements table:** Complete audit trail
- **Generated column:** `available_quantity = quantity - reserved_quantity`

#### 3. **Product Bundles**
- Separate junction table (`product_bundle_items`)
- Prevents circular dependencies with CHECK constraint
- Flexible composition (bundles can evolve over time)

#### 4. **Supplier Relationships**
- Many-to-many with additional attributes
- `is_preferred` flag for primary supplier selection
- Stores supplier-specific SKU and pricing

#### 5. **Performance Optimizations**
- Strategic indexes on foreign keys and query patterns
- Materialized view for sales analytics (refreshed hourly)
- Partial indexes for filtered queries
- Partitioning strategy for time-series data

### Questions for Product Team (Critical Missing Info)

#### User Management & Auth
1. Authentication method? (SSO, OAuth, local accounts?)
2. User roles and permissions model?
3. Multi-tenancy isolation requirements?

#### Inventory Details
4. Do we track batch/lot numbers?
5. Expiration date tracking needed?
6. Warehouse zones/locations within facilities?
7. Inventory adjustment workflows?

#### Business Logic
8. How are "recent sales" defined? (30 days? 90 days?)
9. Bundle behavior: Auto-decrement components on sale?
10. Can bundles contain other bundles (nested)?

#### Supplier Management
11. Multiple suppliers per product pricing strategy?
12. Purchase order tracking needed?
13. Supplier lead times and minimum order quantities?

#### Scalability
14. Expected data volume? (products, companies, transactions)
15. Data retention policy?
16. Real-time vs eventual consistency requirements?

### Entity Relationship Highlights

```
companies (1) -----> (N) warehouses
companies (1) -----> (N) products
companies (1) -----> (N) users
companies (1) -----> (N) suppliers

products (N) <-----> (N) suppliers (via product_suppliers)
products (1) -----> (N) inventory (per warehouse)
products (1) -----> (N) product_bundle_items

inventory (1) -----> (N) inventory_movements
warehouses (1) ----> (N) inventory
```

**Full schema:** See `part2_database_design.sql`

---

## Part 3: API Implementation - Low Stock Alerts

### Endpoint Specification

```
GET /api/companies/{company_id}/alerts/low-stock

Query Parameters:
  - warehouse_id (optional): Filter by warehouse
  - threshold_days (optional): Alert if stockout within X days (default: 30)
  - page (optional): Page number (default: 1)
  - per_page (optional): Items per page (default: 50, max: 200)

Response: 200 OK
{
  "alerts": [
    {
      "product_id": 123,
      "product_name": "Widget A",
      "sku": "WID-001",
      "warehouse_id": 456,
      "warehouse_name": "Main Warehouse",
      "current_stock": 5,
      "threshold": 20,
      "days_until_stockout": 12,
      "sales_velocity": {
        "avg_daily_sales": 0.42,
        "total_sold_30d": 12
      },
      "supplier": {
        "id": 789,
        "name": "Supplier Corp",
        "contact_email": "orders@supplier.com"
      },
      "reorder_info": {
        "unit_cost": 45.99,
        "minimum_order_quantity": 50
      }
    }
  ],
  "total_alerts": 1,
  "pagination": { ... }
}
```

### Implementation Approach

#### 1. **Business Logic**
```sql
-- Recent sales activity (last 30 days)
avg_daily_sales = SUM(sales_quantity) / 30.0

-- Days until stockout calculation
days_until_stockout = current_stock / avg_daily_sales

-- Low stock condition
current_stock <= threshold AND days_until_stockout <= threshold_days
```

#### 2. **Query Strategy**
- **Subquery:** Calculate sales velocity per product/warehouse
- **Main query:** Join inventory with sales data and suppliers
- **Window function:** Select preferred supplier or first available
- **Filtering:** Only products with recent sales and available suppliers

#### 3. **Edge Cases Handled**

| Edge Case | Solution |
|-----------|----------|
| No sales data | Exclude (no way to predict stockout) |
| Division by zero | Use NULLIF and return None |
| Multiple suppliers | Window function selects preferred |
| Missing thresholds | Cascade: product → category → system default (10) |
| Deleted records | Filter with `deleted_at IS NULL` |
| Unauthorized access | Validate user belongs to company |
| Large result sets | Pagination with metadata |
| No supplier | Exclude (alert would not be actionable) |

#### 4. **Performance Optimizations**

1. **Materialized View:** Pre-calculated sales analytics (refreshed hourly)
2. **Strategic Indexes:** All JOIN and WHERE columns indexed
3. **Early Filtering:** company_id, is_active filters reduce dataset early
4. **Pagination:** Prevents memory issues with large result sets
5. **Raw SQL Option:** Alternative implementation for high-volume scenarios

### Assumptions Made

1. **Sales Period:** "Recent sales" = last 30 days
2. **Stockout Calculation:** Linear projection based on average daily sales
3. **Threshold Priority:** Product-specific → Category default → System default (10)
4. **Supplier Selection:** Preferred supplier if marked, otherwise first available
5. **Active Products Only:** Exclude inactive/deleted products from alerts
6. **Authentication:** Middleware provides `current_user` with company access
7. **Database:** PostgreSQL with window functions support

**Full implementation:** See `part3_api_implementation.py`

---

## Testing Strategy

### Unit Tests
```python
# Input validation
test_valid_sku_format()
test_duplicate_sku_rejection()
test_negative_price_rejection()

# Business logic
test_stockout_calculation_with_sales()
test_stockout_calculation_without_sales()
test_threshold_fallback_chain()

# Edge cases
test_zero_stock_handling()
test_no_supplier_exclusion()
test_pagination_boundaries()
```

### Integration Tests
```python
# Full workflow
test_create_product_and_verify_inventory()
test_low_stock_alert_generation()
test_supplier_selection_priority()

# Performance
test_query_performance_with_1000_products()
test_concurrent_alert_requests()
```

### Load Testing
- 100 concurrent users requesting alerts
- Companies with 10,000+ products
- Query response time < 2 seconds

---

## Scalability Considerations

### Database Optimizations
1. **Partitioning:** `inventory_movements` by created_at (monthly)
2. **Archival:** Move data older than 12 months to cold storage
3. **Read Replicas:** Analytics queries on replica, transactions on primary
4. **Caching:** Redis cache for inventory levels, invalidate on write

### Application Architecture
1. **API Rate Limiting:** Prevent abuse
2. **Background Jobs:** Complex analytics calculated async
3. **Monitoring:** Query performance, error rates, alert volumes
4. **Horizontal Scaling:** Stateless API servers behind load balancer

---

## Alternative Approaches Considered

### Part 1 (Code Review)
- **Considered:** Schema validation library (marshmallow)
- **Chose:** Manual validation for clarity and control
- **Trade-off:** More code but explicit business rules

### Part 2 (Database Design)
- **Considered:** NoSQL for flexibility
- **Chose:** PostgreSQL for ACID guarantees and complex queries
- **Trade-off:** Schema changes require migrations vs schema flexibility

### Part 3 (API Implementation)
- **Considered:** Real-time calculation vs pre-computed aggregates
- **Chose:** Hybrid (materialized view refreshed hourly)
- **Trade-off:** Slight data staleness for massive performance gain

---

## Production Readiness Checklist

### Code Quality
- ✅ Comprehensive error handling
- ✅ Input validation and sanitization
- ✅ Logging for debugging and monitoring
- ✅ Clear variable names and comments
- ✅ Type hints (where applicable)

### Security
- ✅ Authentication and authorization checks
- ✅ SQL injection prevention (ORM)
- ✅ Input sanitization
- ⚠️ Rate limiting (would add in production)
- ⚠️ API key rotation (would implement)

### Performance
- ✅ Database indexes on query patterns
- ✅ Pagination for large result sets
- ✅ Optimized queries (avoid N+1)
- ✅ Materialized views for analytics
- ⚠️ Caching layer (would add in production)

### Monitoring
- ✅ Application logging
- ✅ Error tracking
- ⚠️ Metrics collection (would add APM)
- ⚠️ Alerting (would set up PagerDuty)

### Documentation
- ✅ API endpoint documentation
- ✅ Code comments explaining complex logic
- ✅ Assumptions clearly stated
- ✅ Database schema documented

---

## Questions & Discussion Points for Live Session

### Technical Deep Dive
1. **Transaction Management:** Should we use database transactions vs distributed transactions for microservices?
2. **Caching Strategy:** When to invalidate cache vs accept eventual consistency?
3. **Query Optimization:** Materialized view vs real-time calculation trade-offs?

### Scalability
4. **Data Partitioning:** When to partition tables? What's the migration strategy?
5. **Read Replicas:** How to handle replication lag in reporting?
6. **Microservices:** Should inventory and orders be separate services?

### Business Logic
7. **Bundle Handling:** How should bundle sales affect component inventory?
8. **Stockout Prediction:** Should we use ML for more accurate predictions?
9. **Multi-warehouse:** How to suggest optimal warehouse for reordering?

### Product Decisions
10. **Alert Fatigue:** How to prevent too many alerts?
11. **Notification Method:** Email, SMS, in-app, webhook?
12. **Customization:** Should users define custom alert rules?

---

## Assumptions Summary

### Technical Stack
- **Backend:** Python 3.11+ with Flask 2.x
- **Database:** PostgreSQL 14+
- **ORM:** SQLAlchemy 2.x
- **Deployment:** Cloud environment (AWS/GCP)

### Business Rules
- SKU uniqueness enforced per company (not global)
- Products can exist in multiple warehouses with different stock
- Low stock threshold can be overridden at product level
- Sales velocity calculated over trailing 30 days
- Preferred supplier takes priority over others

### Not Implemented (Out of Scope)
- User authentication system (assumed middleware exists)
- Email/SMS notification delivery
- Purchase order generation
- Inventory reservation system
- Barcode scanning integration
- Mobile app API endpoints

---

## Time Allocation

- **Part 1 (Code Review):** ~25 minutes
- **Part 2 (Database Design):** ~35 minutes  
- **Part 3 (API Implementation):** ~30 minutes
- **Total:** ~90 minutes

---

## File Structure
```
stockflow_case_study/
├── part1_code_review.py         # Code review and corrected implementation
├── part2_database_design.sql    # Complete database schema
├── part3_api_implementation.py  # Low stock alerts endpoint
├── SUBMISSION_SUMMARY.md        # This file
└── README.md                    # Quick start guide
```

---

## Closing Thoughts

This case study reflects real-world backend engineering challenges:
- **Incomplete requirements** force clarifying questions
- **Trade-offs** between performance, complexity, and maintainability
- **Production readiness** requires more than just working code

I focused on:
1. **Code quality** over quick hacks
2. **Scalability** from day one
3. **Documentation** for team collaboration
4. **Asking questions** when requirements were ambiguous

I'm excited to discuss these solutions and explore alternative approaches in our live session!

---

**Ready for live discussion on:**
- Design trade-offs and alternative approaches
- Scalability challenges and solutions
- Missing requirements and how to gather them
- Integration with existing systems
