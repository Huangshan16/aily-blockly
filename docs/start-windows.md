# Windows 启动指南

## 目标

这份文档只解决一件事：从零开始把 `aily-blockly` 在 Windows 上以开发模式跑起来，并看到 Electron 客户端窗口。

## 前置条件

- Windows 10/11
- Git
- Node.js 20 LTS
- npm 10+
- 7-Zip，用于解压 `child/windows` 下的 `.7z`

建议使用 PowerShell 或 Windows Terminal，在原生 Windows 环境执行，不要先走 WSL。Electron、串口和文件对话框在 Windows 原生环境下更稳定。

## 1. 克隆仓库并安装依赖

```powershell
git clone https://github.com/ailyProject/aily-blockly.git
cd aily-blockly
npm install
cd electron
npm install
cd ..
```

## 2. 准备 Windows 运行时组件

仓库中的 `child/windows` 只提供压缩包，真正运行前需要展开到 `child/`。

1. 将 `child/windows/*` 复制到 `child/`
2. 解压 `child/node-v22.*-win-x64.7z` 到 `child/node`
3. 解压 `child/aily-builder-*.7z` 到 `child/aily-builder`

完成后至少应看到：

```text
child/
  node/
  aily-builder/
  7za.exe
```

## 3. 启动开发版客户端

```powershell
npm run electron
```

这个命令会同时启动：

- Angular 开发服务：`http://localhost:4200`
- Electron 主进程：加载本地前端页面并打开桌面窗口

如果只想先验证前端是否正常，可单独执行：

```powershell
npm run start -- --host 127.0.0.1
```

然后用浏览器访问 `http://localhost:4200`。

## 4. 常见问题

### `child/node` 或 `child/aily-builder` 不存在

说明第 2 步没有完成。这个项目依赖仓库内置运行时，缺失时桌面端功能会不完整，甚至直接启动失败。

### 4200 端口被占用

先结束占用进程，再重试 `npm run electron`。

### Electron 窗口没出来，但前端已编译

优先检查 `electron/` 依赖是否安装成功，以及 `child/` 目录是否已按要求解压。

## 5. 打包

```powershell
npm run build
```

Windows 打包前请开启“开发者模式”。产物默认输出到 `dist/aily-blockly/`。
