---
sidebar_position: 1
title: Projection Queries
---

# Projection Queries

Projection queries let you select specific fields instead of loading entire entities. Use `QuerySpec.select()` to choose fields.

:::info
Projection queries return `Tuple` or DTO objects (not entities). `QuerySpec.select()` switches the spec into projection mode; projection-mode specs must go through `find(...)` (since 1.3.11 `findAll(...)` rejects them and `asDto()` was removed).

- `MyJpaRepository.find(Class<R> resultType, Consumer<QuerySpec<T>> config)` -> `List<R>` (Tuple, DTO/Record, or the entity class itself)
- `MyJpaTemplate.find(Class<T> entityClass, QuerySpec<T> spec)` -> `List<Tuple>`
- `MyJpaTemplate.find(Class<T> entityClass, Class<R> resultType, QuerySpec<T> spec)` -> `List<R>`
:::

## Basic Usage

### Tuple Projection

**Option 1 (recommended): via `MyJpaTemplate`**
```java
@Autowired
private MyJpaTemplate template;

public List<Tuple> getUserNames() {
    QuerySpec<User> spec = new QuerySpec<User>()
        .select(User::getName, User::getEmail)
        .eq(User::getStatus, "ACTIVE");
    return template.find(User.class, spec);
}
```

**Option 2: via `MyJpaRepository` — `find(resultType, ...)`, no casting**
```java
public interface UserRepository extends MyJpaRepository<User, Long> {
}

List<Tuple> results = repository.find(Tuple.class, s -> s
    .select(User::getName, User::getEmail)
    .eq(User::getStatus, "ACTIVE"));
```

Generated SQL:
```sql
SELECT name, email FROM users WHERE status = 'ACTIVE'
```

### DTO Constructor Projection

Pass the DTO/Record class as `resultType` — constructor parameters are matched to the selected fields by **name**:

**Option 1 (recommended): via `MyJpaTemplate`**
```java
public record UserSummary(String name, String email) {}

QuerySpec<User> spec = new QuerySpec<User>()
    .select(User::getName, User::getEmail)
    .eq(User::getStatus, "ACTIVE");

List<UserSummary> results = template.find(User.class, UserSummary.class, spec);
```

**Option 2: via `MyJpaRepository`**
```java
List<UserSummary> results = repository.find(UserSummary.class, s -> s
    .select(User::getName, User::getEmail)
    .eq(User::getStatus, "ACTIVE"));
```

Generated SQL:
```sql
SELECT name, email FROM users WHERE status = 'ACTIVE'
```

## WHERE Conditions

Add conditions directly on the `QuerySpec`:

```java
QuerySpec<User> spec = new QuerySpec<User>()
    .select(User::getName, User::getAge)
    .eq(User::getStatus, "ACTIVE")
    .gt(User::getAge, 18)
    .orderByAsc(User::getName);

List<Tuple> results = template.find(User.class, spec);
```

Generated SQL:
```sql
SELECT name, age FROM users WHERE status = 'ACTIVE' AND age > 18 ORDER BY name ASC
```

## JOIN Support

```java
QuerySpec<User> spec = new QuerySpec<User>()
    .select(User::getName)
    .select(Department::getName)  // field from joined entity
    .join(User::getDepartment, j -> j
        .eq(Department::getActive, true))
    .eq(User::getStatus, "ACTIVE");

List<Tuple> results = template.find(User.class, spec);
```

Generated SQL:
```sql
SELECT u.name, d.name
FROM users u
INNER JOIN departments d ON u.department_id = d.id
WHERE d.active = true AND u.status = 'ACTIVE'
```

### LEFT JOIN

```java
QuerySpec<User> spec = new QuerySpec<User>()
    .select(User::getName)
    .leftJoin(User::getDepartment, j -> j
        .eq(Department::getActive, true))
    .eq(User::getStatus, "ACTIVE");
```

Generated SQL:
```sql
SELECT u.name
FROM users u
LEFT JOIN departments d ON u.department_id = d.id
WHERE d.active = true AND u.status = 'ACTIVE'
```

## DISTINCT

```java
QuerySpec<User> spec = new QuerySpec<User>()
    .select(User::getDepartment)
    .distinct();
```

Generated SQL:
```sql
SELECT DISTINCT department FROM users
```

## Aggregate Functions

### COUNT

```java
QuerySpec<User> spec = new QuerySpec<User>()
    .select(QuerySpec.count());

List<Tuple> results = template.find(User.class, spec);
```

Generated SQL:
```sql
SELECT COUNT(*) FROM users
```

### COUNT(DISTINCT)

```java
QuerySpec<User> spec = new QuerySpec<User>()
    .select(User::getDepartment)
    .select(QuerySpec.countDistinct())
    .groupBy(User::getDepartment);
```

Generated SQL:
```sql
SELECT department, COUNT(DISTINCT department) FROM users GROUP BY department
```

### SUM, AVG, MAX, MIN

```java
QuerySpec<Order> spec = new QuerySpec<Order>()
    .select(Order::getCustomerId)
    .select(QuerySpec.sum(Order::getAmount))
    .select(QuerySpec.avg(Order::getAmount))
    .select(QuerySpec.max(Order::getAmount))
    .select(QuerySpec.min(Order::getAmount))
    .groupBy(Order::getCustomerId);
```

Generated SQL:
```sql
SELECT customer_id, SUM(amount), AVG(amount), MAX(amount), MIN(amount)
FROM orders
GROUP BY customer_id
```

