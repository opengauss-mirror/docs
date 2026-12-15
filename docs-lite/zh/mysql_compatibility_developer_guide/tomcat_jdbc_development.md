# 基于Tomcat JDBC Pool开发

本文使用 Tomcat JDBC Pool 配合 MySQL Connector/J，通过 Dolphin 的 MySQL 协议连接 openGauss B 兼容数据库，完成建表、批量写入、查询、更新、删除、事务提交与回滚。下面给出从创建空项目到运行结果的完整步骤和全部源文件。

## 准备工作

- 服务端已安装 openGauss 和与其构建匹配的 Dolphin 插件，能够使用 gsql 连接数据库。
- 客户端使用 Windows PowerShell，已安装 JDK 11 或以上、Maven 3.6.3 或以上，且 java 和 mvn 已加入 PATH。
- 本文使用 Tomcat JDBC Pool 10.1.59、MySQL Connector/J 8.0.33。连接池作为独立 Maven 依赖使用，不需要安装 Tomcat 服务器。Tomcat 10.1.x 需要 Java 11+。
- 本文以 B 数据库、schema、登录用户均为 tomcat_jdbc_test，原生协议端口为 5432，Dolphin 端口为 3308 为例。数据库和 schema 是不同层级的对象；JDBC URL 路径中的 database 对应 B 库中的 schema。

服务端初始化步骤用于专用单节点测试实例，由实例管理员在数据库操作系统用户的 Linux 终端和 gsql 中执行；客户端步骤在 Windows PowerShell 中执行。请先替换实际地址、端口、数据目录、客户端网段和密码。已有可用的 B 库、schema 和普通用户时，直接使用现有连接参数，从“创建 Maven 项目”开始，无需改动该实例的监听、默认数据库或重启配置。

### 1. 准备数据库、schema 和连接用户

以下步骤用于一个新的专用示例数据库。如果同名对象已经存在，不要重复执行 CREATE，也不要删除已有对象。原生协议端口不为 5432 时，请替换两处 gsql 命令中的端口。

先从 Linux 终端连接 postgres：

```bash
gsql -d postgres -p 5432 -r -v ON_ERROR_STOP=1
```

在 gsql 中执行以下整段 SQL。将两处 <实际强密码> 替换为同一个符合部署安全要求的密码。登录用户在 postgres 中创建，MySQL native 密码在目标 B 库中设置：

```sql
CREATE DATABASE tomcat_jdbc_test WITH DBCOMPATIBILITY 'B' ENCODING 'UTF8';
\c tomcat_jdbc_test
CREATE EXTENSION IF NOT EXISTS dolphin;
CREATE SCHEMA tomcat_jdbc_test;

\c postgres
CREATE USER tomcat_jdbc_test WITH PASSWORD '<实际强密码>';
\c tomcat_jdbc_test
SELECT set_native_password('tomcat_jdbc_test', '<实际强密码>', '');
ALTER SCHEMA tomcat_jdbc_test OWNER TO tomcat_jdbc_test;
GRANT ALL ON ALL TABLES IN SCHEMA tomcat_jdbc_test TO tomcat_jdbc_test;
GRANT ALL ON ALL SEQUENCES IN SCHEMA tomcat_jdbc_test TO tomcat_jdbc_test;

ALTER SYSTEM SET enable_dolphin_proto TO on;
ALTER SYSTEM SET dolphin_server_port TO 3308;
\q
```

### 2. 配置监听和客户端访问

回到 Linux 终端，将以下三个变量替换为该实例的数据目录、服务端实际 IP 和实际客户端网段。下面使用单节点的 gs_ctl 管理命令；在集群环境中应由管理员使用对应的集群运维流程重启。

```bash
DATA_DIR=/实际/openGauss/数据目录
SERVER_ADDRESS=192.168.84.130
CLIENT_CIDR=192.168.84.0/24

gs_guc set -D "$DATA_DIR" -c "listen_addresses='localhost,$SERVER_ADDRESS'"
gs_guc set -D "$DATA_DIR" -h "host tomcat_jdbc_test tomcat_jdbc_test $CLIENT_CIDR sha256"
gs_ctl restart -D "$DATA_DIR"
gs_ctl query -D "$DATA_DIR"
```

确认查询结果中数据库状态为 Normal，并允许实际客户端访问 TCP 3308。原生协议端口和 Dolphin 端口不能相同。

### 3. 确认 MySQL 协议配置

数据库重启完成后，在 Linux 终端重新连接目标 B 库：

```bash
gsql -d tomcat_jdbc_test -p 5432 -r -v ON_ERROR_STOP=1
```

在 gsql 中设置默认数据库并检查配置：

```sql
ALTER SYSTEM SET dolphin.default_database_name TO 'tomcat_jdbc_test';
SHOW enable_dolphin_proto;
SHOW dolphin_server_port;
SHOW dolphin.default_database_name;
SELECT extname, extversion FROM pg_extension WHERE extname = 'dolphin';
\q
```

前三项应分别为 on、3308、tomcat_jdbc_test，最后一项应查询到 dolphin 扩展及其版本。dolphin.default_database_name 用于 MySQL 协议尚未提供目标 schema 时选择默认 B 数据库；JDBC URL 路径填写该数据库内的 schema。若客户端地址、实例端口或 schema 与本文示例不同，运行时使用实际连接参数。

## 创建 Maven 项目

在客户端 Windows PowerShell 执行以下命令。java -version 的版本应满足上文要求，mvn -version 应显示 Maven 和 Java 的安装信息：

