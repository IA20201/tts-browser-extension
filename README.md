# TTS Read Aloud 浏览器扩展

多引擎 TTS 朗读扩展，支持 MiMo / AstraTTS / MOSS。

## 功能

- 浮动按钮：选中文字后点击朗读
- 右键菜单：朗读全文 / 朗读选中
- 多引擎：MiMo TTS（云端）、AstraTTS（本地）、MOSS-TTS-Nano（本地）
- 流式合成：边接收边播放

## 安装

### Chrome
1. 打开 `chrome://extensions/`
2. 开启"开发者模式"
3. 点击"加载已解压的扩展程序"
4. 选择 `chrome/` 目录

### Firefox
1. 打开 `about:debugging#/runtime/this-firefox`
2. 点击"临时载入附加组件"
3. 选择 `firefox/manifest.json`

## 使用

1. 安装扩展后，页面右下角出现 🔊 浮动按钮
2. 选中文字，点击按钮朗读
3. 右键页面可朗读全文，右键选中文字可朗读选中
4. 点击扩展图标可配置服务器地址和音色

## 依赖

需要配合 [tts-platform](https://github.com/IA20201/tts-platform) 后端服务使用。
