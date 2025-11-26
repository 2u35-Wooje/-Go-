# Bluebell 🔵

<div align="center">

[![Go Version](https://img.shields.io/badge/Go-1.14+-00ADD8?style=flat&logo=go)](https://golang.org)
[![Gin Framework](https://img.shields.io/badge/Gin-1.6.3-00ADD8?style=flat)](https://github.com/gin-gonic/gin)
[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

一个基于 Go 语言开发的类 Reddit 社区论坛系统

[功能特性](#功能特性) • [技术栈](#技术栈) • [快速开始](#快速开始) • [项目结构](#项目结构) • [API 文档](#api-文档)

</div>

---

## 📖 项目简介

Bluebell 是一个功能完整的 Web 论坛系统，采用前后端分离架构，实现了用户注册登录、帖子发布、社区管理、投票排序等核心功能。项目遵循 MVC 架构模式，代码结构清晰，适合作为 Go Web 开发学习项目。

## ✨ 功能特性

- 🔐 **用户系统**

  - 用户注册与登录
  - JWT 身份认证
  - 密码加密存储
- 📝 **帖子管理**

  - 发布、编辑、删除帖子
  - 支持按时间和热度排序
  - 帖子详情查看
- 👥 **社区功能**

  - 多社区分类
  - 社区列表展示
  - 社区详情查看
- 🗳️ **投票系统**

  - 帖子点赞/点踩
  - 基于投票的热度算法
  - Redis 缓存投票数据
- 🛡️ **安全特性**

  - 请求参数校验
  - JWT Token 认证
  - 限流中间件
  - SQL 注入防护

## 🛠️ 技术栈

### 后端框架

- **Web 框架**: [Gin](https://github.com/gin-gonic/gin) - 高性能 HTTP Web 框架
- **数据库**: MySQL 8.0 - 关系型数据库
- **缓存**: Redis 5.0 - 内存数据库
- **ORM**: [sqlx](https://github.com/jmoiron/sqlx) - SQL 扩展库

### 核心依赖

- **日志**: [zap](https://github.com/uber-go/zap) - 高性能日志库
- **配置**: [viper](https://github.com/spf13/viper) - 配置管理
- **JWT**: [jwt-go](https://github.com/dgrijalva/jwt-go) - JWT 实现
- **雪花算法**: [snowflake](https://github.com/bwmarrin/snowflake) - 分布式 ID 生成
- **校验器**: [validator](https://github.com/go-playground/validator) - 参数验证
- **限流**: [ratelimit](https://github.com/juju/ratelimit) - API 限流
- **文档**: [Swagger](https://github.com/swaggo/gin-swagger) - API 文档生成

### 部署工具

- **容器化**: Docker & Docker Compose
- **反向代理**: Nginx
- **热重载**: Air

## 🚀 快速开始

### 环境要求

- Go 1.14+
- MySQL 8.0+
- Redis 5.0+

### 本地运行

1. **克隆项目**

```bash
git clone https://github.com/你的用户名/bluebell.git
cd bluebell
```

2. **安装依赖**

```bash
go mod download
```

3. **配置数据库**

创建数据库并导入 SQL 文件：

```bash
mysql -u root -p < bluebell_user.sql
mysql -u root -p < bluebell_community.sql
mysql -u root -p < bluebell_post.sql
```

4. **修改配置文件**

编辑 `conf/config.yaml`，配置数据库连接信息：

```yaml
mysql:
  host: localhost
  port: 3306
  user: root
  password: your_password
  dbname: bluebell

redis:
  host: localhost
  port: 6379
  password: ""
  db: 0
```

5. **启动服务**

```bash
go run main.go conf/config.yaml
```

服务将在 `http://localhost:8084` 启动

### Docker 部署

使用 Docker Compose 一键启动：

```bash
docker-compose up -d
```

这将自动启动：

- Bluebell 应用服务
- MySQL 数据库
- Redis 缓存
- Nginx 反向代理

## 📁 项目结构

```
bluebell/
├── conf/              # 配置文件
├── controller/        # 控制器层（处理请求）
│   ├── user.go       # 用户相关接口
│   ├── post.go       # 帖子相关接口
│   ├── community.go  # 社区相关接口
│   └── vote.go       # 投票相关接口
├── dao/              # 数据访问层
│   ├── mysql/        # MySQL 数据库操作
│   └── redis/        # Redis 缓存操作
├── logic/            # 业务逻辑层
├── models/           # 数据模型
├── middlewares/      # 中间件
│   ├── auth.go       # JWT 认证中间件
│   └── ratelimit.go  # 限流中间件
├── router/           # 路由配置
├── pkg/              # 公共包
│   ├── jwt/          # JWT 工具
│   └── snowflake/    # 雪花算法 ID 生成
├── logger/           # 日志配置
├── setting/          # 配置管理
├── static/           # 静态文件（前端资源）
├── docs/             # Swagger 文档
├── main.go           # 程序入口
└── docker-compose.yml # Docker 编排文件
```

## 📚 API 文档

项目集成了 Swagger 文档，启动服务后访问：

```
http://localhost:8084/swagger/index.html
```

### 主要 API 端点

| 功能     | 方法 | 路径                  | 说明                 |
| -------- | ---- | --------------------- | -------------------- |
| 用户注册 | POST | `/api/v1/signup`    | 注册新用户           |
| 用户登录 | POST | `/api/v1/login`     | 用户登录获取 Token   |
| 发布帖子 | POST | `/api/v1/post`      | 发布新帖子（需认证） |
| 帖子列表 | GET  | `/api/v1/posts`     | 获取帖子列表         |
| 帖子详情 | GET  | `/api/v1/post/:id`  | 获取帖子详细信息     |
| 社区列表 | GET  | `/api/v1/community` | 获取所有社区         |
| 投票     | POST | `/api/v1/vote`      | 对帖子投票（需认证） |

## 🏗️ 架构设计

项目采用经典的三层架构：

```
Controller 控制器层
    ↓
Logic 业务逻辑层
    ↓
DAO 数据访问层
    ↓
Database 数据库层
```

### 特色设计

- **雪花算法 ID**: 使用 Snowflake 算法生成分布式唯一 ID
- **Redis 缓存**: 帖子投票数据缓存，提升性能
- **中间件链**: JWT 认证、限流、日志记录等中间件
- **参数校验**: 统一的请求参数验证和错误处理
- **日志分割**: 自动按大小和时间分割日志文件

## 🔧 开发工具

推荐使用以下工具提升开发效率：

- **Air**: 热重载工具，修改代码自动重启服务

```bash
air -c .air.conf
```

- **Make**: 使用 Makefile 简化常用命令

```bash
make build    # 构建项目
make run      # 运行项目
make test     # 运行测试
```

## 📝 TODO

- [ ] 添加文件上传功能
- [ ] 实现评论系统
- [ ] 添加用户关注功能
- [ ] 完善单元测试覆盖率
- [ ] 添加 CI/CD 流程
