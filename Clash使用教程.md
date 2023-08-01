<h1 align="center">
  <img src="https://raw.githubusercontent.com/zzzgydi/clash-verge/main/src/assets/image/logo.png" alt="Clash" width="128" />
  <br>
  Clash Verge
  <br>
</h1>

## 特点
> 一款**开源**，小而美的clash客户端，支持 Windows x64, Linux x86_64 and macOS 11+

> 支持meta内核，clash内核，部分premium内核

> [github仓库](https://github.com/zzzgydi/clash-verge)


# Windows

## 步骤

* 依赖Webview2，win10以上一般已经自带Webview2，如果clash软件打不开，试着下载[Webview2](https://developer.microsoft.com/en-us/microsoft-edge/webview2/#download-section)

* 下载符合你系统的的[clash release](https://github.com/zzzgydi/clash-verge/releases)

* 下载名称为`_x64_portable_`的绿色免安装版压缩包并解压

<div align="left">
  <img src="https://github.com/Toperlock/Clash/assets/86833913/7513cd4e-75d7-4b49-ba88-18e92c52bf1a)" alt="download" width="50%" />
</div>

* 打开软件设置更改language

* 内核切换你喜欢的，建议meta内核

* 启动tun模式需要点击服务模式install

* 在配置里导入机场提供的Clash订阅即可使用

# MacOS

## 步骤

* 下载符合你系统的的[clash release](https://github.com/zzzgydi/clash-verge/releases)

> Mac（Intel 版本）下载文件名类似 `Clash.Verge_x.x.x_x64.dmg`

> Mac（M1/M2 版本）下载文件名类似 `Clash.Verge_x.x.x_aarch64.dmg`

* 打开下载的 Clash-verge 安裝文件

> 如果提示「無法開啟App，因為來自未知的開發者」，請參考 [Apple 官方幫助文檔](https://support.apple.com/zh-tw/guide/mac-help/mh40616/mac)。

* 将 Clash Verge 应用程序拖入「Applications」文件夹中
<div align="left">
  <img src="https://github.com/Toperlock/Clash/assets/86833913/29f2adf0-94a8-4143-bb04-b377d1b277de)" alt="download" width="50%" />
</div>

* 打开终端 （Terminal）输入指令后输入开机密码（输入密码不显示）

> `sudo xattr -r -d com.apple.quarantine /Applications/Clash\ Verge.app`

# 无Clash订阅的使用方法

> 使用网站提供的订阅转换（有泄露风险，自行承担后果）https://acl4ssr-sub.github.io/

> 使用手搓Clash配置，使用meta内核的代理软件，支持配置里使用v2通用订阅链接

# 手搓Clash配置
当机场或者网站提供的Clash订阅的配置规则可能不适用你，你需要自行修改规则

不懂得修改你可以下载懒人配置，在配置里添加你的Clash订阅

懒人配置模板：

> [clash 内核](https://github.com/Toperlock/Clash/blob/main/ClashforWindows.yaml) 该配置文件是通用配置。使用规则集`rule-providers`，需要有代理的前提才能下载这些规则集，或者把这份文件用在meta内核上，就会成功下载。可以再切换成premium内核。

> [clash meta内核](https://github.com/Toperlock/Clash/blob/main/MFI.yaml) 该配置有一些参数只能用在meta内核上。使用的是geoip和geosite规则，需要有代理的前提才能下载。可以先用其他配置让电脑能翻墙，再导入这份meta专属配置

下载文件到本地，文件格式为`.yaml`后缀可以选择记事本打开，有vscode软件最佳，notepad++也行

> 找到`proxy-providers`字段，里面根据提示添加Clash订阅链接。

> 多个订阅可以使用网站的[订阅转换](https://acl4ssr-sub.github.io/)

> 多个订阅也可以修改代码段：

```
proxy-providers:
  provider1:
    <<: *p
    url: "" 
    path: ./proxy_providers/tmp1.yaml
  provider2:
    <<: *p
    url: "" 
    path: ./proxy_providers/tmp2.yaml
```
> `provider1`、`provider2`是订阅命名，可以自行修改

> `tmp1.yaml`、`tmp2.yaml`是存放订阅里的节点信息的文件，文件名可自行修改

> 注意添加了`provider2`，锚点里也要相应增加

`auto: &auto {***use: [provider1]}`→`auto: &auto {***use: [provider1, provider2]}`

`use: &use {***use: [provider1]}`→`use: &use {***use: [provider1, provider2]}`

# Clash导入本地配置
把手搓的`.yaml`文件导入Clash就可以了

<div align="left">
  <img src="https://github.com/Toperlock/Clash/assets/86833913/2da6369a-0779-4abf-8a13-b34026824bf9)" alt="demo1" width="32%" />
  <img src="https://github.com/Toperlock/Clash/assets/86833913/372b9a5a-4f43-4374-a87e-1866fe6bb417)" alt="demo2" width="32%" />
</div>