### GROUP BY with HAVING

```java
QuerySpec<Order> spec = new QuerySpec<Order>()
    .select(Order::getCustomerId)
    .select(QuerySpec.count())
    .groupBy(Order::getCustomerId)
    .having((root, cb) -> cb.greaterThan(cb.count(root), 5L));
```

Generated SQL:
```sql
SELECT customer_id, COUNT(*)
FROM orders
GROUP BY customer_id
HAVING COUNT(*) > 5
```

### Combined Aggregates with Fields

When mixing aggregate and non-aggregate fields, include all non-aggregate fields in `groupBy()`:

```java
QuerySpec<Order> spec = new QuerySpec<Order>()
    .select(Order::getCustomerId, Order::getStatus)
    .select(QuerySpec.count())
    .select(QuerySpec.sum(Order::getAmount))
    .groupBy(Order::getCustomerId, Order::getStatus)
    .having((root, cb) -> cb.greaterThan(cb.count(root), 3L))
    .orderByDesc(Order::getCustomerId);
```

Generated SQL:
```sql
SELECT customer_id, status, COUNT(*), SUM(amount)
FROM orders
GROUP BY customer_id, status
HAVING COUNT(*) > 3
ORDER BY customer_id DESC
```

## Custom Column Aliases

Use `selectAs()` to override the default column name:

```java
QuerySpec<User> spec = new QuerySpec<User>()
    .selectAs(User::getName, "fullName")
    .selectAs(User::getCreatedAt, "joinDate")
    .eq(User::getStatus, "ACTIVE");

List<Tuple> results = template.find(User.class, spec);
```

Generated SQL:
```sql
SELECT name AS fullName, created_at AS joinDate FROM users WHERE status = 'ACTIVE'
```

## DTO Name Matching

Constructor parameters are matched by **name** rather than position. Use Java records or compile with `-parameters` for automatic matching:

```java
// Record — component names auto-match field names
public record UserSummary(String name, String email, Integer age) {}

QuerySpec<User> spec = new QuerySpec<User>()
    .select(User::getAge)     // matched to "age"
    .select(User::getName)    // matched to "name"
    .select(User::getEmail);  // matched to "email" — order doesn't matter!

List<UserSummary> results = template.find(User.class, UserSummary.class, spec);
```

Generated SQL:
```sql
SELECT age, name, email FROM users
```

For regular classes, add `-parameters` to javac:

```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-compiler-plugin</artifactId>
    <configuration>
        <parameters>true</parameters>
    </configuration>
</plugin>
```

## Pagination

Projection pagination is provided by `MyJpaTemplate.projectionPage(...)` and returns a `Page<Tuple>`. `MyJpaRepository` has no paged projection method — `findAll(spec, pageable)` rejects projection-mode specs since 1.3.11:

```java
QuerySpec<User> spec = new QuerySpec<User>()
    .select(User::getName, User::getEmail)
    .eq(User::getStatus, "ACTIVE");

Page<Tuple> page = template.projectionPage(User.class, spec, PageRequest.of(0, 20));
```

Generated SQL:
```sql
-- Count query
SELECT COUNT(*) FROM users WHERE status = 'ACTIVE'

-- Data query
SELECT name, email FROM users WHERE status = 'ACTIVE' LIMIT 20 OFFSET 0
```

## Sorting

```java
QuerySpec<User> spec = new QuerySpec<User>()
    .select(User::getName, User::getCreatedAt)
    .orderByAsc(User::getName)
    .orderByDesc(User::getCreatedAt);
```

Generated SQL:
```sql
SELECT name, created_at FROM users ORDER BY name ASC, created_at DESC
```

## Soft Delete Filter

Soft delete filtering is applied automatically for `@SoftDelete` entities when using `MyJpaTemplate`:

```java
QuerySpec<User> spec = new QuerySpec<User>()
    .select(User::getName)
    .eq(User::getStatus, "ACTIVE");

List<Tuple> results = template.find(User.class, spec);
```

Generated SQL (with @SoftDelete on `deleted` field):
```sql
SELECT name FROM users WHERE status = 'ACTIVE' AND deleted = false
```

## Complete Example

```java
@Service
public class OrderReportService {

    @Autowired
    private MyJpaTemplate template;

    public record OrderSummary(String customerName, String productName,
                                BigDecimal amount, Instant orderDate) {}

    public List<OrderSummary> findPaidOrders(Instant startDate, Instant endDate) {
        QuerySpec<Order> spec = new QuerySpec<Order>()
            .select(Customer::getName)
            .select(Product::getName)
            .select(Order::getAmount)
            .select(Order::getCreatedAt)
            .join(Order::getCustomer, j -> j
                .eq(Customer::getCountry, "CN"))
            .join(Order::getProduct, j -> j
                .eq(Product::getCategory, "Electronics"))
            .eq(Order::getStatus, "PAID")
            .between(Order::getCreatedAt, startDate, endDate)
            .orderByDesc(Order::getCreatedAt);

        return template.find(Order.class, OrderSummary.class, spec);
    }
}
```

Generated SQL:
```sql
SELECT c.name, p.name, o.amount, o.created_at
FROM orders o
INNER JOIN customers c ON o.customer_id = c.id
INNER JOIN products p ON o.product_id = p.id
WHERE c.country = 'CN'
  AND p.category = 'Electronics'
  AND o.status = 'PAID'
  AND o.created_at BETWEEN ? AND ?
ORDER BY o.created_at DESC
```

