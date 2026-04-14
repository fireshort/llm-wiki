# LLM Wiki

基于 [Karpathy 的 llm-wiki 模式](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) 的个人知识库实践。

## 核心理念

与传统 RAG（每次查询重新检索、拼凑答案）不同，LLM Wiki 让大语言模型**持续构建和维护一个结构化的 wiki**——一个位于你和原始资料之间的、持久的、不断积累的知识产物。

- **原始资料层**（`剪藏文件/`）：不可修改的原始来源，LLM 只读不写
- **Wiki 层**（`wiki/`）：LLM 生成和维护的 markdown 文件，包含摘要、概念页、对比页、交叉引用
- **Schema 层**（`AGENTS.md`）：告诉 LLM 如何组织 wiki 的约定和工作流

## 工作流

| 操作 | 说明 |
|------|------|
| **Ingest** | 将新资料纳入知识库，LLM 读取、摘要、更新相关页面 |
| **Query** | 基于 wiki 回答问题，可复用的结论回写到 wiki |
| **Lint** | 健康检查——查找矛盾、孤立页、缺失交叉引用 |
| **Verify** | 人工确认某页内容准确，更新复核状态 |

## 目录结构

```
剪藏文件/          # 原始资料（Obsidian Web Clipper 剪藏）
wiki/
  ├── index.md     # 内容地图
  ├── log.md       # 操作日志
  ├── concepts/    # 概念页
  ├── compare/     # 对比页
  └── sources/     # 来源摘要页
AGENTS.md          # LLM 维护规则（Schema）
```

## 工具链

- **Obsidian** — 浏览和可视化 wiki
- **Obsidian Web Clipper** — 快速剪藏网页文章为 markdown
- **LLM Agent**（Gemini / Claude / Codex 等）— 维护 wiki 的执行者

## 致谢

- [Andrej Karpathy 的 llm-wiki gist](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) — 原始方法论
- [Vannevar Bush 的 Memex (1945)](https://en.wikipedia.org/wiki/Memex) — 精神先驱

## License

[MIT](LICENSE)
