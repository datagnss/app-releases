# KIOSK Agent 发布推送说明

本目录是 KIOSK 机台 agent 的自动更新源。**不使用 GitHub Release**：exe 和清单作为普通文件提交在 `windows-amd64/` 下，机台直接从 raw 地址下载：

```
https://raw.githubusercontent.com/datagnss/app-releases/main/kiosk-agent/windows-amd64/
```

## 目录里的文件

| 文件 | 内容 |
|---|---|
| `windows-amd64/kiosk-agent.exe` | 当前发布的 agent（Windows x64） |
| `windows-amd64/latest.json` | 版本、文件名、大小、SHA-256 |
| `windows-amd64/latest.json.sig` | latest.json 的 Ed25519 签名（base64） |

三个文件必须一起更新、一起提交。机台只认签名正确、大小和 SHA-256 都对得上的 exe，任何一项不符都会拒绝更新。

## 机台怎么更新

1. 每 10 分钟读一次 `latest.json`（可由 `KIOSK_UPDATE_INTERVAL` 调整）。
2. 运行中的 exe 的 SHA-256 和清单不同时，下载新 exe 并校验签名、大小和 SHA-256。
3. 满足以下条件时，才把新 exe 交给 kiosk-watchdog 切换：
   - 机台空闲：没有订单，没有在做杯。
   - 不在自恢复：失败后的复位、抽水重试等都已结束。
   - 在升级时段内：正式环境默认 02:00–08:00（`KIOSK_UPDATE_WINDOW`，测试机设为 `always`）。时段外只先下载，不切换。
4. 看门狗停售、换上新 exe 并试运行。健康就转正；不健康就自动换回旧版本，并且这个版本以后不再重试。

## 发布步骤

需要的东西：
- kiosk 仓库（含 `agent/cmd/kiosk-release`）
- 签名私钥 `update-signing.key`（只放在发布人的电脑上，**不要提交到任何仓库**）
- 本仓库的推送权限

```powershell
# 1. 在 kiosk 仓库的 agent 目录构建（版本号用 git 短提交号）
cd <kiosk>\agent
$v = git rev-parse --short HEAD
$env:GOOS = "windows"; $env:GOARCH = "amd64"
go build -trimpath -ldflags "-s -w -X main.version=$v" -o $env:TEMP\kiosk-agent.exe ./cmd/kiosk-agent
Remove-Item Env:GOOS, Env:GOARCH

# 2. 生成目录文件：拷贝 exe，写 latest.json 并签名
go run ./cmd/kiosk-release publish -bin $env:TEMP\kiosk-agent.exe -version $v `
  -key C:\work\Marketing\KIOSK\keys\update-signing.key `
  -out <app-releases>\kiosk-agent\windows-amd64

# 3. 提交并推送
cd <app-releases>
git add kiosk-agent
git commit -m "Publish KIOSK agent $v"
git push origin main
```

推送后检查：

```powershell
curl.exe -s https://raw.githubusercontent.com/datagnss/app-releases/main/kiosk-agent/windows-amd64/latest.json
```

返回的 version 是新版本即可。raw 地址可能有几分钟缓存。机台会在下一次检查、空闲且在升级时段内时切换。

## 发布 UI

UI（消费者界面和本机运维页）放在本仓库的 `kiosk-ui/` 目录，用法和 agent 一样，只是文件换成 `kiosk-ui.zip`：

```powershell
cd <kiosk>\agent
$v = git rev-parse --short HEAD
go run ./cmd/kiosk-release publish -dir ..\ui -version ui-$v `
  -key C:\work\Marketing\KIOSK\keys\update-signing.key `
  -out <app-releases>\kiosk-ui
cd <app-releases>
git add kiosk-ui
git commit -m "Publish KIOSK UI ui-$v"
git push origin main
```

- **打包规则：** 排除 node_modules、.git 和 *.orig，文件时间戳固定。内容相同时，生成的 zip 也完全相同。
- **机台怎么判断版本：** 看 UI 目录里的 `.release.json`。手工拷进去的 UI 没有这个文件，所以第一次检查时一定会换成目录里的包。
- **切换和回滚：** agent 和 UI 作为一个整体切换。新 UI 搭配机台正在跑的 agent，新 agent 也搭配正在跑的 UI。试运行不通过时，两者一起回到上一版。
- **下载地址：** 机台默认从 `kiosk-agent/windows-amd64` 的同级目录 `kiosk-ui` 取 UI。可以用 `KIOSK_UI_UPDATE_URL` 另设地址，设为 `off` 则关闭 UI 更新。

## 注意事项

- **只改这三个文件，不要手工编辑 latest.json。** 改动后签名会失效，所有机台都会拒绝更新。
- **行尾不能被转换。** `kiosk-agent/.gitattributes` 已把 latest.json 和签名设为 `-text`、exe 设为 `binary`，不要删除这个文件。否则 Windows 上的换行转换会让签名失效。
- **回滚**：把旧版本的 exe 重新执行一遍"发布步骤"即可。机台按 SHA-256 判断，不比较版本号大小。
- **紧急停止推送**：在找到好版本之前，可以把 latest.json 恢复成机台当前在跑的版本（用 `git revert` 撤回最后一次发布提交），机台就不会再切换。
- **私钥丢失或泄露**：重新执行 `kiosk-release keygen` 生成新密钥，并把新公钥 `update-signing.pub.pem` 装到所有机台（`KIOSK_UPDATE_PUBLIC_KEY`）。在那之前，机台不会接受新密钥签名的版本。
- **本仓库是公开的**：exe 任何人都能下载。exe 里没有令牌或密码，这些都在机台本地配置里。不要把任何密钥或配置文件放进本目录。

## 机台端配置（参考）

| 环境变量 | 说明 | 默认 |
|---|---|---|
| `KIOSK_UPDATE_URL` | 本目录的 raw 地址 | 不设则不自动更新 |
| `KIOSK_UPDATE_PUBLIC_KEY` | 签名公钥文件（`update-signing.pub.pem`） | 不设则只校验 SHA-256（不建议） |
| `KIOSK_UPDATE_WINDOW` | 切换时段，`HH:MM-HH:MM` 或 `always` | `02:00-08:00` |
| `KIOSK_UPDATE_INTERVAL` | 检查间隔（至少 1m） | `10m` |
| `KIOSK_UPDATE_TOKEN` | 私有仓库的只读令牌（本仓库公开，不需要） | — |

自动更新只在 kiosk-watchdog 看护下运行；切换、试运行和回滚都由看门狗完成。
