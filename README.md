# ClaudeClaw

> Claude Code Communication Gateway

让 Claude Code 用户从任何终端继续会话。

## 特性

- 🌐 **Web 远程访问** - 从任意浏览器访问 CLI 会话
- 💬 **多平台支持** - 计划支持微信、钉钉、飞书、Telegram 等
- 🔒 **安全隧道** - 通过 Cloudflare Tunnel 安全暴露本地服务
- 📱 **无 claude.ai 依赖** - 支持任意 API 提供商

## 开发状态

🚧 **Phase 1: MVP 开发中**

- [x] 项目架构设计
- [x] Agent 团队配置
- [ ] 核心网关实现
- [ ] Web Plugin
- [ ] CLI 集成

## 文档

- [设计文档](docs/REMOTE_CONTROL_DESIGN.md)

## 技术栈

- TypeScript
- Node.js
- WebSocket
- Cloudflare Tunnel
- xterm.js

## 许可证

MIT