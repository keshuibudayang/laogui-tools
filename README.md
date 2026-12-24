<p align="center">
  <a href="https://www.laogui.site">
    <img src="./screenshots/cover.png" alt="老鬼工具箱 - Laogui Tools" width="760" />
  </a>
</p>

<h1 align="center">老鬼工具箱 · Laogui Tools</h1>

<p align="center">
  <b>一站式全能纯本地在线工具箱（160+ 免费实用工具）</b><br/>
  100% 浏览器本地运行 · 零数据上传 · 无广告免登录 · 7 国语言（含 RTL） · 宽屏/专注模式 · 支持离线 PWA
</p>

<p align="center">
  <b>简体中文</b> · <a href="./README_EN.md">English</a> · <a href="./TOOLS.md">160+ 全量工具目录</a> · <a href="https://www.laogui.site/llms.txt">llms.txt (AI 索引)</a>
</p>

<p align="center">
  <a href="https://www.laogui.site"><img src="https://img.shields.io/badge/在线使用-www.laogui.site-0ea5e9?style=for-the-badge" alt="在线使用" /></a>
  <a href="https://www.laogui.site/category/code"><img src="https://img.shields.io/badge/工具数量-160%2B-6366f1?style=for-the-badge" alt="160+工具" /></a>
  <img src="https://img.shields.io/badge/隐私安全-100%25%20本地运行-10b981?style=for-the-badge" alt="纯本地运行" />
  <img src="https://img.shields.io/badge/多语言-7%20国语言%20%2B%20RTL-f59e0b?style=for-the-badge" alt="7国语言" />
  <img src="https://img.shields.io/badge/离线支持-PWA-8b5cf6?style=for-the-badge" alt="PWA" />
</p>

---

## ✨ 为什么做「老鬼工具箱」？

日常开发、办公与硬件排查时，经常要在十几个广告弹窗满天飞的网站之间切换，更让人担心的是：**接口 JSON、合同 PDF、数据库 `.db`、密钥与日志上传到第三方服务器极不安全**。

**老鬼工具箱**将 160+ 高频实用工具整合在一个清爽的纯静态 PWA 应用中：
- 🔒 **数据不出本机**：全部解析、压缩、加解密、PDF、订阅转换与 5 大 WASM 引擎运算均在浏览器本地完成；
- ⚡ **按需懒加载 + 离线可用**：SWR 缓存优先秒开，安装为桌面 PWA 后断网也能照常工作；
- 🖥️ **标准 / 宽屏 / 专注全屏视图**：宽屏模式自动最大化输入输出工作区，支持顶部菜单按钮与 `Esc` 随时呼出/收起侧栏抽屉；
- 🌍 **7 国语言与智能搜索**：原生支持中文、English、日本語、한국어、Español、Français、العربية（含 RTL 排版），全站 12 处搜索框支持自动补全与热门联想；
- 🎨 **高度可定制工作台**：内置 9 套主题（含柔光玻璃、液态玻璃）、自定义首页场景分组，以及端到端 AES-256-GCM 加密多设备配置同步。