```powershell
$ErrorActionPreference = 'Stop'
java -version
if ($LASTEXITCODE -ne 0) { throw '请先安装 JDK 并配置 PATH。' }
mvn -version
if ($LASTEXITCODE -ne 0) { throw '请先安装 Maven 并配置 PATH。' }

$projectRoot = Join-Path $env:USERPROFILE 'opengauss-tomcat-jdbc-guide'
if (Test-Path -LiteralPath $projectRoot) {
    throw '项目目录已存在，请换一个新的空目录，不要覆盖已有工程。'
}
New-Item -ItemType Directory -Path $projectRoot | Out-Null
Set-Location $projectRoot
New-Item -ItemType Directory -Path 'src/main/java/org/opengauss/tomcatjdbc' -Force | Out-Null
```

项目最终目录如下：

```text
opengauss-tomcat-jdbc-guide
├── pom.xml
└── src/main/java/org/opengauss/tomcatjdbc/
    ├── TomcatJdbcDataSourceProvider.java
    └── TomcatJdbcExample.java
```

依次创建下文三个文件。每步先运行给出的 PowerShell 命令打开文件，再复制紧接其后的完整代码块到编辑器，按 Ctrl+S 以 UTF-8（无 BOM）编码保存并关闭该文件。

### 1. 创建 pom.xml

在当前 PowerShell 窗口打开 pom.xml：

```powershell
New-Item -ItemType File -Path .\pom.xml | Out-Null
notepad .\pom.xml
```

将下面的完整内容复制到 pom.xml 并保存：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
  <modelVersion>4.0.0</modelVersion>
  <groupId>org.opengauss.guide</groupId>
  <artifactId>opengauss-tomcat-jdbc-guide</artifactId>
  <version>1.0.0</version>
  <properties>
    <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    <maven.compiler.release>11</maven.compiler.release>
  </properties>
  <dependencies>
    <dependency>
      <groupId>org.apache.tomcat</groupId>
      <artifactId>tomcat-jdbc</artifactId>
      <version>10.1.59</version>
    </dependency>
    <dependency>
      <groupId>com.mysql</groupId>
      <artifactId>mysql-connector-j</artifactId>
      <version>8.0.33</version>
    </dependency>

  </dependencies>
  <build>
    <plugins>
      <plugin>
        <groupId>org.apache.maven.plugins</groupId>
        <artifactId>maven-compiler-plugin</artifactId>
        <version>3.13.0</version>
      </plugin>
      <plugin>
        <groupId>org.codehaus.mojo</groupId>
        <artifactId>exec-maven-plugin</artifactId>
        <version>3.5.0</version>
        <configuration>
          <mainClass>org.opengauss.tomcatjdbc.TomcatJdbcExample</mainClass>
        </configuration>
      </plugin>
    </plugins>
  </build>
</project>
```

### 2. 创建连接池配置类

在 PowerShell 中打开连接池配置文件：

```powershell
New-Item -ItemType File -Path .\src\main\java\org\opengauss\tomcatjdbc\TomcatJdbcDataSourceProvider.java | Out-Null
notepad .\src\main\java\org\opengauss\tomcatjdbc\TomcatJdbcDataSourceProvider.java
```

复制以下完整源码并保存。连接地址和用户名通过环境变量配置，密码在运行时输入：

```java
package org.opengauss.tomcatjdbc;

import org.apache.tomcat.jdbc.pool.DataSource;

import java.util.Map;

/** Creates a Tomcat JDBC Pool configured for the openGauss Dolphin MySQL endpoint. */
public final class TomcatJdbcDataSourceProvider {
    static final String DEFAULT_URL = "jdbc:mysql://127.0.0.1:3308/tomcat_jdbc_test"
            + "?useSSL=false&allowPublicKeyRetrieval=true&serverTimezone=UTC"
            + "&characterEncoding=UTF-8&useServerPrepStmts=true&cachePrepStmts=true"
            + "&connectTimeout=3000&socketTimeout=30000";

    private TomcatJdbcDataSourceProvider() {
    }

    public static DataSource fromEnvironment() {
        return create(System.getenv());
    }

