# Pilot 桌面端 · Wiki

[English](Home) | **中文**

Pilot 是一个**本地优先**的自主编程智能体，装在你自己的电脑上：它把选定的文件夹当作执行环境，
可以读文件、搜代码、跑命令、改代码，并在每轮结束后复盘、写入项目记忆。

[![CI](https://github.com/yunjianmanbu/pilot/actions/workflows/ci.yml/badge.svg)](https://github.com/yunjianmanbu/pilot/actions/workflows/ci.yml)

## 先看这几处

| 想知道 | 去哪 |
| --- | --- |
| 怎么装、怎么选模型 | [README · 快速开始](https://github.com/yunjianmanbu/pilot/blob/main/README.zh-CN.md#快速开始) |
| 手机上怎么用（Pilot Link） | [README · 手机连接](https://github.com/yunjianmanbu/pilot/blob/main/README.zh-CN.md#手机连接) |
| 无界面服务器模式 + 浏览器控制台 | [README · 服务器模式](https://github.com/yunjianmanbu/pilot/blob/main/README.zh-CN.md#服务器模式) |
| 权限模式、回退点、日常操作 | [docs/操作手册.md](https://github.com/yunjianmanbu/pilot/blob/main/docs/操作手册.md) |
| 自建中继（不经过任何公共服务器） | [pilot-connector](https://github.com/yunjianmanbu/pilot-connector) |
| 架构与数据落盘位置 | [README · 目录](https://github.com/yunjianmanbu/pilot/blob/main/README.zh-CN.md#目录) |

## 三个常见问题

**1. 要不要注册账号？** 不用。没有账号、没有云端数据库，只有你自己填的模型 API Key（存在本机）。

**2. 它会不会自己乱改我的电脑？** 权限模式由你选：每次确认 / 自动允许工作区内 / 完全自动。
工作区外的路径、危险命令、凭据文件都在护栏里。详见 README 的「权限模式」与「OS 沙箱」两节。

**3. 出问题该在哪说？**

- 能复现的 bug、已经想清楚的改动 → [Issues](https://github.com/yunjianmanbu/pilot/issues/new/choose)
- 「怎么用」「为什么这样报错」→ [Discussions](https://github.com/yunjianmanbu/pilot/discussions)
- 安全漏洞 → 别开公开 issue，按 [SECURITY.md](https://github.com/yunjianmanbu/pilot/blob/main/SECURITY.md) 走私密渠道

## 其它仓库

- [pilot-link](https://github.com/yunjianmanbu/pilot-link) — 手机端（Pilot Link）
- [pilot-client](https://github.com/yunjianmanbu/pilot-client) — 手机反控端（beta）
- [pilot-connector](https://github.com/yunjianmanbu/pilot-connector) — 自建中继连接器
