---
description: 本文介绍 openGauss mysqljs/mysql 连接示例的相关内容，涵盖准备工作、项目搭建、数据库操作等内容。
keywords: [openGauss, mysqljs/mysql 连接示例, MySQL兼容, 准备工作]
---

# mysqljs/mysql 连接示例

openGauss 完成 MySQL 协议兼容配置后，可以使用 Node.js 驱动 mysqljs/mysql 连接 openGauss B 兼容模式数据库。

## 准备工作

### 准备数据库和连接用户

1. 通过 gsql 连接 openGauss 数据库。

   ```bash
   gsql -d postgres -p 5432 -r
   ```

2. 创建 UTF8 编码的 B 兼容模式数据库。已有符合要求的 B 库时可以跳过该步骤。

   ```sql
   CREATE DATABASE proto_test_db DBCOMPATIBILITY 'B' ENCODING 'UTF8';
   ```

3. 在非 B 库中创建连接用户，然后切换到 B 库。

   ```sql
   CREATE USER mysql_test_db WITH PASSWORD '******';
   \c proto_test_db
   ```

4. 创建与 mysqljs 连接配置中 database 参数对应的 schema，并将其所有者设置为连接用户。在 B 库中，openGauss 的 schema 等价于 MySQL 的 database。

   ```sql
   CREATE SCHEMA mysql_test_db AUTHORIZATION mysql_test_db;
   ```

5. 为连接用户设置 MySQL native 密码。MySQL native 密码用于 MySQL 协议认证，与 openGauss 原生协议登录密码用途不同。

   ```sql
   SELECT set_native_password('mysql_test_db', '******', '');
   ```

6. mysqljs 默认按照 MySQL 的反斜杠转义规则格式化字符串。为使服务端字符串解析方式与驱动一致，为连接用户设置以下参数，并在修改后重新建立连接。

   ```sql
   ALTER USER mysql_test_db SET standard_conforming_strings TO off;
   ```

7. 确认 Dolphin 扩展已加载。

   ```sql
   SELECT extname, extversion
   FROM pg_extension
   WHERE extname = 'dolphin';
   ```

8. 退出 gsql。

   ```sql
   \q
   ```

### 配置 MySQL 协议和客户端认证

按照[配置MySQL协议兼容](./mysql_protocol_compatibility_config.md)完成 Dolphin MySQL 协议配置，并确认：

- enable_dolphin_proto 已开启；
- dolphin_server_port 已设置为未被占用的端口，例如 3308；
- dolphin.default_database_name 指向 proto_test_db；
- 监听地址、防火墙和客户端认证规则允许应用主机接入。

配置客户端认证时应使用实际客户端地址，并尽量缩小网段范围。例如：

```bash
gs_guc set -D /opt/gauss/data/dn1 \
    -h "host proto_test_db mysql_test_db 192.168.1.10/32 sha256"
gs_ctl reload -D /opt/gauss/data/dn1
```

> [!NOTE]说明
> 数据目录和实例管理命令需要根据实际部署方式调整。请勿在生产环境中使用不受限制的 0.0.0.0/0 认证规则。

## 创建 Node.js 项目

以下示例使用 Node.js v24.14.1、npm 11.11.0 和 mysql 2.18.1。

```bash
mkdir mysqljs-connect-opengauss-b
cd mysqljs-connect-opengauss-b
npm init -y
npm pkg set type=commonjs
npm install --save-exact mysql@2.18.1
```

package.json 中应包含以下依赖：

```json
{
  "type": "commonjs",
  "dependencies": {
    "mysql": "2.18.1"
  }
}
```

建议提交 package-lock.json，并在持续集成环境使用 npm ci 安装精确依赖。不要提交 node_modules 目录。

项目目录可以组织为：

```text
mysqljs-connect-opengauss-b/
├── package.json
├── package-lock.json
└── mysqljs_connect_demo.js
```

## 配置连接参数

不要在源码或版本库中保存真实密码。可以通过环境变量传递连接信息。

Linux：

