# Gasp-Design

GSAP 动画组件库 —— 37 个独立、自包含的 HTML 组件，开箱即用。

每个组件是一个单独的 HTML 文件，双击即可在浏览器中运行。无需构建工具、无需 npm install。

## 目录结构

```
Gasp-Design/
├── index.html          ← 组件画廊首页
├── components/         ← 37 个独立组件
│   ├── cursor-magnetic.html        🎯 磁吸光标
│   ├── floating-orbs.html          🫧 浮动光球
│   ├── tilt-card-3d.html           🃏 3D 倾斜卡片
│   ├── scroll-reveal.html          📜 滚动显形
│   ├── horizontal-scroll-gallery.html 🎞️ 横向滚动画廊
│   ├── split-text.html             🔤 逐字动画
│   ├── motion-path.html            🛤️ 轨道运动
│   ├── card-stack-draggable.html   🂠 卡牌堆叠
│   ├── scroll-canvas-sequence.html 🎬 Canvas 序列帧
│   ├── elastic-gallery.html        🎈 弹性画廊
│   ├── number-counter.html         🔢 数字递增
│   ├── before-after-slider.html    🔄 对比滑块
│   ├── flip-drag-reorder.html      🔀 拖拽排序
│   ├── gooey-blobs.html            🫠 粘性形变
│   ├── scroll-progress-ring.html   ⭕ 滚动进度环
│   ├── mouse-spotlight.html        🔦 鼠标聚光灯
│   ├── liquid-button.html          💧 液态按钮
│   ├── scroll-word-highlight.html  📝 逐词高亮
│   ├── shimmer-cards.html          ✨ 流光卡片
│   ├── elastic-wave.html           📊 弹性音波
│   ├── timeline-controller.html    ⏱️ 时间线编排
│   ├── stagger-origins.html        🎛️ 交错源点
│   ├── infinite-marquee.html       🎠 无限滚动条
│   ├── pointcloud-morph.html       🌌 点云形态变换
│   ├── pointcloud-text-morph.html  🔤 点云文字变形
│   ├── vertex-morph.html           🔺 顶点形变
│   ├── shader-distortion.html      🌀 着色器扭曲
│   ├── wireframe-solid-crossfade.html 🔲 线框 ↔ 实体
│   ├── light-trail.html            💫 光带尾迹
│   ├── glass-refraction.html       🪟 玻璃折射
│   ├── pixelation-transition.html  👾 像素化降级
│   ├── disassembly-3d.html         💥 3D 拆解
│   ├── day-night-cycle.html        🌗 日夜循环
│   ├── virtual-gallery.html        🏛️ 虚拟画廊
│   └── threejs-scroll-tour.html    🚀 3D 滚动导览
└── backup/             ← 原始 demo 完整备份
```

## 技术栈

- **[GSAP 3.12.7](https://gsap.com)** — 核心动画引擎
  - ScrollTrigger — 滚动驱动动画
  - Draggable — 拖拽交互
  - Flip — 布局过渡
  - MotionPath — 路径运动
- **[Three.js 0.174](https://threejs.org)** — 3D 渲染（点云、着色器、光照等）

## 使用方式

1. 打开 `index.html` 浏览所有组件
2. 点击任意卡片进入独立组件页面
3. 每个组件是自包含的 HTML 文件，可直接复制到任何项目中使用
