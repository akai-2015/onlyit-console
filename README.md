# OnlyIT 控制台 · 升级源

这个仓库只做一件事：给装了 `OnlyIT控制台.exe` 的电脑提供「检查更新 / 下载新版」的来源。不放源码，不放配置文件。

## 发一个新版本

1. 点右侧 **Releases** → **Draft a new release**
2. **Choose a tag** 里输入 `v1.6.2` 这种格式（数字对得上 exe 里的版本号），点 `+ Create new tag`
3. 标题随便填，比如 `v1.6.2`
4. 把编译好的 exe 拖进附件区，**文件名必须叫 `OnlyIT控制台.exe`**
   - 浏览器下载过一次会自动变成 `OnlyIT控制台 (1).exe`，改名后再传
   - 备选名：`OnlyIT-Console.exe`、`onlyit-console.exe`、`OnlyIT.exe`
5. 点 **Publish release**

## 客户端怎么用它

设置 →「版本升级」→ 填 `akai-2015/onlyit-console` → 保存。之后每次启动会静默查一次有没有新版，左侧栏版本号旁边出现橙色「· 可升级」就点它。

查版本走的是 `releases/latest` 的 302 跳转，不消耗 GitHub API 配额，几十台机器同时开也不会被限流。

## 注意

- 别把 `config.json` 传上来，里面有服务端地址、通行码、填报账号密码。
- Release 建好后不要删，老版本机器升级失败时还要回退用。
- 附件名带括号、带版本后缀都会导致识别失败，下载列表里看到的就是 `OnlyIT控制台.exe` 才算对。
