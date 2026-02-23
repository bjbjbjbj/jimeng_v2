# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

实现即梦API调用的网站项目，全程使用AI进行编写，拆分为项目技术验证和进度记录，使用git维护。

### Git Repository

- **仓库地址**: https://github.com/bjbjbjbj/jimeng_v2

## Development Workflow

### Development Approach

1. **先验证后开发**：必须先实现基本demo的测试验证，通过后再进行完整项目编写
2. **文档记录**：
   - 技术研究文档保存到 `architecture.md`
   - 任务文档保存到 `task.json`，必须包含任务状态
3. **版本控制**：使用git维护项目进度

### Environment Files

- `.env.local` - 需要填写真实的API密钥（用户手动配置）

## When to Stop and Request Human Assistance

必须停止任务并请求人工帮助的情况：

### 缺少环境配置
- `.env.local` 需要填写真实的 API 密钥
- Supabase 项目需要创建和配置
- 外部服务需要开通账号

### 外部依赖不可用
- 第三方 API 服务宕机
- 需要人工授权的 OAuth 流程
- 需要付费升级的服务

## Documentation Files

| 文件 | 用途 |
|------|------|
| `architecture.md` | 技术研究文档 |
| `task.json` | 任务跟踪文档（必须包含任务状态） |