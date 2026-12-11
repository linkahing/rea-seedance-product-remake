# Seedance 商品视频复刻

通过 rea-video 拆解参考视频，用 sd25-pe 编写可粘贴到 Seedance 的逐秒提示词，并用生成图检查商品形状、尺寸和跨镜连续性。提示词包含字幕、口播和分段衔接。默认使用自然的轻度美国南部英语男声。

## 安装

先确认本机 Git 已登录有权访问本仓库的 GitHub 账号。

```powershell
codex plugin marketplace add linkahing/rea-seedance-product-remake
codex plugin add rea-seedance-product-remake@rea-seedance
```

在 Codex 中调用技能 `$rea-seedance-product-remake`，附上授权使用的参考视频、商品图片和已知尺寸。

## 工作流依赖

- 安装 [rea-video](https://github.com/JuneYaooo/rea-video#quick-start) 及其本地视频拆解环境，包括 Python 3.10+ 和 FFmpeg。
- 按 [BytePlus Seedance 提示词指南](https://docs.byteplus.com/en/docs/modelark/seedance-2-5-prompt-guide) 安装 sd25-pe。
- 需要可用的图像生成工具来制作背景参考图和验形图。视频生成在用户选定的 Seedance 环境中完成。

rea-video 的 Codex 插件安装命令

```powershell
codex plugin marketplace add JuneYaooo/rea-video
codex plugin add rea-video@rea-video
```

安装 sd25-pe 需要 Node.js 和 npm。在终端运行 BytePlus 提供的技能安装命令，然后重新打开 Codex。

```powershell
npx --yes skills@latest add "https://arkdocs-en.tos-ap-southeast-1.volces.com/skills/" --skill sd25-pe --yes
```

示例请求

> 用我的产品改编这个参考视频，做 60 秒脚本，每段最长 15 秒。Seedance 只用图片参考。把英文字幕、口播和口音写进每段提示词，按 60 秒时间轴做故事板并生成关键画面核对比例和开合。

## 获取新版本

仓库发布更新后，在 Codex CLI 刷新插件源。

```powershell
codex plugin marketplace upgrade rea-seedance
```