    static DataSource create(Map<String, String> environment) {
        String password = environment.get("OPENGAUSS_MYSQL_PASSWORD");
        if (password == null || password.isEmpty()) {
            throw new IllegalArgumentException(
                    "Environment variable OPENGAUSS_MYSQL_PASSWORD must be set");
        }

        int initialSize = integer(environment, "TOMCAT_JDBC_INITIAL_SIZE", 1);
        int minIdle = integer(environment, "TOMCAT_JDBC_MIN_IDLE", 1);
        int maxIdle = integer(environment, "TOMCAT_JDBC_MAX_IDLE", 4);
        int maxActive = integer(environment, "TOMCAT_JDBC_MAX_ACTIVE", 8);
        int maxWait = integer(environment, "TOMCAT_JDBC_MAX_WAIT_MS", 3000);
        long maxAge = longValue(environment, "TOMCAT_JDBC_MAX_AGE_MS", 540000L);
        validatePoolSizes(initialSize, minIdle, maxIdle, maxActive, maxWait);
        if (maxAge <= 0) {
            throw new IllegalArgumentException("TOMCAT_JDBC_MAX_AGE_MS must be positive");
        }

        DataSource dataSource = new DataSource();
        dataSource.setName("openGaussDolphinTomcatJdbcPool"); // 用于区分连接池的名称。
        dataSource.setDriverClassName("com.mysql.cj.jdbc.Driver"); // MySQL Connector/J 驱动。
        // URL 指向 Dolphin 端口，路径部分是目标 B 库中的 schema。
        dataSource.setUrl(withNetworkTimeouts(value(environment, "OPENGAUSS_MYSQL_URL", DEFAULT_URL)));
        dataSource.setUsername(value(
                environment, "OPENGAUSS_MYSQL_USERNAME", "tomcat_jdbc_test"));
        dataSource.setPassword(password);

        dataSource.setInitialSize(initialSize); // 启动时创建的物理连接数，默认 1。
        dataSource.setMinIdle(minIdle); // 最小空闲连接数，默认 1。
        dataSource.setMaxIdle(maxIdle); // 最大空闲连接数，默认 4。
        dataSource.setMaxActive(maxActive); // 同时借出的连接上限，默认 8。
        dataSource.setMaxWait(maxWait); // 池满时最长等待时间，默认 3000 毫秒。
        dataSource.setMaxAge(maxAge); // 物理连接最大年龄，默认 540000 毫秒。
        dataSource.setValidationQuery("SELECT 1"); // 有效性探测 SQL。
        dataSource.setValidationQueryTimeout(3); // 探测查询超时，单位为秒。
        dataSource.setValidationInterval(30000); // 校验间隔，单位为毫秒。
        dataSource.setTestOnBorrow(true); // 借出前校验，受 validationInterval 限制。
        dataSource.setTestOnReturn(false); // 不在每次归还时校验。
        dataSource.setTestWhileIdle(true); // 后台检查空闲连接。
        dataSource.setTimeBetweenEvictionRunsMillis(60000); // 后台检查周期，单位为毫秒。
        dataSource.setMinEvictableIdleTimeMillis(300000); // 空闲回收阈值，单位为毫秒。
        dataSource.setRemoveAbandoned(false); // 不按借用时长回收正常长事务。
        // ConnectionState 缓存连接状态；StatementFinalizer 关闭归还时遗留的语句。
        // 事务代码仍须显式恢复 autoCommit，不能把状态缓存当作自动事务清理。
        dataSource.setJdbcInterceptors(
                "org.apache.tomcat.jdbc.pool.interceptor.ConnectionState;"
                        + "org.apache.tomcat.jdbc.pool.interceptor.StatementFinalizer");
        return dataSource;
    }

    private static void validatePoolSizes(
            int initialSize, int minIdle, int maxIdle, int maxActive, int maxWait) {
        if (initialSize < 0 || minIdle < 0 || maxIdle < 0 || maxActive <= 0 || maxWait <= 0) {
            throw new IllegalArgumentException("Pool sizes must be non-negative and limits positive");
        }
        if (minIdle > maxIdle || maxIdle > maxActive || initialSize > maxActive) {
            throw new IllegalArgumentException(
                    "Expected minIdle <= maxIdle <= maxActive and initialSize <= maxActive");
        }
    }

    static String withNetworkTimeouts(String url) {
        if (url == null) {
            throw new IllegalArgumentException("MySQL JDBC URL is required");
        }
        int queryStart = url.indexOf('?');
        String base = queryStart < 0 ? url : url.substring(0, queryStart);
        // This example supports one ordinary TCP endpoint, not host-property or failover syntax.
        if (!base.matches("jdbc:mysql://(?:[A-Za-z0-9_.-]+|\\[[0-9A-Fa-f:]+\\])"
                + "(?::[0-9]{1,5})?/[A-Za-z0-9_]+")) {
            throw new IllegalArgumentException("Expected jdbc:mysql://host[:port]/schema (one TCP endpoint)");
        }
        java.util.Set<String> supported = new java.util.HashSet<String>(java.util.Arrays.asList(
                "useSSL", "sslMode", "allowPublicKeyRetrieval", "serverTimezone", "characterEncoding",
                "useServerPrepStmts", "cachePrepStmts", "connectTimeout", "socketTimeout"));
        java.util.Set<String> names = new java.util.HashSet<String>();
        java.util.Map<String, String> timeouts = new java.util.HashMap<String, String>();
        if (queryStart >= 0) {
            for (String parameter : url.substring(queryStart + 1).split("&", -1)) {
                if (parameter.isEmpty()) {
                    continue;
                }
                String[] pair = parameter.split("=", 2);
                String name = decodeUrlPart(pair[0]);
                if (!supported.contains(name) || pair.length != 2) {
                    throw new IllegalArgumentException("Unsupported JDBC URL parameter: " + name);
                }
                if (!names.add(name)) {
                    throw new IllegalArgumentException("Duplicate JDBC URL parameter: " + name);
                }
                String value = decodeUrlPart(pair[1]);
                if ("connectTimeout".equals(name) || "socketTimeout".equals(name)) {
                    positiveTimeout(value);
                    timeouts.put(name, value);
                }
            }
        }
        String bounded = url;
        for (String name : new String[] {"connectTimeout", "socketTimeout"}) {
            if (!timeouts.containsKey(name)) {
                String value = "connectTimeout".equals(name) ? "3000" : "30000";
                bounded += (bounded.contains("?")
                        ? (bounded.endsWith("?") || bounded.endsWith("&") ? "" : "&") : "?")
                        + name + "=" + value;
                timeouts.put(name, value);
            }
        }
        // Verify the driver's effective properties, rather than only our view of the query string.
        com.mysql.cj.conf.ConnectionUrl parsed =
                com.mysql.cj.conf.ConnectionUrl.getConnectionUrlInstance(bounded, null);
        if (parsed.hostsCount() != 1) {
            throw new IllegalArgumentException("Only one MySQL TCP endpoint is supported");
        }
        com.mysql.cj.conf.HostInfo host = parsed.getMainHost();
        if (host.getPort() < 1 || host.getPort() > 65535) {
            throw new IllegalArgumentException("MySQL TCP port must be between 1 and 65535");
        }
        for (String name : timeouts.keySet()) {
            if (positiveTimeout(host.getHostProperties().get(name)) != positiveTimeout(timeouts.get(name))) {
                throw new IllegalArgumentException("Driver network timeout differs from validated value: " + name);
            }
        }
        return bounded;
    }

