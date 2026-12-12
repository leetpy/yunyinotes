---
title: "认识MCP"
date: "2026-12-12T09:44:34+08:00"
draft: false
description: ""
summary: ""
tags: []
categories: []
---

## 定义

`MCP`的全称是 Model Context Protocol（模型上下文协议），
是一个“开放协议”，用于在 LLM 应用与外部数据源、工具之间实现标准化连接。

协议主要提供：

- 与语言模型共享上下文信息
- 将工具和功能开放给人工智能系统
- 构建可组合的集成和工作流

协议具体内容可以参考： [mcp specification](https://modelcontextprotocol.io/specification/2026-07-28)

## MCP 协议中的角色

`MCP` 协议定义了如下角色：

- `Hosts`: 发起连接的 LLM 应用程序，通常是指 `Agent`
- `Clients`: 宿主应用程序内的连接器
- `Servers`: 提供上下文和功能的服务

![role](mcp-role.png)

MCP 客户端与服务器之间的消息，都必须遵循 `JSON-RPC 2.0` 规范进行通信。
目前还不支持 `gRPC/Protobuf`，不过 Google 等公司已经在推进。

### 交互流程

#### 握手

在 LLM 介入之前，MCP Client 必须先与 Server 建立连接并完成“握手”，
确保双方能听懂对方的话。

1. Client 发起 initialize 请求：Client 向 Server 发送请求，
携带自己支持的协议版本、
客户端能力（如是否支持向用户请求额外输入）以及客户端信息。
2. Server 返回 initialize 响应：Server 回复自己支持的协议版本、
服务器能力（如是否提供工具 tools、资源 resources 等）以及服务器信息。
如果版本不匹配，Client 可以选择断开连接。
3. Client 发送 initialized 通知：握手成功后，
Client 发送一个单向通知，告诉 Server“我准备好了，
可以开始正常通信了”。此通知无需回复。

至此，通信通道建立完毕，双方明确了“能做什么”。

#### 能力发现

在用户提问前或提问时，Client 需要知道 Server 到底提供了哪些具体的工具。

1. Client 发送 tools/list 请求：Client 向 Server 查询可用工具列表。
2. Server 返回工具清单：Server 返回一个列表，
包含每个工具的名称（如 get_weather）、
描述以及输入参数的结构定义（inputSchema）。
例如，它会告诉 Client：“我有一个查天气的工具，
但你必须给我一个叫 location 的参数”。

此时，Client 手里握着一份详细的“能力说明书”。

#### LLM 决策与工具调用（核心交互）

这是 LLM 真正参与进来的环节。

1. LLM 选择工具：宿主应用将用户的提问（如“北京天气怎么样？”）
连同上一步获取的工具清单一起，作为上下文发送给 LLM。
LLM 经过推理，判断需要调用 get_weather 工具，
并生成调用意图及参数（{"location": "北京"}）。
2. Client 执行调用：宿主应用拿到 LLM 的决策后，
由 MCP Client 向 Server 发送 tools/call 请求，
明确指定工具名称和参数。
3. Server 执行并返回结果：Server 收到请求后，
执行实际逻辑（比如调用真实的外部天气 API），
然后将结果整理成 MCP 规定的格式（通常是文本或结构化数据），
作为响应回传给 Client。
4. 结果回传给 LLM：Client 将 Server 返回的结果，
再次作为上下文的一部分喂给 LLM。LLM 结合这个结果，
生成最终的自然语言回答反馈给用户。

