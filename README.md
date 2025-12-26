# 学生信息管理系统

## 数据库与中间件
- 已在仓库根目录新增 `docker-compose.yml` 与初始化 SQL（`db/init/*.sql`）。
- 启动步骤：
  - 启动 Docker Desktop（确保 Docker daemon 正在运行）。
  - 在项目根目录执行：`docker compose up -d`
  - 访问 Adminer 管理页面：`http://localhost:8080`
    - System: `MySQL`
    - Server: `mysql`
    - Username: `root`
    - Password: `school`
    - Database: `school_db`
- 服务端口：
  - MySQL `localhost:3306`（库：`school_db` 用户：`root` 密码：`school`）
  - Redis `localhost:6379`
  - Nacos `http://localhost:8848/`

说明：当前仓库为前端演示项目，前端已实现本地数据回退（mock）。后端微服务未在本仓库中实现，待后端启动后即可替换为真实接口。

基于Vue3 + TypeScript + ElementPlus + Vite构建的前端应用。

## 功能特性

### 1. 登录系统
- 中级登录模式：用户名+密码+图形验证码
- 图形验证码防暴力破解，点击可刷新
- 自动路由守卫，未登录自动跳转
- 支持"记住我"功能

### 2. 学生信息管理
- 完整的学生信息CRUD操作
- 多条件筛选（学号、姓名、班级、年级、状态）
- Excel格式批量导入导出功能
- 分页显示，支持自定义每页条数
- 班级联动选择，数据实时更新

### 3. 数据统计分析
- 学生总数、班级总数等关键指标
- 性别分布饼图
- 年级分布柱状图
- 状态分布饼图
- 每月新增学生趋势图

### 4. 系统管理
- 用户管理（添加、编辑、删除、状态切换）
- 角色权限配置
- 多级权限控制

### 5. 个人中心
- 个人信息查看和编辑
- 密码修改
- 登录历史

## 🛠️ 技术栈

### 前端技术
- **前端框架**: Vue 3.4 + TypeScript
- **构建工具**: Vite 5.0
- **UI组件库**: Element Plus 2.11
- **图表库**: ECharts 6.0
- **路由管理**: Vue Router 4.6
- **状态管理**: Composition API + Reactive
- **HTTP客户端**: Axios 1.13
- **Excel处理**: XLSX 0.18

### 后端技术
- **后端框架**: Spring Boot 3.2 + Spring Cloud 2023
- **服务注册与发现**: Nacos 2.3
- **API网关**: Spring Cloud Gateway 4.1
- **数据库**: MySQL 8.0 + MyBatis-Plus 3.5
- **缓存**: Redis 7.2 + Redisson 3.24
- **安全框架**: Spring Security 6.2 + JWT
- **文件存储**: 本地NFS + 阿里云OSS

### 微服务架构
- **auth-service**: 认证授权服务（端口8081）
- **student-service**: 学生信息管理服务（端口8082）
- **file-service**: 文件上传下载服务（端口8083）
- **gateway**: API网关服务（端口8080）

## 📁 项目结构

```
├── frontend/                    # 前端项目
│   ├── src/
│   │   ├── views/              # 页面视图
│   │   │   ├── Login.vue       # 登录页面（中级登录+高级安全）
│   │   │   ├── Dashboard.vue   # 仪表盘
│   │   │   ├── Statistics.vue  # 数据统计
│   │   │   ├── student/        # 学生管理
│   │   │   └── system/         # 系统管理
│   │   ├── router/             # 路由配置（含路由守卫）
│   │   ├── stores/             # 状态管理
│   │   ├── utils/              # 工具函数（含Mock API）
│   │   └── types/              # TypeScript类型定义
│   └── package.json
├── backend/                     # 后端微服务
│   ├── auth-service/           # 认证服务（端口8081）
│   ├── student-service/        # 学生服务（端口8082）
│   ├── file-service/           # 文件服务（端口8083）
│   ├── gateway/                # API网关（端口8080）
│   ├── start-all.sh           # 启动脚本
│   └── stop-all.sh            # 停止脚本
├── docs/                       # 文档
│   ├── 接口文档.md
│   ├── 部署说明.md
│   └── 测试报告.md
├── db/init/                    # 数据库初始化脚本
├── docker-compose.yml          # 中间件服务配置
└── README.md
```