    private static String decodeUrlPart(String text) {
        try {
            return java.net.URLDecoder.decode(text, "UTF-8");
        } catch (java.io.UnsupportedEncodingException exception) {
            throw new IllegalStateException("UTF-8 is unavailable", exception);
        } catch (IllegalArgumentException exception) {
            throw new IllegalArgumentException("Malformed JDBC URL encoding", exception);
        }
    }

    private static int positiveTimeout(String value) {
        if (value == null || !value.matches("[0-9]+")) {
            throw new IllegalArgumentException("Network timeouts must be positive integer milliseconds");
        }
        try {
            int milliseconds = Integer.parseInt(value);
            if (milliseconds > 0) {
                return milliseconds;
            }
        } catch (NumberFormatException exception) {
            throw new IllegalArgumentException("Network timeout exceeds the integer range", exception);
        }
        throw new IllegalArgumentException("Network timeouts must be positive integer milliseconds");
    }

    private static String value(Map<String, String> environment, String name, String fallback) {
        String configured = environment.get(name);
        return configured == null || configured.trim().isEmpty() ? fallback : configured.trim();
    }

    private static int integer(Map<String, String> environment, String name, int fallback) {
        String configured = value(environment, name, Integer.toString(fallback));
        try {
            return Integer.parseInt(configured);
        } catch (NumberFormatException exception) {
            throw new IllegalArgumentException(name + " must be an integer", exception);
        }
    }

    private static long longValue(Map<String, String> environment, String name, long fallback) {
        String configured = value(environment, name, Long.toString(fallback));
        try {
            return Long.parseLong(configured);
        } catch (NumberFormatException exception) {
            throw new IllegalArgumentException(name + " must be an integer", exception);
        }
    }
}
```

### 3. 创建完整操作示例

在 PowerShell 中打开示例入口文件：

```powershell
New-Item -ItemType File -Path .\src\main\java\org\opengauss\tomcatjdbc\TomcatJdbcExample.java | Out-Null
notepad .\src\main\java\org\opengauss\tomcatjdbc\TomcatJdbcExample.java
```

复制以下完整源码并保存。main 按顺序执行批量插入、更新、提交后查询、删除、回滚后查询，并打印各步结果。每次运行创建独立随机表，结束时删除本次创建的表：

```java
package org.opengauss.tomcatjdbc;

import com.mysql.cj.jdbc.AbandonedConnectionCleanupThread;
import org.apache.tomcat.jdbc.pool.DataSource;

import java.sql.Connection;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.Statement;
import java.util.Arrays;
import java.util.UUID;

/** End-to-end CRUD and transaction example using Tomcat JDBC Pool over Dolphin MySQL protocol. */
public final class TomcatJdbcExample {
    private TomcatJdbcExample() {
    }

    public static void main(String[] args) throws Exception {
        String table = "tomcat_jdbc_example_" + UUID.randomUUID().toString().replace("-", "");
        DataSource dataSource = TomcatJdbcDataSourceProvider.fromEnvironment();
        boolean tableMayExist = false;
        Throwable failure = null;
        try {
            System.out.println("[E2E] 1/7 Initializing Tomcat JDBC Pool");
            dataSource.createPool();
            System.out.printf("[E2E] Pool config maxActive=%d maxWait=%d validationQuery=%s%n",
                    dataSource.getMaxActive(), dataSource.getMaxWait(),
                    dataSource.getValidationQuery());
            verifyConnection(dataSource);
            System.out.println("[E2E] 2/7 Creating isolated table " + table);
            // CREATE may succeed even if closing its statement or connection subsequently fails.
            tableMayExist = true;
            prepareTable(dataSource, table);
            System.out.println("[E2E] 3/7 Running PreparedStatement, batch and CRUD transaction");
            runCommittedTransaction(dataSource, table);
            verifyCommittedRowsAndDelete(dataSource, table);
            System.out.println("[E2E] 4/7 Commit verified");
            runRolledBackTransaction(dataSource, table);
            verifyRolledBackRow(dataSource, table);
            System.out.println("[E2E] 5/7 Rollback verified");
            if (dataSource.getActive() != 0 || dataSource.getIdle() < 1) {
                throw new IllegalStateException("Unexpected pool state after returning connections");
            }
            System.out.printf("[E2E] 6/7 Pool state active=%d idle=%d size=%d%n",
                    dataSource.getActive(), dataSource.getIdle(), dataSource.getSize());
        } catch (Exception | Error exception) {
            failure = exception;
            throw exception;
        } finally {
            cleanupExample(dataSource, table, tableMayExist, failure);
        }
        System.out.println("[E2E] 7/7 PASS: Tomcat JDBC Pool end-to-end flow completed");
    }

