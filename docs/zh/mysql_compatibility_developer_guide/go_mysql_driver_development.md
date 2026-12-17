# Go-MySQL-Driver 连接示例

openGauss 完成 MySQL 协议兼容配置后，即可使用 Go 语言标准库 database/sql 配合 MySQL 驱动 Go-MySQL-Driver（github.com/go-sql-driver/mysql）连接 openGauss B 兼容模式数据库。

## 准备工作

### 准备业务表结构

1. 通过 openGauss 命令行工具 gsql 连接 openGauss 数据库

    ```bash
    gsql -d postgres -p 5432 -r
    ```

2. 切换至 MySQL 协议兼容配置的 B 库下

    ```sql
    \c proto_test_db
    ```

    > [!TIP]须知
    > B 库的编码需要是 UTF8。可用下面的语句检查，返回 `UTF8` 即可；如果是 `SQL_ASCII`，请在创建 B 库时显式指定 `ENCODING 'UTF8'`。

    ```sql
    SELECT pg_encoding_to_char(encoding) FROM pg_database WHERE datname = current_database();
    ```

3. 创建连接串中指定的 database。在 B 库下，openGauss 的 schema 等价于 MySQL 的 database

    ```sql
    CREATE SCHEMA mysql_test_db;
    ```

4. 切换 schema，并创建业务表结构

    ```sql
    SET current_schema to mysql_test_db;

    CREATE TABLE `user` (
        `id`      INT AUTO_INCREMENT PRIMARY KEY,
        `name`    VARCHAR(50)  NOT NULL COMMENT '用户名',
        `age`     INT COMMENT '年龄'
    ) DEFAULT CHARSET=utf8mb4;

    INSERT INTO `user` (`name`, `age`) VALUES
        ('张三',  18),
        ('李四',  19),
        ('王五',  20);
    ```

5. 退出 gsql 连接

    ```sql
    \q
    ```

### 准备连接用户

1. 通过 gsql 命令，重新连接 openGauss 数据库

    ```bash
    gsql -d postgres -p 5432 -r
    ```

2. 创建与业务表所在 schema 同名的用户

    ```sql
    CREATE USER mysql_test_db WITH PASSWORD '******';
    ```

    > [!TIP]须知
    > 不要在 schema 所在 B 库下创建同名用户，会创建失败。

3. 切换至 MySQL 协议兼容配置的 B 库下

    ```sql
    \c proto_test_db
    ```

4. 新用户设置 MySQL native 密码

    ```sql
    SELECT set_native_password('mysql_test_db', '******', '');
    ```

5. 修改业务表所在 schema 的所属用户

    ```sql
    alter schema mysql_test_db owner to mysql_test_db;
    ```

6. 赋予用户所有历史表的操作权限

    ```sql
    GRANT ALL ON ALL TABLES IN SCHEMA mysql_test_db to mysql_test_db;
    GRANT ALL ON ALL SEQUENCES IN SCHEMA mysql_test_db to mysql_test_db;
    ```

7. 退出 gsql 连接

    ```sql
    \q
    ```

### 配置客户端接入认证

openGauss 需配置客户端接入认证后，才允许通过指定用户远程连接数据库，否则连接会报错。配置方式如下：

```bash
gs_guc set -N all -I all -h "host all mysql_test_db 0.0.0.0/0 sha256"
# 其中 mysql_test_db 为数据库用户名，此处远程连接禁止使用“omm”用户（即数据库初始化用户）

gs_om -t restart
```

