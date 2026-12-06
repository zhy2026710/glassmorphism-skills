---
name: glass-capsule-nav
description: 胶囊式导航：选中项随点击平滑展宽并带动相邻控件重排（morphing capsule indicator）。当用户要做会「长大/滑动」的胶囊选中态、动态 Tab、弹性导航指示器时使用。含 indicator 实现、时长曲线、避免 layout 抖动与无障碍回退。
---

# 胶囊式导航

核心不是变色，是**形变 + 位移联动**：选中项展宽，相邻控件被推开重排。

## 参数

| 项 | 值 |
|---|---|
| 指示器 | 高 36–40px，圆角 999，实色或 92% 白 |
| 展开 | 由 44px（仅图标）到「文字宽 + 24px 内边距」|
| 时长 | 320–420ms，`cubic-bezier(0.65,0,0.35,1)`（on-screen travel 曲线）|
| 相邻重排 | 同步 320ms，位移 8–16px 以内 |
| 内容切换 | 图标→文字 120ms 交叉淡入，先出文字再定宽 |
| 间距 | 控件间 8px，点击区 ≥44px |

## 实现要点

不要对 flex 子项 `transition: width`——会逐帧触发 layout。用绝对定位的指示器层，只动 `transform`：

```css
.indicator{
  position:absolute; inset:0 auto 0 0; height:38px; border-radius:999px;
  background:#fff; transform-origin:left center;
  transition: transform .36s cubic-bezier(.65,0,.35,1);
}
/* 读取目标项 offsetLeft / offsetWidth，换算成 translateX + scaleX */
```

文字层单独用 `max-width` 过渡或 120ms 淡入，别被 `scaleX` 拉扁。

## 状态

- 选中：指示器到位后再显示标签，标签不能中途被裁
- 按下：`scale(0.97)`，抬起 160ms 到位，不要弹性 overshoot
- 键盘：`focus-visible` 2px 环，Space/Enter 与点击走同一条路径

## 验收

连点 5 个不同 Tab，指示器不跳、不重叠、不挤动相邻图标；`prefers-reduced-motion` 下改为无位移瞬切；4x CPU 节流下 60fps 不掉帧。
