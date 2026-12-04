# 详解 Windows Layered 窗口

Wine 在处理 Windows 应用时，遇到最多的问题之一就是 Windows Layered 窗口。通常表现在：界面不显示、窗口不显示、窗口显示了但事件无响应（无法点击或拖动）。这说明 Wine 在模拟 Windows Layered 窗口行为时，很难做到准确模拟，在研究 Wine Wayland 时，这个问题更加严重。为了能够更好的解决这一问题，需要对 Windows Layered 窗口有一个完整的认知框架。

这篇文章，尝试从设计背景、技术实现，到工程实践中的常见误区，把 Windows 的 layered window 彻底讲清楚。


## 一、Layered Window 出现之前，Win32 UI 有多“原始”？

如果回到早期的 Win32 窗口模型，会发现它有一个非常鲜明的特征：

> **窗口是矩形的，绘制是同步的，透明几乎不存在。**

传统 Win32 窗口：

* 基于矩形区域
* 使用 GDI + `WM_PAINT`
* 依赖无效区重绘
* 不支持 per-pixel alpha

这套模型在 90 年代是完全够用的，但问题也很明显：

* 无法实现平滑的窗口阴影

* 无法实现圆角窗口

* 半透明效果只能靠“伪动画”或 Hack

UI 设计高度依赖矩形裁剪

* 当时常见的解决方案包括：

* 创建多个窗口拼接阴影

* 手动裁剪 Region（SetWindowRgn）

* 使用特殊背景色 + 颜色键透明

这些方案要么效果差，要么性能低，要么行为不可控。

于是，Layered Window 在 Windows 2000 / XP 时代被正式引入。

## 二、什么是 Layered Window？

Layered Window 是一种支持“像素级 Alpha 混合”的顶层窗口类型。

它的核心特征可以总结为一句话：

> 窗口不再是一个“不透明矩形”，而是一个带 Alpha 通道的位图层。

关键特性

* 支持整体透明度（Constant Alpha）

* 支持像素级透明度（Per-pixel Alpha）

* 支持颜色键透明（Color Key）

* 不参与传统 GDI 的直接屏幕绘制


## 三、Layered Window 的 API 入口

Layered Window 并不是一种新的窗口类，而是通过扩展样式启用的：

```c
WS_EX_LAYERED
```

常见相关 API 包括：

* SetLayeredWindowAttributes

* UpdateLayeredWindow

* UpdateLayeredWindowIndirect

### 3.1. SetLayeredWindowAttributes（简单模式）
```c
SetLayeredWindowAttributes(
    hwnd,
    RGB(0, 0, 0),
    180,
    LWA_ALPHA
);
```

特点：

* 操作简单

* 适合整体透明

* 不支持像素级 Alpha

### 3.2. UpdateLayeredWindow（高级模式）
```c
UpdateLayeredWindow(
    hwnd,
    hdcScreen,
    &ptDst,
    &size,
    hdcMem,
    &ptSrc,
    0,
    &blend,
    ULW_ALPHA
);
```

特点：

* 支持完整 ARGB 位图

* 是现代 UI 阴影、圆角的基础

* 本质是 “位图提交”而不是绘制

## 四、Layered Window 的典型用途

### 4.1. 窗口阴影（Shadow Border）

最经典的用途：

* 一个不可交互的 Layered Window

* 位于目标窗口下方

* 绘制模糊 Alpha 边缘

这是许多自绘 UI 框架（如自定义 Popup、浮动面板）常用方案。

### 4.2. 半透明提示与动画

例如：

* Toast 提示

* 拖拽预览

* 悬浮工具条

Layered Window 可以在不影响主窗口绘制逻辑的情况下，实现复杂动画。

### 4.3. 非矩形窗口

圆角、气泡、对话框尖角，都是 Layered Window 的典型应用场景。

## 五、Layered Window 在系统里是怎么工作的？

这是理解一切问题的关键。

### 1️⃣ 和普通窗口的本质差异

普通窗口的绘制流程是：

> 失效区 → WM_PAINT → GDI → 系统合成

而 layered window 的流程是：

> 应用生成位图 → UpdateLayeredWindow → 系统合成

系统并不知道你画了哪些“控件”，它只看到一张最终位图。

### 2️⃣ Vista 之后：Layered Window + DWM

在 Vista 之前，layered window 的性能并不好。

Vista 引入 DWM 之后，情况发生了变化：

* layered window 的位图
* 直接进入 DWM 合成管线
* 成为一个合成纹理

这也是 layered window 在现代 Windows 中被大量使用的真正原因。

