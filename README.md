# GPT 工作状态 · 任务轮播与计时

[下载单个插件](https://github.com/1412105346-oss/flexbar-codex-activity/releases/latest/download/local.codex.activity.flexplugin) · [下载完整七键面板](https://github.com/1412105346-oss/flexbar-codex-power/raw/main/GPT-Panel-Mac.zip) · [FlexGate 页面](https://flexgate.enilinx.com/home/page/detail/4c00b79eacf64d02b69d0361f56cf3d5)

## 1.2.0 使用说明

轻点「正在思考」或工作状态区域，ChatGPT 会切到前台并打开下一个 Codex 对话。最多循环 5 个，进行中的任务优先，空位由最近使用的未归档桌面对话补齐。只有一个对话时，轻点可以切回它。

右上角的数字表示当前位置。上行显示状态和耗时，下行显示任务标题和当前步骤。蓝色波形表示思考，青色表示执行，橙色提示等待确认。标题太长会以省略号收尾，可在「背景 → 宽度」里加宽。

多个任务进行时，小屏每 6 秒自动轮播。只有手动轻点才会切换电脑窗口。自动轮播后再点，接着上次手动选择的位置往下切。打开历史对话不会自动发消息或恢复执行。

在 Mac 上安装插件，在 FlexDesigner 中搜索「GPT 工作状态」，拖入页面后保存并上传。已安装七键面板时，更新同名插件即可。请保持驱动运行，并使用支持 codex://threads/ 链接和本地任务记录的 ChatGPT 桌面版。组件在本机读取任务状态，公开展示前请留意小屏上的标题和步骤。

![组件预览](preview.png)

## 搭配 GPT 控制面板

![七键面板](device.png)

首次使用建议下载完整包。解压后先安装四个 .flexplugin，再通过 FlexDesigner 的「文件 → 导入页面」导入 GPT-Panel.flexpage。按住说话和发送键已随页面配置。已有同名按键时，先备份，更新对应插件即可。
