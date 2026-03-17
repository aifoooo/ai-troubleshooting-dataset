# 飞书卡片 Footer 不显示问题排查实录

> 一个看似简单的功能，排查过程一波三折，最终发现配置和代码都不是关键。

## 问题背景

在 OpenClaw 中配置了飞书卡片 footer，期望在消息底部显示 token 使用量等信息。

配置如下：

```json
{
  "channels": {
    "feishu": {
      "footer": {
        "elapsed": true,
        "status": true
      }
    }
  }
}
```

配置完成后，footer 始终不显示。

---

## 第一层排查：版本问题

### 发现

查看 OpenClaw CHANGELOG，发现 footer 功能处于 **"Unreleased"** 状态：

```
## Unreleased
- feat(feishu): add card footer with agent/model/provider info
```

这说明功能已开发，但可能需要最新版本。

### 解决

升级 OpenClaw：

```bash
# 当前版本
openclaw --version
# OpenClaw 2026.3.8

# 升级
npm install -g openclaw@latest

# 升级后
openclaw --version
# OpenClaw 2026.3.13
```

### 意外：Node.js 版本不兼容

升级后发现 Gateway 无法启动，报错：

```
Error: Node.js version 22.12.0 is not supported. Minimum required: 22.16.0
```

升级 Node.js：

```bash
# 安装最新 LTS
nvm install 22.22.1
nvm use 22.22.1

# 更新 systemd 服务路径
# 因为 OpenClaw 安装在新 Node 版本下
```

### 结果

升级完成后，Gateway 正常运行，但 footer **仍然不显示**。

---

## 第二层排查：权限问题

### 背景

之前遇到过飞书 HTTP 400 错误，当时发现是缺少飞书应用的 API 权限。

### 操作

在飞书开放平台添加权限：

- `cardkit:card:read`
- `cardkit:card:write`
- `im:message`
- `im:message:send_as_bot`

### 结果

权限配置正确，之前的 HTTP 400 错误解决了，但 footer **仍然不显示**。

---

## 第三层排查：日志分析

### 关键发现

查看消息处理日志时间线：

| 时间 | 事件 |
|------|------|
| 14:42:04 | LLM 开始处理 |
| 14:42:50 | LLM 响应完成（46秒） |
| **14:42:51** | 创建 streaming card |
| 14:42:52 | 关闭 streaming card |

**问题**：streaming card 是在 LLM 响应**完成后**才创建的！

### 错误的分析方向

当时认为这是因为 `renderMode` 默认值是 `"auto"`，导致 streaming card 创建时机不对。于是修改配置：

```json
{
  "channels": {
    "feishu": {
      "renderMode": "card"
    }
  }
}
```

重启 Gateway 后，streaming 确实提前启动了，但 footer **仍然不显示**。

---

## 第四层排查：源码分析（错误方向）

### 错误的假设

查看源码中 `resolveCardNote` 的实现，认为 footer 是在 streaming card 关闭时更新的：

```javascript
// extensions/feishu/src/reply-dispatcher.ts

const closeStreaming = async () => {
  // ...
  const finalNote = resolveCardNote(agentId, identity, prefixContext.prefixContext);
  await streaming.close(text, { note: finalNote });
};
```

这个分析方向是错的。

---

## 真正的答案

### 发现

在飞书对话框中输入 `/usage full` 后，footer 终于显示了！

```
Usage: 325k in / 692 out · est $0.0000 · session agent:mime-feishu:feishu:direct:ou_xxx
```

显示内容包括：
- Token 使用量（in/out）
- 预估成本
- 会话标识

### 原因

OpenClaw 提供了一个命令来控制 footer 显示：

```
/usage <off|tokens|full|cost>
```

| 参数 | 效果 |
|------|------|
| `off` | 关闭 usage footer |
| `tokens` | 显示 token 使用量 |
| `full` | 显示完整信息（token + 成本 + 会话） |
| `cost` | 显示成本信息 |

配置文件中的 `footer.elapsed` 和 `footer.status` 只是**默认值**，实际显示由**会话级别**的 `/usage` 命令控制。

---

## 问题总结

### 根本原因

**会话级别的 `/usage` 命令未设置为 `full`**

- 配置文件中的 `footer` 配置只是全局默认值
- 每个会话可以独立控制 footer 显示
- 默认情况下会话的 usage 显示是关闭的

### 错误的排查方向

1. 版本问题 - 升级是必要的，但不是根因
2. 权限问题 - 解决了 HTTP 400，但不是根因
3. renderMode 配置 - 影响的是 streaming 行为，不是 footer 显示
4. 源码分析 - 分析了半天，但方向错了

### 正确的答案

**在飞书中输入 `/usage full` 即可**

---

## 经验教训

### 1. 命令比配置更重要

OpenClaw 有很多命令行交互功能，有些功能是通过命令动态控制的，而不是静态配置。排查问题时应该先了解有哪些可用命令。

### 2. 官方文档是第一选择

如果有官方文档，应该先查阅文档了解功能的使用方式。这次折腾了半天，如果早点看文档可能几分钟就解决了。

### 3. 功能发现渠道

- 查看命令帮助：`/help`
- 查看 OpenClaw 文档
- 查看源码中的命令定义

### 4. 会话级 vs 全局配置

很多功能有"全局默认值"和"会话级别"两层控制：
- 全局默认值：配置文件
- 会话级别：运行时命令

会话级别的设置会覆盖全局默认值。

---

## 附录：相关命令

| 命令 | 作用 |
|------|------|
| `/usage off` | 关闭 footer |
| `/usage tokens` | 显示 token 使用量 |
| `/usage full` | 显示完整信息（token + 成本 + 会话） |
| `/usage cost` | 显示成本信息 |
| `/help` | 查看帮助 |
| `/status` | 查看状态 |

---

## 完整配置示例

```json
{
  "channels": {
    "feishu": {
      "enabled": true,
      "appId": "cli_xxx",
      "appSecret": "xxx",
      "footer": {
        "elapsed": true,
        "status": true
      }
    }
  }
}
```

**注意**：以上配置是默认值，实际显示需要在会话中执行 `/usage full`。

---

*排查时间：2026-03-17*
*OpenClaw 版本：2026.3.13*
*Node.js 版本：22.22.1*
