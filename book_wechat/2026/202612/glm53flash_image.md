# 是我浅薄了，限制了 GLM-5.3-Flash 模型的图象识别能力

在《[使用 GLM 5.4 补齐 Wine Wayland 跨进程渲染方案的最后一块拼图](https://mp.weixin.qq.com/s/O9elg2ZSss05CyJBTwpNTA)》和 《[使用 GLM5.4 成功让企业微信运行在 Wayland，但我的 Coding Plan 爆了](https://mp.weixin.qq.com/s/etP271O8aeWKOK_Ri_EPcQ)》

这两篇文章中，我对 GLM 5.4 模型的视觉编程能力赞叹有加。GLM 5.4 在分析问题、解决问题方面的能力确实提升了一大截，但 tokens 消耗也是真的快，即使我豪执千金，升级到智谱的 Coding Plan Pro 档，依然挡不住限流。5 小时限额、周限额、月度限额接踵而至。不得已，我只得换回 GLM-5.3-Flash，就如模型名中的 Flash，确实省 tokens，响应也快。但解决问题经常需要多轮来回，这对于 UI 调试来说，意味着我必须盯着屏幕，每轮 AI 认为修复后检查界面显示是否正常。如果异常，还需要描述给 AI，但有些复杂的界面，实在不好描述存在哪些异常。如果我干其他活，这边就会一直等着我确认，空耗时间。我现在急需 GLM-5.3-Flash 也能像GLM5.4那样，具有图像识别能力。

去网上查阅资料才发现，GLM 5.3 Flash 也是原生多模态模型，而不是我以为的更快更便宜的文本模型。输入支持文本、图片、视频和文件，输出是文本。看图这件事，它本来就会。

那问题在哪儿呢？我开始从提示词入手，明确要求截图后立即 `read`，禁止用 OCR 和脚本分析。但不起效果，它还是会去写脚本去分析图片，而不是直接看图。

让 CodeBuddy 帮我分析 OpenCode 的配置。它让我直接用文件附件功能做一次单独测试，绕开截图工具和 Agent 行为：

```bash
opencode run \
  -m uniontech/glm-5.3-flash \
  --file /work/tmp/screen_125.png \
  "请只描述这张截图中的三个可见元素。不要写脚本，不要调用 OCR。"
```

返回的报错信息很明确：

```text
ERROR: Cannot read "screen_125.png"
(this model does not support image input)
```

OpenCode 认为这个模型不支持图片输入，但模型明明是多模态模型啊。

接下来我将 OpenCode 的配置文件丢给 CodeBuddy，



一个按钮的位置偏了几像素，代码里看却完全正常。

这段时间在做企业微信的 Wayland 移植，我几乎每天都在和这类问题打交道：窗口大小不对、按钮偏移、缩放比例异常、登录弹窗布局错乱。它们的共同点是，翻代码看不出毛病，只有把界面截下来，问题才浮出水面。

所以我开始用 GLM-5.4 的视觉 Coding：截图交给模型，让它看着渲染结果反推代码。

效果确实好。窗口、按钮、文字、层级它都看得清，也能顺着画面判断该改哪里。以前我得把界面问题一句句翻译成文字描述，现在直接把图递过去，省了很来回。

代价是 tokens。

视觉 Coding 很少一次就收工。截图、分析、改代码、重跑、再截图、再确认，一轮轮滚下去，上下文和推理链都在涨。我买的是 Coding Plan Pro，用起来还是很快撞上 5 小时限额和周限额。

GLM-5.4 好用，但没必要每个任务都请它出山。于是我把目光转向公司环境里的 `glm-5.3-flash`。

## 一、它其实会看图，只是我没把图给它

一开始我以为 GLM-5.3-Flash 就是个更快更便宜的文本模型。

翻官方文档才发现，它是 GLM-5 系列里的原生多模态模型，输入支持文本、图片、视频和文件，输出是文本。看图这件事，它本来就会。

问题出在我这边：图片压根没送到它眼前。

这里有个特别容易混淆的地方——模型支持图片输入，和当前这个客户端愿不愿意把图片传给模型，是两码事。模型能力、OpenCode 的模型配置、Provider 的能力声明，是链路上的几道关，哪一道没打开，外面看起来都长一个样：“这模型不会看图”。

## 二、GLM-5.4 主动看图，换成 5.3-Flash 就开始写脚本

用 GLM-5.4 时，OpenCode 一般会自己走完这条链：调系统截图工具，拿到文件路径，读图，把图片交给模型，模型结合截图和代码分析。

换到 GLM-5.3-Flash，画风突变。

它照样调起截图软件，拿到一个路径，然后开始写 Python、OpenCV、OCR 脚本，想靠程序把图“算”出来。

乍看像是模型不支持图片识别。但真不支持的话，它应该直接报错，而不是绕道自己写脚本。模型这种“想办法”的反应，反而说明它认为自己拿不到图，只能从别处找补。

对模型来说，下面这行只是一个字符串：

```text
/work/tmp/screen_125.png
```

它不知道这个路径背后是什么画面。只有当 OpenCode 用内置 `read` 工具读它、或者通过附件把图片带进去，这张图才真正变成模型眼前的视觉输入。

## 三、一个 `--file`，把真正的错误逼了出来

提示词我改过好几轮：明确要求截图后立即 `read`，禁止用 OCR 和脚本分析。效果不稳定，它时不时还是会去写脚本。

与其继续和提示词较劲，不如把变量掐到最少。我直接用文件附件功能做一次单独测试，绕开截图工具和 Agent 行为：

```bash
opencode run \
  -m uniontech/glm-5.3-flash \
  --file /work/tmp/screen_125.png \
  "请只描述这张截图中的三个可见元素。不要写脚本，不要调用 OCR。"
```

返回的报错很短，但信息量足够：

```text
ERROR: Cannot read "screen_125.png"
(this model does not support image input)
```

看清楚这句话：图片在发出去之前就被拦下了。OpenCode 认为这个模型不支持图片输入，请求可能压根没到上游。

这就不是提示词层面能解决的事了。

顺带提一句，我本来想用 `opencode models --verbose` 查模型能力，但我这版 CLI 不支持这个参数，只列了全局 flags。版本之间命令有差异，这条路我没走通，最后靠 `opencode models` 加 `--file` 实测来定案。

## 四、同一个模型名，换个 Provider 就换了一套能力

看看当前能用的模型：

```bash
opencode models | grep -i -E "glm-5.3-flash|glm-5.4"
```

三个入口：

```text
uniontech/glm-5.3-flash
zai-coding-plan/glm-5.3-flash
zai-coding-plan/glm-5.4
```

斜杠前面那截 Provider，比模型名更值得留意。

`uniontech/glm-5.3-flash` 和 `zai-coding-plan/glm-5.3-flash` 用的是同一个模型，但在 OpenCode 里对应两套不同的 Provider 配置，能力元数据也就可能不一样。

如果 OpenCode 读到的声明是：

```json
"input": ["text"]
```

它就会认定这个模型只吃文本，图片附件直接拒收。这个判断发生在客户端侧，和上游模型有没有视觉能力无关。

这是我这次排查里觉得最值钱的一条经验：**模型名相同，Provider 不同，能力声明可能完全不同。**

## 五、补上声明，再把流程钉住

确认了症结，接下来就是给 `uniontech/glm-5.3-flash` 补上图片输入能力：

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "providers": {
    "uniontech": {
      "models": {
        "glm-5.3-flash": {
          "modelID": "glm-5.3-flash",
          "capabilities": {
            "tools": true,
            "input": ["text", "image"],
            "output": ["text"]
          }
        }
      }
    }
  }
}
```

两点提醒：Provider 里如果已经有别的配置，把这段合并进去，别整个覆盖；我用的是当前版本的 `providers` 结构，旧版本字段名可能不一样，按自己版本的格式来。改完执行 `opencode reload`，不生效就重启一次。

再跑同一条命令，这次成了。模型把截图里的东西一个个说了出来：后台的终端窗口、前台居中的 WPS Office 登录窗口、屏幕底部的系统任务栏，窗口里的文字、按钮、二维码、时间都认了出来。

图这次是真的进去了。

能力通了，还得让 Agent 每次都走对路。我在 OpenCode 的 `AGENTS.md` 里加了这么一段：

```md
## UI 截图分析规则

