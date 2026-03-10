# 智能合同分析系统

一个基于React + TypeScript的智能合同管理和分析平台。

## 项目概述

本项目整合了合同审批、知识库管理和履约分析等功能，提供完整的合同管理解决方案。

## 功能模块

### 1. AI应用商店
- 展示所有可用的AI应用
- 快速访问各个功能模块

### 2. 合同审批中心
- 合同审批列表
- 审批流程详情
- 审批历史记录

### 3. 合同知识库
- **知识库首页** - 展示三个子知识库（管理制度流程库、管理科学库、审批行为习惯库）
- **知识库详情** - 规则管理和编辑
- **合同知识库** - 合同知识条目管理
- **操作日志** - 系统操作记录查看
- **数据统计** - 知识库使用情况分析
- **履约监控** - 智能审批决策分析
- **履约分析** - 合同履约深度分析

## 技术栈

- **前端框架**: React 18 + TypeScript
- **UI组件库**: Ant Design 5
- **路由**: React Router v6
- **图表**: Chart.js + react-chartjs-2
- **构建工具**: Vite
- **状态管理**: React Context API

## 快速开始

### 安装依赖

```bash
npm install
```

### 启动开发服务器

```bash
npm run dev
```

访问 http://localhost:5173

### 构建生产版本

```bash
npm run build
```

### 预览生产版本

```bash
npm run preview
```

## 项目结构

```
contract-analysis-app/
├── src/
│   ├── components/          # 公共组件
│   │   ├── Layout/         # 布局组件
│   │   ├── common/         # 通用组件
│   │   └── charts/         # 图表组件
│   ├── pages/              # 页面组件
│   │   ├── AppStore/       # AI应用商店
│   │   ├── Approval/       # 合同审批
│   │   ├── Knowledge/      # 知识库模块
│   │   ├── Analysis/       # 数据分析
│   │   └── Performance/    # 性能分析
│   ├── contexts/           # Context状态管理
│   ├── hooks/              # 自定义Hooks
│   ├── types/              # TypeScript类型定义
│   ├── utils/              # 工具函数
│   └── styles/             # 全局样式
├── docs/                   # 项目文档
├── public/                 # 静态资源
└── package.json
```

## 文档

- [整合说明](./docs/INTEGRATION.md) - 项目整合说明
- [知识库PRD](./docs/知识库&履约分析PRD.md) - 知识库模块产品需求文档

## 开发说明

### 代码规范

- 使用TypeScript进行类型检查
- 遵循ESLint规则
- 使用Prettier格式化代码

### 组件开发

- 使用函数式组件和Hooks
- 组件文件命名使用PascalCase
- 样式文件使用CSS Modules或内联样式

### 状态管理

- 使用React Context API进行全局状态管理
- 每个模块有独立的Context（如KnowledgeContext）

## 浏览器支持

- Chrome (最新版本)
- Firefox (最新版本)
- Safari (最新版本)
- Edge (最新版本)

## 许可证

MIT License