    private static void cleanupExample(
            DataSource dataSource, String table, boolean tableMayExist, Throwable failure) throws Exception {
        Throwable primary = failure;
        try {
            if (tableMayExist) {
                dropTable(dataSource, table);
            }
        } catch (Exception | Error cleanupFailure) {
            primary = appendFailure(primary, cleanupFailure);
        }
        try {
            dataSource.close(true);
        } catch (Exception | Error closeFailure) {
            primary = appendFailure(primary, closeFailure);
        }
        try {
            shutdownMysqlCleanupThread();
        } catch (Exception | Error shutdownFailure) {
            primary = appendFailure(primary, shutdownFailure);
        }
        if (failure == null && primary != null) {
            if (primary instanceof Exception) {
                throw (Exception) primary;
            }
            throw (Error) primary;
        }
    }

    private static Throwable appendFailure(Throwable primary, Throwable additional) {
        if (primary == null) {
            return additional;
        }
        if (primary != additional) {
            primary.addSuppressed(additional);
        }
        return primary;
    }

    private static void verifyConnection(DataSource dataSource) throws Exception {
        try (Connection connection = dataSource.getConnection();
             Statement statement = connection.createStatement();
             ResultSet resultSet = statement.executeQuery("SELECT version(), current_user")) {
            if (!connection.isValid(3) || !resultSet.next()) {
                throw new IllegalStateException("openGauss connection verification failed");
            }
            String serverVersion = resultSet.getString(1);
            String currentUser = resultSet.getString(2);
            if (!serverVersion.toLowerCase().contains("opengauss")
                    || currentUser == null || currentUser.isEmpty()) {
                throw new IllegalStateException("Unexpected server metadata");
            }
            System.out.println("[E2E] Connected server=" + serverVersion);
            System.out.println("[E2E] Connected user=" + currentUser);
        }
    }

    private static void prepareTable(DataSource dataSource, String table) throws Exception {
        try (Connection connection = dataSource.getConnection();
             Statement statement = connection.createStatement()) {
            statement.execute("CREATE TABLE " + table
                    + " (id BIGINT PRIMARY KEY, content VARCHAR(128) NOT NULL)");
        }
    }

    private static void runCommittedTransaction(DataSource dataSource, String table) throws Exception {
        try (Connection connection = dataSource.getConnection();
             Connection observer = dataSource.getConnection()) {
            observer.setAutoCommit(true);
            observer.setTransactionIsolation(Connection.TRANSACTION_READ_COMMITTED);
            boolean originalAutoCommit = connection.getAutoCommit();
            Throwable failure = null;
            try {
                connection.setAutoCommit(false);
                try (PreparedStatement insert = connection.prepareStatement(
                        "INSERT INTO " + table + "(id, content) VALUES (?, ?)")) {
                    insert.setLong(1, 1L);
                    insert.setString(2, "openGauss");
                    insert.addBatch();
                    insert.setLong(1, 2L);
                    insert.setString(2, "Tomcat JDBC Pool");
                    insert.addBatch();
                    int[] counts = insert.executeBatch();
                    if (counts.length != 2) {
                        throw new IllegalStateException("Expected two batch results");
                    }
                    for (int count : counts) {
                        if (count != 1 && count != Statement.SUCCESS_NO_INFO) {
                            throw new IllegalStateException("Unexpected batch update count: " + count);
                        }
                    }
                    System.out.println("[DML] Batch insert update counts=" + Arrays.toString(counts));
                }
                try (PreparedStatement update = connection.prepareStatement(
                        "UPDATE " + table + " SET content = ? WHERE id = ?")) {
                    update.setString(1, "verified");
                    update.setLong(2, 2L);
                    int updated = update.executeUpdate();
                    if (updated != 1) {
                        throw new IllegalStateException("Expected one updated row");
                    }
                    System.out.println("[DML] UPDATE id=2: affected rows=" + updated);
                }
                requireRowCount(observer, table, 0, "rows must be invisible before COMMIT");
                connection.commit();
                requireRowCount(observer, table, 2, "explicit COMMIT must publish both rows");
                System.out.println("[TCL] COMMIT completed; reading rows from a new borrowed connection");
            } catch (Exception | Error exception) {
                failure = exception;
                throw exception;
            } finally {
                finishTransaction(connection, originalAutoCommit, failure);
            }
        }
    }

    private static void verifyCommittedRowsAndDelete(DataSource dataSource, String table) throws Exception {
        try (Connection connection = dataSource.getConnection()) {
            try (Statement statement = connection.createStatement();
                 ResultSet resultSet = statement.executeQuery(
                         "SELECT id, content FROM " + table + " ORDER BY id")) {
                int rows = 0;
                while (resultSet.next()) {
                    rows++;
                    long id = resultSet.getLong("id");
                    String content = resultSet.getString("content");
                    String expectedContent = rows == 1 ? "openGauss" : "verified";
                    if (id != rows || !expectedContent.equals(content)) {
                        throw new IllegalStateException("Unexpected committed row");
                    }
                    System.out.printf("[DQL] id=%d, content=%s%n", id, content);
                }
                if (rows != 2) {
                    throw new IllegalStateException("Committed CRUD result is incorrect");
                }
                System.out.println("[DQL] Committed rows=" + rows);
            }
            try (PreparedStatement delete = connection.prepareStatement(
                    "DELETE FROM " + table + " WHERE id = ?")) {
                delete.setLong(1, 1L);
                int deleted = delete.executeUpdate();
                if (deleted != 1) {
                    throw new IllegalStateException("Expected one deleted row");
                }
                System.out.println("[DML] DELETE id=1: affected rows=" + deleted);
            }
            try (Statement statement = connection.createStatement();
                 ResultSet resultSet = statement.executeQuery(
                         "SELECT COUNT(*), MIN(id) FROM " + table)) {
                if (!resultSet.next() || resultSet.getInt(1) != 1 || resultSet.getLong(2) != 2L) {
                    throw new IllegalStateException("Unexpected rows after DELETE");
                }
                System.out.println("[DQL] After DELETE: remaining rows=1, remaining id=2");
            }
        }
    }

