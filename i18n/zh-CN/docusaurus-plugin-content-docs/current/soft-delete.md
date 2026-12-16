---
sidebar_position: 1
title: 软删除
---

# 软删除

MyJpa-Plus 使用 `@SoftDelete` 注解提供内置的软删除支持。

## 定义软删除实体

### 基于 Boolean（最常用）

```java
@Entity
public class Product {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    private String name;
    
    @SoftDelete
    private Boolean deleted = false;
    
    // getter 和 setter...
}
```

### 基于 Enum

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

### Boolean 与 Nullable Boolean

```java
// 基本类型 boolean - WHERE deleted = false
@SoftDelete
private boolean deleted;

// 包装类型 Boolean - WHERE deleted IS NULL OR deleted = false
@SoftDelete
private Boolean deleted;
```

可空的 `Boolean` 类型允许三种状态：
- `null` 或 `false` = 未删除
- `true` = 已删除

### Integer 类型

```java
@Entity
public class AuditLog {
    @SoftDelete(deletedIntValue = 1)
    private Integer deleted = 0;
}
```

### String 类型

```java
@Entity
public class Document {
    @SoftDelete(deletedStringValue = "ARCHIVED")
    private String status = "ACTIVE";
}
```

### 删除时间戳

软删除时自动设置时间戳：

```java
@Entity
public class User {
    @SoftDelete(deletedTimestampField = "deletedAt")
    private Boolean deleted;

    private LocalDateTime deletedAt;
}
```

## 使用 MyJpaRepository

`MyJpaRepository` 接口提供内置的软删除方法：

```java
public interface ProductRepository extends MyJpaRepository<Product, Long> {
}
```

```java
// 查找所有未删除的产品
List<Product> products = repository.findNotDeletedAll();
```

生成的 SQL：
```sql
SELECT * FROM products WHERE deleted = false
```

```java
// 带条件查找未删除的实体
List<Product> products = repository.findNotDeletedAll(spec);
```

生成的 SQL：
```sql
SELECT * FROM products WHERE deleted = false AND status = 'ACTIVE'
```

```java
// 分页查找未删除的实体
Page<Product> products = repository.findNotDeletedAll(spec, pageable);
```

生成的 SQL：
```sql
-- 统计
SELECT COUNT(*) FROM products WHERE deleted = false AND status = 'ACTIVE'

-- 数据
SELECT * FROM products WHERE deleted = false AND status = 'ACTIVE' LIMIT 20 OFFSET 0
```

```java
// 查找单个未删除的实体
Optional<Product> product = repository.findNotDeletedOne(spec);
```

生成的 SQL：
```sql
SELECT * FROM products WHERE deleted = false AND status = 'ACTIVE' LIMIT 1
```

```java
// 根据 ID 查找未删除的实体
Optional<Product> product = repository.findNotDeletedById(id);
```

生成的 SQL：
```sql
SELECT * FROM products WHERE id = ? AND deleted = false
```

```java
// 统计未删除的实体数量
long count = repository.countNotDeleted();
```

生成的 SQL：
```sql
SELECT COUNT(*) FROM products WHERE deleted = false
```

## 删除行为（v1.3.12+）

### `delete(entity)` 与游离实体

`delete(entity)` 支持传入已游离的实体（例如无事务上下文中 `findById` 拿到、稍后再删）：

1. 实体仍在持久化上下文中（`entityManager.contains(entity)`）→ 直接 `remove`
2. 游离 → 按 id 查回受管实例再删除
3. 行已不存在 → 幂等返回，不抛异常

软删除路径（`UPDATE SET deleted = true`）不变；删除后会将实体 detach，避免下次 flush 用旧内存状态覆盖软删除结果。

### 原生 SQL 方言探测

软删除的批量/原生 SQL 需要数据库方言，探测顺序：

1. 系统属性 `myjpa-plus.dialect`（显式指定，最高优先级）
2. EntityManagerFactory 的 `hibernate.dialect` 属性
3. JDBC 连接元数据（`DatabaseMetaData.getDatabaseProductName`，并补充 JDBC URL 前缀如 `jdbc:mysql`）
4. Hibernate `Session.doWork` 兜底（事务内 `em.unwrap(Connection)` 抛异常时）
5. Hibernate 方言对象类名（`JdbcEnvironment.getDialect()`，事务内可用）
6. 默认 `postgresql`

瞬态探测失败（如 EntityManagerFactory 尚未就绪）**不会缓存**，下次调用会重试，避免永久锁死错误方言。v1.3.12 之前，事务内 `unwrap(Connection)` 失败可能静默锁定 `postgresql`，在 MySQL 上生成双引号标识符导致语法错误。

## 使用 SoftDeleteHelper

