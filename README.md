# M1 单命令证据流水线 · 千界花园（M 系）


> [!NOTE]
> **📌 仓库状态** · 🟢 活跃 · `Python` · 最近推送 2026-12-25 · 提交历史见 [commits](https://github.com/YIMENGLAOSHI/garden-pipeline/commits/main) · **千界花园 M1 系**
> 🏠 [账户主页](https://github.com/YIMENGLAOSHI) ｜ 🗂 [全目录 garden-index](https://github.com/YIMENGLAOSHI/garden-index) ｜ 📜 [运营登记 garden-registry](https://github.com/YIMENGLAOSHI/garden-registry)

预注册→实验→零模型→五态→null 登记→元审计，一条命令串完 24 条线的公共底座。

**专利**：不立→流程编排属组织方法

## 仓库档案

| 项 | 值 |
|---|---|
| 一句话定位 | 预注册→实验→零模型→五态→null 登记→元审计，一条命令串完 24 条线的公共底座 |
| 所属体系 | 千界花园 M1 系 |
| 主语言 | Python |
| 提交 / 最近推送 | 13 次提交 / 2026-12-10 |
| 当前状态 | 🟢 活跃 |
| 根目录内容 | `LICENSE` `NOTICE.md` `docs/` `ledger/` `templates/` `tools/` |

> 本仓公开的是**方法、模板与可核对记录**，不是既成结论。判定与数字以带锚点的 `docs/` / `ledger/` 记录为准；未经外部复核的主张一律默认 **Suspended**，编译或自检通过不等于语义正确。

## 目录说明

| 目录 | 用途 |
|---|---|
| `tools/` | `m_pipeline.py`（单命令流水线）、`integration_test.py`（跨仓契约 C1–C5） |
| `docs/` | 立项说明书、数据纪律、复用矩阵等治理文档 |
| `templates/` | 预注册模板、阶段门评审表 |
| `ledger/` | 追加式台账：每条判定的五态结论与原始文件哈希，只追加不改写 |

## 复现命令

```bash
# 跨仓契约集成测试（与 CI 一致，不访问网络）
python3 tools/integration_test.py

# 语法与台账自检
python3 -m compileall -q .
```

**未在本机验证**：
- `python3 tools/m_pipeline.py --config pipeline.json`：仓内未附 `pipeline.json` 样例（格式见脚本头部 docstring），**未在本机验证**。

流水线中的每个 `experiment_data` 文件都必须存在，并提供匹配的 SHA-256。

## 🔗 关联项目

| 项目 | 关系 |
|---|---|
| [garden-fcf](https://github.com/YIMENGLAOSHI/garden-fcf) | FCF 校验 |
| [garden-null-registry](https://github.com/YIMENGLAOSHI/garden-null-registry) | null 登记输出 |
| [garden-gatekeeper](https://github.com/YIMENGLAOSHI/garden-gatekeeper) | 验收检查输出 |

**完整目录**：[garden-index](https://github.com/YIMENGLAOSHI/garden-index)
