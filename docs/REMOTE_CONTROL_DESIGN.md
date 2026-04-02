# ClaudeClaw

> Claude Code 的专属通讯网关 - 让你在任何终端继续 Claude Code 会话

## 项目概述

### 背景

Claude Code 官方的 `/remote-control` 和 `Channels` 功能存在限制：
- 需要 claude.ai 订阅 (Pro/Max/Team/Enterprise)
- 必须通过 claude.ai OAuth 认证
- 不支持第三方 API 提供商（如阿里云 DashScope、OpenRouter 等）

**ClaudeClaw** 是一个独立于 claude.ai 基础设施的通讯网关，让任何 Claude Code 用户都能实现远程会话控制。

### 目标愿景

**短期目标**: Web 远程访问
- 从任意设备的浏览器访问当前 CLI 会话
- 实时查看对话内容
- 双向发送消息

**长期愿景**: 多平台通讯助手
- 支持微信、企业微信、飞书、钉钉
- 支持 Telegram、Discord、WhatsApp
- 成为 Claude Code 的专属通讯中心

### 与 OpenClaw 的差异化定位

| 维度 | OpenClaw | ClaudeClaw |
|------|----------|------------|
| **定位** | 独立 AI Agent 平台 | Claude Code 通讯网关 |
| **用户群** | 需要完整 AI 解决方案 | Claude Code 用户 |
| **集成深度** | 独立运行 | 与 CLI 深度集成 (hooks, session) |
| **启动方式** | 独立服务 | 在 Claude Code 中使用 `/rc` |
| **数据流** | Agent → 平台 | CLI ↔ Gateway ↔ 平台 |

---

## 系统架构

### 整体架构图

```
                    ┌─────────────────────────────────────┐
                    │         Claude Code Session         │
                    │        (Local CLI Process)          │
                    └─────────────────┬───────────────────┘
                                      │
                                      ▼
                    ┌─────────────────────────────────────┐
                    │       Session Capture Layer         │
                    │    (Hooks: PostToolUse, etc.)       │
                    └─────────────────┬───────────────────┘
                                      │
                                      ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                        ClaudeClaw Gateway Core                          │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐    │
│  │  Session    │  │   Message   │  │    Auth     │  │   Plugin    │    │
│  │  Manager    │  │   Router    │  │   Manager   │  │   Loader    │    │
│  └─────────────┘  └─────────────┘  └─────────────┘  └─────────────┘    │
└─────────────────────────────────────┬───────────────────────────────────┘
                                      │
          ┌───────────────────────────┼───────────────────────────┐
          │                           │                           │
          ▼                           ▼                           ▼
   ┌─────────────┐            ┌─────────────┐            ┌─────────────┐
   │  Web Plugin │            │Telegram Plg │            │ WeChat Plg  │
   │ (Phase 1)   │            │ (Phase 2)   │            │ (Phase 3)   │
   └──────┬──────┘            └──────┬──────┘            └──────┬──────┘
          │                           │                           │
          ▼                           ▼                           ▼
   ┌─────────────┐            ┌─────────────┐            ┌─────────────┐
   │ Cloudflare  │            │ Telegram    │            │ 企业微信/   │
   │  Tunnel     │            │ Bot API     │            │ 钉钉 API    │
   └─────────────┘            └─────────────┘            └─────────────┘
```

### 核心组件

| 组件 | 职责 |
|------|------|
| **Session Manager** | 管理 Claude Code 会话状态、生命周期 |
| **Message Router** | 消息路由、格式转换、广播 |
| **Auth Manager** | Token 生成、验证、权限控制 |
| **Plugin Loader** | 动态加载、管理通讯平台插件 |

---

## 插件系统

### 插件接口定义

```typescript
interface ChannelPlugin {
  name: string;           // 插件名称
  version: string;        // 版本号
  platforms: string[];    // 支持的平台
  
  // 生命周期
  init(config: PluginConfig): Promise<void>;
  start(): Promise<void>;
  stop(): Promise<void>;
  
  // 消息收发
  sendMessage(target: string, content: MessageContent): Promise<void>;
  onMessage(callback: (msg: IncomingMessage) => void): void;
}
```

### 消息格式

```typescript
interface Message {
  id: string;
  platform: 'web' | 'telegram' | 'wechat' | 'feishu' | 'dingtalk';
  sender: string;
  content: string | Image | File;
  timestamp: number;
  replyTo?: string;
}
```

---

## Roadmap

### Phase 1: Web Gateway (MVP)

**目标**: 实现基础 Web 远程访问

**时间**: 2 周

```
实现内容:
├── 核心网关框架
│   ├── Session Manager      # 会话状态管理
│   ├── Message Router       # 消息路由转发
│   ├── Plugin Loader        # 插件加载器
│   └── Auth Manager         # Token 认证
│
├── Web Plugin
│   ├── WebSocket Server     # 实时通信
│   ├── Tunnel Manager       # Cloudflare Tunnel
│   └── xterm.js Web UI      # 终端风格界面
│
└── CLI 集成
    ├── /rc 命令             # 启动远程控制
    └── Hooks 集成           # 捕获会话内容
```

**验证标准**:
- [ ] `/rc` 启动后显示 Tunnel URL
- [ ] 手机浏览器可访问 URL
- [ ] 实时显示 CLI 会话内容
- [ ] 支持从网页发送消息

---

### Phase 2: 国际通讯平台

**目标**: 添加 Telegram, Discord, WhatsApp

**时间**: 3 周

