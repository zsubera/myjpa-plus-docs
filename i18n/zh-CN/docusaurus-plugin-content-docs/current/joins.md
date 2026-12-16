---
sidebar_position: 1
title: 关联查询
---

# 关联查询

MyJpa-Plus 提供流式 API 来构建带类型安全条件的 JOIN 查询。

## 基本 JOIN

```java
// INNER JOIN 带条件
List<User> users = userRepository.findAll(
    new QuerySpec<User>()
        .join(User::getDepartment, j -> j
            .eq(Department::getName, "Engineering"))
        .toSpecification()
);
```

生成的 SQL：
```sql
SELECT u.* FROM users u
INNER JOIN departments d ON u.department_id = d.id
WHERE d.name = 'Engineering'
```

## LEFT JOIN

```java
// LEFT JOIN - 包含没有部门的用户
List<User> users = userRepository.findAll(
    new QuerySpec<User>()
        .leftJoin(User::getDepartment, j -> j
            .or(o -> o
                .eq(Department::getName, "Engineering")
                .isNull(Department::getName)))
        .toSpecification()
);
```

生成的 SQL：
```sql
SELECT u.* FROM users u
LEFT JOIN departments d ON u.department_id = d.id
WHERE d.name = 'Engineering' OR d.name IS NULL
```

## FETCH JOIN

急切加载关联关系，避免 N+1 查询：

```java
// FETCH JOIN
List<User> users = userRepository.findAll(
    new QuerySpec<User>()
        .fetchJoin(User::getDepartment)
        .toSpecification()
);
```

生成的 SQL：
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

生成的 SQL：
```sql
SELECT u.*, d.* FROM users u
LEFT JOIN departments d ON u.department_id = d.id
```

## JOIN 中的多条件

```java
List<User> users = userRepository.findAll(
    new QuerySpec<User>()
        .join(User::getDepartment, j -> j
            .eq(Department::getName, "Engineering")
            .gt(Department::getLevel, 3))
        .toSpecification()
);
```

生成的 SQL：
```sql
SELECT u.* FROM users u
INNER JOIN departments d ON u.department_id = d.id
WHERE d.name = 'Engineering' AND d.level > 3
```

## JOIN 与 OR 分组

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

生成的 SQL：
```sql
SELECT u.* FROM users u
INNER JOIN departments d ON u.department_id = d.id
WHERE d.name = 'Engineering' OR d.name = 'Product'
```

## 多个 JOIN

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

生成的 SQL：
```sql
SELECT o.* FROM orders o
INNER JOIN customers c ON o.customer_id = c.id
INNER JOIN products p ON o.product_id = p.id
WHERE c.country = 'CN' AND p.category = 'Electronics'
```

## 类型安全关联路径（GraphPath，v1.3.12+）

`GraphPath` 用方法引用而非字符串描述关联路径，自动生成 JOIN，并校验每一层属性确实属于当前实体，拼错在编译期就报错：

```java
GraphPath<SysRole, String> namePath = GraphPath.of(SysRole.class)
    .then(SysRole::getRoleMenus, SysRoleMenu.class)  // Set<SysRoleMenu> → 元素类型 SysRoleMenu（转为 JOIN）
    .then(SysRoleMenu::getName);    // 最后一段 = 条件字段

s.where(namePath, "仪表盘");        // JOIN role_menus ... WHERE role_menus.name = '仪表盘'
s.whereLike(namePath, "%管理%");
```

- 除最后一段外，每段都转为 INNER JOIN；**最后一段作为条件字段**，挂在最深一层 JOIN 内。
- 集合属性请用双参 `then(attr, 元素类型.class)` 显式声明元素类型，后续链式类型才能继续推导（单参 `then` 对集合属性在编译期得到 `Set<...>`，无法继续链式调用）。
- `thenAll(A::getB, B::getC)` 一次追加多层。
- `attributePath()`、`segments()`、`rootType()`、`currentType()` 可检视路径信息。

## 手动 API（旧式）

如果你更喜欢显式的 begin/end 调用：

```java
QuerySpec<User> qs = new QuerySpec<>();
JoinGroup<User, Department> jg = qs.join(User::getDepartment);
jg.eq(Department::getName, "Engineering");
jg.endJoin();
```

生成的 SQL：
```sql
SELECT u.* FROM users u
INNER JOIN departments d ON u.department_id = d.id
WHERE d.name = 'Engineering'
```

## JOIN 缓存

MyJpa-Plus 自动按字段路径缓存 JOIN。如果你多次 JOIN 同一个字段，只会生成一个 SQL JOIN：

```java
// 两个条件使用同一个 JOIN
new QuerySpec<User>()
    .join(User::getDepartment, j -> j.eq(Department::getName, "Engineering"))
    .join(User::getDepartment, j -> j.gt(Department::getLevel, 3))
    .toSpecification()
```

生成的 SQL：
```sql
SELECT u.* FROM users u
INNER JOIN departments d ON u.department_id = d.id
WHERE d.name = 'Engineering' AND d.level > 3
```

