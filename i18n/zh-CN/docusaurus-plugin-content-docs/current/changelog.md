---
sidebar_position: 1
title: 更新日志
---

# 更新日志

所有显著变更均记录在本文件中。格式基于 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.1.0/)，
版本号遵循 [语义化版本](https://semver.org/lang/zh-CN/)。

## [1.3.12] - 2026-12-15

> 本版本包含两部分：① 2026-12-14 在 jcc-platform 项目实战中发现并已合入源码、但未记录的改动（此前版本号停留在 1.3.11）；② 字段加密链路的启动校验与加固。

### 新增

- **`EncryptionStartupValidator`（启动期加密校验，fail-fast）** —— 由 `MyJpaPlusAutoConfiguration` 通过 `@Import` 注册：
  - 扫描实体（含 `@Embeddable`）：`@Encrypt` 字段缺少 `@Convert(converter = EncryptConverter.class)` 时**阻止启动**，避免字段静默明文入库（`myjpa-plus.encrypt.fail-on-wiring-error=false` 可降级为 ERROR 日志）
  - 实体使用了加密字段时调用 `EncryptConverter.verifyEncryptionReady()` 校验密钥可用性，失败**阻止启动**
  - 仅在实体确实使用加密字段时生效，未使用加密的项目不受影响；关闭：`myjpa-plus.encrypt.validate-on-startup=false`
- **`EncryptConverter.verifyEncryptionReady()`** —— fail-fast 校验：密钥存在/长度合法 + 加解密往返一致
  - 与 `warmUpKeyCacheSync()` 区分：后者保持"失败只记 WARN、不抛异常"的原有语义（javadoc 已注明不能用于 fail-fast）
- **`EncryptConverter.MIN_CIPHERTEXT_LENGTH`（43）与 `requiredColumnLength(int)`** —— 密文最小长度常量与列宽估算公式 `3 + 4*ceil((明文字节数 + 28) / 3)`
- **`MyJpaPlusProperties.Encrypt`** —— `myjpa-plus.encrypt.validate-on-startup`（默认 true）、`myjpa-plus.encrypt.fail-on-wiring-error`（默认 true）
- **`EntityColumnConsistencyChecker` 加密字段列检查** —— 加密字段列必须可空；列宽 &lt; 43 告警（写入必然 Data too long），&lt; 64 提示建议 ≥ 128
- **1.3.12 批次（源码已随本版本发布，补记）**
  - `DefaultMyJpaRepository(Class<T>, EntityManager)` 便捷构造器
  - `MyJpaTemplate` / `MyJpaTemplateOperations` 新增 `findOne(Class, QuerySpec, EntityGraphHelper)` 重载
  - `EntityColumnConsistencyChecker` 启动期实体字段 vs 数据库列校验（`myjpa-plus.schema-validation.enabled` / `max-warnings`）
  - `GraphPath` 类型安全关联路径、`EntityGraphHelper` Lambda 便捷入口

### 修复

- **`EncryptConverter.convertToEntityAttribute("")` 抛 `encrypted data too short (0 bytes)`** —— 历史库里明文空串（未加密时代遗留）会让读取实体直接崩溃；现在空串原样返回 `""`（`null` 仍返回 `null`）
- **1.3.12 批次（源码已随本版本发布，补记）**
  - 软删除方言探测失败：事务内 `em.unwrap(Connection)` 抛异常且未显式配置方言时会误判为 PostgreSQL，生成双引号标识符导致 MySQL 语法错 —— 新增 `detectFromDialectObject()`（读取 `JdbcEnvironment.getDialect()`，事务内可用）；`detectFromConnection` 增加 JDBC URL 前缀判断
  - `delete(entity)` 对游离实体抛 `Removing a detached instance` —— 改为先 `contains` 判断，游离时按 id 查回受管实例，不存在则幂等返回

### 变更

- `@Encrypt`、`EncryptConverter` javadoc 与 README 的用法示例补齐 `@Convert(converter = EncryptConverter.class)`（此前示例只写 `@Encrypt`，照抄会导致明文入库）
- `@Encrypt` javadoc 补充：标记注解不启用转换器、密文长度与列宽要求

## [1.3.11] - 2026-07-20

### 变更
- **删除 `asDto()`** — 移除 `QuerySpec.asDto()` 和 `getProjectionDtoClass()`，投影目标类型改由方法参数决定
- **类型安全的投影查询** — `MyJpaRepository` 新增 `<R> List<R> find(Class<R> resultType, Consumer<QuerySpec<T>> config)` 和 `<R> List<R> find(Class<R> resultType, Specification<T> spec)` 方法；`MyJpaTemplate` 新增 `<T, R> List<R> find(Class<T> entityClass, Class<R> resultType, QuerySpec<T> spec)` 重载
- **投影查询强制走 `find()`** — `DefaultMyJpaRepository.findAll(spec)` 在投影模式下抛出 `UnsupportedOperationException`，引导用户使用 `find(Tuple.class, spec)` 或 `find(Dto.class, spec)`
- **`MyJpaTemplate.find(Class, QuerySpec)` 返回类型修正** — 返回 `List<Tuple>` 而非 `List<T>`
- **移除旧代码生成模块** — 删除 `com.zsubera.jpa.codegen.EntityCodeGenerator`，代码生成功能迁移至独立 Maven 插件项目 `myjpa-plus-maven-plugin`
- **SampledEvictionCache.setMaxSize() 初始化保护** — 新增 `initialized` 标志，缓存初始化后调用 `setMaxSize()` 会记录警告日志和堆栈跟踪，防止运行时意外调用导致数据丢失

### 新增
- **SoftDeleteBulkExecutor 软删除乐观锁检查** — 新增 `softDeleteByIdsWithVersionCheck(em, entityClass, ids, expectedVersion)` 方法，支持可选的 `@Version` 乐观锁检查；当提供 `expectedVersion` 时，WHERE 子句包含版本条件，版本不匹配时抛出 `OptimisticLockException`
- **EncryptionKeyManager Spring Environment 生产检测** — 新增 `setSpringProductionEnvironment(Boolean)` 方法，由自动配置注入 Spring `Environment` 的 active profiles，解决仅通过 `application.yml` 配置 `spring.profiles.active=prod` 时无法检测生产环境的问题
- **EncryptionKeyManager PBKDF2 迭代次数运行时保护** — 新增 `keysInUse` 标志，密钥首次派生后禁止更改 PBKDF2 迭代次数，防止运行时更改导致现有密文无法解密
- **DeleteSpec.executeAsSoftDeleteInTransaction** — 新增事务管理方法，包装软删除操作以自动管理事务，修复在非事务上下文中调用时抛出 `TransactionRequiredException` 的问题

### 修复
- **JoinGroup.or(Consumer) 单消费者 OR 语义错误** — `JoinGroup.or(Consumer)` 单消费者变体未将 lambda 内部条件包装在 AndNode 中，导致链式调用的条件被 OR 而非 AND 组合。修复：单消费者变体与多消费者变体保持一致，将 lambda 内部条件包装在 AndNode 中
- **QueryBuildHelper.executeCountQuery() 软删除过滤不一致** — 当 `GlobalConfigHolder.getConfig()` 返回 null 时，count 查询忽略软删除过滤（`autoFilterEnabled=false`），而 `MyJpaTemplate.shouldApplySoftDeleteFilter()` 返回 true（`cfg == null` 时默认开启）。修复：count 查询与数据查询保持一致的软删除过滤逻辑
- **硬删除路径 EntityModifiedEvent affectedRows 不准确** — `deleteAll()`、`deleteAllInBatch()` 硬删除路径发布事件时硬编码 `affectedRows=1`，`deleteAllById()`、`deleteAll(Iterable)`、`deleteInBatch()` 硬删除路径使用输入列表大小而非实际删除行数。修复：所有硬删除路径改用 CriteriaDelete 批量操作并捕获 `executeUpdate()` 返回值，确保事件发布准确的 affectedRows 计数
- **RedisCacheAdapter.putAll() TTL &lt;= 0 时仍缓存条目** — `putAll()` 在 `defaultTtlSeconds <= 0` 时使用无过期时间的 `set()` 存储条目，导致 Redis 中永久积累过期数据。修复：`ttlSeconds <= 0` 时直接返回，与 `put()` 方法行为一致
- **AbstractBulkOperationSpec.rollbackOrMarkRollbackOnly() Spring 双重回滚** — 在 Spring 管理的事务中直接调用 `tx.rollback()` 后，Spring 的 `processRollback()` 会再次尝试回滚，抛出 `IllegalStateException("Not valid without active transaction")` 并丢失原始异常信息。修复：优先检测 Spring 事务并使用 `setRollbackOnly()`，仅在非 Spring 事务中使用 `tx.rollback()`
- **DefaultMyJpaRepository.findById/existsById/findAllById 复合主键不兼容** — 对 `@IdClass` 实体，`EntityClassResolver.resolveIdFieldName()` 仅返回第一个 `@Id` 字段名，导致 `cb.equal(root.get(firstIdFieldName), id)` 将单列与 `@IdClass` 实例比较，类型不匹配抛出异常。修复：复合主键实体回退到 `entityManager.find()` + 手动软删除检查
- **PostgresDialect.buildUpsertSql() 缺少空列检查** — 单行 UPSERT 路径未检查 `insertColumns` 是否为空，当实体仅有 `@GeneratedValue` 的 `@Id` 字段时生成无效 SQL `INSERT INTO t () VALUES ()`。修复：添加与 MySQL 方言一致的空列检查
- **SoftDeleteBulkExecutor.resolveTimestampColumn() 未验证字段存在性** — 原生 SQL 路径在 `deletedTimestampField` 引用不存在的字段时，会通过 `camelToSnake()` 生成引用不存在列的 SQL，导致运行时 SQL 异常。而 Criteria API 路径会优雅忽略。修复：添加字段存在性检查，不存在时返回 null 跳过时间戳列
- **PredicateHelper.validateRange() 未检查 end 值的 Infinity/NaN** — 同类型路径仅检查 `start` 值的 Infinity/NaN，`end` 值的 Infinity/NaN 会通过验证并生成无效 SQL。修复：对 Double 和 Float 类型同时检查 start 和 end 值
- **CoalesceUpsertTransformer COALESCE 回退列名未引用** — `new Column(col.getColumnName())` 创建的 Column 对象丢失引号元数据，保留字列名（如 `order`）生成无效 SQL。修复：复用原始 Column 对象保留引号
- **Oracle/SqlServer MERGE ON 子句引用不存在的源列** — 当冲突列不在 insertColumns 中时，MERGE ON 子句引用 `source."conflict_col"` 导致数据库报错。修复：将缺失的冲突列以 NULL 值添加到源子查询
- **softDeleteByIdsWithVersionCheck() 部分成功静默** — 批量软删除部分 ID 版本不匹配时，仅返回成功计数而不抛异常或记录警告，调用方无法识别哪些 ID 未被删除。修复：添加警告日志
- **QueryProjectionSupport 投影 count 查询忽略 GROUP BY** — 当投影查询包含 `groupBy()` 时，`executeCountQuery()` 传入 null CriteriaQuery 避免 GROUP BY 副作用，导致 `totalElements` 返回原始行数而非分组数。修复：检测 GROUP BY 存在时执行数据查询并在 Java 中计数分组数
- **EncryptionKeyManager 旧密文多密钥切换不可解密** — 从单密钥切换到多密钥配置后，无 `vN:` 前缀的旧密文因版本为 "default" 无法匹配任何条目而抛出不明确的异常。修复：为 "default" 版本提供明确的迁移指引异常消息
- **DialectDetector JDBC URL 检查可被主机名欺骗** — `contains("postgresql")` 匹配整个 URL 字符串，主机名包含关键词时误判方言（如 `jdbc:mysql://postgresql-replica.internal:3306/mydb`）。修复：改为匹配 JDBC 子协议 `:postgresql:` 等
- **CteSpec setParameter() 与内部参数名冲突** — 用户可调用 `setParameter("_cte_0_param_0", value)` 覆盖 `asSafe()` 生成的内部参数值。修复：禁止以 `_cte_` 开头的参数名
- **Spec-based 操作缺失 EntityModifiedEvent 发布** — `MyJpaRepository` 接口默认方法和 `DefaultMyJpaRepository` 覆写方法中，`update(Consumer)`、`delete(Consumer)`、`merge(Consumer)`、`execute(UpdateSpec)`、`execute(DeleteSpec)`、`execute(MergeSpec)` 六个 spec-based 操作在成功变更后（`affected > 0`）发布 `EntityModifiedEvent`，修复应用级缓存（Redis、Caffeine QueryCacheManager、CacheAdapter）在这些操作后未失效导致脏数据的问题
- **BatchSaveTemplate.isDefaultPrimitiveValue() Float/Double 缺失** — 添加 `Float` 和 `Double` 零值检查，修复 `@Id float/double` 类型实体被错误识别为已存在的问题
- **MergeSpec 不必要的 em.flush()** — 移除 `doBatchSingleRow` 和 `doBatchMultiRow` 中的 `em.flush()` 调用，修复 AUTO_CLEAR 模式下意外持久化无关脏数据的问题
- **DeleteSpec.executeAsSoftDelete() 双重软删除过滤器** — 移除手动添加的软删除守卫谓词，因为 `buildPredicates()` 已经处理，修复 WHERE 子句中冗余的 `deleted = FALSE` 条件
- **DefaultMyJpaRepository.delete() 软删除事务管理** — 软删除路径现在使用 `executeAsSoftDeleteInTransaction()` 包装，修复在非事务上下文中调用时抛出 `TransactionRequiredException` 的问题
- **GlobalConfigHolder.getConfig() 重验证失败循环** — 重验证失败时将 `cachedBeanVerifyTime` 设置为当前时间而非 0，避免立即重试导致警告日志风暴
- **EncryptionKeyManager 非单调时钟** — `getKeyVersion()` 改用 `System.nanoTime()` 替代 `System.currentTimeMillis()`，修复 NTP 同步可能导致的缓存过期异常
- **QueryCacheManager.computeIfAbsent() 幽灵条目** — 在 `addToPrefixIndex` 之前检查 `cache.getIfPresent(key) != null`，避免创建幽灵条目
- **MergeSpec.executeBatchInSeparateTransactions 无限制** — 添加 `resolveMaxBulkOperationRows()` 检查，修复批量 UPSERT 操作不遵守最大行数限制的问题
- **MyJpaTemplate.publishEntityModifiedEvent 多类缓存驱逐** — 为所有不同的实体类发布事件而非仅第一个元素的类，修复混合类型批量保存时缓存驱逐不完整的问题
- **MergeSpec.executeSingleBatchInTransaction() em.flush() 持久化无关脏实体** — 移除 `tx.commit()` 前的 `em.flush()` 调用，修复首次批量 UPSERT 时将调用方持久化上下文中无关脏实体意外持久化的问题
- **EntityFieldExtractor.resolveColumnName() boolean 字段列名解析错误** — 添加 `isXxx()` getter 回退，修复属性访问模式下 `@Column` 注解在 `isActive()` getter 上时列名解析为 snake_case 而非注解值的问题
- **SoftDeleteHelper.doResolveColumnName() 缺少标识符校验和 boolean getter** — 在 camelToSnake 回退路径添加 `IdentifierValidator.validateColumnName()` 调用，并添加 boolean 字段的 `isXxx()` getter 回退，与 `doResolveIdColumnName()` 保持一致

### 迁移
- `asDto()` 已删除，需替换为 `find()` 的 `resultType` 参数
  ```java
  // 之前
  repo.findAll(new QuerySpec<User>().select(User::getName).asDto(NameDto.class));
  // 之后
  repo.find(NameDto.class, s -> s.select(User::getName));
  ```
- `findAll(spec)` 不再支持投影模式，需改用 `find()`:
  ```java
  // 之前
  repo.findAll(new QuerySpec<User>().select(User::getName));
  // 之后
  repo.find(Tuple.class, s -> s.select(User::getName));
  ```

## [1.3.1] - 2026-07-14

### 新增
- **持久化上下文策略** — `AbstractBulkOperationSpec.persistenceStrategy()` 和 `MergeSpec.persistenceStrategy()` 支持 `PersistenceContextStrategy.DEFER_TO_CALLER`，允许调用者管理批量操作后的 flush/clear；默认保持 `AUTO_CLEAR` 以向后兼容
- **线程安全的批量更新/删除限制** — 增强了行限制检查的线程安全性，修复了并发下限制绕过的缺陷

### 变更
- **Caffeine 缓存统一** — 所有手写缓存实现替换为 Caffeine，消除了约 1000 行手动缓存代码
  - `SampledEvictionCache`：内部实现从 ConcurrentHashMap + 采样淘汰变更为 Caffeine（13 个以上引用）
  - `QueryCacheManager`：从 847 行手写代码降至约 300 行 Caffeine 实现
  - `EncryptionKeyManager`：密钥缓存从 ConcurrentHashMap + RWLock + 手动 LRU 变更为 Caffeine
  - `DialectDetector`：方言缓存从 ConcurrentHashMap + 手动淘汰变更为 Caffeine
  - `QueryMetricsCollector`：指标存储从 ConcurrentHashMap + 手动淘汰变更为 Caffeine
  - 13 个 `ConcurrentReferenceHashMap` 弱引用缓存替换为 `Caffeine.newBuilder().weakKeys()`
  - 移除了 `EncryptionKeyManager` 中的 `ReentrantReadWriteLock` 和手动 LRU 淘汰
- **CteSpec UNION SELECT 检测移除** — 移除了 UNION SELECT / UNION ALL SELECT 注入检测模式；它们在非递归和递归 CTE 中是合法语法（如 `WITH cte AS (SELECT 1 UNION ALL SELECT 2)`），导致误报
- **BulkTransactionHelper 清理时机** — `em.clear()` 移至 `tx.commit()` 之后，修复了新事务中提交后 L1 缓存丢失的问题
- **CacheEvictionHelper Hibernate 检测** — 添加了 `hibernateSessionClass.isInstance()` 空安全检查，防止非 Hibernate 环境中的 `ClassCastException`

### 修复
- **EncryptConverter Cipher 池 RuntimeException 泄漏** — `cipher.init()` 抛出 RuntimeException 时 Cipher 未归还池中；添加了 `cipherReturned` 标志确保所有异常路径都能归还
- **DefaultMyJpaRepository 批量操作忽略 AUTO_FILTER_OVERRIDE** — `update()` 和 `delete()` 默认方法现在委托给 `shouldApplySoftDeleteFilter()`
- **SoftDeleteHelper.isSoftDeleted NPE** — 在弱引用缓存重建时添加了防御性空检查
- **SoftDeleteBulkExecutor 计数查询** — 修复了布尔类型软删除实体的有效行计数
- **SoftDeleteHelper.clearCaches 方言缓存** — 添加了 `cachedDialect = null` 清理以支持上下文切换
- **DeleteSpec.executeAsSoftDelete 行限制** — COUNT 查询现在包含软删除过滤以准确匹配
- **DeleteSpec JTA 回滚** — 在 JTA 环境的 `rollback()` 前添加了 `IllegalStateException` 捕获
- **executeCountQuery 缺少 AUTO_FILTER_OVERRIDE** — 修复了分页计数查询未检查 ThreadLocal 的问题
- **批量保存异常处理和缓存清理** — 修复了批量保存失败时缓存未清理的问题
- **Condition 节点空值处理** — 修复了不一致的空值处理，增加了 71 个测试覆盖
- **批量操作安全漏洞** — 修复了 SQL 注入和行限制绕过问题
- **批量操作重复行处理** — 修复了基于游标的批处理中由于不稳定排序导致的重复处理问题
- **17 项正确性修复** — 涵盖数据完整性、并发安全、安全漏洞和崩溃风险
- **EntityManagerHelper 多数据源竞态条件** — 修复了并发注册竞态
- **SQL 标识符引用** — 修复了标识符引用和多数据源支持

### 优化
- **查询性能和加密转换器** — 优化了多个组件的性能和线程安全性
- **批量保存模板版本处理** — 修复了版本方法处理和安全警告日志

## [1.3.0] - 2026-07-04

### 新增
- **executeWithCallbacks** — `MergeSpec.executeWithCallbacks(em)` 先 flush 持久化上下文触发 JPA 生命周期回调后再执行原生 UPSERT
- **多行 UPSERT 批处理** — `MergeSpec.executeBatch()` 自动使用 `INSERT INTO ... VALUES (...), (...) ON CONFLICT ...` 多行语法（MySQL/PostgreSQL），方言不支持时回退逐行
- **supportsBatchUpsert()** — `DialectStrategy` 新增能力检测方法，`MergeSpec` 改用能力检查而非 try-catch
- **SoftDeleteBulkExecutor** — 从 `SoftDeleteHelper` 提取批量软删除操作（~450 行），Helper 降至 ~740 行，保留所有公共 API 委托保持向后兼容
- **查询 Lambda 便捷重载** — `MyJpaRepository` 和 `MyJpaTemplate` 新增 `Consumer<QuerySpec<T>>` Lambda 重载，无需 `new QuerySpec<>()`
  - `findAll(consumer)`, `findOne(consumer)`, `count(consumer)`, `exists(consumer)`
  - `MyJpaTemplate` 同步新增对应 Lambda 重载
- **QuerySpec.of() 工厂方法** — 新增 `QuerySpec.of(consumer)` 静态工厂方法，将 3 行创建代码简化为 1 行
- **虚拟线程兼容性** — `SoftDeleteContext` 和 `DefaultMyJpaRepository` 完全兼容 Java 21+ 虚拟线程
  - 新增 `withIgnore(Runnable)` 和 `withIgnore(Supplier)` 便捷方法，自动管理生命周期
  - 虚拟线程隔离性验证测试
- **UPSERT 方言扩展** — `MergeSpec` 支持 4 种数据库方言
  - 新增 `OracleDialect`（`MERGE INTO ... USING ... ON ... WHEN MATCHED/NOT MATCHED`）
  - 新增 `SqlServerDialect`（`[方括号]` 转义 + `MERGE INTO`）
  - `DialectDetector` 默认注册 postgresql、mysql、oracle、sqlserver 四种方言
  - 新增 `removeDialect()` 运行时移除方言方法
- **聚合查询工具类** — 新增 `QueryAggregates` 提供独立的 `count`/`sum`/`avg`/`max`/`min` 聚合表达式工厂方法
- **softDeleteAll 行数保护** — `SoftDeleteHelper.softDeleteAll()` 新增 `maxRows` 参数，默认最多更新 10000 行
- **multiLike 嵌套字段校验** — `multiLike(keyword, "address.city")` 现在对每段调用 `IdentifierValidator.validateColumnName()` 进行安全校验
- **EncryptConverter 事务清理** — 新增 `registerTransactionCleanupIfNeeded()`，在事务中自动注册 `afterCompletion` 回调清理 Cipher ThreadLocal
- **CacheAdapter SPI** — 新增可插拔缓存适配器接口，支持注入 Redis/Caffeine 等分布式缓存
  - 新增 `CacheAdapter` 接口、`DisabledCacheAdapter` 无操作实现
  - `QueryCacheManager` 实现 `CacheAdapter`（向后兼容）
  - `MyJpaTemplate` 内部使用 `CacheAdapter`，新增 `setCacheAdapter()`/`getCacheAdapter()`
- **Java 模块系统兼容性** — 完整的 `--add-opens` 修复指引
- **Op.resolve() 策略模式** — `Op` 枚举作为谓词构建的唯一真实来源

### 优化
- **EncryptionKeyManager LRU 缓存淘汰** — 密钥缓存从 FIFO 改为 LRU 策略
- **SlowQueryDataSourceProxy 移除冗余锁** — 直接使用 `SampledEvictionCache.computeIfAbsent()` 的原子性保证线程安全
- **QuerySpec 拆分** — 从 1265 行拆分为 887 行 + 7 个辅助类
- **Deprecated API 清理** — 移除 11 个废弃方法
- **QuerySpec.copy() 性能优化** — 空条件树使用快速路径，跳过深拷贝

### 修复
- **EncryptConverter Cipher 对象池泄漏** — 修复加密/解密失败路径中 Cipher 对象未归还到对象池的问题
- **BulkOperationTemplate 迭代计数** — 修复失败批次 iteration 双重递增问题
- **MergeSpec 事务管理** — 提取 `safeRollback()` 方法消除重复的 rollback 逻辑
- **QuerySpec.copy() 深拷贝** — 修复浅拷贝导致嵌套条件共享可变状态的问题
- **NodeResolver LEFT JOIN 软删除过滤位置** — 软删除条件从 WHERE 子句移至 ON 子句
- **EncryptConverter GCM Cipher 生命周期** — 移除 ThreadLocal Cipher 缓存，每次操作新建实例（JDK-8201324）
- **CacheKeyBuilder 递归深度保护** — 添加 128 层递归深度限制
- 另有 20+ 项缺陷修复（详见源码 CHANGELOG.md）

## [1.2.0] - 2026-06-12

### 新增
- **UPSERT/MERGE 支持** — `MergeSpec` 构建器，支持 PostgreSQL `ON CONFLICT`、MySQL `ON DUPLICATE KEY`、H2 `MERGE`
- **CTE 支持** — `CteSpec` 支持普通和递归 Common Table Expression
- **SQL 慢查询监控** — `SqlSlowQueryInterceptor` + `myjpa-plus.monitoring` 配置
- **字段加密** — `@Encrypt` 注解 + `EncryptConverter`（AES/GCM，随机 IV）
- **字段脱敏** — `@Mask` 注解 + `MaskSerializer`（Jackson，支持 PHONE/EMAIL/ID_CARD/NAME）
- **乐观锁自动重试** — `@RetryOnOptimisticLock` 注解，指数退避
- **查询结果缓存** — `QueryCacheManager`，TTL 过期策略
- **数据库函数调用** — `func(field, functionName, comparisonOp, value)` 条件方法
- **Case-insensitive 字符串查询** — `eqIgnoreCase`、`neIgnoreCase`、`likeIgnoreCase`
- **多字段 LIKE 搜索** — `multiLike(keyword, "field1", "field2")` 支持字符串字段名
- **String 类型软删除** — 支持 `@SoftDelete` 注解的 String 类型 deletedValue

### 变更
- **移除 H2 数据库支持** — 测试统一使用 MySQL
- **移除 BaseEntity 类** — 审计字段改用 Spring Data JPA `AuditingEntityListener`
- **重构实体字段提取和方言检测**
- **重构批量操作模板** — 优化事务管理和内存控制
- **重构条件构建器接口** — 拆分为 8 个子接口

### 修复
- **not() 语义一致性** — 修复否定条件组的语义问题
- **缓存驱逐** — 修复批量操作中的缓存驱逐问题
- **LIKE 通配符转义** — 修复 `likeSafe()` 的通配符转义问题
- **null 校验统一** — 统一条件方法的 null 校验逻辑

## [1.1.0] - 2026-05-31

### 新增
- **枚举转换支持** — `@CodeEnum` + `@CodeEnumValue` 注解解决 Hibernate 6 枚举映射问题
  - 支持 CHAR(1) 存储枚举编码（如 '0'、'1'、'M'、'F'）
  - 支持 int、long、String 类型的 code 字段
  - 无需创建转换器类，只需在枚举和实体字段上添加注解
- **multiLike 支持字符串字段名** — `multiLike(keyword, "field1", "field2")` 适用于动态字段名场景
- **软删除 Integer 类型支持** — `@SoftDelete(deletedIntValue = 1)` 支持用整数值标记删除状态
- **MyJpaTemplate.count() 方法** — 新增便捷的计数方法
- **聚合函数 API** — 新增聚合查询功能

### 变更
- `ConditionBuilder` 添加 `notBetween` 和 `likeIgnoreCase` 的条件变体
- `SubQuerySpec` 和 `AbstractBulkOperationSpec` 添加更多条件便捷方法
- 优化 `LambdaUtils` 缓存驱逐策略，使用 CAS 操作避免竞态条件
- 优化 `InClauseBuilder` 批次处理，避免内存泄漏

### 修复
- 修复 EXISTS 子查询关联限制，支持从 Join 路径关联
- 修复 `MyJpaTemplate.findAllStream` 废弃策略
- 修复 `DefaultMyJpaRepository.deleteById` 方法，正确处理软删除实体

## [1.0.0] - 2026-05-28

### 破坏性变更
- `DeleteSpec` 现在要求显式 WHERE 条件
- 修复 `resolveOr()` 空分组语义

### 新增
- `eqIgnoreCase` / `likeIgnoreCase` — 不区分大小写的字符串条件
- `groupBy(SFunction...)` — GROUP BY 子句支持
- `having(BiFunction)` — HAVING 子句
- `not(Consumer)` — 否定条件组
- `startsWith` / `endsWith` / `contains` — 便捷 LIKE 方法
- Consumer 模式：`or(Consumer)` / `join(field, Consumer)` / `leftJoin(field, Consumer)`
- Spring Boot 自动配置
- `ProjectionSpec` — DTO 投影查询
- `MyJpaTemplate` 流式 API 和批量操作
- `EntityGraphHelper` — 动态 JPA EntityGraph 构建器
- `PageableHelper` — QuerySpec/Pageable 排序集成

### 修复
- `SubQuerySpec` 条件不再互相覆盖
- `SoftDeleteHelper.findSoftDeleteField()` 竞态条件修复

## [0.0.2] - 2026-05-28

### 新增
- **批量操作 LIMIT 支持** — `executeWithMaxRows()` 方法
- **大型 IN 子句处理** — 自动拆分超过数据库参数限制的 IN 子句
- **GroupBy + Having 支持** — `groupBy(SFunction...)` 和 `having(BiFunction)`
- **SubQuerySpec 关联** — `correlate(root)` 支持子查询关联
- **Spring Boot 自动配置** — 自动注册 `MyJpaTemplate` 和相关组件

## [0.0.1] - 2026-05-26

### 初始发布
- 基于 Lambda API 的类型安全 JPA `Specification` 构建器
- `QuerySpec<T>`：eq, ne, gt, ge, lt, le, like, notLike, in, notIn, between, isNull, isNotNull
- JOIN 支持：`join()`、`leftJoin()` 配合 `JoinGroup`
- OR 分组：`or()` 配合 `OrGroup`
- EXISTS 子查询配合 `SubQuerySpec`
- 通过 `multiLike` 实现多字段 LIKE 搜索
- 针对 Hibernate 延迟代理的 Jackson 序列化器

