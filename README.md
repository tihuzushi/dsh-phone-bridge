[English](README.en.md) | 中文

# DSH Phone Bridge

在手机上使用电脑上运行的 **DeepSeek Harness**。手机负责显示与输入，模型调用、文件读写和终端命令在电脑上执行。

手机与电脑通过 Tailscale tailnet 连接：手机使用 4G/5G、电脑放在家里，两端登录同一个 Tailscale 账号即可跨城市、跨运营商使用。两端各运行一个 `tsnet` 用户态节点，电脑端与手机端都无需另行安装 Tailscale。

## 运行方式

| 项目 | 说明 |
|---|---|
| DSH 的位置 | 运行在电脑上；手机打开的是这台电脑的 DSH 界面 |
| 数据位置 | 会话、工作区、插件、API 密钥保存在电脑上，手机端不保存副本 |
| 计算位置 | 模型调用、文件读写、终端命令在电脑上执行 |
| 连接前提 | 电脑在线，且电脑端内置节点已登录 tailnet |
| 远程连接 | 支持 4G/5G、跨城市、跨运营商，不要求在同一 Wi-Fi |
| 服务端 | 项目不运行自建服务端；连接在两端 tailnet 节点之间直接建立 |

连接拓扑：两端在 tailnet 内优先点对点直连；直连不可用时由 Tailscale 的 DERP 中继转发加密流量，中继只能看到密文。

## 两个仓库

