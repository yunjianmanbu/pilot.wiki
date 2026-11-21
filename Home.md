# Pilot desktop · Wiki

**English** | [中文](Home.zh-CN)

Pilot is a **local-first** autonomous coding agent that runs on your own computer: it treats the folder you pick as its execution environment, so it can read files, search code, run commands and edit code — and at the end of every turn it reviews what actually happened and writes project memory.

[![CI](https://github.com/yunjianmanbu/pilot/actions/workflows/ci.yml/badge.svg)](https://github.com/yunjianmanbu/pilot/actions/workflows/ci.yml)

## Start here

| What you want to know | Where to go |
| --- | --- |
| Install it, pick a model | [README · Quick start](https://github.com/yunjianmanbu/pilot#quick-start) |
| Use it from your phone (Pilot Link) | [README · Phone connection](https://github.com/yunjianmanbu/pilot#phone-connection) |
| Headless server mode + browser console | [README · Headless server mode](https://github.com/yunjianmanbu/pilot#headless-server-mode) |
| Permission modes, checkpoints, daily operation | [docs/操作手册.md](https://github.com/yunjianmanbu/pilot/blob/main/docs/操作手册.md) (in Chinese) |
| Self-hosted relay, no public server involved | [pilot-connector](https://github.com/yunjianmanbu/pilot-connector) |
| Architecture and where data is written | [README · Repository layout](https://github.com/yunjianmanbu/pilot#repository-layout) |

## Three common questions

**1. Do I need an account?** No. There is no account system and no cloud database — only the model API key you enter yourself, stored on this machine.

**2. Will it wreck my computer on its own?** You pick the permission mode: confirm every call / auto-allow inside the workspace / fully automatic. Paths outside the workspace, dangerous commands and credential files stay behind the guardrails. See the "Permission modes" and "OS sandbox" sections of the README.

**3. Where should I report something?**

- A reproducible bug or a change you already thought through → [Issues](https://github.com/yunjianmanbu/pilot/issues/new/choose)
- "How do I…" and "why this error" → [Discussions](https://github.com/yunjianmanbu/pilot/discussions)
- A security vulnerability → do not open a public issue; follow [SECURITY.md](https://github.com/yunjianmanbu/pilot/blob/main/SECURITY.md)

## Other repositories

- [pilot-link](https://github.com/yunjianmanbu/pilot-link) — the phone side (Pilot Link)
- [pilot-client](https://github.com/yunjianmanbu/pilot-client) — desktop controlling the phone (beta)
- [pilot-connector](https://github.com/yunjianmanbu/pilot-connector) — the self-hosted relay