```bash
export OG_MYSQL_HOST=127.0.0.1
export OG_MYSQL_PORT=3308
export OG_MYSQL_DATABASE=mysql_test_db
export OG_MYSQL_USER=mysql_test_db
IFS= read -r -s -p "MySQL native password: " OG_MYSQL_PASSWORD </dev/tty
echo
export OG_MYSQL_PASSWORD
```

Windows PowerShell：

```powershell
$env:OG_MYSQL_HOST='127.0.0.1'
$env:OG_MYSQL_PORT='3308'
$env:OG_MYSQL_DATABASE='mysql_test_db'
$env:OG_MYSQL_USER='mysql_test_db'
$securePassword=Read-Host 'MySQL native password' -AsSecureString
$env:OG_MYSQL_PASSWORD=[Net.NetworkCredential]::new('', $securePassword).Password
Remove-Variable securePassword
```

## 建立连接

`mysql.createConnection()` 创建连接对象。可调用 `connection.connect()` 显式建立连接，也可在首次调用 `connection.query()` 时由驱动自动连接。以下示例显式连接，以便单独处理连接错误。

```javascript
'use strict';

const mysql = require('mysql');

const requiredVariables = [
  'OG_MYSQL_HOST',
  'OG_MYSQL_USER',
  'OG_MYSQL_PASSWORD',
  'OG_MYSQL_DATABASE',
];

const missing = requiredVariables.filter((name) => !process.env[name]);
if (missing.length > 0) {
  throw new Error(`缺少环境变量: ${missing.join(', ')}`);
}

const port = Number(process.env.OG_MYSQL_PORT || '3308');
if (!Number.isInteger(port) || port < 1 || port > 65535) {
  throw new Error('OG_MYSQL_PORT 必须是 1 到 65535 之间的整数');
}

const connection = mysql.createConnection({
  host: process.env.OG_MYSQL_HOST,
  port,
  user: process.env.OG_MYSQL_USER,
  password: process.env.OG_MYSQL_PASSWORD,
  database: process.env.OG_MYSQL_DATABASE,
  charset: 'UTF8MB4_GENERAL_CI',
  connectTimeout: 10000,
  supportBigNumbers: true,
  bigNumberStrings: true,
  dateStrings: true,
  multipleStatements: false,
});

connection.connect((error) => {
  if (error) {
    console.error(error);
    process.exitCode = 1;
    connection.destroy();
    return;
  }

  connection.query('SELECT DATABASE() AS database_name', (queryError, rows) => {
    if (queryError || rows?.[0]?.database_name !== process.env.OG_MYSQL_DATABASE) {
      console.error(queryError || new Error('连接的逻辑 database 与请求值不符'));
      process.exitCode = 1;
      connection.destroy();
      return;
    }
    console.log('连接成功，逻辑 database 已核对');
    connection.end();
  });
});
```

database 表示 B 兼容物理数据库中的业务 schema，不是 dolphin.default_database_name 指定的 openGauss 物理数据库。

## 执行数据库操作

为了便于展示资源清理和异常处理，以下示例将回调接口包装为 Promise。该包装不会把 mysqljs 变成原生 Promise 驱动。

将以下内容保存为 mysqljs_connect_demo.js：

