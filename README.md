# Cursor Agent Skills

个人 Cursor Agent Skill 集合，用于增强 AI 编程助手在特定领域的能力。每个 Skill 是一个独立的知识模块，当用户的请求匹配 Skill 描述时，AI 会自动加载并遵循其中的指令，生成更专业、更准确的输出。

## Skills 一览

| Skill 名称 | 简介 |
|------------|------|
| **odps-writer** | 基于阿里云 MaxCompute（ODPS）语法编写高质量 SQL |
| **skill-creator** | 创建新 Skill、迭代改进现有 Skill、运行评估和基准测试 |

---

## odps-writer

### 描述

使用阿里云 MaxCompute（ODPS）语法帮助用户编写 SQL 语句。涵盖 SQL 查询、建表、数据插入、数据分析以及 UDF 开发等场景。即使用户没有明确提到 "MaxCompute"，只要涉及 SQL 编写，该 Skill 都会自动触发以确保生成的 SQL 符合 MaxCompute 语法规范。

### 核心能力

- 严格遵循 MaxCompute SQL 语法（而非 MySQL / Oracle / 标准 SQL）
- 自动规避 MaxCompute 与其他 SQL 方言的常见差异陷阱
- 内置分区表、窗口函数、多表 JOIN 等常用模板
- 创建UDF（python，java）

### 用法示例

**示例 1：创建分区表**

> 帮我创建一个用户订单表，按日期分区，包含用户ID、订单金额和订单状态字段

**示例 1：创建分区表**

> 帮我创建一个基于python的udf，实现http请求

## skill-creator

### 描述

用于创建新的 Skill、修改和改进现有 Skill、运行评估测试以及进行基准性能分析。适用于从零开始构建 Skill、优化 Skill 指令、运行评测用例验证效果、以及优化 Skill 描述以提升自动触发准确率等场景。

### 核心能力

- **创建 Skill**：通过结构化流程（需求捕捉 → 编写草稿 → 测试用例 → 迭代优化）帮助用户从零构建 Skill
- **评估与基准测试**：并行运行有/无 Skill 的对比测试，量化衡量 Skill 效果
- **迭代改进**：基于用户反馈和定量指标持续优化 Skill 指令
- **描述优化**：通过自动化评测循环优化 Skill 的触发描述，提升触发准确率
- **盲评对比**：通过独立评审 agent 进行 A/B 盲测，严格比较两个版本的优劣

### 用法示例

**示例 1：从零创建一个 Skill**

> 我想创建一个 Skill，帮助我自动生成 Git commit message

**示例 2：改进现有 Skill**

> 我的 odps-writer Skill 在处理复杂子查询时表现不好，帮我改进一下

AI 会并行运行所有测试用例（含有 Skill 和无 Skill 的对照组），生成包含通过率、时间和 token 消耗的基准报告，并在浏览器中打开交互式查看器供你审阅。

---

## 安装使用

将本仓库中的 Skill 目录复制到你的 Cursor 配置目录下即可使用：

```bash
# 复制单个 Skill
cp -r odps-writer ~/.cursor/skills/

# 或复制全部
cp -r ./* ~/.cursor/skills/
```

Skill 安装后，在对话中涉及相关场景时会自动触发，无需手动调用。
