# pudge-proxy

## [打开在线 DNS 描述文件生成器 →](https://pudge9527.github.io/pudge-proxy/)

给 iPhone 生成 DNS 描述文件（`.mobileconfig`）。无需登录，配置在浏览器本地生成，不会上传。

- **域名黑名单**：填入要屏蔽的域名，匹配范围包括子域名。
- **自定义 DNS**：支持 DoH / DoT，可全局使用，也可按域名或网络条件启用。
- **[特斯拉黑名单专用预设 →](https://pudge9527.github.io/pudge-proxy/tesla-blacklist/)**：不用手填域名，用 iPhone 的 Safari 浏览器打开并跟随图示操作。

### 安装与移除

1. 在生成器填写配置，点击「生成描述文件」，再用 iPhone 的 Safari 浏览器打开描述文件。
2. 前往「设置 → 通用 → VPN 与设备管理 → 配置描述文件」安装。
3. 前往「设置 → 通用 → VPN 与设备管理 → DNS」，选中刚安装的配置。

想恢复原来的设置，切回原 DNS 或移除描述文件。配置只影响系统 DNS 查询；连接 iPhone 热点的设备是否生效，以实测为准。

## 请我喝杯咖啡

微信扫一扫，自愿支持开源。[打开赞赏页](https://pudge9527.github.io/pudge-proxy/sponsor/)

<img src="docs/sponsor/wechat-appreciation.jpeg" width="200" alt="pudge-proxy 微信赞赏码">