需要更多控制时，直接使用 `SoftDeleteHelper`：

```java
// 获取未删除实体的 Specification（缓存）
Specification<Product> notDeleted = SoftDeleteHelper.isNotDeleted(Product.class);
List<Product> products = repository.findAll(notDeleted);
```

生成的 SQL：
```sql
SELECT * FROM products WHERE deleted = false
```

```java
// 仅获取已删除的实体（缓存）
Specification<Product> deleted = SoftDeleteHelper.isDeleted(Product.class);
List<Product> archived = repository.findAll(deleted);
```

生成的 SQL：
```sql
SELECT * FROM products WHERE deleted = true
```

## 使用 QuerySpec

```java
// 构建带软删除过滤的 QuerySpec
QuerySpec<Product> qs = SoftDeleteHelper.notDeletedQuery(Product.class);
qs.eq(Product::getCategory, "Electronics");
List<Product> products = repository.findAll(qs.toSpecification());
```

生成的 SQL：
```sql
SELECT * FROM products WHERE deleted = false AND category = 'Electronics'
```

## 工具方法

```java
// 查找软删除字段名（缓存，无则返回 null）
String fieldName = SoftDeleteHelper.findSoftDeleteField(Product.class);

// 检查实体实例是否已软删除
boolean isDeleted = SoftDeleteHelper.isSoftDeleted(Product.class, product);
```

## 自动过滤配置

在 `application.yml` 中启用自动软删除过滤：

```yaml
myjpa-plus:
  soft-delete:
    auto-filter: true  # 默认：true
```

## @IgnoreSoftDelete

使用 `@IgnoreSoftDelete` 跳过特定方法或类型的自动过滤：

```java
// 跳过特定仓库方法
@IgnoreSoftDelete
@Query("SELECT p FROM Product p WHERE p.id = :id")
Optional<Product> findByIdIncludingDeleted(@Param("id") Long id);

// 跳过整个仓库
@IgnoreSoftDelete
public interface ArchiveRepository extends MyJpaRepository<Product, Long> {
    // 该仓库的所有查询都会包含已软删除的实体
}
```

生成的 SQL：
```sql
SELECT * FROM products WHERE id = ?
-- 注意：没有 deleted = false 条件，包含已删除的记录
```

## SoftDeleteBulkExecutor

批量软删除操作：

```java
// 软删除所有实体（带行数保护）
int affected = SoftDeleteBulkExecutor.softDeleteAll(em, User.class, true);
```

生成的 SQL：
```sql
UPDATE users SET deleted = true WHERE deleted = false
```

```java
// 按 ID 软删除
int affected = SoftDeleteBulkExecutor.softDeleteByIds(em, User.class, List.of(1L, 2L, 3L));
```

生成的 SQL：
```sql
UPDATE users SET deleted = true WHERE id IN (1, 2, 3) AND deleted = false
```

::: warning 行数保护
`softDeleteAll()` 在执行前会检查 `TransactionSynchronizationManager.isActualTransactionActive()`。如果没有活动事务，会抛出异常以防止不可回滚的数据丢失。
:::

## SoftDeleteFilterBean

使用 `SoftDeleteFilterBean` 进行编程式控制：

```java
@Autowired
private SoftDeleteFilterBean filterBean;

// 对任意 Specification 应用软删除过滤
Specification<Product> spec = ...;
Specification<Product> filtered = filterBean.apply(spec, Product.class);

// 检查实体是否有软删除字段
boolean hasSoftDelete = filterBean.hasSoftDeleteField(Product.class);

// 预注册实体以缓存
filterBean.registerEntity(Product.class);
```

## SoftDeleteContext（虚拟线程支持）

虚拟线程（Java 21+）场景：

```java
// 使用 withIgnore — 推荐用于虚拟线程
List<User> allUsers = SoftDeleteContext.withIgnore(() -> repository.findAll());

// 使用 withIgnore 带回返回值
Optional<User> user = SoftDeleteContext.withIgnore(() -> repository.findById(id));

// 手动 push/pop（传统方式，仍支持）
SoftDeleteContext.pushIgnore();
try {
    List<User> all = repository.findAll();
} finally {
    SoftDeleteContext.popIgnore();
}

// 异步边界支持——在创建虚拟线程前捕获上下文
int savedIgnoreCount = SoftDeleteContext.captureAndResetForAsync();
try {
    // 在另一个线程中（如虚拟线程）
    List<User> all = repository.findAll();  // 遵守原始忽略状态
} finally {
    SoftDeleteContext.restoreForAsync(savedIgnoreCount);
}
```

生成的 SQL（临时禁用软删除过滤）：
```sql
SELECT * FROM users
-- 注意：没有 deleted = false 条件，包含所有记录
```

