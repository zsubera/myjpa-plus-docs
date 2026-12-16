---
sidebar_position: 1
title: Soft Delete
---

# Soft Delete

MyJpa-Plus provides built-in soft delete support using the `@SoftDelete` annotation.

## Define Soft Delete Entity

### Boolean-based (most common)

```java
@Entity
public class Product {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    private String name;
    
    @SoftDelete
    private Boolean deleted = false;
    
    // getters and setters...
}
```

### Enum-based

```java
public enum Status {
    ACTIVE, INACTIVE, DELETED
}

@Entity
public class Order {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    @SoftDelete(deletedValue = "DELETED")
    private Status status = Status.ACTIVE;
}
```

### Boolean vs Nullable Boolean

```java
// Primitive boolean - WHERE deleted = false
@SoftDelete
private boolean deleted;

// Wrapper Boolean - WHERE deleted IS NULL OR deleted = false
@SoftDelete
private Boolean deleted;
```

Nullable `Boolean` allows three states:
- `null` or `false` = not deleted
- `true` = deleted

### Integer-based

```java
@Entity
public class AuditLog {
    @SoftDelete(deletedIntValue = 1)
    private Integer deleted = 0;
}
```

### String-based

```java
@Entity
public class Document {
    @SoftDelete(deletedStringValue = "ARCHIVED")
    private String status = "ACTIVE";
}
```

### Deletion Timestamp

Automatically set a timestamp when the entity is soft-deleted:

```java
@Entity
public class User {
    @SoftDelete(deletedTimestampField = "deletedAt")
    private Boolean deleted;

    private LocalDateTime deletedAt;
}
```

## Using MyJpaRepository

The `MyJpaRepository` interface provides built-in soft delete methods:

```java
public interface ProductRepository extends MyJpaRepository<Product, Long> {
}

// Find all non-deleted products
List<Product> products = repository.findNotDeletedAll();
```

Generated SQL:
```sql
SELECT * FROM products WHERE deleted = false
```

```java
// Find non-deleted entities with conditions
List<Product> products = repository.findNotDeletedAll(spec);
```

Generated SQL:
```sql
SELECT * FROM products WHERE deleted = false AND status = 'ACTIVE'
```

```java
// Paginated non-deleted entities
Page<Product> products = repository.findNotDeletedAll(spec, pageable);
```

Generated SQL:
```sql
-- Count
SELECT COUNT(*) FROM products WHERE deleted = false AND status = 'ACTIVE'

-- Data
SELECT * FROM products WHERE deleted = false AND status = 'ACTIVE' LIMIT 20 OFFSET 0
```

```java
// Find single non-deleted entity
Optional<Product> product = repository.findNotDeletedOne(spec);
```

Generated SQL:
```sql
SELECT * FROM products WHERE deleted = false AND status = 'ACTIVE' LIMIT 1
```

```java
// Find non-deleted entity by ID
Optional<Product> product = repository.findNotDeletedById(id);
```

Generated SQL:
```sql
SELECT * FROM products WHERE id = ? AND deleted = false
```

```java
// Count non-deleted entities
long count = repository.countNotDeleted();
```

Generated SQL:
```sql
SELECT COUNT(*) FROM products WHERE deleted = false
```

## Delete Behavior (v1.3.12+)

### `delete(entity)` with detached entities

`delete(entity)` accepts entities that are no longer managed (e.g. loaded with `findById` outside a transaction and passed in later):

1. If the entity is still managed (`entityManager.contains(entity)`), it is removed directly.
2. Otherwise the managed instance is re-resolved by id and removed.
3. If the row no longer exists, the call is a no-op (idempotent delete).

The soft-delete path (`UPDATE SET deleted = true`) is unchanged; the entity is detached afterwards so stale in-memory state cannot overwrite the soft delete on the next flush.

### Native SQL dialect detection

Soft-delete bulk/native SQL needs the database dialect. Resolution order:

1. `myjpa-plus.dialect` system property (explicit override)
2. `hibernate.dialect` EntityManagerFactory property
3. JDBC connection metadata (`DatabaseMetaData.getDatabaseProductName`, plus JDBC URL prefix such as `jdbc:mysql`)
4. Hibernate `Session.doWork` fallback (when `em.unwrap(Connection)` fails inside a transaction)
5. Hibernate dialect object class name via `JdbcEnvironment.getDialect()` (usable inside transactions)
6. Default `postgresql`

Transient detection failures (e.g. EntityManagerFactory not ready) are **not cached** — the next call retries instead of permanently locking in a wrong dialect. Before v1.3.12, a failed `unwrap(Connection)` inside a transaction could silently lock in `postgresql`, producing double-quoted identifiers and SQL syntax errors on MySQL.

## Using SoftDeleteHelper

For more control, use `SoftDeleteHelper` directly:

