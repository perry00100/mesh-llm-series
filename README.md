# MeshLLM Series 收藏

> 把多台电脑的 GPU + 内存池化，拼成一台虚拟 AI 超级计算机，对外暴露 OpenAI 兼容 API
> 把SSD当内存用，18GB模型跑在8GB Mac上

---

## ⭐ 主项目

**[Mesh-LLM/mesh-llm](https://github.com/Mesh-LLM/mesh-llm)** · 2,463 ⭐
> Distributed AI/LLM for the people. Share compute privately or publicly to power your agents and chat.
- 18MB 轻量包 | P2P 无中心 | OpenAI 兼容 | 40+ 模型
- iroh 点对点网络 · GPU 池化 · Skippy 模型切分流水线

---

## 🔌 插件生态（Mesh-LLM 组织）

| 仓库 | Stars | 说明 |
|------|-------|------|
| [openai-endpoint](https://github.com/Mesh-LLM/openai-endpoint) | 1 | OpenAI 兼容 API 端点插件 |
| [hf-mesh-skippy-splitter](https://github.com/Mesh-LLM/hf-mesh-skippy-splitter) | 0 | Skippy 模型分片：大型 GGUF 模型按层分文件，用于 HF 分布式推理 |
| [iroh-fabric](https://github.com/Mesh-LLM/iroh-fabric) | 2 | iroh 网络架构 |
| [agents](https://github.com/Mesh-LLM/agents) | 3 | Mesh 原生 A2A Agent + MCP 工具链 |
| [flash-moe](https://github.com/Mesh-LLM/flash-moe) | 1 | Flash-MoE 推理端点插件 |
| [desktop-app](https://github.com/Mesh-LLM/desktop-app) | 2 | Mesh SDK + Goose SDK 桌面端 P2P 体验示例 |
| [MeshChat](https://github.com/Mesh-LLM/MeshChat) | 0 | Swift MacOS/iOS 端 Mesh LLM 聊天 App |

---

## 🔀 相关项目

| 仓库 | Stars | 说明 |
|------|-------|------|
| [selimozten/drift](https://github.com/selimozten/drift) | 0 | 自托管 Serverless LLM，iroh/QUIC P2P Mesh，OpenAI 兼容 |
| [mrunalpendem123/meshthatworks](https://github.com/mrunalpendem123/meshthatworks) | 0 | 把 SSD 当内存，分割模型到多设备，iroh + SwiftLM，8GB Mac 跑 18GB 模型 |
| [cramt/llama-mesh](https://github.com/cramt/llama-mesh) | 0 | llama-cpp RPC 分布式推理，WebSocket 加入/退出，GPU 抢占 |
| [Percival-Labs/mesh-llm-trust](https://github.com/Percival-Labs/mesh-llm-trust) | 0 | MeshLLM 行为信任层，MCP-T traces + Nostr 评分 |

---

## 📚 核心特性

```
✅ 18MB 轻量包（主程序）
✅ P2P 无中心架构（iroh 点对点网络）
✅ OpenAI 兼容 API（无需改代码，直接接 Agent）
✅ 40+ 模型支持
✅ GPU 池化 + 内存池化
✅ Skippy 模型切分流水线（按层分片）
✅ 本地即服务（隐私优先）
✅ Mac/PC 多设备协同
```