    private static void runRolledBackTransaction(DataSource dataSource, String table) throws Exception {
        try (Connection connection = dataSource.getConnection();
             Connection observer = dataSource.getConnection()) {
            observer.setAutoCommit(true);
            observer.setTransactionIsolation(Connection.TRANSACTION_READ_COMMITTED);
            boolean originalAutoCommit = connection.getAutoCommit();
            Throwable failure = null;
            try {
                connection.setAutoCommit(false);
                try (PreparedStatement insert = connection.prepareStatement(
                        "INSERT INTO " + table + "(id, content) VALUES (?, ?)")) {
                    insert.setLong(1, 3L);
                    insert.setString(2, "must be rolled back");
                    if (insert.executeUpdate() != 1) {
                        throw new IllegalStateException("Expected one row before rollback");
                    }
                }
                connection.rollback();
                try (Statement check = connection.createStatement();
                     ResultSet rows = check.executeQuery("SELECT COUNT(*) FROM " + table + " WHERE id = 3")) {
                    if (!rows.next() || rows.getInt(1) != 0) {
                        throw new IllegalStateException("ROLLBACK must remove id=3 from the writer");
                    }
                }
                try (Statement check = observer.createStatement();
                     ResultSet rows = check.executeQuery("SELECT COUNT(*) FROM " + table + " WHERE id = 3")) {
                    if (!rows.next() || rows.getInt(1) != 0) {
                        throw new IllegalStateException("explicit ROLLBACK must remove id=3");
                    }
                }
                System.out.println("[TCL] ROLLBACK completed for inserted id=3");
            } catch (Exception | Error exception) {
                failure = exception;
                throw exception;
            } finally {
                finishTransaction(connection, originalAutoCommit, failure);
            }
        }
    }

    private static void verifyRolledBackRow(DataSource dataSource, String table) throws Exception {
        try (Connection connection = dataSource.getConnection();
             Statement statement = connection.createStatement();
             ResultSet resultSet = statement.executeQuery("SELECT COUNT(*) FROM " + table + " WHERE id = 3")) {
            if (!resultSet.next() || resultSet.getInt(1) != 0) {
                throw new IllegalStateException("Rolled-back row is still visible");
            }
            System.out.println("[DQL] After ROLLBACK: rows with id=3=" + resultSet.getInt(1));
        }
    }

    private static void dropTable(DataSource dataSource, String table) {
        try (Connection connection = dataSource.getConnection();
             Statement statement = connection.createStatement()) {
            statement.execute("DROP TABLE IF EXISTS " + table);
            try (PreparedStatement query = connection.prepareStatement(
                    "SELECT COUNT(*) FROM information_schema.tables WHERE table_schema = DATABASE() AND table_name = ?")) {
                query.setString(1, table);
                try (ResultSet rows = query.executeQuery()) {
                    if (!rows.next() || rows.getInt(1) != 0) {
                        throw new IllegalStateException("Test table still exists after DROP TABLE");
                    }
                }
            }
            System.out.println("[E2E] Cleanup completed for " + table);
        } catch (Exception exception) {
            System.err.println("[E2E] Cleanup failed for " + table + ": " + exception.getMessage());
            throw new IllegalStateException("Failed to clean up the end-to-end table", exception);
        }
    }

    private static void requireRowCount(Connection observer, String table, int expected, String message)
            throws Exception {
        try (Statement check = observer.createStatement();
             ResultSet rows = check.executeQuery("SELECT COUNT(*) FROM " + table)) {
            if (!rows.next() || rows.getInt(1) != expected) {
                throw new IllegalStateException(message);
            }
        }
    }

    static void finishTransaction(
            Connection connection, boolean originalAutoCommit, Throwable failure) throws Exception {
        try {
            // Resolve the physical transaction even if the pool wrapper lost its transaction state.
            Connection physical = connection.unwrap(Connection.class);
            physical.rollback();
            connection.rollback();
            physical.setAutoCommit(originalAutoCommit);
            connection.setAutoCommit(originalAutoCommit);
        } catch (Exception cleanupFailure) {
            discardConnection(connection, cleanupFailure);
            if (failure != null) {
                if (cleanupFailure != failure) {
                    failure.addSuppressed(cleanupFailure);
                }
            } else {
                throw cleanupFailure;
            }
        }
    }

    private static void discardConnection(Connection connection, Throwable failure) {
        try {
            if (connection.isWrapperFor(org.apache.tomcat.jdbc.pool.PooledConnection.class)) {
                connection.unwrap(org.apache.tomcat.jdbc.pool.PooledConnection.class).setDiscarded(true);
            }
        } catch (Exception discardFailure) {
            failure.addSuppressed(discardFailure);
        }
        try {
            connection.unwrap(Connection.class).close();
        } catch (Exception closeFailure) {
            failure.addSuppressed(closeFailure);
        }
    }