```java
// Get Specification for non-deleted entities (cached)
Specification<Product> notDeleted = SoftDeleteHelper.isNotDeleted(Product.class);
List<Product> products = repository.findAll(notDeleted);
```

Generated SQL:
```sql
SELECT * FROM products WHERE deleted = false
```

```java
// Get only deleted entities (cached)
Specification<Product> deleted = SoftDeleteHelper.isDeleted(Product.class);
List<Product> archived = repository.findAll(deleted);
```

Generated SQL:
```sql
SELECT * FROM products WHERE deleted = true
```

```java
// Combine with other Specifications
Specification<Product> active = SoftDeleteHelper.isNotDeleted(Product.class)
    .and((root, query, cb) -> cb.equal(root.get("status"), "ACTIVE"));
List<Product> products = repository.findAll(active);
```

## Using QuerySpec

```java
// Build QuerySpec with soft delete filter
QuerySpec<Product> qs = SoftDeleteHelper.notDeletedQuery(Product.class);
qs.eq(Product::getCategory, "Electronics");
List<Product> products = repository.findAll(qs.toSpecification());
```

Generated SQL:
```sql
SELECT * FROM products WHERE deleted = false AND category = 'Electronics'
```

## Utility Methods

```java
// Find the soft delete field name (cached, returns null if none)
String fieldName = SoftDeleteHelper.findSoftDeleteField(Product.class);

// Check if an entity instance is soft-deleted
boolean isDeleted = SoftDeleteHelper.isSoftDeleted(Product.class, product);
```

## Auto-Filter Configuration

Enable automatic soft delete filtering in `application.yml`:

```yaml
myjpa-plus:
  soft-delete:
    auto-filter: true  # Default: true
```

## @IgnoreSoftDelete

Use `@IgnoreSoftDelete` to skip auto-filtering on specific methods or entire types:

```java
// Skip on a specific repository method
@IgnoreSoftDelete
@Query("SELECT p FROM Product p WHERE p.id = :id")
Optional<Product> findByIdIncludingDeleted(@Param("id") Long id);

// Skip on an entire repository
@IgnoreSoftDelete
public interface ArchiveRepository extends MyJpaRepository<Product, Long> {
    // All queries in this repository include soft-deleted entities
}
```

Generated SQL:
```sql
SELECT * FROM products WHERE id = ?
-- Note: no deleted = false condition, includes deleted records
```

## SoftDeleteFilterBean

Use `SoftDeleteFilterBean` for programmatic control:

```java
@Autowired
private SoftDeleteFilterBean filterBean;

// Apply soft delete filter to any Specification
Specification<Product> spec = ...;
Specification<Product> filtered = filterBean.apply(spec, Product.class);

// Check if entity has soft delete field
boolean hasSoftDelete = filterBean.hasSoftDeleteField(Product.class);

// Pre-register entity for caching
filterBean.registerEntity(Product.class);
```

## SoftDeleteBulkExecutor

For batch soft-delete operations:

```java
// Soft-delete all entities (with row-count protection)
int affected = SoftDeleteBulkExecutor.softDeleteAll(em, User.class, true);
```

Generated SQL:
```sql
UPDATE users SET deleted = true WHERE deleted = false
```

```java
// Soft-delete with custom max rows (default: 10000)
int affected = SoftDeleteBulkExecutor.softDeleteAll(em, User.class, true, 5000);

// Soft-delete by IDs
int affected = SoftDeleteBulkExecutor.softDeleteByIds(em, User.class, List.of(1L, 2L, 3L));
```

Generated SQL:
```sql
UPDATE users SET deleted = true WHERE id IN (1, 2, 3) AND deleted = false
```

::: warning Row-Count Protection
`softDeleteAll()` checks `TransactionSynchronizationManager.isActualTransactionActive()` before executing. Without an active transaction, it throws an exception to prevent un-rollable data loss.
:::

## SoftDeleteContext (Virtual Thread Support)

For virtual thread (Java 21+) scenarios:

```java
// Using withIgnore -- recommended for virtual threads
List<User> allUsers = SoftDeleteContext.withIgnore(() -> repository.findAll());

// Using withIgnore with return value
Optional<User> user = SoftDeleteContext.withIgnore(() -> repository.findById(id));

// Manual push/pop (legacy approach, still supported)
SoftDeleteContext.pushIgnore();
try {
    List<User> all = repository.findAll();
} finally {
    SoftDeleteContext.popIgnore();
}

// Async boundary support — capture context before spawning a virtual thread
int savedIgnoreCount = SoftDeleteContext.captureAndResetForAsync();
try {
    // In another thread (e.g., virtual thread)
    List<User> all = repository.findAll();  // respects original ignore state
} finally {
    SoftDeleteContext.restoreForAsync(savedIgnoreCount);
}
```

Generated SQL (soft-delete filtering temporarily disabled):
```sql
SELECT * FROM users
-- Note: no deleted = false condition, includes all records
```