```javascript
'use strict';

const assert = require('node:assert/strict');
const { randomBytes } = require('node:crypto');
const mysql = require('mysql');

// 本次运行专用名称；只包含安全的字母、数字和下划线。
const TABLE_NAME = `mysqljs_user_demo_${randomBytes(8).toString('hex')}`;

function required(name) {
  const value = process.env[name];
  if (!value) {
    throw new Error(`缺少环境变量: ${name}`);
  }
  return value;
}

function loadConfig() {
  const port = Number(process.env.OG_MYSQL_PORT || '3308');
  if (!Number.isInteger(port) || port < 1 || port > 65535) {
    throw new Error('OG_MYSQL_PORT 必须是 1 到 65535 之间的整数');
  }

  return {
    host: required('OG_MYSQL_HOST'),
    port,
    user: required('OG_MYSQL_USER'),
    password: required('OG_MYSQL_PASSWORD'),
    database: required('OG_MYSQL_DATABASE'),
    charset: 'UTF8MB4_GENERAL_CI',
    connectTimeout: 10000,
    supportBigNumbers: true,
    bigNumberStrings: true,
    dateStrings: true,
    multipleStatements: false,
  };
}

function connect(connection) {
  return new Promise((resolve, reject) => {
    connection.connect((error) => error ? reject(error) : resolve());
  });
}

function query(connection, sql, values = []) {
  return new Promise((resolve, reject) => {
    connection.query(sql, values, (error, results, fields) => {
      if (error) {
        reject(error);
        return;
      }
      resolve({ results, fields });
    });
  });
}

function end(connection) {
  return new Promise((resolve, reject) => {
    connection.end((error) => error ? reject(error) : resolve());
  });
}

async function main() {
  const config = loadConfig();
  const connection = mysql.createConnection(config);
  let connected = false;
  let schemaVerified = false;
  let tableCreated = false;

  try {
    await connect(connection);
    connected = true;

    const { results: databaseRows } = await query(
      connection,
      'SELECT DATABASE() AS database_name',
    );
    if (databaseRows[0]?.database_name !== config.database) {
      throw new Error(`逻辑 database 不匹配：请求 ${config.database}，实际 ${databaseRows[0]?.database_name ?? 'NULL'}`);
    }
    schemaVerified = true;
    console.log(`当前 database：${databaseRows[0].database_name}`);

    await query(connection, `
      CREATE TABLE ${TABLE_NAME} (
        id BIGINT AUTO_INCREMENT PRIMARY KEY,
        name VARCHAR(100) NOT NULL,
        balance DECIMAL(10, 2) NOT NULL,
        created_at DATETIME NOT NULL
      )
    `);
    tableCreated = true;

    const specialName = "C:\\path\\to\\file O'Brien 中文 😀";
    const { results: insertResult } = await query(
      connection,
      `INSERT INTO ${TABLE_NAME} (name, balance, created_at) VALUES (?, ?, ?)`,
      [specialName, '100.50', '2026-09-20 12:34:56'],
    );

    assert.equal(insertResult.affectedRows, 1);
    assert.ok(Number(insertResult.insertId) > 0);
    const insertedId = insertResult.insertId;
    console.log(`新增记录 id：${insertedId}`);

    const { results: insertedRows } = await query(
      connection,
      `SELECT id, name, balance, created_at FROM ${TABLE_NAME} WHERE id = ?`,
      [insertedId],
    );
    assert.equal(insertedRows.length, 1);
    assert.equal(insertedRows[0].name, specialName);
    console.log(`新增记录：${JSON.stringify(insertedRows[0])}`);

    const { results: updateResult } = await query(
      connection,
      `UPDATE ${TABLE_NAME} SET balance = ? WHERE id = ?`,
      ['110.75', insertedId],
    );
    assert.equal(updateResult.affectedRows, 1);
    console.log(`更新匹配行数：${updateResult.affectedRows}`);

    const { results: updatedRows } = await query(
      connection,
      `SELECT id, name, balance, created_at FROM ${TABLE_NAME} WHERE id = ?`,
      [insertedId],
    );
    assert.equal(updatedRows[0].balance, '110.75');
    console.log(`更新后记录：${JSON.stringify(updatedRows[0])}`);

    const { results: deleteResult } = await query(
      connection,
      `DELETE FROM ${TABLE_NAME} WHERE id = ?`,
      [insertedId],
    );
    assert.equal(deleteResult.affectedRows, 1);
    console.log(`删除行数：${deleteResult.affectedRows}`);

    const { results: remainingRows } = await query(
      connection,
      `SELECT COUNT(*) AS remaining FROM ${TABLE_NAME}`,
    );
    assert.equal(Number(remainingRows[0].remaining), 0);
    console.log(`剩余行数：${remainingRows[0].remaining}`);
  } finally {
    if (connected) {
      try {
        if (schemaVerified && tableCreated) {
          await query(connection, `DROP TABLE IF EXISTS ${TABLE_NAME}`);
        }
      } finally {
        await end(connection);
      }
    } else {
      connection.destroy();
    }
  }
}

main().catch((error) => {
  console.error({
    name: error.name,
    message: error.message,
    code: error.code,
    errno: error.errno,
    sqlState: error.sqlState,
    sqlMessage: error.sqlMessage,
  });
  process.exitCode = 1;
});
```

运行示例：

