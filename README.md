# mem-embed — Ollama Embedding 驱动的记忆管理工具

为 Hermes Agent 提供基于本地 ollama embedding（bge-m3/nomic-embed-text）的语义记忆检索。

## 功能

1. **存记忆** — 输入文本 → ollama embedding → 写入 SQLite 向量库
2. **搜记忆** — 输入查询 → ollama embedding → 语义相似度检索 → 返回 Top-N
3. **列记忆** — 列出所有已存记忆
4. **删记忆** — 按 ID 删除
5. **重索引** — 对现有记忆重新生成 embedding

## 技术方案

- 语言：Python 3.11+
- 向量库：用 sqlite3 + 简单向量比较（小而精，不加 faiss/chroma 等重依赖）
- Embedding：调用 ollama REST API（`http://localhost:11434/api/embed`）
- 默认模型：bge-m3（已在用户本地部署）
- 相似度度量：余弦相似度

## 使用方法

```bash
# 存一条记忆
./mem-embed add "杭州下周降温，记得加衣服"

# 语义搜索
./mem-embed search "天气怎么样"

# 列出所有记忆
./mem-embed list

# 删除记忆
./mem-embed del <id>

# 重索引所有记忆
./mem-embed reindex
```

## 目录结构

```
mem-embed/
├── mem-embed          # 主入口脚本（Python，可执行）
├── requirements.txt   # 依赖（只有 requests + numpy）
├── README.md          # 本文件
└── .gitignore
```
