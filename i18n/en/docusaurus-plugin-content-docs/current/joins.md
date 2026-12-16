---
sidebar_position: 1
title: Join Queries
---

# Join Queries

MyJpa-Plus provides a fluent API for building type-safe JOIN queries with conditions.

## Basic JOIN

```java
// INNER JOIN with condition
List<User> users = userRepository.findAll(
    new QuerySpec<User>()
        .join(User::getDepartment, j -> j
            .eq(Department::getName, "Engineering"))
        .toSpecification()
);
```

Generated SQL:
```sql
SELECT u.* FROM users u
INNER JOIN departments d ON u.department_id = d.id
WHERE d.name = 'Engineering'
```

## LEFT JOIN

```java
// LEFT JOIN - includes users without departments
List<User> users = userRepository.findAll(
    new QuerySpec<User>()
        .leftJoin(User::getDepartment, j -> j
            .or(o -> o
                .eq(Department::getName, "Engineering")
                .isNull(Department::getName)))
        .toSpecification()
);
```

Generated SQL:
```sql
SELECT u.* FROM users u
LEFT JOIN departments d ON u.department_id = d.id
WHERE d.name = 'Engineering' OR d.name IS NULL
```

## FETCH JOIN

Eagerly load associations to avoid N+1 queries:

```java
// FETCH JOIN
List<User> users = userRepository.findAll(
    new QuerySpec<User>()
        .fetchJoin(User::getDepartment)
        .toSpecification()
);
```

Generated SQL:
```sql
SELECT u.*, d.* FROM users u
INNER JOIN departments d ON u.department_id = d.id
```

```java
// LEFT FETCH JOIN
List<User> users = userRepository.findAll(
    new QuerySpec<User>()
        .leftFetchJoin(User::getDepartment)
        .toSpecification()
);
```

Generated SQL:
```sql
SELECT u.*, d.* FROM users u
LEFT JOIN departments d ON u.department_id = d.id
```

## Multiple Conditions in JOIN

```java
List<User> users = userRepository.findAll(
    new QuerySpec<User>()
        .join(User::getDepartment, j -> j
            .eq(Department::getName, "Engineering")
            .gt(Department::getLevel, 3))
        .toSpecification()
);
```

Generated SQL:
```sql
SELECT u.* FROM users u
INNER JOIN departments d ON u.department_id = d.id
WHERE d.name = 'Engineering' AND d.level > 3
```

## JOIN with OR Groups

```java
List<User> users = userRepository.findAll(
    new QuerySpec<User>()
        .join(User::getDepartment, j -> j
            .or(or -> or
                .eq(Department::getName, "Engineering")
                .eq(Department::getName, "Product")))
        .toSpecification()
);
```

Generated SQL:
```sql
SELECT u.* FROM users u
INNER JOIN departments d ON u.department_id = d.id
WHERE d.name = 'Engineering' OR d.name = 'Product'
```

## Multiple JOINs

```java
List<Order> orders = orderRepository.findAll(
    new QuerySpec<Order>()
        .join(Order::getCustomer, j -> j
            .eq(Customer::getCountry, "CN"))
        .join(Order::getProduct, j -> j
            .eq(Product::getCategory, "Electronics"))
        .toSpecification()
);
```

Generated SQL:
```sql
SELECT o.* FROM orders o
INNER JOIN customers c ON o.customer_id = c.id
INNER JOIN products p ON o.product_id = p.id
WHERE c.country = 'CN' AND p.category = 'Electronics'
```

## Type-Safe Relation Paths (GraphPath, v1.3.12+)

`GraphPath` describes a relation path with method references instead of strings, generates JOINs automatically and validates that each attribute actually belongs to the entity at that level (a wrong entity is a compile error):

```java
GraphPath<SysRole, String> namePath = GraphPath.of(SysRole.class)
    .then(SysRole::getRoleMenus, SysRoleMenu.class)  // Set<SysRoleMenu> → element type SysRoleMenu (becomes a JOIN)
    .then(SysRoleMenu::getName);    // last segment = condition field

s.where(namePath, "Dashboard");     // JOIN role_menus ... WHERE role_menus.name = 'Dashboard'
s.whereLike(namePath, "%admin%");
```

- Every segment except the last becomes an INNER JOIN; the **last segment is the condition field** on the deepest joined entity.
- For collection-valued attributes use the two-arg `then(attr, ElementClass.class)` so the element type is declared and later segments stay type-safe (a single-arg `then` gives `Set<...>` at compile time and cannot be chained further).
- `thenAll(A::getB, B::getC)` appends multiple levels in one call.
- `attributePath()`, `segments()`, `rootType()`, `currentType()` inspect the path.

## Manual API (Legacy)

If you prefer explicit begin/end calls:

```java
QuerySpec<User> qs = new QuerySpec<>();
JoinGroup<User, Department> jg = qs.join(User::getDepartment);
jg.eq(Department::getName, "Engineering");
jg.endJoin();
```

## JOIN Caching

MyJpa-Plus automatically caches JOINs by field path. If you JOIN the same field multiple times, only one SQL JOIN is generated:

```java
// Two conditions using the same JOIN
new QuerySpec<User>()
    .join(User::getDepartment, j -> j.eq(Department::getName, "Engineering"))
    .join(User::getDepartment, j -> j.gt(Department::getLevel, 3))
    .toSpecification()
// Generates: SELECT ... FROM user u INNER JOIN department d ON ... WHERE d.name = ? AND d.level > ?
```

