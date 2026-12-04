# 使用 GLM5.4 成功让企业微信运行在 Wayland，但我的Coding Plan爆了

在前两篇文章《[上游正式合入！Wine 有了 Wayland 跨进程渲染方案，CEF 类 Windows 应用有望告别白屏](https://mp.weixin.qq.com/s/TfRgFmRVu7yJlD6xqfFmCw?forbs=1&scene=126&subscene=91&sessionid=1796368164&flutter_pos=4&clicktime=1796368184&enterid=1796368184&finder_biz_enter_id=5&jumppath=10001_1796368150260,1003_1796368151119,1001_1796368152191,50094_1796368164415&jumppathdepth=4&ascene=56&fasttmpl_type=0&fasttmpl_fullversion=8549949-zh_CN-zip&fasttmpl_flag=0&realreporttime=1796368184059&devicetype=android-36&version=2800506a&nettype=cmnet&lang=zh_CN&session_us=gh_cb450a7cd835&countrycode=CN&exportkey=n_ChQIAhIQB4x/URKIWSbzp2sxw2VvTxLxAQIE97dBBAEAAAAAAKpEE1Rse8gAAAAOpnltbLcz9gKNyK89dVj0fp3+PWdCqrsGNT+8BMGnTPDVne9I11QzGRl5X1IFPb3/mYukXRVtEL9BUddtYkE74GoualgqGoUQQMPZvCkEnLrezKItlgnksDVeR4ZA1aVEOI5X/ILgaNrKhO68EXLqbMD8sHSFCpcVuQOMdsn11Xy9GzijmQoL9uKo2pohEyXup2SKH+jDiKdLPmzEnacRvivr/Q8A9HwMr4i/5p3gAJo0n0e/hjDiGxDcobFz2wRkdhdbJ/6MmuJBIO48aGGqkfks9aupKjFB06w=&pass_ticket=QIRXiOnkVUKze+tliPnbfPXt/TEoRe2i5+VwK5rp+oqGhPMmN5m3DGkaXXhRjRUR16el0LtgmkRJFpl7bkF+sQ==&wx_header=3&from=industrynews&color_scheme=light)》和《[使用 GLM 5.4 补齐 Wine Wayland 跨进程渲染方案的最后一块拼图](https://mp.weixin.qq.com/s/O9elg2ZSss05CyJBTwpNTA?forbs=1&scene=126&subscene=91&sessionid=1796368164&flutter_pos=3&clicktime=1796368227&enterid=1796368227&finder_biz_enter_id=5&jumppath=WebViewStubProxyUI_1796368203825,50096_1796368204042,20020_1796368218913,50094_1796368224285&jumppathdepth=4&ascene=56&fasttmpl_type=0&fasttmpl_fullversion=8549949-zh_CN-zip&fasttmpl_flag=0&realreporttime=1796368227374&devicetype=android-36&version=2800506a&nettype=cmnet&lang=zh_CN&session_us=gh_cb450a7cd835&countrycode=CN&exportkey=n_ChQIAhIQMnpM6oo87EHrUSzieA+YHxLxAQIE97dBBAEAAAAAAP6JJ0SyCiQAAAAOpnltbLcz9gKNyK89dVj0eCgphwEbjPivtuACibmxEyQ9zFbyN5j+bd9G62iYiKq+63KN9gT2a+17I+kZPQQ/UERd5ruxQDkzbS3Ux8EH5lS9SBOtbDewh7zrTzHgFuuy2oYzwnYRAvgkaQpWsGoIizxbhmBfU1BNIzBSsB3bAY0XdVWTmQWCYE6tnengS7yV/zHrUPZXf187hlCUpHA4gN1EjNSjrgRC76Noy0OyYOL7M/drLUwPUa4bxF08RDdCQ/I1fQ0BcpvC0vpsCCv0SlqVw5wQRjN4RYs=&pass_ticket=gDydPVSueva/QKILTZGZqhowVgWtlF/r738BuoLx7ZQWzyJhPPzza8Sjht5PDCTrs5PhmPv5v8iT+LNfISUfDg==&wx_header=3&from=industrynews&color_scheme=light)》中介绍了 Wine 上游对于 Wayland 跨进程渲染的最新进展，并借助 AI 补齐了软件渲染的路径，使得 cefclient 能否在 GPU 和 CPU 模式下正确的渲染出网页。那是否意味着常用的基于 CEF 开发的应用都能在 Wayland 下使用了呢？答案是否定的。我尝试了企业微信等应用，依然是白屏。但有了前面的工作基础，让 AI 来解决余下的问题，也不是那么难的事情了。

我把目标瞄向了企业微信，这个应用使用广泛，程序复杂，至今还没有出 Linux 原生版，也是我们团队重点维护的应用之一。

整个过程也没有什么复杂的，使用 OpenCode + GLM 5.4 组合，把问题报告给 AI，由 AI 来修复。经过几天的时间（主要受限于 tokens，无法连续工作），终于有点样子出来了：

![](./images/wxwork_wayland_01.png)

在使用 glm5.4解决企业微信在 Wayland 上的运行问题，发现现在多模态模型确实强，调试 UI 界面确实比原来方便不少，模型懂得截图，识别界面，可以分析哪些地方显示异常。另外反汇编能力确实强，我在排除一个 字体渲染异常问题时，模型硬是通过反汇编找到异常点，定位到具体函数，然后结合 chromium 源码，分析出问题根因，给出解决方案。但也存在如下不足：1. 处理不了网络问题，在解决 cef 问题时，查阅 chromium 源码，但因为无法直接访问 Googlesource，需要人工干预。2. 仍然需要人工操作，比如界面没有显示在屏幕上，由于 Wayland 协议限制， 无法提到前台。模型模拟的点击事件，实际上是通过发系统消息，但有些操作仍然需要人操作。3.无法解决登录问题，比如企业微信启动后，需要扫码登录4. 无法判断鼠标指针形状异常。比如移动到企业微信的邮件界面，鼠标指针无法显示，ai 就没识别到，需要人告知问题在哪。

4. 缺少直觉。比如如下界面，主界面上面覆盖了一层边框，作为程序员，凭直觉就判断出这是主窗口的边框，只是位置错误。GLM 5.4大模型也通过截图探测到主窗口有异样，但经过很长时间的分析，再结合日志，才判断出这是主窗口的边框。

![](./images/wxwork_wayland_02.png)

更为关键的是 tokens 完全不够用呀。开始我使用的是智谱的 Coding Plan Lite 套餐。最开始时还能跑个一两个小时，但随着交互增多，上下文也增长，往往一两轮会话就超出 5 小时额度限制。为了节省 tokens，我都是在晚上让 AI 干活。而 Opencode 没法在额度满了之后，自动在额度恢复后自动重启任务。所以大部分时间都在空转。照这样下去，让企业微信能够正常跑起来遥遥无期。一气之下，我将Coding Plan升级到 Pro 套餐。

![](./images/wxwork_wayland_03.png)

总结如下省流方法：

1. 默认模型直接设成 Flash
在 OpenCode 里用 /models 选择 glm-5.3-flash，不要默认长期挂 GLM-5.4。
推荐分工：

GLM-5.3-Flash：查环境、读日志、定位报错、执行 Wine 命令、修改配置、补脚本、跑测试。
GLM-5.4：分析复杂依赖冲突、比较多种修复方案、审查最终改动。
简单问题甚至不需要 GLM-5.4。

Wine 排错大量是“读日志—提取错误—执行命令—看结果”，非常吃调用次数，但不一定需要最强模型。
2. 避开工作日 14:00–18:00
这个高峰时段消耗是基础积分，其他时间只要一半。能把调试、测试、批量分析安排在晚上或周末，额度会明显耐用。
3. 不要开一堆 GLM-5.4 子代理
每个子代理都有独立上下文、系统提示和工具定义。并行 5 个 GLM-5.4 子代理，往往比串行调用更费额度。
建议：

explore、general 等调查型子代理使用 Flash。
真正需要复杂推理时再手动切 GLM-5.4。
不要为了找几个报错关键词就启动多个代理。

4. 限制工具输出和自动循环
OpenCode 默认工具输出可能达到 2000 行、50KB 左右。Wine 日志如果整份读进去，积分会迅速消耗。
可以在 ~/.config/opencode/opencode.jsonc 中增加：
jsonc{
    "$schema": "https://opencode.ai/config.json",
    "model": "zhipuai-coding-plan/glm-5.3-flash",
    "tool_output": {
    "max_lines": 300,
    "max_bytes": 12000
    },
    "compaction": {
    "auto": true,
    "keep": {
      "tokens": 8000
    },
    "buffer": "20%"
    },
    "agents": {
    "build": {
      "steps": 30
    },
    "explore": {
      "model": "zhipuai-coding-plan/glm-5.3-flash",
      "steps": 8
    },
    "general": {
      "model": "zhipuai-coding-plan/glm-5.3-flash",
      "steps": 15
    }
    }
}

其中 steps 可以防止代理在没有新证据时无限循环。small_model 虽然还存在，但当前已标记为弃用，不必依赖它。
5. Wine 排错必须改变日志喂法
不要对 Agent 说：“帮我解决这个 Wine 问题”，然后让它读整个项目、整个 Prefix、整份日志。
更省额度的流程：

先提供发行版、架构、Wine 版本、Wine 版本来源。
提供一条能复现问题的命令。
提供第一个错误及其前后 30～50 行，不要提供完整日志。
一次只验证一个假设。
没有新证据时，最多尝试 3 轮，然后停下来总结。

可以在项目 AGENTS.md 中加入：
markdown## Wine 排错约定

- 禁止读取超过 200 行的日志；先用 grep 定位首个错误及上下文。
- 先确认 Wine 版本、系统架构、WINEPREFIX 和复现命令。
- 一次只修改一个变量，并记录修改前后的结果。
- 不要反复重跑相同命令；没有新证据时停止尝试。
- 涉及删除 Prefix、联网下载、修改系统目录时先询问。
- 最终回复只给：根因、证据、已做修改、验证结果、剩余风险。

6. 管好会话和缓存

同一个任务尽量在同一个会话里完成，有利于复用上下文缓存。
无关任务不要一直追加，使用 /new 开新会话。
GLM-5.4 虽然支持 1M 上下文，但智谱建议 Coding Plan 场景设置为 512000。上下文越长，不代表越省，只塞必要文件。
长期不用的 MCP 先关掉，工具定义也会占用每轮上下文。