- 调用系统截图工具后，必须立即使用内置 read 工具读取截图的绝对路径，把图片作为图片媒体加载到上下文。
- 允许使用脚本完成截图或保存文件，但禁止使用 shell、Python、OpenCV、tesseract、OCR 或写脚本替代视觉分析。
- 不要把截图路径当作普通文本路径处理。
- 如果 read 失败、只返回路径，或图片没有进入上下文，立即停止并说明原因，不要继续写分析脚本。
- 分析 UI 截图前，先描述截图中至少 3 个可见事实，再给出 UI 问题判断和修复建议。
```

这段规则的重心，是把“截图”和“分析截图”分开。用脚本截图没问题，截图工具负责把画面存下来，模型负责直接看。反过来让模型再退回 Python、OCR 去“间接看图”，既多花 tokens，也容易把布局、层级和视觉语义丢干净。

Wayland 下还有一个细节值得顺手固定：不同截图工具行为差别挺大，有的存文件，有的只丢剪贴板，有的弹交互窗口。我后来统一让它落到一个明确的绝对路径，比如 `/work/tmp/current_ui.png`，再让 OpenCode 去读。别只跟模型说“刚才截图了”，它需要知道文件在哪，也需要真的把文件加载进来。

## 六、现在怎么用

日常 UI 排查，先让 GLM-5.3-Flash 看一眼截图，再做判断、改代码。复杂的视觉 Coding、长程任务、需要多轮自我验证的，仍然交给 GLM-5.4。

省下来的不只是额度。那种明明手里有把能看图的工具、却让它去写脚本的别扭感，也一并没了。

回到开头那三个提醒。

模型支持多模态，不代表客户端一定用得上。中间隔着的模型能力、Provider 配置、OpenCode 元数据和 Agent 行为，是同一条链上的不同环节，哪一环没接通，外面看起来都像“模型不会看图”。

别只看模型名。斜杠前面那截，才是决定它怎么被配置、怎么被发送的东西。

最小化测试比反复改提示词有效。`opencode run --file` 一句话就能问出真相：如果这里都报 `this model does not support image input`，那就别再动提示词了，去查能力配置。

一个按钮偏了几像素，代码里看不出问题。现在我截个图，让模型自己看。

不是我突然会省钱了，是我终于把该打开的开关打开了。

## 参考资料

- [GLM-5.3-Flash 官方文档](https://docs.bigmodel.cn/cn/guide/models/vlm/glm-5.3-flash)
- [GLM-5.4 官方文档](https://docs.bigmodel.cn/cn/guide/models/glm-5.4)
- [OpenCode 附件与图片处理](https://opencode.ai/zh/docs/attachments)
- [OpenCode 指令配置](https://opencode.ai/docs/instructions)

---

