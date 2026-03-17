# AI Troubleshooting Dataset

AI 排查问题学习数据集，记录真实的问题排查过程，供 AI 学习问题分析思路。

## 为什么需要这个数据集？

AI 从原始排查过程中可以学习：
- 问题分析的思路
- 错误方向的识别
- 最终找到答案的路径

人类看这些弯弯绕绕太耗费心力，但对 AI 来说是宝贵的学习材料。

## 目录结构

```
ai-troubleshooting-dataset/
├── README.md                    # 本文件
├── template.md                  # 记录模板
├── openclaw/                    # OpenClaw 相关问题
│   └── feishu-footer-usage.md
├── coding/                      # 编程相关问题
└── devops/                      # 运维相关问题
```

## 记录规范

每条记录应包含：

1. **问题背景** - 期望功能和实际表现
2. **排查过程** - 每一层排查的思路和发现（包括错误方向）
3. **真正的答案** - 最终的关键发现
4. **经验教训** - 总结的规律和方法论

详见 [template.md](./template.md)

## 已收录记录

| 文件 | 日期 | 问题 | 关键发现 |
|------|------|------|----------|
| [openclaw/feishu-footer-usage.md](./openclaw/feishu-footer-usage.md) | 2026-03-17 | 飞书卡片 footer 不显示 | 需要执行 `/usage full` 命令显示 token 使用量 |

---

*本项目由 AI 辅助维护*
