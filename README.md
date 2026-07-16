<p align="center">
  <h1 align="center">🏆 大学生竞赛生存手册</h1>
  <p align="center"><b>你大学四年最大的遗憾，<br>可能不是没拿过国奖——而是根本不知道自己该打什么竞赛。</b></p>
</p>

<p align="center">
  <img src="https://img.shields.io/github/stars/YOUR_USERNAME/college-competitions?style=social" alt="GitHub stars">
  <img src="https://img.shields.io/badge/覆盖竞赛-24+-blue" alt="24+ competitions">
  <img src="https://img.shields.io/badge/实用模板-3个可下载打印-orange" alt="3 templates">
  <img src="https://img.shields.io/badge/不只是给人看-也驱动AI Agent-purple" alt="AI + Human">
  <img src="https://img.shields.io/badge/license-MIT-green" alt="MIT License">
</p>

---

## ⚡ 一分钟找到你的竞赛

**你是什么情况？对号入座：**

| 你的状态 | 直接跳转 | 一句话建议 |
|---------|---------|-----------|
| 😰 "大二了，周围的同学都在打比赛，我不知道选哪个" | [→ 决策框架](SKILL.md#decision-framework-choosing-the-right-competition) | 先定保研/就业/创业，再按专业匹配 |
| 🎯 "我就要保研加分，给个最值的竞赛" | [→ 选择矩阵](SKILL.md#competition-selection-matrix-速查表) | ACM/数模国赛/电赛/大挑，专业对口的那个 |
| 🏫 "我是双非/二本/三本学生，打竞赛有用吗？" | [→ FAQ](docs/faq.md#q-我学校不好双非二本三本专科打竞赛有意义吗) | 有用，而且可能比985学生更需要。选个人赛 |
| 📉 "GPA 不高（<3.0），还要打竞赛吗？" | [→ GPA红线表](SKILL.md#gpa-red-lines) | 先拉到3.0以上。竞赛是锦上添花，GPA是基本盘 |
| 👥 "队友划水/想散伙，怎么办？" | [→ 止损规则](SKILL.md#stop-loss-rules-下限思维) | 三次缺席就换人。一个想走的队友比菜的队友更可怕 |
| 🏅 "竞赛失败了，三个月的准备是不是白费了？" | [→ 失败预案](SKILL.md#failure--recovery-失败预案) | 不是——但前提是你做了复盘。打开post-mortem模板 |
| 🔍 "想了解XX竞赛的具体规则和备赛方法" | [→ 竞赛图鉴](competition-catalog.md) | 24个竞赛详细档案，含评分标准+备赛指南 |
| 🤖 "我用 Claude Code，想让 AI 自动回答竞赛问题" | [→ 安装](#-方式一用-ai-agent推荐) | clone 到 skills 目录，Agent 自动加载 |

---

## 🗺️ 决策速查：30 秒定位你的竞赛方向

```
你的目标是什么？
    │
    ├── 💼 就业 ──→ 技术岗？→ 蓝桥杯 / ACM / Kaggle / 软件杯
    │                 非技术？→ 互联网+ / 挑战杯 / 大广赛
    │
    ├── 🎓 保研 ──→ STEM专业？→ ACM / 数模国赛 / 电赛 / 大挑
    │                 文社科？  → 大挑(哲社类) / 大创 / 大英赛
    │
    ├── 🚀 创业 ──→ 互联网+ / 小挑 / 三创赛
    │
    └── 📚 考研 ──→ 初试分数 > 一切。蓝桥杯当调剂，别本末倒置

然后查你的专业 → [完整选择矩阵](SKILL.md#competition-selection-matrix-速查表)
```

---

## 🤔 凭什么信这个项目而不是百度/知乎/学长？

| 百度/知乎/学长 | 这个项目 |
|--------------|---------|
| 信息碎片化，搜 10 个帖子拼不出全貌 | **一个仓库覆盖 24+ 竞赛**，从选赛到赛后复盘完整闭环 |
| "XXX竞赛含金量高！"——然后呢？ | **具体到你可以操作**：几月报名、找谁组队、评委想听什么、失败了怎么讲 |
| 默认你是 985/GPA 3.7/队友靠谱 | **覆盖非理想情况**：GPA 不高、学校不好、队友划水、比赛失败——大多数人的真实处境 |
| 纯阅读材料 | **可下载模板**：团队合同、备赛清单、复盘框架——打印出来直接用 |
| 写于 2021 年，已经过时 | **开源 + 社区维护**：竞赛规则每年变，这个项目跟着变 |
| 人写的，人看的 | **同时驱动 AI**：如果你是 Claude Code 用户，Agent 能自动用这份知识回答你的问题 |

---

## 📦 这个仓库里有什么

```
college-competitions/
│
├── 📖 核心指南
│   ├── SKILL.md                    ← 选赛决策 + 年度日历 + 避坑 + 止损 + 失败预案 + 场外信息
│   └── competition-catalog.md      ← 24个竞赛详细档案（规则/评分/备赛/资源），含可点击目录
│
├── 🛠️ 实用模板（可下载打印）
│   ├── templates/team-contract.md      ← 组队当天三个人签字画押
│   ├── templates/prep-checklist.md     ← 赛前3个月到赛后，逐项打勾
│   └── templates/post-mortem.md        ← 48小时复盘六步法 + STAR-R面试模板
│
├── 📚 文档
│   └── docs/faq.md                 ← 14个高频问题：选赛/组队/备赛/失败/双非学生
│
└── 📋 项目管理
    ├── CONTRIBUTING.md             ← 欢迎贡献：更新竞赛信息、补充经验
    ├── CHANGELOG.md                ← 版本记录
    └── LICENSE                     ← MIT
```

### 🔥 最常被打开的文件

1. **[竞赛详细图鉴](competition-catalog.md)** — 查某个竞赛的具体规则和备赛方法
2. **[赛后复盘模板](templates/post-mortem.md)** — 比赛结束后 48 小时内必填
3. **[FAQ](docs/faq.md)** — "没队友怎么办""双非有用吗""和实习冲突怎么选"
4. **[赛前准备清单](templates/prep-checklist.md)** — 打印出来贴在墙上
5. **[止损规则](SKILL.md#stop-loss-rules-下限思维)** — 什么时候该退出一个竞赛

---

## 🚀 怎么用

### 方式一：用 AI Agent（最推荐）

如果你在用 **Claude Code**：

```bash
git clone https://github.com/YOUR_USERNAME/college-competitions.git ~/.claude/skills/college-competitions
```

然后直接问：

> "我是自动化大三，GPA 3.3，想保研。推荐什么竞赛？"

> "数模省三在保研面试里怎么讲？"

> "电赛队友想散伙，怎么判断该换还是留？"

Agent 会自动加载这份知识库。效果预览：

<p align="center">
  <i>📸 Agent 使用本知识库回答问题的效果示例（待截屏替换）</i>
</p>

### 方式二：直接读文档

不需要 AI。直接在 GitHub 上浏览 Markdown 文件——所有内容都是给人看的。

### 方式三：用模板

打开 `templates/` 目录，三个文件都可以下载、打印、手写填写：
- **赛前** → `prep-checklist.md` 贴墙上
- **组队** → `team-contract.md` 三个人签字
- **赛后** → `post-mortem.md` 48小时内填完

---

## 🏆 成功案例

> *这里放社区贡献的真实案例。如果你用这份指南拿到了奖、找到了方向、或者避免了一个坑——欢迎提 PR 或 Issue 分享你的故事。格式："XX大学 XX专业 XX年级 | XX竞赛 XX奖 | 一句话经验"*

| 学校 | 竞赛 | 结果 | 一句话 |
|------|------|------|--------|
| *你的故事在这里* | | | |

👉 **[分享你的经历](CONTRIBUTING.md)** — 你的故事可能让一个正在迷茫的学弟学妹做出正确的选择。

---

## 📊 为什么这个项目值得你 Star

1. **你早晚会用到。** 大学生不可能绕开竞赛这个话题——保研要加分、就业要简历、考研复试要谈资。Star 这个项目，等你需要的时候不用从零搜索。

2. **信息会过时，但我们不会。** 竞赛规则每年变。开源项目的好处是——有人发现变了就会更新。你 Star 了就能看到最新的。

3. **不只是给你看——也给你的 AI 助手看。** 如果你用 AI 辅助学习，这个项目是少数同时为人 *和* AI 优化的知识库。

4. **Star 数多了，就有更多人贡献。** 更多人贡献 → 信息更全更准 → 对你更有用。这是一个正向循环。你现在点的 Star，是这个循环的启动器。

---

## 🤝 贡献

这个项目需要你。竞赛信息每年都在变——

- 发现某竞赛的时间节点、规则、赛道变了？
- 你实际打过某个比赛，有教科书上没有的经验？
- 发现了一个值得收录但还没被覆盖的竞赛？

→ **[看 CONTRIBUTING.md 提 Issue 或 PR](CONTRIBUTING.md)**。不需要会写代码，只需要你知道一些别人不知道的事。

<a href="https://github.com/YOUR_USERNAME/college-competitions/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=YOUR_USERNAME/college-competitions" alt="Contributors" />
</a>

---

## 📢 分享这个项目

如果这个项目对你有帮助，分享给更多人。**信息差是大学生最大的不公平**——你知道哪个竞赛值得打、什么时候开始准备、怎么组队，而另一个和你同年级同专业的人完全不知道。你们两个的起点相同，但大学四年的结果可能完全不同。

**复制这段话发朋友圈/QQ空间/知乎：**

> 发现一个GitHub项目，把大学生该打什么竞赛、怎么准备、怎么组队、失败了怎么补救全讲清楚了。不是那种"XXX竞赛含金量高"的废话，是真的告诉你几月报名、找谁当导师、评委想听什么话术。还有团队合同模板、备赛清单可以直接下载打印。GitHub搜"college-competitions"。

**或者截图这张决策速查表发小红书/知乎：**

```
你的目标是什么？
    ├── 💼 就业 → 技术岗 = 蓝桥杯/ACM/Kaggle
    │             非技术岗 = 互联网+/挑战杯/大广赛
    ├── 🎓 保研 → STEM = ACM/数模国赛/电赛/大挑
    │             文社科 = 大挑/大创/大英赛
    ├── 🚀 创业 → 互联网+/小挑/三创赛
    └── 📚 考研 → 初试分数 > 一切，竞赛是调剂

详情: github.com/YOUR_USERNAME/college-competitions
```

---

## ⚠️ 免责声明

- 竞赛规则和时间节点每年调整，参赛前务查官方最新通知
- 保研加分政策各校差异大，以本校教务处《推荐免试研究生工作实施细则》为唯一权威依据
- 建议基于普遍经验，你的具体情况可能需要不同策略

## 📄 License

MIT © 2026 — 随便用，随便改，随便分发。署不署名都行。

---

<p align="center">
  <br>
  <b>⭐ Star 这个项目，下次你需要竞赛信息的时候，它就在你的 GitHub 列表里。</b><br><br>
  <sub>一个国奖 > 十个参与奖 · GPA 是基本盘，竞赛是锦上添花 · 90% 的人拿不到理想名次</sub><br>
  <sub>但 100% 的人都可以在失败中学到比课堂上更多的东西 · 而你——现在就已经比昨天更有准备了</sub>
</p>
