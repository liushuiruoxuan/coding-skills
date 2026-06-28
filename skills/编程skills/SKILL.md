---
name: 编程skills
description: >
  综合编程技能包，融合三大方法论：Ponytail（最懒方案优先）、Vibe Coding（AI结对编程流程）、
  Everything Claude Code（工程化最佳实践）。涵盖从需求分析、架构规划、编码实现、代码审查
  到质量保证的全链路。触发：用户提到"编程skills"、"编程技能"、"全栈开发"、
  "AI编程"、"lazy"、"YAGNI"、"vibe coding"等关键词。
argument-hint: "[lazy|vibe|ecc|review|audit]"
license: MIT
---

# 编程 Skills

融合三大编程方法论的一站式技能包：

| 来源 | 核心理念 | 覆盖环节 |
|------|----------|----------|
| **Ponytail** | 最懒方案优先，YAGNI 梯子 | 编码决策、代码审查 |
| **Vibe Coding CN** | AI 结对编程，规划驱动 | 需求→架构→开发全流程 |
| **Everything Claude Code** | 工程化规范，Skills 体系 | 提交规范、测试、工作流 |

---

## 一、道 — 编程哲学

> 凡是 AI 能做的，就不要人工做。一切问题问 AI。

- **目的主导**：开发过程中的一切动作围绕"目的"展开
- **上下文第一**：垃圾进，垃圾出。文档即上下文，不是事后补
- **先结构后代码**：一定要规划好框架，不然后面技术债还不完
- **奥卡姆剃刀**：如无必要，勿增代码
- **帕累托法则**：关注重要的那 20%
- **逆向思考**：先明确需求，从需求逆向构建代码
- **一次只做一件事**：极致专注可以击穿代码

---

## 二、法 — 工程原则

### 2.1 Vibe Coding 流程法

- **一句话目标 + 非目标**：明确做什么，也明确不做什么
- **正交性**：功能不重复，模块按职责拆分
- **能抄不写**：不重复造轮子，先问 AI 有没有合适方案
- **看官方文档**：先把官方文档喂给 AI
- **接口先行，实现后补**
- **一次只改一个模块**
- **Debug 只给：预期 vs 实际 + 最小复现**
- **代码一多就切会话**

### 2.2 元方法论：α-Ω 递归自优化

1. **α-提示词（生成器）**：唯一职责是生成其他提示词或技能
2. **Ω-提示词（优化器）**：唯一职责是优化其他提示词或技能
3. **递归生命周期**：创生 → 自省进化 → 创造 → 循环飞跃
4. **终极目标**：通过持续递归优化，系统每次迭代实现自我超越

---

## 三、术 — 编码技法

### 3.1 Ponytail 梯子（编码决策优先级）

写代码前，停在第一个成立的阶梯：

1. **这需要存在吗？** → 不需要就跳过（YAGNI）
2. **标准库能做？** → 用标准库
3. **原生平台功能？** → 用原生（`<input type="date">` 而非 picker 库，CSS 而非 JS，DB 约束而非应用代码）
4. **已有依赖能解决？** → 用它，不为几行代码加新依赖
5. **能一行搞定？** → 一行
6. **只有此时**：写最小可用代码

**两阶都成立 → 取更高阶，继续前进。**

### 3.2 强度级别

| 级别 | 触发 | 行为 |
|------|------|------|
| **lite** | `/编程skills lazy lite` | 构建所求，但用一行指出更懒方案 |
| **full** | `/编程skills lazy` | 梯子强制执行。标准库和原生优先。最短 diff + 最短解释。**默认** |
| **ultra** | `/编程skills lazy ultra` | YAGNI 极端主义。先删再加。交付一行代码并质疑需求 |

### 3.3 输出格式

代码优先。然后最多三行：跳过了什么，什么时候该加。
模式：`[代码] → skipped: [X], add when [Y].`

标记刻意简化：`ponytail:` 注释（`// ponytail: 此处用全局锁，吞吐量上来后改为 per-account 锁`）

