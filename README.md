# Hive Optimization Skill · Hive on MapReduce 优化最佳实践

> 一个面向 **Hive on MapReduce** 任务优化的 Agent Skill：覆盖存储与表设计、查询优化、JOIN 优化、数据倾斜治理与 MapReduce 参数调优，共 **6 大类 26 条可引用规则**。供 AI 编码助手（Cursor / Claude Code 等）在审查、优化 Hive 任务时自动遵循，人类工程师亦可直接参考。

![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)
![Hive](https://img.shields.io/badge/Hive-2.x%20%7C%203.x-yellow.svg)
![Engine](https://img.shields.io/badge/engine-MapReduce-orange.svg)

## 这是什么

Hive on MapReduce 有一套特定的执行机制（每个 MR 作业中间结果落 HDFS、Shuffle 成本、单 Reducer 瓶颈、数据倾斜长尾、小文件），通用数据库直觉常常失效。本项目把这些「踩过坑」的优化经验，编码成一组**原子化、可引用、带正反示例**的规则，让 AI 助手在优化 HQL 或建表时有据可依、给出一致且可验证的建议。

每条规则都包含：

- **影响等级**（CRITICAL / HIGH / MEDIUM）与量化收益
- **错误示例**（反模式 + 为什么慢）
- **正确示例**（最佳实践 + 具体 `SET` 参数 / SQL）
- **对照表 + 官方文档链接**

## 规则总览

| 前缀 | 数量 | 覆盖范围 |
|------|------|----------|
| `storage-*` | 5 | 列式存储(ORC/Parquet)、压缩、分区、分桶、小文件治理 |
| `query-*` | 7 | 分区裁剪、列裁剪、谓词下推、CBO、矢量化、count distinct、排序 |
| `join-*` | 4 | Map Join、Bucket Map / SMB Join、JOIN 顺序、JOIN 倾斜 |
| `skew-*` | 2 | GROUP BY 倾斜、NULL 关联键倾斜 |
| `mr-*` | 6 | Mapper/Reducer 数量、Map 聚合、并行、推测执行、输出合并 |
| `engine-*` | 2 | 动态分区、执行引擎选择(Tez/Spark) |

## 安装与使用

### 作为 Cursor / Claude Code Skill

把本仓库克隆到对应的 skills 目录即可被自动发现：

```bash
# Cursor（项目级）
git clone https://github.com/reverie2129/hive-optimization-skill.git \
  your-project/.cursor/skills/hive-optimization-skill

# Cursor（用户级，全局可用）
git clone https://github.com/reverie2129/hive-optimization-skill.git \
  ~/.cursor/skills/hive-optimization-skill

# Claude Code（用户级）
git clone https://github.com/reverie2129/hive-optimization-skill.git \
  ~/.claude/skills/hive-optimization-skill
```

之后当你向 AI 助手提出诸如「优化这条 HQL」「这个 Hive 任务为什么慢」「怎么处理数据倾斜」时，skill 会自动激活并引用对应规则。

### 直接作为文档参考

- 想快速查阅：打开 [`AGENTS.md`](./AGENTS.md)，所有规则内联展开在一页。
- 想了解审查流程：打开 [`SKILL.md`](./SKILL.md)，含建表 / 查询 / JOIN / 倾斜 / 参数分场景检查清单。
- 想看单条规则细节：进入 [`rules/`](./rules) 目录。

## 触发场景

- `CREATE TABLE` / `ALTER TABLE` 设计
- HQL 查询慢、跑得久、卡在某个阶段
- 「作业卡在 99%」/ Reduce 长尾 / 数据倾斜
- 大表 JOIN、小文件过多、Mapper/Reducer 数量异常
- `GROUP BY` / `COUNT(DISTINCT)` / `ORDER BY` 性能问题
- 动态分区写入、ETL 调度任务优化
- 评估从 MapReduce 切换执行引擎

## 目录结构

```
hive-optimization-skill/
├── SKILL.md          # 快速参考 + 分场景审查流程（skill 入口）
├── AGENTS.md         # 完整规则汇编（所有规则内联展开，便于速查）
├── README.md         # 项目说明（本文件）
├── LICENSE           # Apache-2.0
└── rules/            # 26 条原子规则 + 元文件
    ├── _sections.md  # 分类定义与排序
    ├── _template.md  # 新增规则的模板
    └── *.md          # 单条规则（正反示例 + 参数 + 文档链接）
```

## 适用范围

- Apache **Hive 2.x / 3.x**，执行引擎为 **MapReduce**（`hive.execution.engine=mr`）。
- 大部分规则（存储格式、分区、JOIN、数据倾斜）对 Hive on **Tez / Spark** 同样适用。
- 规则中的具体参数默认值可能因发行版（Apache / CDH / EMR 等）与版本而异，落地前请结合自身集群核对。

## 贡献

欢迎通过 Issue / PR 补充规则或修订内容。新增规则请：

1. 复制 [`rules/_template.md`](./rules/_template.md) 作为骨架；
2. 文件名使用 `分类前缀-简短描述.md`（如 `query-xxx.md`）；
3. 在 [`rules/_sections.md`](./rules/_sections.md)、[`SKILL.md`](./SKILL.md)、[`AGENTS.md`](./AGENTS.md) 中登记；
4. 每条规则务必带「错误 / 正确」对照示例与官方文档链接。

## License

[Apache License 2.0](./LICENSE)