更多详细内容请参考，[配置客户端接入认证](https://docs.opengauss.org/zh/docs/latest/database_administration_guide/configuring_client_access_authentication.html)。

## Go 项目搭建

### 创建 Go 项目

创建项目目录并初始化 Go 模块，项目可以命名为 go-connect-opengauss-b。如果没有 Go 环境，请先完成安装。

```bash
mkdir go-connect-opengauss-b
cd go-connect-opengauss-b
go mod init go-connect-opengauss-b
```

### 添加依赖

在项目目录下添加 Go-MySQL-Driver 依赖：

```bash
go get github.com/go-sql-driver/mysql@v1.10.1
```

本文示例基于 Go 1.27.1、go-sql-driver/mysql v1.10.1 验证。

### 项目目录参考

```text
go-connect-opengauss-b
├── go.mod          # 模块定义与依赖版本
├── go.sum          # 依赖校验信息
└── main.go         # 示例代码
```

### 准备连接串

Go-MySQL-Driver 通过连接串（DSN）指定连接信息，格式为 `用户名:密码@tcp(主机:端口)/schema名?参数`：

```text
mysql_test_db:******@tcp(127.0.0.1:3308)/mysql_test_db?charset=utf8mb4&parseTime=true&loc=UTC&clientFoundRows=true
```

其中 3308 为 `dolphin_server_port` 配置的 MySQL 协议端口。各参数的作用：

| 参数 | 作用 |
|---|---|
| `charset=utf8mb4` | 指定连接字符集 |
| `parseTime=true` | DATE、DATETIME、TIMESTAMP 列读取为 `time.Time`；不设置时读取为字符串 |
| `loc=UTC` | `time.Time` 使用的时区。openGauss 的 TIMESTAMP 不随会话时区换算，建议统一按 UTC 存取 |
| `clientFoundRows=true` | openGauss 的 `RowsAffected()` 始终返回匹配的行数；加上该参数后，同一份代码在 MySQL 和 openGauss 上的返回值一致 |

> [!TIP]须知
> - 写入 BLOB 或 VARBINARY 时，保留默认的 `interpolateParams=false`，让驱动通过预处理语句发送参数。若需兼容 7.0.0-LTS，使用下文「写入数据」中的十六进制写法。
> - 在 7.0.0-LTS 上保留驱动默认的 `maxAllowedPacket`。设置为 `0` 后，大参数走分块传输时可能报错。相同的分块写入用例在 8.0.0-RC1 测试构建上已通过。
> - 使用 `caching_sha2_password` 的 7.0.0-LTS 用户，在数据库重启后的首次非 TLS 登录可能失败。可配置能验证服务端证书的 TLS 连接。包含认证修复的 Dolphin 构建已验证非 TLS 冷启动登录成功，本文示例使用的 `mysql_native_password` 用户不涉及这一场景。[认证修复 #2653](https://gitcode.com/opengauss/Plugin/pull/2653)

## Go 数据库操作示例

### 示例代码

创建 main.go：

```go
package main

import (
	"database/sql"
	"fmt"
	"log"

	_ "github.com/go-sql-driver/mysql"
)

// 连接串格式：用户名:密码@tcp(主机:端口)/schema名?参数
const dsn = "mysql_test_db:******@tcp(127.0.0.1:3308)/mysql_test_db?charset=utf8mb4&parseTime=true&loc=UTC&clientFoundRows=true"

// User 对应业务表 user 的一行
type User struct {
	ID   int64
	Name string
	Age  sql.NullInt64 // age 列允许为 NULL
}

func (u User) String() string {
	return fmt.Sprintf("User{id=%d, name='%s', age=%d}", u.ID, u.Name, u.Age.Int64)
}

// queryUsers 执行查询，并把结果集逐行扫描成 User
func queryUsers(db *sql.DB, query string, args ...any) ([]User, error) {
	rows, err := db.Query(query, args...)
	if err != nil {
		return nil, err
	}
	defer rows.Close()

	var users []User
	for rows.Next() {
		var u User
		if err := rows.Scan(&u.ID, &u.Name, &u.Age); err != nil {
			return nil, err
		}
		users = append(users, u)
	}
	return users, rows.Err()
}

// selectAll 查询所有用户。user 是关键字，表名用反引号括起来
func selectAll(db *sql.DB) ([]User, error) {
	return queryUsers(db, "SELECT id, name, age FROM `user` ORDER BY id")
}

// selectByName 根据用户名模糊查询
func selectByName(db *sql.DB, name string) ([]User, error) {
	return queryUsers(db, "SELECT id, name, age FROM `user` WHERE name LIKE ? ORDER BY id", "%"+name+"%")
}

// selectByID 根据 ID 查询用户
func selectByID(db *sql.DB, id int64) (User, error) {
	var u User
	err := db.QueryRow("SELECT id, name, age FROM `user` WHERE id = ?", id).Scan(&u.ID, &u.Name, &u.Age)
	return u, err
}

// insertUser 返回本次插入的自增主键，后续操作通过该主键定位记录
func insertUser(db *sql.DB, name string, age int) (int64, error) {
	res, err := db.Exec("INSERT INTO `user` (name, age) VALUES (?, ?)", name, age)
	if err != nil {
		return 0, err
	}
	return res.LastInsertId()
}

// updateUser 更新用户信息，返回更新的行数
func updateUser(db *sql.DB, id int64, name string, age int) (int64, error) {
	res, err := db.Exec("UPDATE `user` SET name = ?, age = ? WHERE id = ?", name, age, id)
	if err != nil {
		return 0, err
	}
	return res.RowsAffected()
}

// deleteByID 根据 ID 删除用户，返回删除的行数
func deleteByID(db *sql.DB, id int64) (int64, error) {
	res, err := db.Exec("DELETE FROM `user` WHERE id = ?", id)
	if err != nil {
		return 0, err
	}
	return res.RowsAffected()
}

// printAll 查询并打印所有用户
func printAll(db *sql.DB) error {
	users, err := selectAll(db)
	if err != nil {
		return err
	}
	for _, u := range users {
		fmt.Println(u)
	}
	return nil
}

func run() error {
	// sql.Open 只校验连接串格式，不会真正建立连接；用 Ping 确认数据库可以连通
	db, err := sql.Open("mysql", dsn)
	if err != nil {
		return err
	}
	defer db.Close()

	if err := db.Ping(); err != nil {
		return err
	}

	fmt.Println("=== 查询所有用户 ===")
	if err := printAll(db); err != nil {
		return err
	}

	fmt.Println("=== 新增用户 ===")
	id, err := insertUser(db, "zhaoliu", 18)
	if err != nil {
		return err
	}
	fmt.Printf("新增用户ID：%d\n", id)

	fmt.Println("=== 模糊查询用户名包含zhao的用户 ===")
	zhaoUsers, err := selectByName(db, "zhao")
	if err != nil {
		return err
	}
	for _, u := range zhaoUsers {
		fmt.Println(u)
	}

	fmt.Println("=== 更新用户信息 ===")
	updateCount, err := updateUser(db, id, "zhaoliuliuliu", 28)
	if err != nil {
		return err
	}
	fmt.Printf("更新行数：%d\n", updateCount)

	fmt.Println("=== 根据ID查询用户 ===")
	userByID, err := selectByID(db, id)
	if err != nil {
		return err
	}
	fmt.Println(userByID)

	fmt.Println("=== 删除用户 ===")
	deleteCount, err := deleteByID(db, id)
	if err != nil {
		return err
	}
	fmt.Printf("删除行数：%d\n", deleteCount)

	fmt.Println("=== 查询所有用户 ===")
	return printAll(db)
}

func main() {
	if err := run(); err != nil {
		log.Fatal(err)
	}
}
```

在项目目录下运行：

```bash
go run .
```

### 示例运行日志

```text
=== 查询所有用户 ===
User{id=1, name='张三', age=18}
User{id=2, name='李四', age=19}
User{id=3, name='王五', age=20}
=== 新增用户 ===
新增用户ID：4
=== 模糊查询用户名包含zhao的用户 ===
User{id=4, name='zhaoliu', age=18}
=== 更新用户信息 ===
更新行数：1
=== 根据ID查询用户 ===
User{id=4, name='zhaoliuliuliu', age=28}
=== 删除用户 ===
删除行数：1
=== 查询所有用户 ===
User{id=1, name='张三', age=18}
User{id=2, name='李四', age=19}
User{id=3, name='王五', age=20}
```

## 注意事项

以下各表记录 openGauss 7.0.0-LTS（build `2397a86f`）、UTF8 B 库和 go-sql-driver/mysql v1.10.1 的实测行为。使用默认 DSN 时，带参数的查询（如 `db.Query("SELECT ... WHERE id = ?", id)`）使用二进制预处理协议，直接执行的无参查询使用文本协议。

各表下方注明了 8.0.0-RC1 测试构建（主仓基线 `a7477fd8`）的复测结果。部署其他版本时，可核对主程序和 Dolphin 是否包含相应修复，再决定是否采用表中的规避方法。

### 写入数据

| 场景 | 7.0.0-LTS 上的行为 | 使用建议 |
|---|---|---|
| 参数为空字符串 `""` 或空字节数组 | 被当作 NULL：写入后存为 NULL，用在 WHERE 条件中匹配不到任何行 | SQL 中写成 `COALESCE(?, '')` |
| 用 `[]byte` 参数写 BLOB、VARBINARY 等二进制列 | 数据中的反斜杠序列被改写，在第一个 0x00 处被截断，以不完整的 UTF-8 多字节序列结尾时尾部多出字节 | 传十六进制字符串并在 SQL 中写 `UNHEX(?)`，或 Base64 编码后存入 VARCHAR 列 |

在上述 8.0.0-RC1 构建上，默认协议下的空字符串、空字节数组、反斜杠、内嵌 `0x00` 和不完整 UTF-8 结尾数据均已通过复测。

开启 `interpolateParams=true` 时，驱动会将参数拼入 SQL 文本。7.0.0-LTS 上含引号或反斜杠的参数可能报错或被改写。应用两个参考补丁后，在 BLOB 和 VARBINARY 上写入反斜杠和以不完整 UTF-8 序列结尾的数据（如 `DEADBEEF`）均可原样读回，但写入 `[]byte{1, 0, 2}` 仍报 1064。需要开启该选项时，可将二进制数据编码为十六进制字符串，再用 `UNHEX(?)` 写入。[Dolphin 补丁 #2676](https://gitcode.com/opengauss/Plugin/pull/2676) · [主仓补丁 #10087](https://gitcode.com/opengauss/openGauss-server/pull/10087) · [含零字节的复测记录 #1663](https://gitcode.com/opengauss/Plugin/issues/1663)

下面的示例在两种协议下均可使用。`COALESCE` 使空字节切片在旧构建上也按零长度值写入。

```go
// 使用 encoding/hex。t 的 id 为主键，data 为 BLOB 或 VARBINARY。
func roundTrip(db *sql.DB, id int, data []byte) ([]byte, error) {
	if _, err := db.Exec("INSERT INTO t (id, data) VALUES (?, UNHEX(COALESCE(?, '')))",
		id, hex.EncodeToString(data)); err != nil {
		return nil, err
	}
	var h string
	if err := db.QueryRow("SELECT HEX(data) FROM t WHERE id = ?", id).Scan(&h); err != nil {
		return nil, err
	}
	return hex.DecodeString(h)
}
```

### 读取数据

| 场景 | 7.0.0-LTS 上的行为 | 使用建议 |
|---|---|---|
| 带参数的查询读取 TEXT 家族、BLOB 家族、BINARY、VARBINARY 列 | 非 ASCII 字符和不可打印字节被读成转义文本（如 `\346\226\207`），以 0x00 开头的 VARBINARY 读成空 | 文本内容使用 VARCHAR（不受影响）；二进制内容使用 `SELECT HEX(col)` 读取 |
| 带参数的查询读取 TIME 列 | 负值使驱动 panic，超过 255 小时的值回绕，`00:00:00` 读成 `-00:00:00` | 使用 `CAST(col AS CHAR)` 或 `TIME_TO_SEC(col)` 读取 |
| 带参数的查询读取 BIT 列 | 读到由 '0'、'1' 组成的字符串，而不是原始字节 | 使用 BOOLEAN、TINYINT 或整数类型代替 BIT |
| 表达式列的列名 | `COUNT(*)` 的列名为 `count`，`1+1` 的列名为 `?column?` | 表达式列显式写别名 |
| `rows.ColumnTypes()` 返回的列元数据 | 所有列都报告为可空；MEDIUMINT、DECIMAL 精度、TEXT / BLOB 子类型等信息不准确 | 不依赖列元数据做判断；可空性和 DECIMAL 精度可查询 `information_schema.columns`（表名需小写） |

8.0.0-RC1 测试构建中，TEXT 和二进制列的上述读取问题已不再复现。包含 TIME 修复时，带参数查询能正确读回负值、零值和超过 255 小时的时长。包含 BIT 修复时，可将结果读入 `[]byte`，按右对齐的二进制值处理。例如 `BIT(10)` 的数值 99 对应两个字节 `00 63`。[TIME 修复 #2656](https://gitcode.com/opengauss/Plugin/pull/2656) · [BIT 修复 #2655](https://gitcode.com/opengauss/Plugin/pull/2655)

### 执行结果与错误处理

| 场景 | 7.0.0-LTS 上的行为 | 使用建议 |
|---|---|---|
| 错误码 | 与 MySQL 不同，如主键冲突和非空约束均为 20674（MySQL 为 1062、1048），语法错误为 24708，表不存在为 132，认证失败为 514，死锁为 4 | 不要照搬 MySQL 错误码；同一错误码对应多种情况时结合错误消息判断 |
| `RowsAffected()` | UPDATE 返回匹配的行数，而不是实际改变的行数；`INSERT ... ON DUPLICATE KEY UPDATE` 始终返回 1 | 连接串加 `clientFoundRows=true`；不依赖返回值区分插入和更新 |
| 带参数的语句执行报错（如主键冲突）之后 | 同一连接上不带参数的查询返回空值，且不报错 | 查询统一带参数执行，带参数的查询不受影响 |

包含执行错误处理修复时，带参数的语句报错后，同一连接可继续执行无参查询。在显式事务内，仍须按下节处理事务中止。[连接状态修复 #2657](https://gitcode.com/opengauss/Plugin/pull/2657)

### 事务

| 场景 | 7.0.0-LTS 上的行为 | 使用建议 |
|---|---|---|
| 事务内某条语句报错 | 整个事务进入中止状态，后续语句全部报错（错误码 322）；此时调用 `Commit()` 返回 nil，但事务实际已回滚 | 任何语句报错后立即 `Rollback()`；需要只撤销出错的语句时使用 SAVEPOINT |
| 隔离级别 | 默认为 READ COMMITTED（MySQL 默认为 REPEATABLE READ）；SERIALIZABLE 按 REPEATABLE READ 执行 | 需要 REPEATABLE READ 时在 `sql.TxOptions` 中显式指定 |
| 事务内执行 DDL | 可以随事务回滚（MySQL 会隐式提交） | 不依赖 DDL 的隐式提交 |

在包含 #2654 修复的构建上，对已中止的事务调用 `tx.Commit()` 会返回错误码 322，事务内的写入已回滚。应用应检查每次 `Exec` 和最终 `Commit` 的错误。若业务要求某条语句失败后仍能继续，应在执行前建立保存点，出错时先执行 `ROLLBACK TO SAVEPOINT`。[事务提交修复 #2654](https://gitcode.com/opengauss/Plugin/pull/2654)

事务的推荐写法：

```go
tx, err := db.Begin()
if err != nil {
	return err
}
if _, err := tx.Exec("INSERT INTO t (id, name) VALUES (?, ?)", id, name); err != nil {
	tx.Rollback() // 出错后立即回滚，不要继续执行其他语句后再提交
	return err
}
return tx.Commit()
```

### 其他

- 连接串中的 schema 名写错时连接不会报错，会话落在与用户同名的 schema 下。连接后可用 `SELECT DATABASE()` 确认。
- `tls=true` 会校验服务端证书，默认证书不含 IP 地址，按 IP 连接时校验失败。可按主机名连接并注册 CA 证书，测试环境可使用 `tls=skip-verify`。
- TIMESTAMP 不随会话时区（`time_zone`）换算，建议统一按 UTC 存取，时区换算在应用层完成。
- ENUM 列按字母顺序排序，而不是按定义顺序；需要按定义顺序时使用 CASE 表达式。
- `information_schema` 下的表名需要小写（如 `information_schema.columns`）。
- 通过 MySQL 协议连接时不支持游标和存储过程，详见[《MySQL 协议兼容》](https://gitcode.com/opengauss/Plugin/blob/master/docs/zh/extension_reference/dolphin_mysql_protocol_compatibility.md)。