> 👉 **立即体验**：[https://www.laogui.site](https://www.laogui.site)

---

## 📸 界面预览

| 首页与场景分组 | 手绘无限画布白板（RoughJS） |
| :---: | :---: |
| [![首页预览](./screenshots/home.png)](https://www.laogui.site) | [![手绘白板](./screenshots/whiteboard.png)](https://www.laogui.site/tool/whiteboard) |

| Web Serial 浏览器串口调试助手 | Linux 329 条命令速查大全 |
| :---: | :---: |
| [![串口调试助手](./screenshots/serial.png)](https://www.laogui.site/tool/serial-debug) | [![Linux命令速查](./screenshots/linux-cmd.png)](https://www.laogui.site/tool/linux-cmd) |

| 浏览器本地 AI 智能抠图（框选 + 魔棒 + 画笔） | 双引擎本地视频处理工作台（GPU + FFmpeg） |
| :---: | :---: |
| [![本地AI智能抠图](./screenshots/image-cutout.png)](https://www.laogui.site/tool/image-cutout) | [![视频处理工作台](./screenshots/video-tools.png)](https://www.laogui.site/tool/video-tools) |

---

## 🧰 六大分类与核心工具直达

### 1. 💻 [开发调试工具大全](https://www.laogui.site/category/code)
- [JSON 格式化与校验](https://www.laogui.site/tool/json-format) / [JSON Diff 对比](https://www.laogui.site/tool/json-diff) / [JSONPath 与截断修复](https://www.laogui.site/tool/jsonpath-repair)
- [正则表达式测试（多语言代码 + SVG 铁路图）](https://www.laogui.site/tool/regexp)
- [Web Serial 在线串口调试助手（AT / Modbus CRC16 / GPS）](https://www.laogui.site/tool/serial-debug)
- [SQLite (WASM) 本地数据库查询](https://www.laogui.site/tool/sqlite) / [SQL 格式化](https://www.laogui.site/tool/sql-format) / [MyBatis 日志还原 SQL](https://www.laogui.site/tool/sql-mybatis)
- [Linux 命令速查大全（329 条含参数详解与示例）](https://www.laogui.site/tool/linux-cmd)
- [Cron 表达式解析](https://www.laogui.site/tool/crontab) / [JWT 本地解析与验签](https://www.laogui.site/tool/jwt-parse)

### 2. 🔄 [编码与配置转换工具大全](https://www.laogui.site/category/convert)
- [订阅链接转 Clash / sing-box / Xray（本地解析 + TUN / Tailscale 分流配置）](https://www.laogui.site/tool/sub-to-clash)
- [时间戳转换（秒/毫秒/微秒/纳秒 + 时区 + 批量互转）](https://www.laogui.site/tool/timestamp)
- [配置格式互转（.env / INI / TOML / YAML / JSON / CSV→SQL）](https://www.laogui.site/tool/config-convert)
- [URL / Base64 / Unicode / HTML 编解码](https://www.laogui.site/tool/en-decode)
- [颜色转换（HEX / RGB / HSL）](https://www.laogui.site/tool/trans-color) / [进制转换](https://www.laogui.site/tool/trans-radix)

### 3. 🎨 [图像、文档与可视化工具大全](https://www.laogui.site/category/media)
- [智能抠图（浏览器本地 AI 一键抠图 / 框选保留精准抠单主体 / 魔棒叠加 / 擦除恢复画笔 / 去白边换底）](https://www.laogui.site/tool/image-cutout)
- [视频处理工作台（WebCodecs GPU + FFmpeg.wasm 双引擎剪辑 / 压缩 / 水印实时预览 / 字幕烧录 / 高清 GIF）](https://www.laogui.site/tool/video-tools)
- [手绘白板 / 无限画布（RoughJS + 锚点连线 + PNG/SVG 导出）](https://www.laogui.site/tool/whiteboard)
- [在线思维导图（XMind 快捷键 + Markdown 双向大纲）](https://www.laogui.site/tool/naotu)
- [本地 PDF 工具箱（合并 / 拆分 / 转图片 / 扫描件效果）](https://www.laogui.site/tool/pdf-tools) / [本地 PDF 深度压缩 / 解密 / Office 转 PDF / 中文水印](https://www.laogui.site/tool/doc-convert)
- [二维码生成与本地解码](https://www.laogui.site/tool/qr-code) / [图片转 Base64](https://www.laogui.site/tool/image-base64)

### 4. ⚡ [效率办公工具大全](https://www.laogui.site/category/eff)
- [文档本地转 Markdown（.docx / .xlsx / .pdf / .html）](https://www.laogui.site/tool/doc2md)
- [Markdown 实时预览与 HTML 转 MD](https://www.laogui.site/tool/html2markdown) / [文本对比（LCS）](https://www.laogui.site/tool/text-diff) / [Excel 转 JSON](https://www.laogui.site/tool/excel2json)

### 5. 🧮 [计算与生成工具大全](https://www.laogui.site/category/calc)
- [小学 1~6 年级口算试卷生成 & A4 打印 / 迷宫 / 格子纸 / 301 跳转](https://www.laogui.site/tool/creative-gen)
- [Mock 数据生成（自定义 Schema / 业务预设 / Seed 复现 / JSON·CSV·SQL·Markdown 导出）](https://www.laogui.site/tool/mock-data)
- [随机强密码生成与强度检测](https://www.laogui.site/tool/password) / [UUID v4/v7 & ULID 生成](https://www.laogui.site/tool/uuid)
- [MD5 / SHA / HMAC 哈希校验](https://www.laogui.site/tool/hash) / [全规格 CRC-8/16/24/32/64](https://www.laogui.site/tool/crc-base58)
- [数理统计与图表](https://www.laogui.site/tool/stats-calc) / [财务复利 / 个税 / 房贷计算](https://www.laogui.site/tool/finance-calc)

### 6. 🔧 [网络拨测、硬件检测与其他实用工具](https://www.laogui.site/category/more)
- [全球多节点 Ping / Traceroute / MTR / 端口拨测（Globalping）](https://www.laogui.site/tool/net-probe)
- [截图级网页像素栅格标尺 & 断点监测](https://www.laogui.site/tool/grid-ruler)
- [音视频与外设检测（麦克风 / 左右声道 / 摄像头 / 手柄）](https://www.laogui.site/tool/av-hw-test) / [屏幕坏点与全键无冲键盘检测](https://www.laogui.site/tool/hw-tester)
- [CPU / GPU 浏览器性能压测](https://www.laogui.site/tool/perf-bench) / [IPv4 & CIDR 子网计算](https://www.laogui.site/tool/cidr)

> 🗺️ 查看全部 **160+ 工具完整清单与直达链接**：[TOOLS.md](./TOOLS.md)

---

## 💬 反馈与新工具许愿

- 直接在 [https://www.laogui.site](https://www.laogui.site) 点击右下角悬浮球 → **意见反馈 / 留言**；
- 或在本仓库提交 Issue，说明你希望新增的实用工具或改进建议。

如果觉得好用，欢迎点一个 ⭐ **Star** 支持！
