---
sidebar_position: 1
title: 字段加密
---

# 字段加密

`@Encrypt` 注解配合 `EncryptConverter` 提供透明的 AES-GCM 字段级加密存储。

## 快速开始

### 1. 设置密钥

```bash
# 环境变量（推荐）
export MYJPA_ENCRYPT_KEY=0123456789abcdef  # 16/24/32 字节

# 或系统属性
java -Dmyjpa.encrypt.key=0123456789abcdef -jar app.jar
```

### 2. 标记实体字段

```java
@Entity
public class User {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Encrypt
    @Convert(converter = EncryptConverter.class)
    @Column(name = "phone", length = 255)
    private String phone;

    @Encrypt
    @Convert(converter = EncryptConverter.class)
    @Column(name = "id_card", length = 255)
    private String idCard;
}
```

:::warning
`@Encrypt` 只是标记注解，**本身不启用转换器**。务必同时标注 `@Convert(converter = EncryptConverter.class)`，否则字段会以明文入库。
自 v1.3.12 起，缺少 `@Convert` 会在启动校验阶段**直接阻止启动**。
:::

### 3. 自动加解密

```java
// 写入时自动加密
user.setPhone("13812341234");
userRepository.save(user);
```

生成的 SQL：
```sql
INSERT INTO users (phone, id_card) VALUES (?, ?)
-- phone 值: 'v1:Base64编码的密文'
```

```java
// 读取时自动解密
User found = userRepository.findById(id).orElseThrow();
String phone = found.getPhone();  // → "13812341234"
```

生成的 SQL：
```sql
SELECT * FROM users WHERE id = ?
-- phone 列包含加密值，由 EncryptConverter 自动解密
```

## 加密算法

- **算法**: AES/GCM/NoPadding（认证加密）
- **IV**: 每次加密使用随机 12 字节 IV
- **密钥派生**: PBKDF2WithHmacSHA256（600,000 次迭代）
- **输出格式**: `version:Base64(iv + ciphertext)`

## 密钥配置

### 环境变量（推荐）

```bash
export MYJPA_ENCRYPT_KEY=0123456789abcdef
```

### 系统属性

```bash
java -Dmyjpa.encrypt.key=0123456789abcdef -jar app.jar
```

### 密钥长度要求

- 最小 16 字节（UTF-8 编码）
- 推荐 32 字节
- 支持 16/24/32 字节

## 多版本密钥轮换

支持多版本密钥配置，格式：`v1:key1,v2:key2`

```bash
export MYJPA_ENCRYPT_KEY="v1:old_key_16_bytes!,v2:new_key_16_bytes!"
export MYJPA_ENCRYPT_KEY_VERSION=v2
```

### 在线密钥轮换

```java
// 1. 更新环境变量以添加新密钥版本
// export MYJPA_ENCRYPT_KEY="v1:old_key,v2:new_key"
// export MYJPA_ENCRYPT_KEY_VERSION=v2

// 2. 在运行时刷新密钥版本
EncryptConverter.refreshKeyVersion();

// 3. 使用新密钥重新加密现有数据
// 读取旧值（使用旧密钥解密）
User user = userRepository.findById(id).orElseThrow();
String oldValue = user.getPhone(); // 自动解密

// 使用当前密钥版本重新加密
String reEncrypted = EncryptConverter.reEncrypt(oldValue);

// 4. 批量重新加密（对所有记录进行密钥轮换）
List<User> allUsers = userRepository.findAll();
for (User u : allUsers) {
    String decrypted = u.getPhone();
    if (decrypted != null) {
        u.setPhone(EncryptConverter.reEncrypt(decrypted));
    }
}
userRepository.saveAll(allUsers);
```

生成的 SQL：
```sql
-- 第 3 步：读取旧值
SELECT * FROM users WHERE id = ?

-- 第 4 步：批量重新加密
SELECT * FROM users
-- 然后对每个用户：
UPDATE users SET phone = ? WHERE id = ?
-- phone 值：'v2:newly-encrypted-ciphertext'
```

## 调整 PBKDF2 迭代次数

根据安全/性能需求配置密钥派生迭代次数：

```java
// 增加以提高安全性（更慢的密钥派生）
EncryptConverter.setPbkdf2Iterations(1_000_000);

// 或通过配置
// myjpa-plus.query.pbkdf2-iterations=1000000
```

## 密钥验证

在应用启动时验证加密密钥配置：

```java
// 检查密钥是否正确配置
EncryptConverter.validateKeyConfiguration();

// 预热密钥缓存以提高性能
EncryptConverter.warmUpKeyCache();      // 异步
EncryptConverter.warmUpKeyCacheSync();  // 同步
```

### 启动期 fail-fast 校验（v1.3.12+）

`EncryptionStartupValidator` 由 `MyJpaPlusAutoConfiguration` 自动注册：

- 扫描 metamodel 中的全部 JPA 实体（含 `@Embeddable`）
- `@Encrypt` 字段缺少 `@Convert(converter = EncryptConverter.class)` 时**阻止启动**，杜绝字段静默明文入库
- 实体确实使用加密字段时调用 `EncryptConverter.verifyEncryptionReady()`（密钥存在/长度合法 + 加解密往返探针），失败**阻止启动**
- 未使用加密字段的项目不受影响

| 配置项 | 默认值 | 说明 |
|--------|--------|------|
| `myjpa-plus.encrypt.validate-on-startup` | `true` | 启动时校验密钥可用性；设为 `false` 可跳过（如无密钥的集成测试上下文） |
| `myjpa-plus.encrypt.fail-on-wiring-error` | `true` | `@Encrypt` 缺 `@Convert` 时阻止启动；`false` 仅记 ERROR 日志 |

## 列要求（v1.3.12+）

密文格式为 `v1:Base64(iv + ciphertext)`，总比明文长——即使明文为空也**至少 43 个字符**（`EncryptConverter.MIN_CIPHERTEXT_LENGTH`）。

- **列必须可空** —— `NOT NULL` 列在字段值为 `null` 时会失败
- **列宽至少 43** —— 否则写入必然报 `Data too long`；小于 64 会告警，建议 `varchar(128)` 及以上（推荐 `varchar(255)`）
- 用 `EncryptConverter.requiredColumnLength(明文最大字节数)` 估算所需列宽：`3 + 4 * ceil((明文字节数 + 28) / 3)`
- 启动期 `EntityColumnConsistencyChecker` 会对过窄的加密列告警

历史数据说明：`EncryptConverter.convertToEntityAttribute("")` 现在原样返回 `""`——加密启用前遗留的明文空串不再导致读取实体崩溃（`null` 仍返回 `null`）。

## 盐值管理

### 生产环境（必须配置）

```bash
export MYJPA_ENCRYPT_SALT=your_unique_salt_here
```

### 开发环境

未配置时使用固定的开发盐值，仅限开发使用。

## 虚拟线程兼容性

`EncryptConverter` 自动注册事务清理回调，防止虚拟线程（Java 21+）场景中的 Cipher ThreadLocal 内存泄漏。

## 安全说明

- 密钥通过 PBKDF2 派生，600,000 次迭代
- 每次加密使用随机 IV
- GCM 模式提供认证加密（完整性保护）
- 生产环境必须配置唯一盐值
- 不要在代码中硬编码密钥

