# ClaudeClaw - Claude Code Communication Gateway

> 让你在任何终端继续 Claude Code 会话

## Project Vision

ClaudeClaw 是一个通讯网关，让 Claude Code 用户能够：
- 从任意浏览器远程访问 CLI 会话
- 通过微信、钉钉、飞书、Telegram 等平台与 Claude Code 交互
- 无需 claude.ai 订阅，支持任意 API 提供商

## Agent Team

本项目拥有一支专业 Agent 团队，按需调度：

| Agent | 职责 | 触发词 |
|-------|------|--------|
| `gateway-architect` | 网关架构设计 | architect, design, system design |
| `plugin-developer` | 平台插件开发 | plugin, channel, platform, integration |
| `tunnel-engineer` | 隧道解决方案 | tunnel, cloudflare, ngrok, expose |
| `session-capturer` | 会话捕获机制 | session, capture, hook, state |

### 从 ECC 继承的 Agents

| Agent | 用途 |
|-------|------|
| `planner` | 复杂功能实现规划 |
| `architect` | 系统架构决策 |
| `tdd-guide` | 测试驱动开发 |
| `code-reviewer` | 代码质量审查 |
| `security-reviewer` | 安全漏洞检测 |
| `build-error-resolver` | 构建错误修复 |

### 调度原则

1. **复杂功能** → `planner` + `gateway-architect`
2. **插件开发** → `plugin-developer` + `tdd-guide`
3. **隧道问题** → `tunnel-engineer`
4. **会话同步** → `session-capturer`
5. **代码完成后** → `code-reviewer` + `security-reviewer`

## Project Skills

| Skill | 用途 |
|-------|------|
| `typescript-gateway` | TypeScript 网关开发模式 |
| `backend-patterns` | 后端架构模式 (ECC) |
| `security-review` | 安全检查清单 (ECC) |
| `tdd-workflow` | TDD 工作流 (ECC) |
| `verification-loop` | 验证循环 (ECC) |

## Development Workflow

### Phase 1: MVP (当前阶段)

```
目标: Web 远程访问

任务:
├── [ ] 核心网关框架
│   ├── Session Manager
│   ├── Message Router
│   ├── Plugin Loader
│   └── Auth Manager
│
├── [ ] Web Plugin
│   ├── WebSocket Server
│   ├── Tunnel Manager
│   └── xterm.js UI
│
└── [ ] CLI 集成
    ├── /rc 命令
    └── Hooks 集成
```

### 开发检查点

每完成一个模块后运行：

```bash
# 1. 类型检查
npm run typecheck

# 2. 测试
npm run test:coverage

# 3. 构建
npm run build

# 4. 安全检查
npm audit
```

## File Structure

```
.claude/
├── CLAUDE.md              # 本文件 - Orchestrator
├── agents/
│   ├── gateway-architect.md
│   ├── plugin-developer.md
│   ├── tunnel-engineer.md
│   └── session-capturer.md
├── skills/
│   └── typescript-gateway.md
└── commands/
    └── (future commands)

src/
├── core/
│   ├── gateway.ts
│   ├── session-manager.ts
│   ├── message-router.ts
│   ├── auth-manager.ts
│   └── plugin-loader.ts
├── plugins/
│   ├── types.ts
│   └── web/
├── hooks/
└── utils/

web/
├── index.html
├── app.tsx
└── styles.css

docs/
├── REMOTE_CONTROL_DESIGN.md
├── ARCHITECTURE.md
└── PLUGIN_DEVELOPMENT.md
```

## Key Decisions

| 决策 | 选择 | 理由 |
|------|------|------|
| 语言 | TypeScript | 类型安全，与 Claude Code 一致 |
| 运行时 | Node.js | 生态丰富，WebSocket 支持好 |
| 隧道 | Cloudflare Tunnel | 免费，支持 WebSocket，无需账号 |
| Web UI | xterm.js | 终端风格，与 CLI 一致 |
| 测试 | Vitest | 快速，ESM 原生支持 |

## Checkpoints

### Checkpoint 1: 国内平台 API 研究
- **状态**: ⏳ 待研究
- **优先级**: Phase 3 启动前
- **内容**: 研究 OpenClaw 如何接入企业微信、钉钉、飞书

## Security Checklist

在每次提交前检查：

- [ ] 无硬编码密钥 (API keys, tokens)
- [ ] Token 使用 UUID v4 生成
- [ ] WebSocket 连接需要认证
- [ ] 用户输入经过验证
- [ ] 错误消息不暴露敏感信息

## Quick Commands

```bash
# 开发
npm run dev

# 测试
npm test

# 构建
npm run build

# 类型检查
npm run typecheck
```

## Status Tracking

当前会话状态将通过 hooks 自动更新到 session buffer。

---

**记住**: 这是一个开源项目，代码质量和文档同等重要。每个功能都应该有清晰的文档和测试。