```bash
node mysqljs_connect_demo.js
```

示例输出：

```text
当前 database：mysql_test_db
新增记录 id：1
新增记录：{"id":"1","name":"C:\\path\\to\\file O'Brien 中文 😀","balance":"100.50","created_at":"2026-09-20 12:34:56"}
更新匹配行数：1
更新后记录：{"id":"1","name":"C:\\path\\to\\file O'Brien 中文 😀","balance":"110.75","created_at":"2026-09-20 12:34:56"}
删除行数：1
剩余行数：0
```

示例只应在专用测试 schema 中执行。它为每次运行生成唯一表名；仅在核对逻辑 database 且本次成功建表后，才删除自己创建的测试表。连接的 database 与请求值不符时不会执行删表。

## 使用事务

以下函数复用“执行数据库操作”中的 `query()`。调用 `insertInTransaction(connection, tableName)` 时，传入已核对 schema 的连接和已创建的表名。表结构与前面的 CRUD 示例相同。事务中的所有语句使用同一连接。

```javascript
function beginTransaction(connection) {
  return new Promise((resolve, reject) => {
    connection.beginTransaction((error) => error ? reject(error) : resolve());
  });
}

function commit(connection) {
  return new Promise((resolve, reject) => {
    connection.commit((error) => error ? reject(error) : resolve());
  });
}

function rollback(connection) {
  return new Promise((resolve, reject) => {
    connection.rollback((error) => error ? reject(error) : resolve());
  });
}

async function insertInTransaction(connection, tableName) {
  await beginTransaction(connection);
  try {
    await query(
      connection,
      'INSERT INTO ?? (name, balance, created_at) VALUES (?, ?, ?)',
      [tableName, 'transaction-user', '10.00', '2026-09-20 13:00:00'],
    );
    await commit(connection);
  } catch (error) {
    try {
      await rollback(connection);
    } catch (rollbackError) {
      connection.destroy();
      throw new AggregateError([error, rollbackError], '事务执行和回滚均失败，连接已销毁');
    }
    throw error;
  }
}
```

事务结束后再释放连接。若回滚失败，应销毁该连接，保留原始错误和回滚错误以便排查。已销毁的连接无需再归还连接池。

## 使用连接池

新建 `mysqljs_pool_demo.js`，先复制“执行数据库操作”中的 `required()` 和 `loadConfig()` 两个函数，再添加以下代码。设置连接参数后执行 `node mysqljs_pool_demo.js`。

```javascript
const mysql = require('mysql');

const pool = mysql.createPool({
  ...loadConfig(),
  connectionLimit: 4,
  waitForConnections: true,
  queueLimit: 0,
});

pool.query('SELECT DATABASE() AS database_name', (error, rows) => {
  if (error) {
    console.error(error);
    process.exitCode = 1;
  } else if (rows?.[0]?.database_name !== process.env.OG_MYSQL_DATABASE) {
    console.error(new Error('连接池的逻辑 database 与请求值不符'));
    process.exitCode = 1;
  } else {
    console.log(rows[0].database_name);
  }

  pool.end((endError) => {
    if (endError) {
      console.error(endError);
      process.exitCode = 1;
    }
  });
});
```

`pool.query()` 自动获取和释放连接。使用 `pool.getConnection()` 手动获取连接时，应在 `finally` 中释放仍可用的连接。调用 `pool.end()` 后不要继续提交查询。

## 参数格式化和安全

mysqljs 的 ? 和 ?? 占位符由客户端格式化，不是 MySQL 服务端 prepared statement：

- ? 用于值；
- ?? 用于标识符；
- 数组可以格式化为 IN 列表；
- 嵌套数组可以格式化为批量 VALUES。

```javascript
const mysql = require('mysql');

const tableName = 'mysqljs_user_demo_example';
const sql = mysql.format(
  'SELECT ?? FROM ?? WHERE id IN (?)',
  ['name', tableName, [1, 2, 3]],
);
console.log(sql);
```

先校验外部输入的类型和取值范围，再通过 `?` 传入。只接受单个值时，不要传入对象或数组。表名和列名应从允许的名称中选取，并通过 `??` 传入。

