# 手机怎么翻墙？安卓、苹果手机上外网的流程和常见的坑

> 这份说明由 [船锚VPN](https://getchuanmao.com/?from=github-zh-shouji-fanqiang) 团队维护，以我们自己做的船锚为例。

手机翻墙不必折腾节点和代理：装一个 VPN App，点一下连接，手机里的 App 就都经过它。这份说明把重点放在手机上最容易出问题的地方。

## 先看大概的流程

安卓是「官网下载安装包 → 安装 → 邮箱注册 → 点连接」；苹果手机多一步，要先装苹果官方的 TestFlight，再从官网跳过去安装。每一步点哪里，见 [科学上网教程：三个平台一张表](https://github.com/chuanmaovpn/kexue-shangwang)。

官网：[getchuanmao.com](https://getchuanmao.com/?from=github-zh-shouji-fanqiang)

## 安卓：装的时候卡住了

| 遇到的情况 | 怎么办 |
|---|---|
| 在微信里点下载没反应 | 点右上角「…」，选「在浏览器中打开」 |
| 「禁止安装未知应用」「未知来源」 | 按提示进设置，允许这个浏览器安装应用 |
| 「风险应用」，或被「纯净模式」拦下 | 选「继续安装」；开着「纯净模式」的先在设置里暂时关掉 |
| 「解析软件包时出现问题」 | 确认系统是安卓 7.0 及以上；安装包没下完的，重新下载 |
| 「应用未安装」 | 较旧的手机下载官网的「老手机版」；装过很早的旧版本先卸载 |

华为手机：鸿蒙 4 及更早的系统可以像安卓一样安装；新的纯鸿蒙系统（HarmonyOS NEXT）装不了安卓的安装包。

## 苹果手机：三件事先知道

- **不用换外区 Apple ID。** 中国区账号也能装。网上的共享 Apple ID 不要用。
- **下载链接用 Safari 打开。** 在微信里打不开，就把链接复制到 Safari。
- **系统要 iOS 15 及以上。**

第一次点「保护连接安全」，iPhone 会问是否添加 VPN 配置，点「允许」。

## 怎么算连上了

首页显示「已受保护」，就可以打开谷歌、YouTube 等网站和 App。国内的 App（微信、支付宝、淘宝）不走国外，照常用。要换地区，进「所有位置」。

## 手机上的四个坑

**锁屏一会儿就断了？** 安卓手机上，多半是系统为了省电，把后台的 App 关掉了。到系统的「电池」或「应用管理」里，允许船锚在后台运行。

**开了另一个梯子或加速器，这个就断了？** 手机同一时间只让一个 VPN 工作，后开的会把先开的顶掉。用哪个就只开哪个。

**怎么都连不上？** 先看手机的日期和时间对不对，差得多会连不上。

**想省事，装别人发来的安装包行不行？** 不行。只从官网下载，来路不明的安装包可能被人改过。

## 常见问题

**试用收费吗？** 不收。新用户试用 7 天，不用绑卡，到期也不会自动扣费；试用结束后还有每天 200 MB 的免费流量。

**费电、费流量吗？** 见 [开着 VPN 耗电吗？费流量吗？](https://getchuanmao.com/guide-battery-data.html?from=github-zh-shouji-fanqiang)

**电脑怎么翻墙？** 见 [电脑怎么翻墙、上外网？](https://getchuanmao.com/guide-pc-fanqiang.html?from=github-zh-shouji-fanqiang)

## 延伸阅读

- [手机怎么翻墙？安卓、iPhone 上外网的方法](https://getchuanmao.com/guide-phone-fanqiang.html?from=github-zh-shouji-fanqiang)
- [苹果手机怎么翻墙？不用换外区 Apple ID](https://getchuanmao.com/guide-iphone-fanqiang.html?from=github-zh-shouji-fanqiang)
- [安卓手机装不上 VPN 怎么办](https://getchuanmao.com/guide-android-install-fail.html?from=github-zh-shouji-fanqiang)
- [全部使用指南](https://getchuanmao.com/guide.html?from=github-zh-shouji-fanqiang)