    private static void shutdownMysqlCleanupThread() throws InterruptedException {
        AbandonedConnectionCleanupThread.uncheckedShutdown();
        long deadline = System.nanoTime() + 2_000_000_000L;
        while (AbandonedConnectionCleanupThread.isAlive() && System.nanoTime() < deadline) {
            Thread.sleep(50L);
        }
        if (AbandonedConnectionCleanupThread.isAlive()) {
            throw new IllegalStateException("MySQL Connector/J cleanup thread did not stop");
        }
        System.out.println("[E2E] MySQL Connector/J cleanup thread stopped");
    }
}
```

## 连接池参数说明

| 参数 | 示例值 | 作用 |
| --- | --- | --- |
| initialSize / minIdle / maxIdle | 1 / 1 / 4 | 初始连接数、最小和最大空闲连接数。 |
| maxActive / maxWait | 8 / 3000 | 活动连接上限、池满等待毫秒数；本文同时持有写连接与观察连接，maxActive 至少为 2。 |
| connectTimeout / socketTimeout（JDBC URL） | 3000 / 30000 | TCP 建连超时、网络读取超时，单位为毫秒；必须为正数，可按网络条件及查询时长调整。 |
| maxAge | 540000 | 物理连接最大年龄，单位为毫秒；应小于服务端或网络设施的连接超时。 |
| testOnBorrow / validationInterval | true / 30000 | 借出前校验，两次校验之间至少间隔 30000 毫秒。 |
| testOnReturn / testWhileIdle | false / true | 不在每次归还时校验；启用后台空闲检查。 |
| timeBetweenEvictionRunsMillis / minEvictableIdleTimeMillis | 60000 / 300000 | 后台检查周期、空闲回收阈值，单位为毫秒。 |
| jdbcInterceptors | ConnectionState;StatementFinalizer | 前者缓存连接状态；后者在归还连接时关闭遗留语句。事务代码仍须恢复 autoCommit。 |
| validationQuery / validationQueryTimeout | SELECT 1 / 3 | 连接有效性 SQL、查询超时秒数。 |
| removeAbandoned | false | 不按借用时长回收正常业务连接；所有连接和语句仍需正确关闭。 |

maxAge 按物理连接年龄决定是否重建连接，在借出、归还及后台空闲检查时生效，不会中断正在执行的业务。服务端启用 session_timeout 时，应结合其空闲超时调整 maxAge 和检查周期。validationInterval 会限制校验频率；需要每次借出都执行探测时，可将它设为 0。ConnectionState 缓存状态，事务示例在归还前显式恢复 autoCommit。

JDBC URL 中 useServerPrepStmts=true 和 cachePrepStmts=true 用于服务端预编译语句及驱动缓存。allowPublicKeyRetrieval=true 用于认证协商需要获取公钥的场景；本文在隔离测试网络中使用 useSSL=false，生产部署应按安全策略配置 TLS 和认证。

connectTimeout 限制 TCP 建连等待，socketTimeout 限制握手及后续网络读取等待；maxWait 只限制从连接池借用连接的等待，validationQueryTimeout 只用于有效性探测查询。本文以 3 秒建连、30 秒读取为例，长查询应适当增大 socketTimeout。配置类会为未设置的网络超时补上上述值，拒绝 0、负数、重复或非法超时参数。

本示例的自定义 URL 仅支持 `jdbc:mysql://host[:port]/schema` 的单个 TCP 端点（IPv6 地址用方括号，schema 使用字母、数字或下划线）。不支持多主机、`address=(...)`、内嵌账号、配置预设或属性转换器。查询参数限于 `useSSL`、`sslMode`、`allowPublicKeyRetrieval`、`serverTimezone`、`characterEncoding`、`useServerPrepStmts`、`cachePrepStmts`、`connectTimeout` 和 `socketTimeout`；参数名区分大小写，先按 UTF-8 解码再检查重复项和超时值，最后核对 Connector/J 8.0.33 的实际解析结果。账号和密码通过环境变量提供。

Test-NetConnection 检查 TCP 端口是否可达。随后运行 Java 示例，验证 Dolphin/MySQL 协议握手、账号认证和数据访问。出现通信异常时，先核对协议端口及服务端响应。

## 编译并运行

确认当前目录是前面创建的项目根目录。若数据库在另一台机器上，将 databaseHost 改为实际 IP；Dolphin 端口不为 3308 时修改 databasePort。复用现有 schema 或用户时，同时修改 databaseSchema 和 databaseUser。输入的密码应与 set_native_password 设置的密码相同。

在同一个 Windows PowerShell 窗口执行以下完整代码块；密码通过隐藏输入读取，结束后恢复运行前的连接环境变量：