```
实现内容:
├── Telegram Plugin
│   ├── Bot API 集成
│   ├── 消息格式转换
│   └── 权限控制 (allowlist)
│
├── Discord Plugin
│   ├── Bot 集成
│   ├── 频道管理
│   └── Slash Commands
│
└── WhatsApp Plugin
    ├── Business API 集成
    └── 消息模板
```

---

### Phase 3: 国内通讯平台

**目标**: 添加企业微信、钉钉、飞书

**时间**: 4 周

```
实现内容:
├── 企业微信 Plugin
│   ├── 应用配置
│   ├── 消息加密/解密
│   └── 通讯录同步
│
├── 钉钉 Plugin
│   ├── 机器人配置
│   ├── Stream 模式
│   └── 审批流集成
│
└── 飞书 Plugin
    ├── 自建应用
    ├── 事件订阅
    └── 卡片消息
```

---

### Phase 4: 高级功能

**目标**: 企业级功能

**时间**: 持续迭代

```
实现内容:
├── 多会话管理
├── 消息队列 (离线消息)
├── Webhook 支持 (CI/CD 集成)
├── REST API 开放
└── Web 管理后台
```

---

## Checkpoints

### Checkpoint 1: 国内平台 API 开放性研究

**背景**: OpenClaw 已经支持企业微信、钉钉、飞书等国内平台，这表明这些平台对外部接入有一定程度的开放。

**待研究问题**:
1. OpenClaw 是如何接入企业微信、钉钉、飞书的？
2. 这些平台对外开放了哪些官方 API？
3. 个人开发者 vs 企业开发者，接入门槛有何不同？
4. 是否需要企业资质才能使用相关 API？
5. OpenClaw 的实现方案是否可以参考或复用？

**研究方法**:
- 阅读 OpenClaw 源码中相关插件的实现
- 查阅企业微信、钉钉、飞书的官方开放平台文档
- 对比 OpenClaw 的接入方式与官方推荐方式

**优先级**: Phase 3 启动前完成

**状态**: ⏳ 待研究

---

## 技术栈

| 层级 | 技术选择 | 理由 |
|------|----------|------|
| **核心框架** | Node.js + TypeScript | 轻量、生态丰富、与 Claude Code 一致 |
| **插件系统** | 动态加载 + 标准接口 | 可扩展、社区可贡献 |
| **消息路由** | 事件驱动模式 | 解耦、高效 |
| **存储** | SQLite / 文件 | 轻量、无需外部依赖 |
| **Web UI** | React + xterm.js | 终端风格、可定制 |
| **隧道** | Cloudflare Tunnel | 免费、自动 TLS、支持 WebSocket |

---

## 项目结构

```
claudeclaw/
├── package.json
├── README.md
├── LICENSE (MIT)
├── tsconfig.json
│
├── src/
│   ├── core/
│   │   ├── gateway.ts           # 网关主入口
│   │   ├── session-manager.ts   # 会话管理
│   │   ├── message-router.ts    # 消息路由
│   │   ├── auth-manager.ts      # 认证管理
│   │   └── plugin-loader.ts     # 插件加载器
│   │
│   ├── plugins/
│   │   ├── types.ts             # 插件接口定义
│   │   ├── web/                 # Phase 1
│   │   │   ├── index.ts
│   │   │   ├── server.ts
│   │   │   └── tunnel.ts
│   │   ├── telegram/            # Phase 2
│   │   ├── discord/             # Phase 2
│   │   ├── whatsapp/            # Phase 2
│   │   ├── wework/              # Phase 3 (企业微信)
│   │   ├── dingtalk/            # Phase 3
│   │   └── feishu/              # Phase 3
│   │
│   ├── hooks/
│   │   ├── capture-output.ts    # PostToolUse
│   │   └── capture-input.ts     # UserPromptSubmit
│   │
│   └── utils/
│       ├── qr.ts                # QR 码生成
│       └── logger.ts            # 日志工具
│
├── web/                         # Web UI
│   ├── index.html
│   ├── app.tsx
│   └── styles.css
│
├── commands/
│   ├── rc.md                    # /rc 命令
│   └── rc-stop.md               # /rc-stop 命令
│
├── config/
│   └── default.json             # 默认配置
│
└── docs/
    ├── ARCHITECTURE.md          # 架构文档
    ├── PLUGIN_DEVELOPMENT.md    # 插件开发指南
    └── PLATFORM_SETUP.md        # 各平台配置指南
```

---

## 安装和使用 (预期)

### 安装

```bash
# npm 全局安装
npm install -g claudeclaw

# 或在项目中安装
npm install claudeclaw --save-dev
```

### 使用

```bash
# 在 Claude Code 中
/rc                          # 启动远程控制 (自动选择 web)
/rc --platform telegram      # 启动并连接 Telegram
/rc --platform all           # 启动所有已配置的平台

# 停止
/rc-stop
```

### 配置

```json
// ~/.claude/claudeclaw/config.json
{
  "platforms": {
    "web": {
      "enabled": true,
      "port": 0
    },
    "telegram": {
      "enabled": false,
      "token": "YOUR_BOT_TOKEN"
    }
  },
  "security": {
    "allowlist": ["YOUR_USER_ID"]
  }
}
```

---

## 许可证

MIT License

---

## 致谢

- [Claude Code](https://github.com/anthropics/claude-code) - Anthropic 官方 CLI
- [OpenClaw](https://github.com/openclaw/openclaw) - 开源 AI Agent 平台，架构参考
- [xterm.js](https://xtermjs.org/) - 终端 UI 库
- [Cloudflare Tunnel](https://developers.cloudflare.com/tunnel/) - 免费隧道服务