# Scoop 下载报 403 Forbidden：CDN 拦截 Referer 头

> 以 `tencent-meeting`（腾讯会议）更新失败为实例，记录一类"看起来像链接失效、其实是请求头被拦"的 Scoop 故障。
>
> 首次记录：2026-12-04 ｜ 对应 manifest 修复：[tencent-meeting.json](../tencent-meeting.json)（commit `0bc387a`）

## 现象

```
Updating 'tencent-meeting' (3.49.1.410 -> 3.49.3.407)
Downloading new version
OperationStopped: E:\scoop\apps\scoop\current\lib\download.ps1:85
Line |
  85 |          throw $e
     |          ~~~~~~~~
     | The remote server returned an error: (403) Forbidden.
```

第一反应是"下载地址过期了"，去浏览器里点链接却能正常下载 —— 因为浏览器不发送 `Referer`。

## 根因

腾讯会议的 CDN（`updatecdn.meeting.qq.com`）对**任何带 `Referer` 头的请求**返回 403。

而 Scoop 默认会给每个下载 URL 加 `Referer` —— `lib/download.ps1`：

```powershell
if (-not ($url -match 'sourceforge\.net' -or $url -match 'portableapps\.com')) {
    $wreq.Referer = strip_filename $url
}
```

只有 URL 里出现 `sourceforge.net` 或 `portableapps.com` 时才省略。

关键点：**manifest 里 URL 的 fragment（`#` 后面那部分）不会发给服务器，但会参与上面的正则匹配。** 于是可以拿它来"骗"过这个判断。

### 验证

同一代理、同一 URL，只变 `Referer` 一个变量：

| 请求 | 结果 |
|---|---|
| 无 Referer | `200 OK` |
| 带 Referer | `403 Forbidden` |
| Scoop 的 User-Agent + 无 Referer | `200 OK` |
| Scoop 的 User-Agent + Referer | `403 Forbidden` |

User-Agent 完全无关 —— **只有 `Referer` 决定 403**。

## 修复

把 `sourceforge.net` 塞进 URL 的 fragment：

```
.../TencentMeeting_0300000000_3.49.3.407_x86_64.publish.officialwebsite.exe#/dl.7z?sourceforge.net
```

- `#` 之后的内容不会发给服务器（`Invoke-Download` 里 `$url -split '#'` 会剥掉），服务器看到的 URL 一个字节都没变
- `-match 'sourceforge\.net'` 命中 → Scoop 不再发 `Referer` → 200 OK
- fragment 里**必须保留 `/`**（`#/dl.7z`）：`Split-Path -Leaf` 靠它切出干净的本地文件名 `dl.7z`；写成 `#dl.7z` 会让本地文件名带上 `#`，在 Windows 上非法

`url` 和 `autoupdate.url` **两处都要改**：

| 字段 | 谁在用 | 不改的后果 |
|---|---|---|
| `url` | `scoop update <app>` / `scoop install` | 当下就 403 |
| `autoupdate.url` | `scoop checkver <app> -u`（`Invoke-AutoUpdate`）用模板重新生成 URL | 跑一次 checkver，修复就被覆盖回 403 |

`scoop update <app>` 本身**不会**重写 manifest，所以改完 `url` 立刻生效；但 manifest 的自动更新是独立的 `checkver -u` 流程，模板漏改就会前功尽弃。

> 上游 `extras-cn` 桶的同名 manifest 早就在用这个技巧，本桶这份是漏掉了。

## 三个 manifest，两种安装包

同一个产品（`meeting.tencent.com`，版本 3.49.3.407），腾讯发了两个不同的安装包：

| manifest | 桶 | 安装包 | 大小 | 主程序 |
|---|---|---|---|---|
| `tencent-meeting` | **mybucket**（本桶） | `..._x86_64.publish.officialwebsite.exe` | 293.2 MB | `wemeetapp.exe` + `WeMeetApp.exe` 启动器 |
| `we-meet` | scoopcn（gitee） | `...publish.officialwebsite.exe` | 252.8 MB | `WeMeet.exe` |
| `tencent-meeting` | extras-cn（github） | `...publish.officialwebsite.exe` | 252.8 MB | `wemeetapp.exe` |

- 显式 x86_64 的包比通用包大 40 MB
- scoopcn 的 `we-meet` **有同样的 403 隐患**（URL 里没有 `?sourceforge.net`）；本桶只维护 `tencent-meeting`，保证 mybucket 这份是对的即可
- 同一个 app 名别装两份 —— 会得到两份腾讯会议和两个同名"腾讯会议"快捷方式

## 通用排查清单：scoop 更新报 403

1. **先确认 URL 本身是好的** —— 不带 Referer 试一次：
   ```powershell
   curl -sI "<去掉 fragment 的真实 URL>"
   ```
2. **再带 Referer 试一次**，对比结果：
   ```powershell
   curl -sI -H "Referer: https://example.com/" "<真实 URL>"
   ```
3. 两次结果不同（一个 200 一个 403）→ 就是 Referer 触发 → 用 `#/dl.7z?sourceforge.net` 片段技巧
4. 两次都 403 → 不是 Referer 问题，换源；或需要 Cookie / 特定 UA 时用 `scoop config PRIVATE_HOSTS` 加自定义请求头

## 手动兜底

manifest 短期内改不动时，可以自己下好放进 scoop 缓存，scoop 会直接命中缓存跳过下载。

缓存文件名规则见 `lib/core.ps1` 的 `cache_path`：

```
<app>#<version>#<sha256(url) 前 7 位><扩展名>
```

扩展名取自 `Path.GetExtension($url)` —— 注意 URL 末尾是 `#/dl.7z` 时得到 `.7z`，末尾是 `#/dl.7z?sourceforge.net` 时因为最后一个点在 `net` 前面，得到 `.net`。

例：

```
E:\Scoop\cache\tencent-meeting#3.49.1.410#a729b58.7z
```

（`a729b58` = 旧 URL 的 sha256 前 7 位，可用 `[System.Security.Cryptography.SHA256]::Create()` 对 URL 字节验证。）

注意这个文件名**跟着 URL 变**：改了 fragment，缓存文件名也跟着变，需要重新下载。
