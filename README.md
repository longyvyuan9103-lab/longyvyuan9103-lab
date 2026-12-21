# 张浚鸥 / 龙与渊

**西南民族大学 · 计算机与人工智能学院 · 2024 级计算机类**
把 AI 组织成一支有分工、有边界、有复核的队伍 —— 从模糊想法到真的部署上线。

> **学生实验项目**：最早只是想自己做出来，看看上线会是什么样。没有商业目标，网站跑在 1 个月 0 元的试用机上。

主页正式地址（GitHub Pages）：https://longyvyuan9103-lab.github.io/

---

## 30 秒认识我

| | |
|---|---|
| **身份** | 计算机类本科在读（成都），方向是 AI 辅助交付 |
| **我的角色** | 不写生产代码主体；我定义产品、编排多个模型、定验收口径、把东西真的推上线 |
| **我的判断** | 代码主体由模型生成 ≠ 项目完成 —— **每个结论都要能回源到证据** |
| **当前投入** | 每天 60 分钟 AI 能力建设：本地模型部署与能力评测、多模型横向对比 |

## 我实际做的三件事

**1. 产品定义** —— 把"我想做一个 F1 爱好者能用的 App"这种模糊需求，变成信息架构、页面清单、数据源分工和一份明确的"砍掉清单"。

**2. 代理编排** —— 给不同模型分工（主工程负责人 / 临时研究 / 授权辅助开发 / 高价值第二意见 / 独立审查 / 视觉顾问 / 创意顾问），并用文件把工作界限、契约冻结、Git 权限与上下文规则写死。

**3. 证据化验收** —— 每个对外数字都能回到一条测试、一份实测记录或一个 SHA-256；没验证过的部分如实标注，不拿"看起来完成了"当交付。

## 代表作

| 项目 | 说明 |
|---|---|
| **[ApexRadioMobile](https://github.com/longyvyuan9103-lab/ApexRadioMobile)** | F1 数据 App（Flutter / Dart 3.14）：赛程、成绩、车手档案、围场新闻，离线可查历年赛季数据 |
| **[围场内外 官网](http://43.136.35.84/)** | F1 独立品牌站（JSP + Servlet + JDBC + MySQL + Tomcat 9），已部署云主机并逐条通过上线自检（1 个月试用机，无 HTTPS）——课程学生实验项目，实际全部由我一人完成 |
| **[ai-delivery-playbook](https://github.com/longyvyuan9103-lab/ai-delivery-playbook)** | 前两者的方法论沉淀：多代理协作规则、决策记录模板、证据化验收清单 |

### ApexRadioMobile · 关键数字

| 项 | 值 |
|---|---|
| 平台 | Android · Flutter 3.50.0 / Dart 3.14.0 |
| 代码量 | `lib/` 126 个 Dart 文件 · 26,296 行；`test/` + `integration_test/` 68 个文件 · 12,035 行 |
| 自动化测试 | **356 个用例全部通过**（`flutter test` 实跑 22 秒） |
| 数据模块 | 6 个：jolpica / openf1 / f1official / formula1 官网 / autosport + 本地 F1DB 离线库 |
| Release 包 | 106,833,900 字节，正式签名 `CN=Apex Radio`，安装包见 [Releases v1.0.0](https://github.com/longyvyuan9103-lab/ApexRadioMobile/releases/tag/v1.0.0)；**已在 Android 真机与鸿蒙 4.2 真机完成安装、启动、主要页面、离线历年数据与精确闹钟/通知系统弹窗交互验证** |
| 许可证 | MIT |

### 围场内外 官网 · 关键数字

| 项 | 值 |
|---|---|
| 技术栈 | JSP + Servlet + JDBC + MySQL + Tomcat 9 |
| 数据表 | 33 张 |
| 后台模块 | 13 个 |
| 安全 | 写操作全量审计、CSRF、限流、BCrypt |
| 在线地址 | http://43.136.35.84/ （试用机，无域名 / 无 HTTPS） |

> 各仓库的 README 里都写了**已知限制与未验证项**，不要只看这里的摘要。

## 文章

- **[《我用 5 个模型代理，交付了一个真在跑的系统》](https://github.com/longyvyuan9103-lab/longyvyuan9103-lab/blob/main/articles/ai-delivery-story.md)**
  三次把自己打脸的翻车现场（一条结论被自己的复核推翻 / 交付物看着更好其实交不出去 / 文档里的"全通过"是上一个时点的），
  以及我最后靠"决策记录 · 代理协作 · 契约冻结 · 三级验证 · 口径纪律"五件套稳住交付的方法。
  - 全文也可在仓库内直接看：`articles/ai-delivery-story.md`
  - **网页阅读版**：[https://longyvyuan9103-lab.github.io/longyvyuan9103-lab/articles/ai-delivery-story.html](https://longyvyuan9103-lab.github.io/longyvyuan9103-lab/articles/ai-delivery-story.html)
  - **性质说明**：这是我自己的**项目复盘文章**，正文由 AI 协助撰写、事实与数字由我逐条核对；不是媒体报道，也不是任何机构的背书。
  - **掘金首发**：[https://juejin.cn/post/7721187953233854518](https://juejin.cn/post/7721187953233854518) —— 2026-12-20 发布
  - 文中配图含**官网真实部署态截图**（首页 / 积分榜 / 新闻页）与 App 真机截图，可与线上站点逐处对照。

## 工具箱

| 类别 | 我实际在用的 |
|---|---|
| **本地模型** | Ollama 0.40.25 + Qwen3.5 4B（Q4_K_M，8 GB 显存 100% GPU）+ 4B-Vision 识图版；自写批量跑批脚本（CSV → 逐条问模型 → 写回新列） |
| **客户端与工具链** | Cherry Studio（接本地 Ollama）、MCP、Skill 化的工程规则文件 |
| **开发** | Flutter / Dart、Python、Java（JSP / Servlet）、MySQL、Git |
| **协作模型** | Kimi · GPT 系（Codex / ChatGPT）· DeepSeek · Claude · Gemini · Grok · MiniMax Code —— 角色划分见 [Playbook](https://github.com/longyvyuan9103-lab/ai-delivery-playbook) |

## 最近在做

- **f1-ai-eval** —— 44 条人工校订参考译文 + 多模型横向评测：同一道题，3B 和 4B 的术语译法不一样，这就是评测集存在的理由。
- **本地模型能力基线** —— 9 道客观判分的识图题（7 正题 + 2 反题，专测它会不会顺着问题编造）；前缀缓存命中实测 76.4%，同一前缀第二次提问快 4 倍。
- **手写能力 30 天计划** —— 不让 AI 写主体代码，卡住先自己写 15 分钟，每天留 commit 和笔记。

## 边界声明

以上项目的**代码主体由大语言模型生成**。本人负责产品定义、代理协作规则、验收口径与交付把关，并如实标注尚未验证的部分。
这是"如何把 AI 变成可交付系统"的一次实践，**不是**独立专业工程、安全、法律或财务意见。

已在 Android 与鸿蒙 4.2 真机完成安装、启动、主要页面、离线历年数据与精确闹钟/通知系统弹窗交互验证；iOS 未支持、部分真实链路尚未完成 —— 边界都写在各自仓库的 README 里。
