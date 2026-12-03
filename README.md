# 剧本杀预约场次管理系统 (JavaEE8)

## 是什么

JavaEE 课程期末大作业，一个基于 **Servlet + JSP + JDBC** 的剧本杀预约与场次管理系统。

## 技术栈

| 项 | 版本 |
|---|---|
| JavaEE | 8 (`javax.*`) |
| Tomcat | 9.0.x |
| JDK | 11 / 8+ |
| MySQL | 8.0 |
| 构建 | PowerShell + `javac`（自包含，无需 Maven/Gradle） |

## 目录结构

```
jubensha/
├── build.ps1              一键构建脚本
├── lib/                   依赖 jar（仓库内自包含）
│   ├── javax.servlet-api-4.0.1.jar
│   ├── jstl-1.2.jar
│   └── mysql-connector-j-8.4.0.jar
├── reports/               8 份实验报告（docx）
├── sql/schema.sql         数据库建表脚本
├── src/
│   ├── main/java          Java 源码（33 个文件）
│   │   └── com/jubensha/
│   │       ├── dao/       数据访问层
│   │       ├── filter/    过滤器（登录/权限/编码）
│   │       ├── model/     实体类
│   │       ├── servlet/   Servlet 控制器
│   │       └── util/      工具类
│   ├── main/resources     配置文件
│   └── main/webapp        Web 页面（JSP）
└── .gitignore
```

## 构建

```powershell
# 前置条件：JDK 8+ 已安装（java / javac 可用）
powershell -ExecutionPolicy Bypass -File .\build.ps1
# 输出: dist\jubensha.war (2.8 MB)
```

## 部署

1. 安装 MySQL 8.0，执行 `sql/schema.sql` 建库建表
2. 修改 `src/main/resources/db.properties` 中的数据库连接信息，然后重新构建
3. 安装 Tomcat 9.0.x，把 `dist/jubensha.war` 复制到 `webapps/` 目录
4. 启动 Tomcat，访问 http://localhost:8080/jubensha/

## 功能

- 用户注册 / 登录 / 会话管理
- 剧本列表 / 详情浏览
- 场次查询 / 预约 / 取消预约
- 剧本评价
- 管理员后台：剧本、场次、预约、评价管理
