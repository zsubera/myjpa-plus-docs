---
sidebar_position: 1
title: Changelog
---

# Changelog

All notable changes are documented in this file. Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and versioning follows [Semantic Versioning](https://semver.org/).

## [1.3.12] - 2026-12-15

> This release has two parts: ① changes discovered while using the library in a real project (jcc-platform) on 2026-12-14, already merged into source but previously unreleased (the version had stayed at 1.3.11); ② startup validation and hardening of the field-encryption chain.

### Added

- **`EncryptionStartupValidator` (startup encryption validation, fail-fast)** — registered by `MyJpaPlusAutoConfiguration` via `@Import`:
  - Scans entities (including `@Embeddable`): if an `@Encrypt` field lacks `@Convert(converter = EncryptConverter.class)`, startup is **aborted**, preventing fields from silently being stored as plaintext (`myjpa-plus.encrypt.fail-on-wiring-error=false` downgrades this to an ERROR log)
  - When entities use encrypted fields, calls `EncryptConverter.verifyEncryptionReady()` to verify key availability; failure **aborts startup**
  - Only active when encrypted fields are actually used; projects without encryption are unaffected; disable with `myjpa-plus.encrypt.validate-on-startup=false`
- **`EncryptConverter.verifyEncryptionReady()`** — fail-fast check: key exists / length valid + encrypt-decrypt round-trip consistency
  - Different from `warmUpKeyCacheSync()`: the latter keeps its original "log WARN on failure, never throw" semantics (javadoc notes it must not be used for fail-fast)
- **`EncryptConverter.MIN_CIPHERTEXT_LENGTH` (43) and `requiredColumnLength(int)`** — minimum ciphertext length constant and column width formula `3 + 4*ceil((plaintextBytes + 28) / 3)`
- **`MyJpaPlusProperties.Encrypt`** — `myjpa-plus.encrypt.validate-on-startup` (default true), `myjpa-plus.encrypt.fail-on-wiring-error` (default true)
- **`EntityColumnConsistencyChecker` encrypted-field column checks** — encrypted columns must be nullable; width &lt; 43 is flagged (writes will inevitably fail with Data too long); width &lt; 64 suggests >= 128
- **1.3.12 batch (source was already released with this version, recorded retroactively)**
  - `DefaultMyJpaRepository(Class<T>, EntityManager)` convenience constructor
  - `MyJpaTemplate` / `MyJpaTemplateOperations` new `findOne(Class, QuerySpec, EntityGraphHelper)` overload
  - `EntityColumnConsistencyChecker` startup entity-field vs database-column validation (`myjpa-plus.schema-validation.enabled` / `max-warnings`)
  - `GraphPath` type-safe relation paths, `EntityGraphHelper` lambda conveniences

### Fixed

- **`EncryptConverter.convertToEntityAttribute("")` threw `encrypted data too short (0 bytes)`** — legacy plaintext empty strings in existing databases crashed entity reads; blank strings are now returned as `""` (`null` still returns `null`)
- **1.3.12 batch (source was already released with this version, recorded retroactively)**
  - Soft-delete dialect detection failure: when `em.unwrap(Connection)` throws inside a transaction and no dialect is explicitly configured, the dialect was misdetected as PostgreSQL, producing double-quoted identifiers and syntax errors on MySQL — added `detectFromDialectObject()` (reads `JdbcEnvironment.getDialect()`, usable inside transactions); `detectFromConnection` now also checks the JDBC URL prefix
  - `delete(entity)` threw `Removing a detached instance` for detached entities — now checks `contains` first, re-resolves the managed instance by id when detached, and returns idempotently when the row no longer exists

### Changed

- `@Encrypt` / `EncryptConverter` javadoc and README usage examples now include `@Convert(converter = EncryptConverter.class)` (examples previously only showed `@Encrypt`, which silently stores plaintext when copied)
- `@Encrypt` javadoc notes: it is a marker annotation that does not enable the converter; also documents ciphertext length and column width requirements

## [1.3.11] - 2026-07-20

### Changed
- **Removed `asDto()`** — removed `QuerySpec.asDto()` and `getProjectionDtoClass()`; the projection target type is now determined by the method parameter
- **Type-safe projection queries** — `MyJpaRepository` adds `<R> List<R> find(Class<R> resultType, Consumer<QuerySpec<T>> config)` and `<R> List<R> find(Class<R> resultType, Specification<T> spec)`; `MyJpaTemplate` adds `<T, R> List<R> find(Class<T> entityClass, Class<R> resultType, QuerySpec<T> spec)` overload
- **Projection queries must go through `find()`** — `DefaultMyJpaRepository.findAll(spec)` throws `UnsupportedOperationException` in projection mode, guiding users to `find(Tuple.class, spec)` or `find(Dto.class, spec)`
- **`MyJpaTemplate.find(Class, QuerySpec)` return type fixed** — returns `List<Tuple>` instead of `List<T>`
- **Removed legacy code generation module** — deleted `com.zsubera.jpa.codegen.EntityCodeGenerator`; code generation moved to the standalone `myjpa-plus-maven-plugin` Maven plugin project
- **`SampledEvictionCache.setMaxSize()` initialization guard** — added an `initialized` flag; calling `setMaxSize()` after cache initialization logs a warning and stack trace, preventing accidental runtime calls from losing data

### Added
- **SoftDeleteBulkExecutor optimistic-lock check** — new `softDeleteByIdsWithVersionCheck(em, entityClass, ids, expectedVersion)` method supporting an optional `@Version` check; when `expectedVersion` is provided, the WHERE clause includes the version condition and `OptimisticLockException` is thrown on mismatch
- **EncryptionKeyManager Spring Environment production detection** — new `setSpringProductionEnvironment(Boolean)` method; auto-configuration injects the Spring `Environment` active profiles, fixing production detection when `spring.profiles.active=prod` is only set in `application.yml`
- **EncryptionKeyManager PBKDF2 iteration runtime guard** — new `keysInUse` flag forbids changing PBKDF2 iterations after keys have been derived, preventing existing ciphertext from becoming undecryptable
- **DeleteSpec.executeAsSoftDeleteInTransaction** — new transaction-managing method wrapping soft-delete operations, fixing `TransactionRequiredException` when called without an active transaction

### Fixed
- **JoinGroup.or(Consumer) single-consumer OR semantics** — the single-consumer `JoinGroup.or(Consumer)` variant did not wrap lambda conditions in an AndNode, causing chained conditions to be OR-ed instead of AND-ed. Fixed: the single-consumer variant now wraps lambda conditions in an AndNode, consistent with the multi-consumer variant
- **QueryBuildHelper.executeCountQuery() soft-delete filter inconsistency** — when `GlobalConfigHolder.getConfig()` returned null, count queries ignored soft-delete filtering (`autoFilterEnabled=false`), while `MyJpaTemplate.shouldApplySoftDeleteFilter()` returned true (defaults to on when `cfg == null`). Fixed: count queries now apply the same soft-delete filter logic as data queries
- **Hard-delete path EntityModifiedEvent affectedRows inaccurate** — `deleteAll()` and `deleteAllInBatch()` hardcoded `affectedRows=1`; `deleteAllById()`, `deleteAll(Iterable)` and `deleteInBatch()` used the input list size instead of the actual deleted row count. Fixed: all hard-delete paths use CriteriaDelete bulk operations and capture the `executeUpdate()` return value so events publish accurate affectedRows
- **RedisCacheAdapter.putAll() still caches entries when TTL &lt;= 0** — `putAll()` used `set()` without expiration when `defaultTtlSeconds <= 0`, letting expired data accumulate in Redis. Fixed: return immediately when `ttlSeconds <= 0`, consistent with `put()`
- **AbstractBulkOperationSpec.rollbackOrMarkRollbackOnly() Spring double rollback** — calling `tx.rollback()` directly in a Spring-managed transaction made Spring's `processRollback()` attempt rollback again, throwing `IllegalStateException("Not valid without active transaction")` and losing the original exception. Fixed: detect Spring transactions and use `setRollbackOnly()`; only non-Spring transactions call `tx.rollback()`
- **DefaultMyJpaRepository.findById/existsById/findAllById incompatible with composite keys** — for `@IdClass` entities `EntityClassResolver.resolveIdFieldName()` returned only the first `@Id` field name, so `cb.equal(root.get(firstIdFieldName), id)` compared a single column against an `@IdClass` instance and threw. Fixed: composite-key entities fall back to `entityManager.find()` plus a manual soft-delete check
- **PostgresDialect.buildUpsertSql() missing empty-column check** — the single-row UPSERT path did not check whether `insertColumns` was empty, generating invalid SQL `INSERT INTO t () VALUES ()` when the entity only has a `@GeneratedValue` `@Id`. Fixed: added the same empty-column check as the MySQL dialect
- **SoftDeleteBulkExecutor.resolveTimestampColumn() did not validate field existence** — the native SQL path converted non-existent `deletedTimestampField` names via `camelToSnake()` into references to missing columns (runtime SQL errors), while the Criteria API path ignored them gracefully. Fixed: validate field existence and return null to skip the timestamp column
- **PredicateHelper.validateRange() did not check end value for Infinity/NaN** — only the `start` value was checked for Infinity/NaN; an `end` value of Infinity/NaN passed validation and produced invalid SQL. Fixed: validate both start and end for Double and Float
- **CoalesceUpsertTransformer COALESCE fallback column loses quoting** — `new Column(col.getColumnName())` dropped the quote metadata, producing invalid SQL for reserved-word column names (e.g. `order`). Fixed: reuse the original Column instance to preserve quoting
- **Oracle/SqlServer MERGE ON references non-existent source column** — when a conflict column was not in insertColumns, the MERGE ON clause referenced `source."conflict_col"` and the database errored. Fixed: add missing conflict columns to the source subquery with NULL values
- **softDeleteByIdsWithVersionCheck() silent partial success** — when some IDs had version mismatches, the batch only returned the success count without throwing or logging a warning. Fixed: log a warning
- **QueryProjectionSupport projection count query ignores GROUP BY** — when a projection query contained `groupBy()`, `executeCountQuery()` passed a null CriteriaQuery to avoid GROUP BY side effects, so `totalElements` returned raw row count instead of the group count. Fixed: detect GROUP BY, run the data query and count groups in Java
- **EncryptionKeyManager legacy ciphertext not decryptable after switching to multi-key config** — ciphertext without a `vN:` prefix resolved to version "default" and matched no entry, throwing an unclear exception. Fixed: provide a clear migration-guidance error message for the "default" version
- **DialectDetector JDBC URL check spoofable by hostname** — `contains("postgresql")` matched the entire URL, so a hostname containing the keyword was misdetected (e.g. `jdbc:mysql://postgresql-replica.internal:3306/mydb`). Fixed: match the JDBC subprotocol (`:postgresql:` etc.)
- **CteSpec setParameter() collides with internal parameter names** — callers could call `setParameter("_cte_0_param_0", value)` to override internal values generated by `asSafe()`. Fixed: forbid parameter names starting with `_cte_`
- **Spec-based operations missing EntityModifiedEvent publishing** — six spec-based operations in `MyJpaRepository` default methods and `DefaultMyJpaRepository` overrides — `update(Consumer)`, `delete(Consumer)`, `merge(Consumer)`, `execute(UpdateSpec)`, `execute(DeleteSpec)`, `execute(MergeSpec)` — now publish `EntityModifiedEvent` after a successful change (`affected > 0`), fixing stale data in application-level caches (Redis, Caffeine QueryCacheManager, CacheAdapter)
- **BatchSaveTemplate.isDefaultPrimitiveValue() missing Float/Double** — added zero-value checks for `Float` and `Double`, fixing `@Id float/double` entities being misidentified as existing
- **MergeSpec unnecessary em.flush()** — removed `em.flush()` calls in `doBatchSingleRow` and `doBatchMultiRow`, fixing unrelated dirty data being persisted unexpectedly in AUTO_CLEAR mode
- **DeleteSpec.executeAsSoftDelete() duplicate soft-delete filter** — removed the manually added soft-delete guard predicate since `buildPredicates()` already handles it, fixing the redundant `deleted = FALSE` condition in WHERE
- **DefaultMyJpaRepository.delete() soft-delete transaction management** — the soft-delete path is now wrapped in `executeAsSoftDeleteInTransaction()`, fixing `TransactionRequiredException` when called outside a transaction
- **GlobalConfigHolder.getConfig() re-validation failure loop** — on validation failure, `cachedBeanVerifyTime` is set to the current time instead of 0, avoiding immediate retries that flood warning logs
- **EncryptionKeyManager non-monotonic clock** — `getKeyVersion()` now uses `System.nanoTime()` instead of `System.currentTimeMillis()`, fixing cache expiry anomalies caused by NTP synchronization
- **QueryCacheManager.computeIfAbsent() ghost entries** — check `cache.getIfPresent(key) != null` before `addToPrefixIndex` to avoid creating ghost entries
- **MergeSpec.executeBatchInSeparateTransactions unlimited** — added a `resolveMaxBulkOperationRows()` check so batch UPSERT operations respect the max row limit
- **MyJpaTemplate.publishEntityModifiedEvent multi-class cache eviction** — publish events for all distinct entity classes instead of only the first element's class, fixing incomplete cache eviction for mixed-type batch saves
- **MergeSpec.executeSingleBatchInTransaction() em.flush() persists unrelated dirty entities** — removed the `em.flush()` call before `tx.commit()`, fixing unrelated dirty entities in the caller's persistence context being persisted on the first batch UPSERT
- **EntityFieldExtractor.resolveColumnName() boolean field column name resolution** — added an `isXxx()` getter fallback, fixing column names resolving to snake_case instead of the annotated value when `@Column` is on a boolean `isActive()` getter in property-access mode
- **SoftDeleteHelper.doResolveColumnName() missing identifier validation and boolean getter** — added `IdentifierValidator.validateColumnName()` on the camelToSnake fallback path, plus the boolean `isXxx()` getter fallback consistent with `doResolveIdColumnName()`

### Migration
- `asDto()` is removed — replace it with the `resultType` parameter of `find()`
  ```java
  // Before
  repo.findAll(new QuerySpec<User>().select(User::getName).asDto(NameDto.class));
  // After
  repo.find(NameDto.class, s -> s.select(User::getName));
  ```
- `findAll(spec)` no longer supports projection mode — use `find()` instead:
  ```java
  // Before
  repo.findAll(new QuerySpec<User>().select(User::getName));
  // After
  repo.find(Tuple.class, s -> s.select(User::getName));
  ```

## [1.3.1] - 2026-07-14

### Added
- **Persistence context strategy** — `AbstractBulkOperationSpec.persistenceStrategy()` and `MergeSpec.persistenceStrategy()` support `PersistenceContextStrategy.DEFER_TO_CALLER`, allowing callers to manage flush/clear after bulk operations; default remains `AUTO_CLEAR` for backward compatibility
- **Thread-safe bulk update/delete limits** — Enhanced row limit checking thread safety, fixing limit bypass under concurrency

### Changed
- **Caffeine cache unification** — All hand-written cache implementations replaced with Caffeine, eliminating ~1000 lines of manual cache code
  - `SampledEvictionCache`: internal implementation changed from ConcurrentHashMap + sampling eviction to Caffeine (13+ references)
  - `QueryCacheManager`: from 847 lines hand-written to ~300 lines Caffeine-backed
  - `EncryptionKeyManager`: key cache from ConcurrentHashMap + RWLock + manual LRU to Caffeine
  - `DialectDetector`: dialect cache from ConcurrentHashMap + manual eviction to Caffeine
  - `QueryMetricsCollector`: metrics storage from ConcurrentHashMap + manual eviction to Caffeine
  - 13 `ConcurrentReferenceHashMap` weak-reference caches replaced with `Caffeine.newBuilder().weakKeys()`
  - Removed `ReentrantReadWriteLock` and manual LRU eviction from `EncryptionKeyManager`
- **CteSpec UNION SELECT detection removed** — Removed UNION SELECT / UNION ALL SELECT injection detection patterns; they are legal syntax in non-recursive and recursive CTEs (e.g., `WITH cte AS (SELECT 1 UNION ALL SELECT 2)`) and caused false positives
- **BulkTransactionHelper clear timing** — `em.clear()` moved to after `tx.commit()`, fixing L1 cache loss after commit in new transactions
- **CacheEvictionHelper Hibernate detection** — Added `hibernateSessionClass.isInstance()` null-safe check to prevent `ClassCastException` in non-Hibernate environments

### Fixed
- **EncryptConverter Cipher pool RuntimeException leak** — Cipher not returned to pool when `cipher.init()` threw RuntimeException; added `cipherReturned` flag ensuring return on all exception paths
- **DefaultMyJpaRepository bulk operations ignore AUTO_FILTER_OVERRIDE** — `update()` and `delete()` default methods now delegate to `shouldApplySoftDeleteFilter()`
- **SoftDeleteHelper.isSoftDeleted NPE** — Added defensive null check when weak reference cache rebuilds
- **SoftDeleteBulkExecutor count query** — Fixed active row count for boolean-type soft-delete entities
- **SoftDeleteHelper.clearCaches dialect cache** — Added `cachedDialect = null` clearing for context switching
- **DeleteSpec.executeAsSoftDelete row limit** — COUNT query now includes soft-delete filter for accurate matching
- **DeleteSpec JTA rollback** — Added `IllegalStateException` catch before `rollback()` for JTA environments
- **executeCountQuery missing AUTO_FILTER_OVERRIDE** — Fixed pagination count query not checking ThreadLocal
- **Batch save exception handling and cache cleanup** — Fixed cache not cleaned on batch save failure
- **Condition node null handling** — Fixed inconsistent null handling, added 71 test coverage
- **Bulk operation security vulnerabilities** — Fixed SQL injection and row-limit bypass issues
- **Bulk operation duplicate row processing** — Fixed unstable sort leading to duplicate processing in cursor-based batches
- **17 correctness fixes** — Covering data integrity, concurrency safety, security vulnerabilities, and crash risks
- **EntityManagerHelper multi-datasource race condition** — Fixed concurrent registration race
- **SQL identifier quoting** — Fixed identifier quoting and multi-datasource support

### Optimized
- **Query performance and encrypt converter** — Optimized multiple components for performance and thread safety
- **Batch save template version handling** — Fixed version method handling and security warning logs

## [1.3.0] - 2026-07-04

### Added
- **executeWithCallbacks** — `MergeSpec.executeWithCallbacks(em)` flushes the persistence context to trigger JPA lifecycle callbacks before executing the native UPSERT
- **Multi-row UPSERT batching** — `MergeSpec.executeBatch()` automatically uses `INSERT INTO ... VALUES (...), (...) ON CONFLICT ...` multi-row syntax (MySQL/PostgreSQL), falls back to row-by-row when dialect doesn't support it
- **supportsBatchUpsert()** — `DialectStrategy` adds capability detection method; `MergeSpec` uses capability check instead of try-catch
- **SoftDeleteBulkExecutor** — Extracted bulk soft-delete operations from `SoftDeleteHelper` (~450 lines), Helper reduced to ~740 lines, all public APIs preserved via delegation for backward compatibility
- **Lambda convenience overloads** — `MyJpaRepository` and `MyJpaTemplate` add `Consumer<QuerySpec<T>>` Lambda overloads, no need for `new QuerySpec<>()`
  - `findAll(consumer)`, `findOne(consumer)`, `count(consumer)`, `exists(consumer)`
  - `MyJpaTemplate` adds corresponding Lambda overloads
- **QuerySpec.of() factory method** — `QuerySpec.of(consumer)` static factory reduces 3-line creation to 1 line
- **Virtual thread compatibility** — `SoftDeleteContext` and `DefaultMyJpaRepository` fully compatible with Java 21+ virtual threads
  - `withIgnore(Runnable)` and `withIgnore(Supplier)` convenience methods with automatic lifecycle management
  - Virtual thread isolation verification tests
- **UPSERT dialect expansion** — `MergeSpec` supports 4 database dialects
  - `OracleDialect` (`MERGE INTO ... USING ... ON ... WHEN MATCHED/NOT MATCHED`)
  - `SqlServerDialect` (`[bracket]` escaping + `MERGE INTO`)
  - `DialectDetector` registers postgresql, mysql, oracle, sqlserver by default
  - `removeDialect()` for runtime dialect removal
- **QueryAggregates** — Standalone `count`/`sum`/`avg`/`max`/`min` aggregate expression factory methods
- **softDeleteAll row protection** — `SoftDeleteHelper.softDeleteAll()` adds `maxRows` parameter, defaults to 10000 rows max
- **multiLike nested field validation** — `multiLike(keyword, "address.city")` now validates each segment via `IdentifierValidator.validateColumnName()`
- **CacheAdapter SPI** — Pluggable cache adapter interface for Redis/Caffeine/Hazelcast
  - `CacheAdapter` interface, `DisabledCacheAdapter` no-op implementation
  - `QueryCacheManager` implements `CacheAdapter` (backward compatible)
  - `MyJpaTemplate` uses `CacheAdapter` internally, adds `setCacheAdapter()`/`getCacheAdapter()`
  - `CacheInvalidationListener` accepts `CacheAdapter`
- **Java module system compatibility** — Complete `--add-opens` fix guide
- **Op.resolve() strategy pattern** — `Op` enum as single source of truth for predicate building

### Optimized
- **EncryptionKeyManager LRU cache eviction** — Key cache changed from FIFO to LRU strategy with access timestamp tracking
- **SlowQueryDataSourceProxy lock removal** — Removed `ReentrantLock`, uses `SampledEvictionCache.computeIfAbsent()` atomicity
- **QuerySpec split** — From 1265 lines to 887 lines + 7 helper classes
- **Deprecated API cleanup** — Removed 11 deprecated methods
- **QuerySpec.copy() performance** — Fast path for empty condition trees, skips deep copy

### Fixed
- **EncryptConverter Cipher pool leak** — Cipher objects returned to pool on encryption/decryption failure paths
- **BulkOperationTemplate iteration count** — Fixed double-increment in failed batch iteration
- **MergeSpec transaction management** — Extracted `safeRollback()` to unify rollback logic
- **QuerySpec.copy() deep copy** — Fixed shallow copy causing shared mutable state in nested conditions
- **NodeResolver LEFT JOIN soft-delete** — Moved soft-delete condition from WHERE to ON clause
- **EncryptConverter GCM state corruption** — Removed ThreadLocal Cipher cache, create new instance per operation (JDK-8201324)
- **CacheKeyBuilder recursion protection** — 128-level depth limit prevents StackOverflowError
- Plus 20+ additional bug fixes (see source CHANGELOG.md for full list)

## [1.2.0] - 2026-06-12

### Added
- **UPSERT/MERGE support** — `MergeSpec` builder for PostgreSQL `ON CONFLICT`, MySQL `ON DUPLICATE KEY`, H2 `MERGE`
- **CTE support** — `CteSpec` for non-recursive and recursive Common Table Expressions
- **SQL slow query monitoring** — `SqlSlowQueryInterceptor` + `myjpa-plus.monitoring` configuration
- **Field encryption** — `@Encrypt` annotation + `EncryptConverter` (AES/GCM, random IV)
- **Field masking** — `@Mask` annotation + `MaskSerializer` (Jackson, supports PHONE/EMAIL/ID_CARD/NAME)
- **Optimistic lock retry** — `@RetryOnOptimisticLock` annotation with exponential backoff
- **Query result caching** — `QueryCacheManager` with TTL expiration
- **Database function calls** — `func(field, functionName, comparisonOp, value)` condition method
- **Case-insensitive string queries** — `eqIgnoreCase`, `neIgnoreCase`, `likeIgnoreCase`
- **Multi-field LIKE search** — `multiLike(keyword, "field1", "field2")` with string field names
- **String soft delete** — `@SoftDelete` supports String type deletedValue
- **EntityManagerFactory support** — Improved `EntityManagerFactory` integration

### Changed
- **Removed H2 database support** — Tests unified on MySQL
- **Removed BaseEntity class** — Use Spring Data JPA `AuditingEntityListener` instead
- **Refactored entity field extraction and dialect detection**
- **Refactored bulk operation template** — Optimized transaction management and memory control
- **Refactored condition builder interfaces** — Split into 8 sub-interfaces

### Fixed
- **not() semantics** — Fixed negation condition group semantics
- **Cache eviction** — Fixed cache eviction in bulk operations
- **LIKE wildcard escaping** — Fixed `likeSafe()` wildcard escaping
- **null validation** — Unified condition method null validation

## [1.1.0] - 2026-05-31

### Added
- **Enum conversion support** — `@CodeEnum` + `@CodeEnumValue` annotations for Hibernate 6 enum mapping
  - CHAR(1) storage for enum codes (e.g., '0', '1', 'M', 'F')
  - Supports int, long, String code fields
  - No converter class needed
- **multiLike string field names** — `multiLike(keyword, "field1", "field2")` for dynamic field name scenarios
- **Integer soft delete** — `@SoftDelete(deletedIntValue = 1)` for integer-based delete markers
- **MyJpaTemplate.count()** — Convenience count method
- **Aggregate functions API** — New aggregate query functionality

### Changed
- `ConditionBuilder` adds `notBetween` and `likeIgnoreCase` condition variants
- `SubQuerySpec` and `AbstractBulkOperationSpec` add more condition convenience methods
- Optimized `LambdaUtils` cache eviction with CAS operations
- Optimized `InClauseBuilder` batch processing

### Fixed
- EXISTS subquery association limitation
- `MyJpaTemplate.findAllStream` deprecation strategy
- `DefaultMyJpaRepository.deleteById` for soft-deleted entities

## [1.0.0] - 2026-05-28

### Breaking Changes
- `DeleteSpec` now requires explicit WHERE conditions
- Fixed `resolveOr()` empty group semantics

### Added
- `eqIgnoreCase` / `likeIgnoreCase` — Case-insensitive string conditions
- `groupBy(SFunction...)` — GROUP BY clause support
- `having(BiFunction)` — HAVING clause for aggregate queries
- `not(Consumer)` — Negation condition groups
- `startsWith` / `endsWith` / `contains` — Convenience LIKE methods
- Consumer pattern: `or(Consumer)` / `join(field, Consumer)` / `leftJoin(field, Consumer)`
- Spring Boot auto-configuration
- `ProjectionSpec` — DTO projection queries
- `MyJpaTemplate` streaming API and batch operations
- Conditional (guarded) methods for all condition builders
- `EntityGraphHelper` — Dynamic JPA EntityGraph builder
- `PageableHelper` — QuerySpec/Pageable sort integration

### Fixed
- `SubQuerySpec` conditions no longer override each other
- Race condition in `SoftDeleteHelper.findSoftDeleteField()`

## [0.0.2] - 2026-05-28

### Added
- **Batch operation LIMIT support** — `executeWithMaxRows()` for max affected rows
- **Large IN clause handling** — Auto-split IN clauses exceeding database parameter limits
- **GroupBy + Having support** — `groupBy(SFunction...)` and `having(BiFunction)`
- **SubQuerySpec correlation** — `correlate(root)` for subquery correlation
- **Spring Boot auto-configuration** — Auto-register `MyJpaTemplate` and components

## [0.0.1] - 2026-05-26

### Initial Release
- Lambda API based type-safe JPA `Specification` builder
- `QuerySpec<T>`: eq, ne, gt, ge, lt, le, like, notLike, in, notIn, between, isNull, isNotNull
- JOIN support: `join()`, `leftJoin()` with `JoinGroup`
- OR groups: `or()` with `OrGroup`
- EXISTS subqueries with `SubQuerySpec`
- Multi-field LIKE search via `multiLike`
- Jackson serializer for Hibernate lazy proxies

