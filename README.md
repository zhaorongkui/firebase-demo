# Vue 3 + TypeScript + Vite

This template should help get you started developing with Vue 3 and TypeScript in Vite. The template uses Vue 3 `<script setup>` SFCs, check out the [script setup docs](https://v3.vuejs.org/api/sfc-script-setup.html#sfc-script-setup) to learn more.

Learn more about the recommended Project Setup and IDE Support in the [Vue Docs TypeScript Guide](https://vuejs.org/guide/typescript/overview.html#project-setup).

在 Windows 10 上按照你的思路配置 Firebase 登录的具体步骤如下（利用 VPN 全局模式和命令行代理）：
1. 确认 VPN 已设置为全局模式并获取端口
打开你的 VPN 客户端，将其设置为「全局全局模式 <|FunctionExecuteResultEnd|>（通常在 VPN 设置中可找到，不同客户端名称可能不同，如 “全局代理”“系统代理” 等）
找到 VPN 客户端显示的本地代理端口（假设是你提到的 9788，确认协议是 HTTP 或 SOCKS）
2. 配置命令行代理环境变量
Windows 的命令行（CMD 或 PowerShell）设置代理的方式与 Linux 不同，需要用对应命令：
方法 1：使用 CMD 命令行（推荐）
按下 Win + R，输入 cmd 打开命令提示符
输入以下命令设置代理（端口替换为你的 VPN 实际端口）：
cmd
set http_proxy=http://localhost:7890
set https_proxy=http://localhost:7890

注意：如果 VPN 用的是 SOCKS 协议，命令应为：
set http_proxy=socks5://localhost:7890
set https_proxy=socks5://localhost:7890
方法 2：使用 PowerShell
按下 Win + R，输入 powershell 打开 PowerShell
输入以下命令：
powershell
$env:http_proxy = "http://localhost:7890"
$env:https_proxy = "http://localhost:7890"

3. 执行 Firebase 登录
在已经设置好代理的命令行中，输入登录命令：
cmd
firebase login

此时会自动打开浏览器，按照提示完成 Google 账号授权
授权成功后，命令行会显示登录成功信息
Firebase init 失败，重新firebase login --reauth
执行上面命令，重新配置代理，再执行firebase init

在执行firebase deploy 命令部署时

firebase.json文件中
"site": "fir-demo-4d4a1",  这行配置很重要，没有这行会报错
{
  "hosting": {
    "site": "fir-demo-4d4a1",
    "public": "dist",
    "ignore": [
      "firebase.json",
      "**/.*",
      "**/node_modules/**"
    ]
  }
}
![Alt text](image.png)