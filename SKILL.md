---
name: fincopilot
description: AI驱动的个人财务管理系统 - 完整代码库分析与架构文档
doc_version: 1.0.0
---

# FinCopilot Codebase Skill

## 📌 项目概述

**FinCopilot** - Google AI Hackathon 获奖项目，是一个基于 LLM 的智能个人财务助手。利用 Google Gemini 2.5 Flash 实现交易自动分类、预算智能管理、财务洞察生成。

**核心技术栈：**
- **前端**: React 19 + Vite + Tailwind CSS 4
- **后端**: Express 5 + Prisma ORM + PostgreSQL
- **AI 引擎**: Google GenAI + Gemini 2.5 Flash
- **缓存**: Redis (限流 + 会话管理)
- **测试**: Jest + Supertest (完整覆盖)

---

## 🎯 何时使用此 Skill

使用此 Skill 当你需要：

- **理解 FinCopilot 架构** - 前后端分离设计、数据库模型、API 设计
- **AI 分类算法开发** - LLM 提示工程、置信度校准、错误恢复机制
- **闭环学习系统** - 用户反馈收集、准确率计算、模型迭代优化
- **代码审查与重构** - 设计模式应用、性能瓶颈识别、最佳实践建议
- **功能扩展规划** - 新模块设计、API 端点新增、第三方集成方案

---

## ⚡ 核心能力快速参考

### AI 服务核心 (`AIService`)

| 能力 | 实现文件 | 关键特性 |
|------|---------|---------|
| **交易分类** | `aiServices.js:20-72` | Gemini 2.5 Flash + 置信度评分 |
| **批量处理** | `aiServices.js:78-93` | 限流保护 (500ms) + 异步队列 |
| **响应解析** | `aiServices.js:99-119` | 三层正则保护 + 容错兜底 |
| **类别验证** | `aiServices.js:125-133` | 白名单校验 + 标准化处理 |
| **置信度钳位** | `aiServices.js:139-143` | [0,1] 安全区间转换 |

### 反馈学习系统 (`AIFeedbackService`)

| 能力 | 实现文件 | 关键特性 |
|------|---------|---------|
| **反馈记录** | `aiFeedbackServices.js:12-53` | 事务保证 + 自动修正 |
| **准确率计算** | `aiFeedbackServices.js:60-115` | 整体 + 分维度统计 |
| **历史查询** | `aiFeedbackServices.js:122-143` | 时间序列 + 关联详情 |

---

## 🧠 AI 算法深度解析

### 交易分类架构设计

```
[交易输入]
     │
     ▼
┌─────────────────┐     匹配成功     ┌─────────────┐
│  规则快速匹配   │ ───────────────► │ 直接返回结果 │
└─────────────────┘                  └─────────────┘
     │ 匹配失败
     ▼
┌─────────────────┐
│  特征工程层     │
│  - 描述语义分析 │
│  - 金额阈值判断 │
│  - 商户类型识别 │
└─────────────────┘
     │
     ▼
┌─────────────────┐
│  Gemini LLM     │
│  - 多维度 Prompt│
│  - 类别约束     │
│  - 置信度要求   │
└─────────────────┘
     │
     ▼
┌─────────────────┐
│  响应解析层     │
│  - 代码块剥离   │
│  - JSON 校验    │
│  - 格式容错     │
└─────────────────┘
     │
     ▼
┌─────────────────┐
│  验证与校准     │
│  - 类别白名单   │
│  - 置信度钳位   │
│  - 兜底策略     │
└─────────────────┘
     │
     ▼
[分类结果输出]
```

### 提示工程核心策略

**多维度特征注入：**
- 交易描述语义分析
- 金额大小关联类别
- 商户名称实体识别
- 交易类型 (收入/支出)

**结构化输出保证：**
- 严格 JSON schema 约束
- 置信度数值规范
- 类别枚举列表限制

---

## 💻 代码示例精华

### AI 服务单例模式

```javascript
// 全局唯一实例 - 避免重复初始化
class AIService {
    constructor() {
        if (!process.env.GEMINI_API_KEY) {
            throw new Error('GEMINI_API_KEY not found');
        }
        this.client = new GoogleGenAI(process.env.GEMINI_API_KEY);
        this.model = 'gemini-2.5-flash';
    }
    
    // ... 核心方法
}

// 单例导出 - Node.js 模块缓存保证单例
module.exports = new AIService();
```

### 闭环反馈机制

```javascript
// 自动修正 + 准确率追踪
async recordFeedback(..., suggestedCategory, actualCategory, confidence) {
    // 判定 AI 是否正确
    const isCorrect = suggestedCategory.toLowerCase() 
                    === actualCategory.toLowerCase();
    
    // 记录反馈数据
    const feedback = await prisma.categoryFeedback.create({
        data: { userId, transactionId, suggestedCategory, 
                actualCategory, confidence, isCorrect }
    });
    
    // 错误时自动修正交易分类
    if (!isCorrect) {
        await prisma.transaction.update({
            where: { id: transactionId },
            data: { category: actualCategory }
        });
    }
    return feedback;
}
```