multipleStatements 默认应保持 false。只有确实需要且 SQL 完全可信时才启用该选项，否则会扩大 SQL 注入影响范围。

## 常用类型选项

| 场景 | 建议配置或处理 |
|---|---|
| BIGINT 超出 JavaScript 安全整数范围 | 设置 supportBigNumbers=true；需要全部返回字符串时再设置 bigNumberStrings=true |
| DECIMAL 精度 | 按字符串处理，避免转换为 Number 后丢失精度 |
| BLOB | 使用 Buffer 读取和写入 |
| DATE、DATETIME、TIMESTAMP | 需要保留原始文本时设置 dateStrings=true |
| 时区转换 | 使用 timezone 选项并在应用中统一时区策略 |
| NULL 与空字符串 | 分别判断，不要互相替代 |
| UTF8 多字节文本 | 连接 charset 使用 UTF8MB4_GENERAL_CI，并确保物理数据库编码为 UTF8 |

默认配置下，超出 Number.MAX_SAFE_INTEGER 的 BIGINT 可能发生精度损失。

## 错误处理

以下片段复用“建立连接”中的 `connection`。用它替换该示例中核对逻辑库成功后的 `console.log(...)` 和 `connection.end()` 两行。先确认测试 schema 中没有 `missing_table`，以便观察查询失败时的错误信息。

```javascript
connection.query('SELECT * FROM missing_table', (error) => {
  if (error) {
    console.error({
      code: error.code,
      errno: error.errno,
      sqlState: error.sqlState,
      sqlMessage: error.sqlMessage,
      fatal: error.fatal,
    });
    process.exitCode = 1;
  }
  connection.end((endError) => {
    if (endError) {
      console.error(endError);
      process.exitCode = 1;
    }
  });
});
```

应用应优先根据 code、errno 和 sqlState 分类处理错误，不要依赖完整错误文本。

连接发生 PROTOCOL_CONNECTION_LOST 后，原连接不可复用，应重新创建连接或由连接池重新获取连接。

## 注意事项

1. insertId 只表示当前 INSERT/REPLACE 响应中的插入 ID。应在插入完成后立即保存，不要从后续 UPDATE 或 DELETE 结果中读取插入 ID。

2. mysqljs 从 UPDATE OK packet 的 update-info 文本中解析 changedRows。Dolphin 当前没有返回可靠的实际变化行数，因此 changedRows 为 0 时数据也可能已经改变。需要判断实际变化时，请回读并比较数据；affectedRows 表示匹配行数，也不能替代实际变化行数。

3. MySQL 协议握手包中的版本号表示协议兼容版本。要查看 openGauss 的实际版本，请执行 `SELECT VERSION()`。

4. connection.end 会等待已排队查询完成后关闭连接；connection.destroy 会立即销毁连接。销毁后的连接不可复用。

5. 不要把真实密码写入源码、示例输出、日志或版本库。

## 常见问题

### 无法连接 MySQL 协议端口

检查 enable_dolphin_proto、dolphin_server_port、监听地址、防火墙及客户端认证规则。连接 Dolphin 时使用 MySQL 协议端口，不要误用 gsql 原生协议端口。

### 认证失败

确认已经通过 set_native_password 设置 MySQL native 密码，并且应用使用的是该密码。还需要确认认证规则中的物理数据库、用户和客户端地址正确。

### 提示 database 不存在

确认 dolphin.default_database_name 指向正确的 B 兼容物理数据库，并且其中存在与 database 参数同名的 schema。

### 单引号或反斜杠字符串写入失败

确认驱动和服务端使用相同的转义方式。使用 mysqljs 默认转义方式时，为连接用户设置 standard_conforming_strings=off，并重新建立连接。

### BIGINT 数值不精确

设置 supportBigNumbers=true。需要始终返回字符串时，同时设置 bigNumberStrings=true。

### 进程不能正常退出

确认所有连接均已调用 connection.end 或 connection.destroy，所有连接池均已调用 pool.end。

## 参考资料

- [配置MySQL协议兼容](./mysql_protocol_compatibility_config.md)
- [mysqljs/mysql 项目](https://github.com/mysqljs/mysql)
- [mysql npm 包](https://www.npmjs.com/package/mysql)
