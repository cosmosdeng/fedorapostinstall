# fedorapostinstall

Fedora 装机后的配置备忘。记录本机环境的完整复现步骤，重装系统后照做即可还原，不用再从头摸索。

## 内容

| 文档 | 说明 |
|---|---|
| [RIME-SETUP.md](./RIME-SETUP.md) | RIME 雾凇拼音环境复现手册（ibus-rime + GNOME Wayland） |

## 用法

重装系统后，把 `RIME-SETUP.md` 整份交给 AI Agent（或照着手动执行），按 §2 → §7 顺序做即可。

手册是**可执行 runbook**，不是给人读的散文：

- §0 目标状态：先看这张表就知道复现完应该长什么样
- §2–§5 安装 / 输入源 / 配置改动 / 部署，每步都是可直接粘贴的命令
- §4 的配置改动给**完整替换块**，不依赖上游版本
- §7 验收清单里的脚本可直接跑，输出 `ALL OK` 即通过
- §8 记录踩过的坑

## 环境基线

```
Fedora Linux 45 Workstation   x86_64   GNOME Wayland
ibus 1.5.35 · ibus-rime 1.6.0 · librime 1.16.1 · 雾凇拼音 rime-ice (2026.06.03)
```
