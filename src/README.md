# Pagination 分页组件使用文档

> 纯 CSS 实现的分页组件，无需任何 JavaScript 依赖。通过语义化的 HTML 结构与 CSS 类名组合，表达页码按钮、当前页高亮、禁用态、省略号等分页场景。

---

## 目录

1. [快速开始](#快速开始)
2. [HTML 结构](#html-结构)
3. [页码按钮样式](#页码按钮样式)
4. [当前页高亮](#当前页高亮)
5. [禁用态](#禁用态)
6. [省略号显示逻辑](#省略号显示逻辑)
7. [hover / active 状态颜色过渡](#hover--active-状态颜色过渡)
8. [尺寸变体](#尺寸变体)
9. [完整示例](#完整示例)
10. [类名速查表](#类名速查表)

---

## 快速开始

```html
<link rel="stylesheet" href="pagination.css" />

<ul class="pagination">
  <li class="prev"><a href="#!">上一页</a></li>
  <li><a href="#!">1</a></li>
  <li class="active"><span>2</span></li>
  <li><a href="#!">3</a></li>
  <li class="next"><a href="#!">下一页</a></li>
</ul>
```

---

## HTML 结构

组件基于 `<ul>` 无序列表，每个分页项是一个 `<li>`，内部包裹 `<a>`（可点击）或 `<span>`（不可交互）：

```
ul.pagination
  └── li              普通页码项
  │     └── a         可点击链接
  └── li.active       当前页
  │     └── span      不可点击
  └── li.disabled     禁用项
  │     └── span      不可点击
  └── li.ellipsis     省略号
  │     └── span      显示 "..."
  └── li.prev         "上一页"按钮
  └── li.next         "下一页"按钮
```

**关键原则**：

- 可交互的页码使用 `<a>` 标签。
- 不可交互的状态（当前页、禁用、省略号）使用 `<span>` 标签。
- 通过给 `<li>` 添加类名来表达特殊状态。

---

## 页码按钮样式

普通页码按钮的默认样式如下：

| 属性 | 值 |
|------|-----|
| 最小宽度 | 32px |
| 高度 | 32px |
| 内边距 | 0 6px |
| 边框 | 1px solid #d9d9d9 |
| 圆角 | 4px |
| 背景色 | #fff（白色） |
| 文字颜色 | #333 |
| 字体大小 | 14px |

```html
<!-- 普通页码 -->
<li><a href="#!">3</a></li>
```

按钮之间通过容器的 `gap: 4px` 保持 4px 间距。

---

## 当前页高亮

为 `<li>` 添加 `.active` 类，内部使用 `<span>` 代替 `<a>`，表示当前页不可再次点击。

```html
<li class="active"><span>2</span></li>
```

**高亮样式**：

| 属性 | 值 |
|------|-----|
| 背景色 | #1677ff（品牌蓝） |
| 文字颜色 | #fff（白色） |
| 边框颜色 | #1677ff |
| 字体粗细 | 600（半粗） |
| 光标 | default（默认箭头） |

高亮项设置了 `pointer-events: none`，确保不会触发任何鼠标交互。

---

## 禁用态

为 `<li>` 添加 `.disabled` 类，用于"上一页"/"下一页"到达边界时的不可点击状态。

```html
<!-- 第一页时，"上一页"禁用 -->
<li class="prev disabled"><span>上一页</span></li>

<!-- 最后一页时，"下一页"禁用 -->
<li class="next disabled"><span>下一页</span></li>
```

**禁用样式**：

| 属性 | 值 |
|------|-----|
| 背景色 | #f5f5f5（浅灰） |
| 文字颜色 | #bfbfbf（灰色） |
| 边框颜色 | #e8e8e8 |
| 光标 | not-allowed（禁止符号） |

禁用态同样设置了 `pointer-events: none`，防止误触。

---

## 省略号显示逻辑

当总页数较多、当前页附近的页码无法全部展示时，使用省略号跳过中间部分。

```html
<li class="ellipsis"><span>...</span></li>
```

**省略号样式**：

| 属性 | 值 |
|------|-----|
| 边框 | 无 |
| 背景 | 透明 |
| 文字颜色 | #999 |
| 字间距 | 2px |
| 光标 | default |

**省略号的放置规则**（需在业务逻辑中实现）：

```
场景：共 20 页，当前第 7 页

[上一页] 1 ... 5 6 [7] 8 9 ... 20 [下一页]
                ^               ^
            前省略号          后省略号
```

规则说明：
1. **始终显示**第 1 页和最后一页。
2. 当前页前后各显示 **2 个**相邻页码。
3. 当相邻页码与首/尾页之间存在间隔时，插入省略号。
4. 如果当前页靠近首页（如第 2、3 页），则前省略号不出现，直接连续显示到第 1 页。
5. 如果当前页靠近末页，同理后省略号不出现。

---

## hover / active 状态颜色过渡

组件通过 CSS `transition` 属性为颜色变化添加平滑过渡效果。

### 过渡配置

```css
transition: color 0.25s ease,
            background-color 0.25s ease,
            border-color 0.25s ease,
            box-shadow 0.25s ease;
```

过渡时长 **0.25 秒**，缓动函数 **ease**，覆盖颜色、背景、边框和阴影四个属性。

### hover 态（鼠标悬停）

| 属性 | 默认 | hover |
|------|------|-------|
| 文字颜色 | #333 | **#1677ff**（蓝色） |
| 背景色 | #fff | **#f0f5ff**（淡蓝底） |
| 边框颜色 | #d9d9d9 | **#1677ff**（蓝色） |

### active 态（鼠标按下）

| 属性 | 默认 | active |
|------|------|--------|
| 文字颜色 | #333 | **#fff**（白色） |
| 背景色 | #fff | **#1677ff**（品牌蓝） |
| 边框颜色 | #d9d9d9 | **#1677ff**（品牌蓝） |
| 阴影 | 无 | **0 0 0 2px rgba(22,119,255,0.2)** |

按下时会产生一个蓝色外发光（focus ring 效果），提供明确的点击反馈。

### 状态流转

```
默认 (#333 / #fff)
  │
  ├──hover──▶ 蓝色文字 (#1677ff) + 淡蓝背景 (#f0f5ff)
  │              │
  │              └──active──▶ 白字 (#fff) + 蓝底 (#1677ff) + 蓝色外发光
  │                              │
  │                              └──松开──▶ 回到 hover 态
  │
  └──离开──▶ 回到默认态
```

所有状态切换均通过 `transition: 0.25s ease` 平滑过渡，无突变感。

---

## 尺寸变体

在 `<ul>` 上追加尺寸类名即可切换：

| 类名 | 按钮尺寸 | 字号 |
|------|---------|------|
| `.pagination-sm` | 24px × 24px | 12px |
| （默认） | 32px × 32px | 14px |
| `.pagination-lg` | 40px × 40px | 16px |

```html
<!-- 小号 -->
<ul class="pagination pagination-sm">...</ul>

<!-- 默认 -->
<ul class="pagination">...</ul>

<!-- 大号 -->
<ul class="pagination pagination-lg">...</ul>
```

---

## 完整示例

```html
<link rel="stylesheet" href="pagination.css" />

<!-- 典型分页：共 20 页，当前第 7 页 -->
<ul class="pagination">
  <li class="prev"><a href="#!">上一页</a></li>
  <li><a href="#!">1</a></li>
  <li class="ellipsis"><span>...</span></li>
  <li><a href="#!">5</a></li>
  <li><a href="#!">6</a></li>
  <li class="active"><span>7</span></li>
  <li><a href="#!">8</a></li>
  <li><a href="#!">9</a></li>
  <li class="ellipsis"><span>...</span></li>
  <li><a href="#!">20</a></li>
  <li class="next"><a href="#!">下一页</a></li>
</ul>
```

---

## 类名速查表

| 类名 | 作用 | 添加位置 |
|------|------|---------|
| `.pagination` | 分页容器 | `<ul>` |
| `.prev` | "上一页"按钮 | `<li>` |
| `.next` | "下一页"按钮 | `<li>` |
| `.active` | 当前页高亮 | `<li>` |
| `.disabled` | 禁用态 | `<li>` |
| `.ellipsis` | 省略号 | `<li>` |
| `.pagination-sm` | 小号尺寸 | `<ul>` |
| `.pagination-lg` | 大号尺寸 | `<ul>` |

---

**浏览器兼容性**：支持所有现代浏览器（Chrome 60+、Firefox 55+、Safari 11+、Edge 79+）。CSS 过渡效果在 IE11 下可能降级为无动画切换。
