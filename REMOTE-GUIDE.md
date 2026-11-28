# 远程真机接入指南（真 Windows / 真安卓）

目标：把一台**真实的 Windows 电脑**（或真安卓手机）的画面接进云桌面窗口，鼠标键盘直接操作那台机器——微信、QQ、钉钉、网易云都是真的。

前提：需要一台**常开的设备** + 同一条网络能访问到它。推荐顺序：Windows 电脑（最实用）→ 安卓手机（临时）→ RustDesk 直连（最稳但不在网页里）。

---

## 方案 A：Windows 电脑 + noVNC（可嵌进网页）

在**那台 Windows 电脑**上操作：

1. 装 VNC 服务端
   - 下载 TightVNC（免费）：https://www.tightvnc.com/download.php
   - 安装时勾选服务模式，设置访问密码，端口保持 5900。
   - 防火墙放行 5900。

2. 装 Python + websockify
   - Python：https://www.python.org/downloads/（安装时勾选 Add to PATH）
   - 命令行执行：

     ```
     pip install websockify
     ```

3. 下载 noVNC 并启动网页客户端

   ```
   curl -L -o novnc.zip https://github.com/novnc/noVNC/archive/refs/heads/master.zip
   tar -xf novnc.zip
   cd noVNC-master
   websockify --web . 6080 127.0.0.1:5900
   ```

   本机浏览器打开 http://localhost:6080/vnc.html 能看到 Windows 桌面即成功。

4. 映射成 https（关键：本站是 https，嵌 http 会被浏览器拦截）

   任选其一（都在那台 Windows 上跑）：

   - Cloudflare Tunnel（最简单）：

     ```
     cloudflared tunnel --url http://localhost:6080
     ```

     输出一个 `https://xxxx.trycloudflare.com` 地址。

   - Tailscale Funnel（需装 Tailscale 并登录）：

     ```
     tailscale funnel 6080
     ```

5. 把地址填进云桌面

   打开云桌面 → 桌面「远程真机」→ 设置地址，粘贴：

   ```
   https://xxxx.trycloudflare.com/vnc.html?autoconnect=1&resize=scale&password=你的VNC密码
   ```

   保存后窗口里就是那台电脑的真实桌面，可以像本机一样拖窗口、开微信。

安全提醒：临时隧道地址不要发给别人；VNC 必须设密码；用完关掉 cloudflared。

---

## 方案 B：安卓手机 + ws-scrcpy（真手机画面）

1. 手机开启开发者选项 → USB 调试（或无线调试），USB 连到一台电脑。
2. 电脑装 Node.js（https://nodejs.org/），执行：

   ```
   npx ws-scrcpy
   ```

3. 浏览器打开 http://localhost:8000，能看到手机屏幕并可点击控制。
4. 用 cloudflared 把 8000 映射成 https，地址粘进「远程真机」窗口。

适合临时演示；长期用不如方案 A 稳定。

---

## 方案 C：RustDesk / ToDesk（不嵌网页，但最稳）

1. 主机装 RustDesk（https://rustdesk.com/，免费开源）或 ToDesk，记下 ID 和临时密码。
2. 平板/手机装同名 App，输入 ID 连接。
3. 得到的是完整真机画面，支持声音、文件传输、剪贴板；缺点是不能出现在这个网页桌面里。

如果只求「打开就是真微信、真 QQ」，这条最快。

---

## 常见问题

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| 窗口一直黑屏 | 服务没起 / 地址错 / 站点禁止 iframe | 先在浏览器新标签页直接打开地址验证；不行就点「新窗口打开」 |
| 提示被浏览器拦截 | 用了 http 地址 | 换 https 隧道地址 |
| 连上但画面很卡 | 隧道带宽 / 分辨率太高 | noVNC 地址加 `&quality=6&compression=2`，或降低主机分辨率 |
| 输入密码后断开 | VNC 密码错 / 只允许本机 | 检查 TightVNC 设置里的 Access Control |
| 平板触控不好点 | 远程桌面按鼠标逻辑 | 用「触摸板模式」或接蓝牙鼠标 |

---

## 需要我做什么

- 你告诉我主机类型（Windows 电脑 / 安卓手机）和是否能装软件，我可以把上面的命令整理成一键脚本。
- 拿到隧道地址后，我可以直接写进配置并调整窗口分辨率、缩放模式。
- 如果最终目标是「真微信 + 真 QQ + 真钉钉」，建议直接用方案 C 或方案 A 接一台 Windows，网页这套桌面当作启动器和门面。
