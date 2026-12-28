<p align="center">
  <img alt="WeSync Logo" src="screen_shot/WeSync.png" width="100">
</p>

# WeSync

基于 Java Swing 的数据库数据同步工具，支持通过快照差异与自定义映射，从 SQL Server 向 MySQL 单向传输、加工数据。

[功能与支持范围](#功能与支持范围) · [安全说明](#安全说明) · [源码构建](#源码构建) · [使用流程](#使用流程) · [历史界面](#历史界面) · [目录结构](#目录结构)

> **项目状态：历史项目 / 仅供学习和参考。** 当前源码的 Maven 版本为 1.0，采用 Java 8 技术栈，尚无 GitHub Releases 正式发布版本。依赖、安全性以及新版本数据库和操作系统的兼容性未重新验证。不建议直接用于生产数据库或无人值守的数据同步任务。

## 功能与支持范围

| 能力 | 当前源码范围 |
| --- | --- |
| 数据库同步 | SQL Server → MySQL 单向传输 |
| 表及字段映射 | 支持不同表名、字段和表结构间的映射 |
| 数据加工 | 通过 SQL 和映射规则对数据进行转换，可扩展 |
| 差异处理 | 生成 CSV 快照、比较快照差异并执行目标库 SQL |
| 调度执行 | 提供同步时间配置和执行状态界面 |
| 备份及失败恢复 | 包含数据库备份相关脚本、事务回滚和快照恢复逻辑 |

其他数据库组合需要自行扩展驱动、连接、映射和同步逻辑；当前实现不等同于通用数据库迁移平台，不承诺双向同步、跨数据库事务原子性、无损恢复或生产级高可用能力。

## 安全说明

**首次启动应用前，请先阅读本节。**

- 当前 [App.java](src/main/java/com/luoboduner/wesync/App.java) 构造函数会调用启动调度按钮，应用打开时可能启动同步任务。不要在配置尚未核对时运行，也不要先连接生产数据库再尝试停用调度。
- 在独立工作目录以及与生产环境隔离的测试网络中操作。仅使用一次性测试库和合成数据；来源库使用只读账号，目标库仅授予必要权限。
- 切勿直接沿用仓库内的历史连接配置、历史快照、账号或 SQL 示例。先检查并替换配置，审阅映射规则及可能执行的 INSERT、UPDATE、DELETE 语句。
- 同步前进行独立数据库备份，并验证恢复流程。已有回滚逻辑和快照备份并不能替代可靠的数据库级恢复方案。
- [config/config.xml](config/config.xml)、SQL 流水、快照及备份可能包含数据库连接信息、凭据或业务数据。应限制文件访问权限，避免将实际凭据和数据提交到 Git 或公开分享。

## 源码构建

### 环境

- JDK 8：当前 [pom.xml](pom.xml) 的 Java 编译目标为 1.8。
- Maven：用于构建应用和获取 JDBC 驱动等依赖。
- 可视化桌面环境及隔离的 SQL Server、MySQL 测试库。

当前源码依赖包含 MySQL Connector/J 6.0.6、Microsoft SQL Server JDBC Driver 8.4.1.jre8 等历史版本，尚未进行最新安全审计，也没有验证与当前主流数据库版本的兼容性。

### 从源码构建

如需阅读或尝试编译，应从完整源码检出开始：

```bash
git clone https://github.com/rememberber/WeSync.git
cd WeSync
java -version
mvn -version
mvn clean package
```

根据 Maven 配置，预期构建输出为 `target/WeSync-1.0.jar` 及 `target/lib/` 依赖目录，入口为 `com.luoboduner.wesync.App`。

**这些是从当前构建配置整理的步骤，尚未在本次文档更新中重新完成构建或运行验证。**

如果构建成功，并且已经按“安全说明”完成隔离、配置审查及测试库准备，在源码根目录中才可尝试启动：

```bash
java -jar target/WeSync-1.0.jar
```

程序以当前工作目录定位配置、触发规则、SQL 映射、备份和快照目录，不能仅复制一个 JAR 就假定其可正常工作。原项目的 [dist/WeSync.bat](dist/WeSync.bat) 是 Windows 启动脚本；macOS、Linux 及现代 Windows 版本没有重新进行运行验证。

### 历史分发文件

仓库保留了 [dist/](dist/) 中的旧版 JAR、启动脚本和依赖，供了解原项目结构。它们并非经过重新验证的发布包，且部分库版本与当前 Maven 配置不同、分发目录没有独立的 Microsoft SQL Server JDBC 驱动 JAR。因此不推荐直接下载或运行旧 `dist`。

## 使用流程

以下是基于现有源码和历史界面整理的试验流程，不是经验证的生产部署指南。

1. **准备环境**：创建隔离的来源 SQL Server 测试库与目标 MySQL 测试库，使用最小权限的临时账号；检查并替换工作目录配置，确保应用自动启动调度时也只可能访问隔离环境。
2. **定义映射**：检查 [Trigger/Trigger.txt](Trigger/Trigger.txt) 的来源表、主键、字段及目标表规则；根据实际测试表结构配置 [TableField/](TableField/) 中的 INSERT、UPDATE、DELETE SQL 模板。历史示例仅用于参考，不应原样应用到真实数据。
3. **备份目标数据**：使用独立数据库工具备份目标测试库，确认能够恢复。
4. **验证连接及同步**：打开程序后核对调度状态、连接方向及实例配置，使用最小数据量观察快照和生成的 SQL。注意应用启动时可能自动开始调度。
5. **核对结果**：逐条核对目标表变更、SQL 流水、状态及备份；发现异常应停止调度并在隔离环境排查。不要将未验证的任务配置投入生产。

## 历史界面

下面的截图来自原仓库，用于展示历史界面和功能入口，并不代表当前系统或数据库版本已经兼容。

<p align="center">
  <img alt="WeSync 历史界面 1" src="screen_shot/%E5%9B%BE%E5%83%8F%20030.png" width="760">
</p>

<details>
<summary>查看更多历史界面</summary>

<p align="center">
  <img alt="WeSync 历史界面 2" src="screen_shot/%E5%9B%BE%E5%83%8F%20031.png" width="760">
  <img alt="WeSync 历史界面 3" src="screen_shot/%E5%9B%BE%E5%83%8F%20032.png" width="760">
  <img alt="WeSync 历史界面 4" src="screen_shot/%E5%9B%BE%E5%83%8F%20033.png" width="760">
  <img alt="WeSync 历史界面 5" src="screen_shot/%E5%9B%BE%E5%83%8F%20034.png" width="760">
  <img alt="WeSync 历史界面 6" src="screen_shot/%E5%9B%BE%E5%83%8F%20035.png" width="760">
</p>

</details>

## 目录结构

| 路径 | 说明 |
| --- | --- |
| [src/main/java/](src/main/java/) | Java Swing 界面、数据库访问与同步逻辑 |
| [src/main/resources/](src/main/resources/) | 图标、日志等资源 |
| [config/](config/) | UI 配置持久化（config.xml）、初始化 SQL、中文语言文件 |
| [DB_Backup/](DB_Backup/) | 备份相关脚本及目标目录，包括 mysql_backup.bat 和 mysql_table_backup.sql |
| [log_SQL/](log_SQL/) | 每次执行的 SQL 流水 |
| [snaps/](snaps/) | CSV 快照 |
| [snaps_bak/](snaps_bak/) | CSV 快照备份 |
| [TableField/](TableField/) | 表与字段对应关系、SQL 映射规则 |
| [Trigger/](Trigger/) | 同步触发与映射规则配置 |
| [dist/](dist/) | 历史分发文件，不建议作为最新安装包 |
| [screen_shot/](screen_shot/) | 历史界面截图 |

## 版本记录

当前源码版本号 1.0，历史记录可见 [提交历史](https://github.com/rememberber/WeSync/commits/master/)；暂无正式 Releases 安装包。项目恢复维护时，应在完成依赖安全检查、数据库兼容性验证、启动调度安全改造、构建与恢复测试后再发布新的分发包。

## 许可证及声明

本项目采用 [MIT License](LICENSE.txt)。

历史图标来源：[Linecons Free](https://designmodo.com/linecons-free/)。

---

**English summary:** WeSync is a historical Java Swing database-synchronization project implementing one-way SQL Server to MySQL transfers through snapshot differences and SQL mappings. Its legacy Java 8/Maven source, bundled binaries, dependencies, and compatibility have not been revalidated. The original application can start scheduling at launch, so inspect its configuration and use only isolated disposable databases with least-privilege credentials. Do not run it with production data or unverified historical packages.
