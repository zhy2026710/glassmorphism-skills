# Glassmorphism Skills

从抖音「西瓜同学」161 秒视频《提升 AI 审美！5 种玻璃拟态高级交互设计》提炼的五套可执行 UI 技能。视频里的设计指令用的是一套名为 finesse 的 UI 设计 Skill（`Justmalhar/finesse-skill`，其 `references/glass.md` 即玻璃材质规范）；本仓库把视频演示的五种风格拆成独立技能，每套自带参数、CSS、交互与验收判据。

## 五套一览

| 技能 | 场景 | 一句话 |
|---|---|---|
| `glass-dark-float` | 深色悬浮底栏 / 悬浮 Tab / 播放器控制条 | 43% 深灰 + 20px 模糊 + 1px 描边 + 15% 上沿光 |
| `glass-capsule-nav` | 会「长大」的胶囊选中态 | 指示器只动 transform，展宽并带动相邻项重排 |
| `glass-deep-frost` | 深灰玻璃下拉菜单 / popover | 43%、22px 模糊，展开菜单与底栏共用材质 |
| `glass-dark-app` | 深色磨砂整页 App（影像类） | 图片透进卡片，局部暗渐变兜住文字 |
| `glass-light-panel` | 浅色玻璃说明栏 / 轻盈浮层 | 白填充 80%→54%，深色标题 + 44px 实色主按钮 |

## 三条验收判据（视频最后一页）

1. **透出的底色** — 先看背景穿过玻璃后是否干净可读。
2. **玻璃的边界** — 1px 内描边 + 15% 上沿光稳住轮廓，不靠阴影硬撑。
3. **清楚的按钮** — 核心操作露出实色，不被光影吞没。

## 通用底线

- 玻璃只浮在**会变化**的内容上（滚动、换图、播放）；平坦静态背景上就是装饰。
- 不玻璃叠玻璃：同一时刻只保留一层模糊；弹层/展开菜单打开时，底栏转不透明或用不透明 surface。
- 一屏模糊层 ≤3 个，合计面积 <1/3 视口；滚动列表内不做 blur；不动画 blur 半径。
- 正文 4.5:1、图标与边界 3:1，按**最坏背景**测，不够就提高填充 alpha，不要加阴影补救。
- 主操作永远实色，玻璃只做次级控件与容器。
- 先给不透明底，再在 `@supports (backdrop-filter: blur(1px))` 里打开；同时写 `-webkit-backdrop-filter`；为 `prefers-reduced-transparency` / `prefers-contrast: more` / `forced-colors` 留回退。

## 安装

把需要的技能目录整个复制到你的 agent 技能目录即可（每个目录是独立的 `SKILL.md` + 内置规范，无外部依赖）：

```bash
# 例如安装到 Doubao / Claude 的技能目录
cp -r skills/glass-light-panel ~/.doubao/agent_mode/workspace/.user_skills/
```

也可以在提示词里直接点名：

```
用 glass-light-panel 的规范，做一个影像 App 的浅色玻璃说明栏，只调填充，不动布局。
```

## 来源

- 视频：抖音 @西瓜同学《提升 AI 审美！5 种玻璃拟态高级交互设计》（161s）
- 配套 Skill：[Justmalhar/finesse-skill](https://github.com/Justmalhar/finesse-skill) → `skills/finesse/references/glass.md`