```powershell
$ErrorActionPreference = 'Stop'
$databaseHost = '192.168.84.130' # 改为服务端实际 IP。
$databasePort = 3308
$connectTimeoutMs = 3000
$socketTimeoutMs = 30000 # 长查询时按业务需要增大，不能设为 0。
$databaseSchema = 'tomcat_jdbc_test'
$databaseUser = 'tomcat_jdbc_test'

if (-not (Test-NetConnection $databaseHost -Port $databasePort -InformationLevel Quiet)) {
    throw 'Dolphin 端口不可达，请先检查服务端监听、网络和防火墙。'
}
$securePassword = Read-Host '输入 MySQL native 密码' -AsSecureString
$passwordPointer = [IntPtr]::Zero
$savedEnvironment = @{}
foreach ($name in @('OPENGAUSS_MYSQL_URL', 'OPENGAUSS_MYSQL_USERNAME', 'OPENGAUSS_MYSQL_PASSWORD')) {
    $savedEnvironment[$name] = [Environment]::GetEnvironmentVariable($name, 'Process')
}
try {
    $passwordPointer = [Runtime.InteropServices.Marshal]::SecureStringToBSTR($securePassword)
    $env:OPENGAUSS_MYSQL_PASSWORD = [Runtime.InteropServices.Marshal]::PtrToStringBSTR($passwordPointer)
    if ([string]::IsNullOrEmpty($env:OPENGAUSS_MYSQL_PASSWORD)) {
        throw '密码不能为空。'
    }
    $env:OPENGAUSS_MYSQL_USERNAME = $databaseUser
    $env:OPENGAUSS_MYSQL_URL = "jdbc:mysql://${databaseHost}:${databasePort}/${databaseSchema}?useSSL=false&allowPublicKeyRetrieval=true&serverTimezone=UTC&characterEncoding=UTF-8&useServerPrepStmts=true&cachePrepStmts=true&connectTimeout=${connectTimeoutMs}&socketTimeout=${socketTimeoutMs}"
    mvn -B clean compile exec:java
    if ($LASTEXITCODE -ne 0) { throw '编译或示例执行失败，请根据第一条错误排查。' }
} finally {
    foreach ($name in $savedEnvironment.Keys) {
        [Environment]::SetEnvironmentVariable($name, $savedEnvironment[$name], 'Process')
    }
    if ($passwordPointer -ne [IntPtr]::Zero) {
        [Runtime.InteropServices.Marshal]::ZeroFreeBSTR($passwordPointer)
    }
    $securePassword.Dispose()
}
```

### 成功输出

以下是 2026 年 11 月 11 日在 openEuler 20.03 LTS-SP4、openGauss 7.0.0-LTS 企业版和 Dolphin 5.3 上的实测输出。这次复测使用已有的 druid_test 账号和 schema，Dolphin 端口是 13308。按前文配置运行时，登录账号为 tomcat_jdbc_test。随机表名和池计数以实际输出为准。批处理更新计数也可能显示 -2（JDBC 的 SUCCESS_NO_INFO），程序随后查询实际写入的两行数据。

```text
[E2E] 1/7 Initializing Tomcat JDBC Pool
[E2E] Pool config maxActive=8 maxWait=3000 validationQuery=SELECT 1
[E2E] Connected server=(openGauss 7.0.0 build 2397a86f) compiled at 2026-09-23 06:11:01 commit 0 last mr 9774  on x86_64-unknown-linux-gnu, compiled by g++ (GCC) 10.3.0, 64-bit
[E2E] Connected user=druid_test
[E2E] 2/7 Creating isolated table tomcat_jdbc_example_c7279faf710b4ae7ab99f0a606b1558e
[E2E] 3/7 Running PreparedStatement, batch and CRUD transaction
[DML] Batch insert update counts=[1, 1]
[DML] UPDATE id=2: affected rows=1
[TCL] COMMIT completed; reading rows from a new borrowed connection
[DQL] id=1, content=openGauss
[DQL] id=2, content=verified
[DQL] Committed rows=2
[DML] DELETE id=1: affected rows=1
[DQL] After DELETE: remaining rows=1, remaining id=2
[E2E] 4/7 Commit verified
[TCL] ROLLBACK completed for inserted id=3
[DQL] After ROLLBACK: rows with id=3=0
[E2E] 5/7 Rollback verified
[E2E] 6/7 Pool state active=0 idle=2 size=2
[E2E] Cleanup completed for tomcat_jdbc_example_c7279faf710b4ae7ab99f0a606b1558e
[E2E] MySQL Connector/J cleanup thread stopped
[E2E] 7/7 PASS: Tomcat JDBC Pool end-to-end flow completed
[INFO] BUILD SUCCESS
```

查询应返回 id=1、content=openGauss 和 id=2、content=verified；删除 id=1 后只剩 id=2；回滚后 id=3 的行数为 0。程序逐项核对这些结果，结果不符会抛出异常。流程结束时输出表清理结果、[E2E] 7/7 PASS 和 BUILD SUCCESS。

## 常见问题

### 编译或启动失败

先确认 JDK 11+、Maven 版本和当前目录，再核对两个 Java 文件的路径、package、类名与 pom.xml 中的 mainClass。Java 8 不能运行本文的 Tomcat JDBC Pool 10.1.x 示例。

### 无法连接或认证失败

检查 Dolphin 端口是否监听、实际客户端是否匹配访问规则，以及 JDBC URL 的路径是否为目标 schema。远程连接使用普通用户，不使用数据库初始化用户 omm。openGauss 登录密码和 MySQL native 密码需要分别设置；修改登录密码后应按需同步 native 密码。

使用 set_native_password 修改已设置的 native 密码时，第三个参数必须是实际旧 native 密码；空字符串仅用于首次设置。将文中的密码占位文字替换为本机实际值，密码不要写入公开日志或截图。首次设置的示例见 [MySQL 协议兼容配置](https://docs.opengauss.org/zh/docs/7.0.0-lite/mysql_compatibility_developer_guide/mysql_protocol_compatibility_config.html)。

### MySQL 协议报告空数据库名

在目标 B 库检查 SHOW dolphin.default_database_name，必要时设置为实际 B 数据库名。客户端 URL 中仍使用实际 schema 名。

### 连接池耗尽或空闲连接失效

确认业务正确关闭 Connection、Statement 和 ResultSet；不要只增大池容量。根据 session_timeout 和网络设施的超时调整上文的有效性校验、连接年龄或保活配置。
