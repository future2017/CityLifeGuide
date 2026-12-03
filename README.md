# CityLifeGuide · 城市生活指南

面向城市日常生活场景的实用指南 — **中国版** 与 **国际版** 双线并行。

> 🚧 项目处于起步阶段，内容正在编写中。

---

## 🎯 这个项目要解决什么

**城市生活的门槛，往往不是知识，而是流程。**

在哪儿办、要带什么、多久办完、收不收费、被拒了找谁 —— 这些答案散落在各级政务网站、12345 热线、街道窗口和过期的经验帖里。第一次办事的人真正付出的代价是跑空一趟、错过时限、多交一笔钱；而这些成本本来是可以避免的。

本项目做的事只有一件：**把一件具体的事，写成第一次办也能照着走完的步骤**。

- **一事项一条**：按「材料 → 渠道 → 时限 → 费用 → 办不成怎么办」四要素组织，不给泛泛而谈的建议。
- **数字必须可查**：政策、收费、时限、比例一律附官方来源与采集日期，并标注复核期限（见每条 front-matter 的 `collected` / `review_by`），过期能被发现。
- **写给不懂的人**：不预设背景知识，直接给出该说什么、该点哪个入口、材料哪些其实不需要。
- **开放可修订**：CC BY-SA 4.0 授权，任何人可以纠错、翻译、二次分发；地方社区、公益组织和出版方都能直接复用。

它不替代官方口径，也不构成法律或政策意见；它的价值在于让你在去窗口之前就知道会发生什么。

## 🗺️ 两个版本怎么分

| 版本 | 覆盖范围 | 组织方式 |
|---|---|---|
| **中国版** `content/cn/` | 中国大陆各城市，**以及香港、澳门、台湾地区** | 以「办事流程」为轴，按事项分部分 |
| **国际版** `content/intl/` | **中国境外**城市 | 以「移居时间线」为轴 |

> 港澳台是中国的一部分，其城市与事务一律放在**中国版**内，不划入国际版。三地制度与内地不同，相关条目会单独注明适用地区与当地官方来源。

---

## 📖 授权协议 / License

本项目采用 **Creative Commons Attribution-ShareAlike 4.0 International（CC BY-SA 4.0，署名—相同方式共享 4.0 协议国际版）** 授权。

| 文件 | 说明 |
|---|---|
| [`LICENSE`](LICENSE) | CC BY-SA 4.0 协议法律文本（英文，官方版本） |
| [`LICENSE-zh-hans.txt`](LICENSE-zh-hans.txt) | CC BY-SA 4.0 协议法律文本（简体中文官方译本） |

协议官网：https://creativecommons.org/licenses/by-sa/4.0/deed.zh-hans

**你可以自由地：**

- **共享** — 以任何媒介或格式复制、发行本作品
- **演绎** — 修改、转换本作品，或基于本作品进行创作
- 用于任何目的，**包括商业目的**

**惟须遵守以下条件：**

- **署名（BY）** — 必须给出适当的署名、提供指向本协议的链接，并**注明是否作了修改**。你可以用任何合理的方式署名，但不得以任何方式暗示作者为你或你的使用背书。
- **相同方式共享（SA）** — 如果你再混合、转换或以本作品为基础进行创作，必须基于**与原先相同的协议**分发你的贡献作品。
- **不得增加额外限制** — 你不得适用法律条款或技术措施，在法律上限制他人做本协议允许的事情。
- 不提供任何担保。

---

## ✍️ 如何署名 / How to Attribute

BY-SA 要求署名，**请使用以下格式**（这是协议第 3 条 a 款的执行方式）：

```text
《城市生活指南》 作者：future2017
来源：https://github.com/future2017/CityLifeGuide
协议：CC BY-SA 4.0 — https://creativecommons.org/licenses/by-sa/4.0/
```

英文版：

```text
CityLifeGuide by future2017
Source: https://github.com/future2017/CityLifeGuide
Licensed under CC BY-SA 4.0 — https://creativecommons.org/licenses/by-sa/4.0/
```

如果对内容作了修改、删减或整合，**必须加注一句**，例如：

```text
本文基于《城市生活指南》原文修改，原作者 future2017，CC BY-SA 4.0。
```

> 建议在正文中放置署名，而不是藏在页脚链接里 —— 协议要求署名方式「适当」，能否被读者看到是判断标准之一。

---

## 📂 仓库结构

```text
CityLifeGuide/
├── LICENSE                  # CC BY-SA 4.0（英文法律文本）
├── LICENSE-zh-hans.txt      # CC BY-SA 4.0（中文法律文本）
├── THIRD-PARTY.md           # 第三方素材来源与授权声明
├── CONTRIBUTING.md          # 贡献指南
├── content/
│   ├── cn/                  # 中国版（OUTLINE.md = 大纲与目录）
│   └── intl/                # 国际版（OUTLINE.md = outline & contents）
└── .gitignore
```

两版的大纲：

- 中国版 → [`content/cn/OUTLINE.md`](content/cn/OUTLINE.md)
- 国际版 → [`content/intl/OUTLINE.md`](content/intl/OUTLINE.md)

> 两个版本是**同一主题的两套独立写法**，不是逐字翻译：中国版以「办事流程」为轴，国际版以「移居时间线」为轴，条目和侧重点都不同。

---

## ⚖️ 第三方素材 / Third-Party Materials

本项目的 CC BY-SA 4.0 授权**仅覆盖作者原创的内容**。文中引用的地图截图、他人摄影作品、数据集、图表等，其版权属于各自权利人，不在本授权范围内。

所有此类素材的使用情况逐项登记在 [`THIRD-PARTY.md`](THIRD-PARTY.md)。转载本项目内容时，请自行核实第三方素材的授权条件。

---

## 🤝 贡献

欢迎通过 Issue / Pull Request 参与。提交前请阅读 [`CONTRIBUTING.md`](CONTRIBUTING.md) —— 其中包含版权归属条款，**这是为保障本项目将来可整体出版而设，请务必留意**。

---

## 📮 联系

所有反馈、勘误与内容建议一律走 GitHub Issue：

https://github.com/future2017/CityLifeGuide/issues

---

Copyright © 2026 future2017. 除另有说明外，本项目内容按 CC BY-SA 4.0 协议授权。
