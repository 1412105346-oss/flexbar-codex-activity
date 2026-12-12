# GPT 工作状态 · 任务轮播与计时

[下载单个插件](https://github.com/1412105346-oss/flexbar-codex-activity/releases/latest/download/local.codex.activity.flexplugin) · [下载完整七键面板](https://github.com/1412105346-oss/flexbar-codex-power/raw/main/GPT-Panel-Mac.zip) · [FlexGate 页面](https://flexgate.enilinx.com/home/page/detail/4c00b79eacf64d02b69d0361f56cf3d5)

![组件预览](preview.png)

在 Flexbar 看 Codex 正在做什么。上行显示状态和耗时，下行显示当前步骤。思考时是蓝色跳动的波形，执行时变成青色，等待确认时出现橙色提示，完成时出现绿色对勾。

单任务时轻点切换步骤和详情。多任务每 6 秒轮换，轻点立即看下一个，右上角显示序号。过长的文字以省略号收尾，可在 FlexDesigner 的「背景 → 宽度」中加宽，整页示例使用 390。

在 Mac 上安装插件，搜索「GPT 工作状态」并拖入页面。保存后上传到 Flexbar，保持 FlexDesigner 运行。打开桌面端执行一项任务即可查看，确认操作仍在电脑完成。

需要 macOS 12 或更高版本及 FlexDesigner 2.0.1 或更高版本。组件在本机读取 Codex 桌面会话状态和任务事件。小屏可能出现任务标题或操作摘要，公开展示前请检查内容。

## 搭配 GPT 控制面板

![七键面板](device.png)

首次使用建议下载完整包。解压后先安装四个 .flexplugin，再通过 FlexDesigner 的「文件 → 导入页面」导入 GPT-Panel.flexpage。按住说话和发送键已随页面配置。已有同名按键时，先备份，更新对应插件即可。
