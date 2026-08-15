# 双视图简历重构实施方案

## 背景
将当前"PPT双层翻页+内层子页滚动"结构重构为"总览平铺 + 幻灯片播放"双视图。所有简历文字内容一字不动。

## DOM 结构

### 总览视图 `#overviewContainer`（默认显示）
```
.overview-container
  .overview-header (标题 + 副标题)
  .overview-grid (3列桌面/1列移动)
    .overview-card[data-slide="0"] 封面摘要（全宽，头像+姓名+badges横向排列）
    .overview-card[data-slide="1"] 核心亮点+教育背景摘要
    .overview-card[data-slide="2"] 专业技能摘要
    .overview-card[data-slide="3"] 项目经历摘要
    .overview-card[data-slide="4"] 联系+AI认证摘要
  button#startAutoPlayBtn "启动自动播放"
```

### 幻灯片视图 `#slideshowContainer`（默认隐藏）
```
.slideshow-container (position:fixed;inset:0;z-index:100)
  .slide × 5（原5页内容，技能/项目页展开平铺，overflow-y:auto）
  .nav-arrow × 2（左右箭头）
  .slide-dots（5个圆点）
  .overview-return-btn "概览"（右上角）
  .esc-hint "ESC"（返回按钮下方）
```

### 共享元素（两个容器之外）
- Toast、Lightbox（不变）

## CSS 变更

### 删除
- 所有内层子页相关：`.inner-pages-wrap`, `.inner-pages-track`, `.inner-page`, `.inner-dots`, `.inner-arrow` 及其变体

### 修改
- `.slide` 过渡：`0.6s` → `0.5s ease`，位移 `40px` → `30px`
- `.slide-inner` 默认 `overflow-y: auto`（技能/项目页可滚动）

### 新增
- 总览容器、卡片网格、卡片hover、启动按钮
- 幻灯片容器（fixed 全屏）、返回按钮、ESC提示
- 响应式：768px以下单列网格

## JS 状态机

```
状态: OVERVIEW | SLIDESHOW_MANUAL | SLIDESHOW_PLAYING | SLIDESHOW_EXITING

OVERVIEW
  └─ 点击卡片N → showSlideshow(N) → SLIDESHOW_MANUAL
  └─ 点击"启动自动播放" → startAutoPlay() → SLIDESHOW_PLAYING(slide=0)

SLIDESHOW_MANUAL
  └─ 方向键/箭头/圆点 → goToSlide(N) → 保持状态
  └─ ESC/返回按钮 → showOverview() → OVERVIEW

SLIDESHOW_PLAYING
  └─ 3.5s定时器触发（非最后一页）→ advanceAutoPlay() → 保持状态
  └─ 3.5s定时器触发（最后一页）→ enterExiting() → SLIDESHOW_EXITING
  └─ 用户操作 → terminateAutoPlay() → SLIDESHOW_MANUAL
  └─ ESC → terminateAutoPlay() + showOverview() → OVERVIEW

SLIDESHOW_EXITING
  └─ 2s定时器 → showOverview() → OVERVIEW
  └─ 用户操作 → terminateAutoPlay() → SLIDESHOW_MANUAL
  └─ ESC → showOverview() → OVERVIEW
```

## 核心函数
- `showOverview()` — 清除定时器，隐藏幻灯片，显示总览
- `showSlideshow(N)` — 隐藏总览，显示幻灯片，跳转到第N页
- `startAutoPlay()` — 从slide 0开始自动播放
- `advanceAutoPlay()` — 前进一页或进入退出状态
- `enterExiting()` — 2秒后自动返回总览
- `terminateAutoPlay()` — 终止自动播放，回到手动模式
- `goToSlide(N, dir)` — 带动画的幻灯片切换
- `jumpToSlide(N)` — 无动画的即时跳转（进入幻灯片时使用）

## 关键边界情况
| 场景 | 处理 |
|------|------|
| ESC在自动播放中 | 终止播放 + 返回总览 |
| ESC在总览视图 | 无操作 |
| 快速点击/按键 | `isTransitioning` 锁防止重复 |
| 标签页隐藏 | 清除定时器，恢复时重新调度 |
| 自动播放结束 | 不循环，2s后返回总览，不自动重启 |
| 滚动展平内容 vs 切换幻灯片 | 滚轮事件检测目标是否在可滚动的 slide-inner 内 |
| 总览卡片的"启动"按钮不可见 | 总览隐藏时 `pointer-events: none` |

## 实施步骤
1. **修改 `<style>`**：删除内层子页CSS，添加总览+幻灯片容器CSS
2. **重写 `<body>` HTML**：构建双视图容器，技能/项目页展平
3. **重写 `<script>`**：新状态机，保留Lightbox/Toast/复制邮箱
4. **验证**：检查所有交互和响应式布局

## 修改文件
- `c:\Users\时清\Desktop\squinn\index.html`（单文件，全部修改在此文件内）

## 验证方法
1. 浏览器打开，确认默认显示总览视图
2. 点击各卡片，确认进入对应幻灯片页
3. 按ESC，确认返回总览
4. 点击"启动自动播放"，确认从slide 0开始，3.5s/页，最后一页后2s返回总览
5. 自动播放中按键/点击，确认停止自动播放
6. 确认技能页和项目页内容完整平铺、可滚动
7. 确认Lightbox、复制邮箱、Toast功能正常
8. 缩小浏览器窗口至手机宽度，确认布局响应式