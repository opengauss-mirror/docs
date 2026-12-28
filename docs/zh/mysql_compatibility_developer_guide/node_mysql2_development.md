---
description: 使用 Node.js 的 mysql2 驱动连接 openGauss B 兼容模式数据库，通过连接池执行参数化查询和事务。
keywords: [openGauss, Node.js, mysql2, MySQL 协议, 连接池, 事务]
---

# node-mysql2 连接示例

本例用 mysql2 连接 openGauss，向商品表插入一条记录，将售价从 19.90 元改为 17.90 元，提交事务后按商品编号查价，最后删除这条记录。

## 准备数据库

服务端需安装 Dolphin，客户端需安装 Node.js 和 npm。如果已有可以通过 MySQL 协议访问的 B 库，且用户有权创建临时表，可直接从“安装驱动”开始。

本例使用 `shopdb` 库中的 `shop` schema。连接时要分清这两个名字。

| 配置项 | 示例值 | 用途 |
| --- | --- | --- |
| 服务端 `dolphin.default_database_name` | `shopdb` | 指定 MySQL 协议连接使用的 B 库 |
| 客户端 `database` | `shop` | 在该库中选择 schema |

### 创建数据库和用户

以数据库管理员身份，通过原生端口连接 openGauss。

```bash
gsql -d postgres -p 5432
```

在 gsql 中执行以下命令。将两个口令占位符换成实际口令。Node.js 程序连接时使用 `set_native_password` 设置的 MySQL 协议口令。

```sql
CREATE DATABASE shopdb WITH DBCOMPATIBILITY 'B' ENCODING 'UTF8';
CREATE USER shop_user WITH PASSWORD '<登录口令>';
\c shopdb
CREATE SCHEMA shop AUTHORIZATION shop_user;
SELECT set_native_password('shop_user', '<MySQL协议口令>', '');
```

### 启用 MySQL 协议

在同一会话中启用 MySQL 协议。本例使用 3308 端口。如果该端口已被占用，换一个空闲端口，并同步修改下文的 `MYSQL_PORT`。

```sql
ALTER SYSTEM SET enable_dolphin_proto TO on;
ALTER SYSTEM SET dolphin_server_port TO 3308;
\q
```

参考[配置 MySQL 协议兼容](./mysql_protocol_compatibility_config.md)，确认监听地址和客户端认证规则允许应用主机访问。

如果集群由 OM 管理，请以安装用户身份执行以下命令重启集群。

```bash
gs_om -t restart
```

如果使用 gs_ctl 管理单节点实例，请以安装用户身份执行下面的命令。将示例路径换成实例的数据目录。

```bash
export GAUSSDATA=/opt/gauss/data/dn1
gs_ctl restart -D "$GAUSSDATA"
```

### 设置默认数据库

重启后，用 gsql 连接刚创建的 B 库。

```bash
gsql -d shopdb -p 5432
```

设置默认数据库，确认 `SHOW` 的输出为 `shopdb`。

```sql
ALTER SYSTEM SET dolphin.default_database_name TO 'shopdb';
SHOW dolphin.default_database_name;
\q
```

## 安装驱动

在客户端新建项目并安装 mysql2。

```bash
mkdir shop-demo
cd shop-demo
npm init -y
npm install mysql2
```

在 Bash 中设置连接参数。示例程序和数据库在同一台主机上。远程连接时，将主机地址和端口换成客户端实际访问的地址和端口。

```bash
export MYSQL_HOST=127.0.0.1
export MYSQL_PORT=3308
export MYSQL_USER=shop_user
export MYSQL_DATABASE=shop
IFS= read -rs -p 'MySQL 协议口令：' MYSQL_PASSWORD
echo
export MYSQL_PASSWORD
```

## 使用连接池执行增删改查

将以下代码保存为 `shop.mjs`。同一事务内的语句必须使用同一个连接。这里先从池中取出连接，建一张仅对当前会话可见的临时表，操作结束后再归还连接。

```javascript
import mysql from 'mysql2/promise';

const pool = mysql.createPool({
  host: process.env.MYSQL_HOST,
  port: Number(process.env.MYSQL_PORT),
  user: process.env.MYSQL_USER,
  password: process.env.MYSQL_PASSWORD,
  database: process.env.MYSQL_DATABASE,
  connectionLimit: 5
});

let conn;
try {
  conn = await pool.getConnection();
  const [[current]] = await conn.query('SELECT DATABASE() AS db');
  console.log(`当前 schema 为 ${current.db}`);

  await conn.query(`
    CREATE TEMPORARY TABLE products (
      id INT PRIMARY KEY,
      name VARCHAR(50),
      price DECIMAL(10, 2)
    )
  `);

  const id = 1;
  await conn.beginTransaction();
  try {
    await conn.execute(
      'INSERT INTO products (id, name, price) VALUES (?, ?, ?)',
      [id, '笔记本', '19.90']
    );
    await conn.execute(
      'UPDATE products SET price = ? WHERE id = ?',
      ['17.90', id]
    );
    await conn.commit();
  } catch (err) {
    await conn.rollback();
    throw err;
  }

  const [rows] = await conn.execute(
    'SELECT name, price FROM products WHERE id = ?',
    [id]
  );
  console.log(`${rows[0].name}售价 ${rows[0].price} 元`);

  const [result] = await conn.execute('DELETE FROM products WHERE id = ?', [id]);
  console.log(`已删除 ${result.affectedRows} 条记录`);
  await conn.query('DROP TEMPORARY TABLE products');
} finally {
  conn?.release();
  await pool.end();
}
```

在 `shop-demo` 目录下运行程序。

```bash
node shop.mjs
```

提交成功后，查询到的是更新后的价格。

```text
当前 schema 为 shop
笔记本售价 17.90 元
已删除 1 条记录
```

`execute()` 使用服务端预处理语句，参数顺序与 SQL 中的 `?` 一一对应。示例中的 `DECIMAL` 默认以字符串返回，因此价格保留两位小数。

## 常见问题

### 连接被拒绝

先核对端口。本例中 gsql 连接 5432，mysql2 连接 3308。远程连接还需检查监听地址、防火墙和 `pg_hba.conf`。

### 提示 Unknown database

用 gsql 连接 `shopdb`，检查 `shop` 是否存在、`shop_user` 是否有权访问。示例中 `MYSQL_DATABASE` 应填 `shop`。

### 字符串中含引号或反斜杠时写入失败

可以像示例一样用 `execute()` 绑定参数。如果使用 `query(sql, values)`，mysql2 会在客户端转义字符串。请确认 `standard_conforming_strings` 为 `off`，且 `dolphin.sql_mode` 未启用 `NO_BACKSLASH_ESCAPES`。