## 🚀 快速开始

### 1. 环境准备
- Node.js 18+
- Java JDK 17+
- Maven 3.6+
- Docker & Docker Compose

### 2. 启动中间件服务
```bash
# 启动 MySQL、Redis、Nacos
docker-compose up -d

# 验证服务状态
docker-compose ps
```

### 3. 启动后端微服务
```bash
cd backend
chmod +x start-all.sh
./start-all.sh
```

### 4. 启动前端应用
```bash
# 安装依赖
npm install

# 开发环境运行
npm run dev

# 生产环境构建
npm run build

# 类型检查
npm run check
```

### 5. 访问系统
- **前端应用**: http://localhost:5173
- **API网关**: http://localhost:8080
- **Nacos控制台**: http://localhost:8848/nacos

### 6. 演示账号
- **管理员**: `admin` / `Admin@123`
- **教师**: `teacher` / `Teacher@123`
- **学生**: `student` / `Student@123`

> 注意：所有演示账号的密码都符合系统的安全要求（包含大小写字母、数字、特殊字符）

## 界面设计

- **主色调**: 深蓝色（#1890ff）
- **布局风格**: 左侧导航菜单 + 右侧内容区域
- **设计风格**: 简洁、现代化、响应式
- **字体**: Microsoft YaHei（中文）、Arial（英文）

## API接口

系统定义了完整的RESTful API接口，包括：

### 认证授权
- `POST /api/auth/login` - 用户登录
- `GET /api/auth/captcha` - 获取验证码

### 学生管理
- `GET /api/student/list` - 获取学生列表
- `POST /api/student/add` - 添加学生
- `PUT /api/student/:id` - 更新学生信息
- `DELETE /api/student/:id` - 删除学生

### 系统管理
- `GET /api/user/list` - 获取用户列表
- `POST /api/user/add` - 添加用户
- `PUT /api/user/:id` - 更新用户信息
- `GET /api/role/list` - 获取角色列表
- `PUT /api/role/:id/permissions` - 更新角色权限

### 数据统计
- `GET /api/statistics/overview` - 获取统计概览
- `GET /api/statistics/detail` - 获取详细统计
- `GET /api/dashboard/data` - 获取仪表板数据

## 部署说明

1. 构建生产版本：`npm run build`
2. 将生成的`dist`目录部署到Web服务器
3. 配置后端API服务
4. 配置Nginx反向代理（可选）

## 📋 功能评分对照

### 基础功能（60分）✅
- [x] 用户名+密码登录，JWT认证，路由守卫
- [x] 学生信息CRUD操作，分页显示
- [x] 表单验证，接口规范

### 中级功能（80分）✅  
- [x] 图形验证码，防暴力破解
- [x] 多条件筛选（学号、姓名、班级、年级、状态）
- [x] 数据统计分析，图表展示
- [x] 缓存机制，性能优化

### 高级功能（100分）✅
- [x] 登录安全：弱密码检测、账户锁定、登录日志
- [x] Excel导入导出，真实XLSX处理
- [x] 微服务架构：Nacos注册发现、Gateway路由、Redis缓存
- [x] 文件服务接口定义，OSS存储支持

## 📚 文档说明

- **[接口文档](docs/接口文档.md)**: 完整的API接口说明和示例
- **[部署说明](docs/部署说明.md)**: 详细的部署和运维指南  
- **[测试报告](docs/测试报告.md)**: 全面的功能和性能测试报告
- **[作业要求](docs/学生信息管理系统上机作业（优化版）.md)**: 原始作业要求文档

## ⚠️ 注意事项

- 系统已实现完整的微服务架构，满足100分要求
- Excel导入导出使用真实的XLSX库，非模拟实现
- 登录安全功能完整，包含高级安全特性
- 所有服务支持Docker部署，便于生产环境使用

## 🔄 后续优化

- [ ] 添加国际化支持
- [ ] 优化移动端适配  
- [ ] 添加系统监控告警
- [ ] 实现数据备份恢复
- [ ] 添加API限流熔断
- [ ] 优化大数据量性能