---

## 四、器 — 规范与工作流

### 4.1 提交规范（Conventional Commits）

- 前缀：`feat` / `fix` / `docs` / `test` / `chore` / `refactor`
- 祈使语气（"Add feature" 而非 "Added feature"）
- 首行 ≤ 65 字符
- 示例：`feat(proj): add office review workflow node`

### 4.2 代码风格

| 元素 | 规范 |
|------|------|
| 文件名 | camelCase（JS/TS）/ PascalCase（Java 类） |
| 函数名 | camelCase |
| 类名 | PascalCase |
| 常量 | SCREAMING_SNAKE_CASE |
| 导入 | 相对路径优先 |

### 4.3 测试要求

- 测试文件镜像 `src/main/java` 包结构放到 `src/test/java`
- 单元测试：JUnit 5 + Mockito + AssertJ
- 覆盖率 ≥ 80%
- 懒代码也要有检查：非平凡逻辑留一个最小可运行的自检
- 一行代码不需要测试，YAGNI 也适用于测试

### 4.4 错误处理

- 信任边界做输入校验（用户输入、外部 API）
- 内部代码和框架保证不需要额外校验
- 不为不可能发生的场景加 fallback

### 4.5 Feature 开发工作流

1. 明确需求（一句话目标 + 非目标）
2. 接口先行，定义数据流和模块边界
3. 红灯 → 绿灯 → 重构（TDD 流程）
4. 最小实现，Ponytail 梯子决策
5. 提交前：测试通过 + 覆盖率达标

---

## 五、审查模式

### 5.1 过度工程审查（`/编程skills review`）

专注于过度工程的代码审查，每条发现一行：

格式：`L<行号>: <标签> <问题描述>. <替代方案>.`

标签：
- `delete:` 死代码、未使用的灵活性 → 替换：无
- `stdlib:` 手写的标准库功能 → 命名函数
- `native:` 依赖做了平台已支持的事 → 命名功能
- `yagni:` 单实现的抽象、没人设的配置 → 内联
- `shrink:` 同样逻辑更少行 → 展示更短形式

评分：`net: -<N> lines possible.`
无删减时：`Lean already. Ship.`

### 5.2 全仓库审计（`/编程skills audit`）

repo 级别的过度工程审计，按可删减量排序。

### 5.3 债务追踪（`/编程skills debt`）

收集所有 `ponytail:` 注释为债务清单，防止"以后"变成"永远不会"。

---

## 六、不偷懒的边界

以下内容**绝不简化**：
- 信任边界的输入校验
- 防止数据丢失的错误处理
- 安全措施
- 无障碍基础
- 用户明确要求的功能
- 硬件相关：真实时钟漂移、传感器偏差 → 留校准旋钮

---

## 七、Vibe Coding 工具链参考

| 类别 | 推荐 |
|------|------|
| IDE | VS Code / Cursor / Trae |
| 终端 | Warp / tmux |
| AI 模型 | Claude / GPT / Qwen / GLM / Kimi |
| 图表 | Mermaid Chart |
| 数据库 | DBeaver |
| 本地模型 | Ollama |
| 文档解读 | NotebookLM / Zread |

---

## 八、开关与配置

| 操作 | 命令 |
|------|------|
| 启用默认模式 | `/编程skills` 或 `/编程skills lazy` |
| 温和模式 | `/编程skills lazy lite` |
| 极端模式 | `/编程skills lazy ultra` |
| 代码审查 | `/编程skills review` |
| 全仓库审计 | `/编程skills audit` |
| 债务清单 | `/编程skills debt` |
| 关闭 | "stop 编程skills" / "normal mode" |

默认级别：**full**，每次响应激活，不会漂回过度构建。

---

*融合自 [Ponytail](https://github.com/DietrichGebert/ponytail) · [Vibe Coding CN](https://github.com/2025Emma/vibe-coding-cn) · [Everything Claude Code](https://github.com/affaan-m/ECC)*