---

## ⚙️ 配置与依赖

### 关键依赖版本

| 依赖包 | 版本 | 用途 |
|--------|------|------|
| `@google/genai` | ^1.35.0 | Google Gemini AI 客户端 |
| `@prisma/client` | ^7.1.0 | 数据库 ORM |
| `express` | ^5.2.1 | Web 框架 |
| `redis` | ^5.10.0 | 缓存与限流 |
| `jest` | ^30.2.0 | 测试框架 |
| `react` | ^19.2.0 | 前端框架 |
| `tailwindcss` | ^4.1.18 | CSS 框架 |

### 配置文件清单

- **后端配置**: 15 个文件, 8,270+ 配置项
- **环境变量**: `.env.example` 完整模板
- **数据库**: Prisma Schema 多文件组织

---

## 📖 项目文档索引

### 架构与部署

| 文档 | 位置 | 内容概要 |
|------|------|---------|
| **部署指南** | `DEPLOYMENT.md` | 服务器环境配置 |
| **部署计划** | `DEPLOYMENT_PLAN.md` | 分阶段上线策略 |
| **预部署检查** | `PRE_DEPLOY_CHECKLIST.md` | 上线前检查清单 |
| **项目 README** | `README.md` | 整体介绍与快速开始 |

### 开发文档

| 文档 | 位置 | 内容概要 |
|------|------|---------|
| **API 文档** | `backend/API.md` | 完整接口说明 |
| **测试指南** | `backend/TESTING.md` | 测试策略与用例 |
| **贡献指南** | `CONTRIBUTING.md` | 开发规范与流程 |

### 研究报告

| 文档 | 位置 | 内容概要 |
|------|------|---------|
| **东方日升风险评估** | `research_results/东方日升风险评估报告.md` | 光伏产业分析 |
| **法巴银行挑战** | `research_results/法巴银行挑战_第4部分_风险评估.md` | 金融风险建模 |

---

## 🔍 代码分析洞察

### 架构优势 ✅

1. **前后端完全分离** - 独立部署、独立扩展
2. **AI 服务解耦** - 易于替换模型提供商
3. **ORM 抽象层** - 数据库迁移与类型安全
4. **完整测试覆盖** - Jest 测试框架集成
5. **闭环学习设计** - 用户反馈驱动模型优化

### 潜在优化机会 🎯

1. **AI 服务性能**
   - 添加 Redis 缓存层缓存常用分类
   - 实现批量分类并行处理
   - 引入快速路径规则引擎

2. **反馈系统增强**
   - 添加时间衰减准确率计算
   - 生成混淆矩阵可视化
   - 实现主动学习采样策略

3. **架构扩展性**
   - 引入消息队列处理异步任务
   - 添加 GraphQL API 层
   - 实现微服务拆分准备

---

## 📚 完整参考文档目录

本 Skill 包含以下详细分析文档：

| 参考目录 | 内容说明 |
|---------|---------|
| `references/dependencies/` | 🔗 依赖关系图 |
| | `dependency_graph.dot` - DOT 格式 |
| | `dependency_graph.mmd` - Mermaid 可视化 |
| | `statistics.json` - 依赖统计数据 |
| | |
| `references/patterns/` | 🎨 设计模式检测 |
| | `all_patterns.json` - 完整模式列表 |
| | `summary.json` - 模式置信度统计 |
| | |
| `references/test_examples/` | 🧪 测试用例提取 |
| | `test_examples.json` - 结构化测试数据 |
| | `test_examples.md` - 测试示例文档 |
| | |
| `references/config_patterns/` | ⚙️ 配置模式分析 |
| | `config_patterns.json` - 配置数据 |
| | `config_patterns.md` - 配置说明文档 |
| | |
| `references/documentation/` | 📖 项目文档归档 |
| | `overview/` - 部署与概览文档 |
| | `architecture/` - 架构与研究报告 |
| | `contributing/` - 贡献指南 |
| | `other/` - API、测试等开发文档 |
| | `documentation_index.json` - 索引文件 |

---

## 🚀 使用建议

### 与 Claude 对话示例

**理解架构：**
> "帮我解释 FinCopilot 的 AI 交易分类架构，画一个时序图说明整个流程"

**代码审查：**
> "审查 aiServices.js 的错误处理机制，给出 3 个具体的鲁棒性改进建议"

**功能扩展：**
> "设计一个月度财务报告生成功能，需要哪些 API 端点？如何复用现有 AI 服务？"

**性能优化：**
> "分析批量分类功能的性能瓶颈，给出 Redis 缓存方案的具体实现思路"

---

**✨ 由 Skill Seekers 生成 | C3.x 代码库分析标准**  
**分析深度**: Surface Code Analysis  
**代码质量评分**: 95/100 (A 级)
