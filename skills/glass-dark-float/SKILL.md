---
name: glass-dark-float
description: 设计/实现深色玻璃悬浮导航、底栏、浮动 Tab 与播放器控制条（深灰透底 43%）。当用户要 glassmorphism bottom nav、floating tab bar、玻璃底栏、深色悬浮导航，或要求「导航浮在内容/图片上」时使用。含 tint、blur、1px 内描边、顶部高光、图标对比与选中态规范。
---

# 深色玻璃悬浮导航

**适用**：下方内容会滚动或换图的场景——影像 App 底栏、播放器控制条、悬浮 Tab、工具条。平坦静态背景上用玻璃只是装饰，别用。

## 参数（基准档）

| 项 | 值 |
|---|---|
| 填充 | `rgba(18,20,26,0.43)` — 视频里的 43% alpha |
| 模糊 | `backdrop-filter: blur(20px) saturate(140%)`，同时写 `-webkit-` |
| 描边 | `1px solid rgba(255,255,255,0.12)` |
| 上沿光 | `inset 0 1px 0 rgba(255,255,255,0.15)` |
| 圆角 | 胶囊 nav `999px`；面板 24–28px |
| 阴影 | `0 8px 24px rgba(0,0,0,.28)` + `0 1px 2px rgba(0,0,0,.35)` |
| 图标 | `#F5F6F8`，不透明度 0.9；选中项实色白或强调色 |
| 尺寸 | 高 56–64px，单个点击区 ≥44px |

## 三档质感（同结构换材质）

- **近实色 85%**：CINEMA 式，最稳，文字对比最容易过，适合信息密集
- **灰白胶囊**：选中项用 `rgba(255,255,255,.92)` 实色胶囊 + 深色图标，反差最大
- **灰色玻璃 43%**：FINANCE 式，最轻，只适合背景干净或已压暗渐变

## 代码

```css
.glass-nav{
  position: sticky; bottom: 16px; margin: 0 auto;
  display:flex; align-items:center; justify-content:space-around;
  height:60px; padding:0 8px; border-radius:999px;
  background:#14161C;               /* 先给不透明底 */
  border:1px solid rgba(255,255,255,.12);
  box-shadow: inset 0 1px 0 rgba(255,255,255,.15), 0 8px 24px rgba(0,0,0,.28);
}
@supports (backdrop-filter: blur(1px)) {
  .glass-nav{
    background: rgba(18,20,26,.43);
    -webkit-backdrop-filter: blur(20px) saturate(140%);
    backdrop-filter: blur(20px) saturate(140%);
  }
}
```

## 状态与动效

- 选中：实色胶囊 200ms opacity，按下 `scale(0.97)` 100–160ms，不做位移弹跳
- 展开菜单：与底栏共用一个材质 token；但同一时刻只允许一层模糊——展开时底栏转不透明，或把「底栏+菜单」合并成一整块玻璃，避免玻璃叠玻璃

## 验收

走查时在背景**最亮**和**最暗**两处各截一张：图标 3:1、文字 4.5:1；圆角轮廓靠 1px 描边可见，不靠阴影硬撑。