| 仓库 | 内容 |
|---|---|
| **[tihuzushi/dsh-phone-bridge](https://github.com/tihuzushi/dsh-phone-bridge)**（本仓库） | 装在电脑 DSH 里的**插件**：桥接服务、手机版界面、配对码与端口设置、内置 tailnet 节点 |
| **[tihuzushi/dsh-phone-bridge-app](https://github.com/tihuzushi/dsh-phone-bridge-app)** | **安卓客户端**（APK）：内置 `tsnet` 节点、离线界面、连接设置、更新检查 |

📦 手机 APK

- **短链（始终指向最新版本）**：<https://www.hanhaichem.cn/dsh.apk>
- 当前版本（2.4.7）直链：<https://www.hanhaichem.cn/wp-content/uploads/2026/12/DSH-Phone-Bridge-2.4.7.apk>
- GitHub Releases：<https://github.com/tihuzushi/dsh-phone-bridge-app/releases/latest>

🎬 作者 B 站主页

<https://space.bilibili.com/157183587>

---

## 部署步骤

### 第 0 步：准备

| 需要 | 说明 |
|---|---|
| 一台 Windows 电脑 | 已安装 DeepSeek Harness，界面可以正常打开 |
| 一台安卓手机 | Android 8.0（API 26）及以上 |
| 一个 Tailscale 账号 | 免费版即可，注册地址：<https://login.tailscale.com/start> |

### 第 1 步：在电脑上安装插件

1. 打开 DSH：**设置 → 插件 → 添加插件**。
2. 在输入框中填入仓库地址：

   ```
   https://github.com/tihuzushi/dsh-phone-bridge
   ```

3. 安装完成后**重启 DSH**。

### 第 2 步：登录内置节点

1. 打开 **设置 → DSH Phone Assistant**，确认顶部状态为 **运行中**（绿点）。
2. 找到 **内置 Tailscale** 卡片。首次使用时状态为 **等待登录（点下面的链接登录一次）**，点卡片里的 **打开登录链接**。
3. 在浏览器中登录你的 Tailscale 账号。
4. 卡片自动变为 **已连接**，并显示 **设备** 与 **地址**（例如 `dsh-bridge` / `100.x.y.z`）。设备名默认为 `dsh-bridge`；账号中已有同名设备时，Tailscale 会分配带后缀的名称。
5. 登录状态保存在本机（`~/.dsh/tailnet`），重启电脑或 DSH 后继续有效。

### 第 3 步：记下配对码

**配对** 卡片中显示 6 位 **配对码**，点 **复制** 可复制。点 **重新生成配对码** 可更换配对码，更换后手机需要重新填写。

### 第 4 步：在手机上安装 App

1. 下载 APK：[短链](https://www.hanhaichem.cn/dsh.apk)（始终最新）或 [GitHub Releases](https://github.com/tihuzushi/dsh-phone-bridge-app/releases/latest)。
2. 在手机上打开安装包，允许 **安装未知来源应用**（APK 使用项目固定的签名密钥，未上架应用商店）。

### 第 5 步：在手机端登录 Tailscale

1. 打开 App。未连接时显示离线界面。
2. 点离线首页的 **连接设置** 按钮打开设置面板，再选 **连接设置** 标签页。
3. 点 **登录 Tailscale**，在浏览器中登录**同一个** Tailscale 账号，然后回到 App。
4. 等 **Tailscale 状态** 变为 **已连接**。

### 第 6 步：选择电脑并配对

1. 在 **连接设备** 列表中选择你的电脑。列表来自你的 tailnet。
2. 填写第 3 步记下的 6 位配对码。
3. 点 **保存并连接**。

连接成功后 DSH 界面在 App 内打开，手机版布局由本插件注入。

### 备用：同一局域网直连

手机与电脑在同一 Wi-Fi 时，可以改走局域网：

1. 在 **连接设置** 面板里把连接方式切到 **局域网直连**。
2. 填入 `电脑IP:8765`（端口默认 8765，可在电脑设置页修改）。
3. 填写配对码，点 **保存并连接**。

此方式要求 Windows 防火墙允许 8765 端口入站。经 tailnet 连接时，流量由电脑端节点进程转发到本机回环端口，无需入站规则。

### 常见问题

| 现象 | 处理 |
|---|---|
| 设置页顶部显示 **未运行** | 插件没有启动：重启 DSH。仍然不行时检查 8765 端口是否被其他程序占用；**端口** 卡片可以改端口或开启 **被占用时自动换端口** |
| 内置 Tailscale 一直显示 **等待登录** | 点 **打开登录链接** 完成一次浏览器登录 |
| 内置 Tailscale 显示 **这台电脑上没有找到内置节点** | 插件包不完整（缺少 `native/win32-x64/dsh-tsnet.exe`），重新安装插件 |
| 设备列表为空 | 手机端尚未登录 Tailscale，或电脑端内置节点未连接 |
| 页面能打开，但会话一直显示 **重新连接中** | 实时通道没有建立。确认插件版本为 **0.4.17** 或更新（该版本修复了 tailnet 入口的 WebSocket 升级），重启 DSH 后重试 |
| 手机提示 **配对尝试过多** | 配对码与电脑端不一致。以电脑设置页当前显示的码为准；输错只会延长重试间隔（3–15 秒），正确的码随时可以通过 |
| 换了电脑或重装了插件 | 配对码会重新生成，按新码重新配对 |

---

## 组成与数据流

| 部分 | 作用 |
|---|---|
| **宿主侧**（`lib/index.js`） | 默认在 `0.0.0.0:8765` 监听，提供配对入口，把 HTTP 与 WebSocket 升级转发到 DSH 自己的回环 Web 服务，并附上本地签发的会话 cookie；同时启动并看护内置 tailnet 节点 |
| **客户端侧**（`lib/client.js`） | 手机打开页面时注入手机版外壳：抽屉导航、顶栏菜单、面板标题内联按钮、文件下载与预览、外观与字号设置、设置面板中的 **连接设置** 标签页 |
| **内置节点**（`native/win32-x64/dsh-tsnet.exe`） | 基于 `tailscale.com/tsnet` 的用户态 tailnet 节点，监听 tailnet 上的桥接端口，把连接转发到本机回环入口 |

数据流：

1. 手机 App 用内置 `tsnet` 节点登录 tailnet，从账号读取设备列表。
2. App 为选中的电脑建立本机回环 HTTP 代理，请求经 tailnet 发往电脑的 8765 端口。
3. 电脑端内置节点接收连接，转发到 `127.0.0.1:<主端口 + 1>`（默认 8766）。
4. 插件在 `0.0.0.0:<主端口>`（局域网）和上述回环入口（tailnet）上执行同一套处理：配对、文件下载、HTTP 与 WebSocket 转发。
5. 插件把请求送到 DSH 的回环 Web 服务（端口自动识别），并附加本地签发的会话 cookie。
6. 首次配对访问 `/pair?code=<6 位码>`：码正确返回 302 并写入 `dsh_phone` cookie，码错误返回 403，重试过快返回 429 并带 `Retry-After`。

DSH 的 Web 服务监听 `127.0.0.1`，只有本机进程可以访问。插件在局域网与 tailnet 上各提供一个入口，把请求转发给它。

## 设置页

**设置 → DSH Phone Assistant** 包含：

- **配对**：配对码、配对页地址、`重新生成配对码`、`配对重试节流` 开关
- **服务**：监听地址、上游 DSH 地址
- **端口**：当前端口、修改端口、`被占用时自动换端口`、`应用`
- **内置 Tailscale**：节点状态（已连接 / 等待登录 / 正在启动 / 未找到内置节点）、设备名、tailnet 地址；等待登录时提供 `打开登录链接`
- **APP 客户端**：手机 APK 下载入口，指向 App 仓库的 Releases
- **版本**：当前插件版本、`检查更新`

配对页地址为 `http://127.0.0.1:<端口>/_dsh-phone`，仅在本机可以打开，页面显示当前配对码与电脑设备名。

## 配对码与重试节流

- 配对码为 6 位数字，保存在 `~/.dsh/phone-bridge.json`。
- 输错配对码只会延长下一次重试的间隔：3 秒起，逐次加倍，最长 15 秒。正确的码随时通过，不锁定。
- 设置页可以关闭 **配对重试节流**（关闭后手机可以任意重试），或点 **重新生成配对码**（同时清除节流记录）。
- 手机端按间隔自动重试，错误页会说明当前状态（403 配对码不正确 / 429 请求过快）。

## 更新插件

**设置 → DSH Phone Assistant → 版本 → 检查更新**：

- 读取仓库 `main` 分支的最新 commit，再按该 commit 的 sha 读取 `package.json` 比较版本。按 sha 取文件可以避免 CDN 缓存把不同提交的文件混在一起。
- 有新版本时弹窗显示新旧版本号。点 **立即更新** 会把 `package.json`、`lib/`、`cordis.patch.yml`、`README.md`、`LICENSE` 覆盖到已安装目录；覆盖前备份到系统临时目录，失败时整体回滚。
- 更新完成后提示重启。**重启一次 DSH** 才会运行新代码。

## 内置 Tailscale 节点

- 可执行文件为 `native/win32-x64/dsh-tsnet.exe`，由 `tailscale.com/tsnet` 构建，以用户态运行，不需要管理员权限，也不创建系统 VPN 网卡或路由。
- 节点源码在 `native/tsnet-forwarder/main.go`，构建脚本为 `native/build-tsnet-forwarder.ps1`（需要 Go 工具链与 Tailscale 源码树）。
- 插件在 DSH 启动时拉起该节点，退出后自动重启：重试间隔为 3、5、8、12、20、30 秒，之后固定 30 秒一次。
- 节点监听 tailnet 上的桥接端口，把连接转发到 `127.0.0.1:<主端口 + 1>`；状态通过 `127.0.0.1:<主端口 + 2>` 上的 `/status` 读取。
- 登录状态保存在 `~/.dsh/tailnet`，在设置页卡片里登录一次即可长期使用。
- 原生节点目前提供 Windows x64 版本。插件包缺少该文件时，插件改用系统安装的 Tailscale 提供的地址；此时设置页卡片标题为 **Tailscale**，显示系统 Tailscale 的状态。

## 配置

状态文件：`~/.dsh/phone-bridge.json`

```json
{
  "port": 8765,
  "autoPort": true,
  "throttle": true,
  "host": "0.0.0.0",
  "pairingCode": "123456",
  "runtimePort": 8765
}
```

- `port`：首选监听端口；`autoPort` 为 `true` 时端口被占用会自动顺延。
- `throttle`：配对重试节流开关。
- `host`：监听地址，默认 `0.0.0.0`。
- `pairingCode`：6 位配对码。
- `runtimePort`：本次进程实际使用的端口（由插件写入）。

诊断文件：`~/.dsh/phone-bridge-status.json`，记录监听阶段、错误与配对码，服务没有起来时先看它。

## 防火墙

局域网直连需要入站规则。首次运行时 Windows 会弹出防火墙提示，选择 **专用网络** 允许访问。没有弹窗但局域网连不上时，检查入站规则里的 8765 端口。

## 卸载

1. DSH → **插件** → **已安装插件** → `dsh-phone-bridge` → **卸载**。
2. 重启 DSH。

如需一并清除配置与 tailnet 登录状态，删除 `~/.dsh/phone-bridge.json`、`~/.dsh/phone-bridge-status.json` 与 `~/.dsh/tailnet`。

## 相关仓库

- **[tihuzushi/dsh-phone-bridge](https://github.com/tihuzushi/dsh-phone-bridge)** — 本仓库：电脑端 DSH 插件
- **[tihuzushi/dsh-phone-bridge-app](https://github.com/tihuzushi/dsh-phone-bridge-app)** — 安卓客户端源码与 APK

## 许可证

插件代码（JavaScript、CSS、构建脚本）以 **MITNC-1.0**（MIT + No Claude）发布，见 [LICENSE](LICENSE)。MITNC-1.0 在 MIT 条款的基础上排除 Anthropic, PBC 及其关联方，属于 source-available 许可证，未获 OSI 认可；以 [LICENSE](LICENSE) 中的全文为准，上游文本见 <https://github.com/the-shop/mitnc>。

本次改许可之前的提交与已发布版本仍适用 MIT 许可证。

`native/win32-x64/dsh-tsnet.exe` 由 `tailscale.com/tsnet` 编译而来，按 BSD-3-Clause 使用，版权归 Tailscale Inc.；许可证全文见 <https://github.com/tailscale/tailscale/blob/main/LICENSE>。

DeepSeek Harness 本身以 MIT 发布，其许可证不受本插件影响。本插件运行在 DSH 之上，调用其插件 API，未复制 DSH 源码。

安卓仓库的 APK 内含 Tailscale 二进制，第三方组件清单见
[dsh-phone-bridge-app/THIRD-PARTY-NOTICES.md](https://github.com/tihuzushi/dsh-phone-bridge-app/blob/main/THIRD-PARTY-NOTICES.md)。

---

## 作者

B 站主页

<https://space.bilibili.com/157183587>
