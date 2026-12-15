# ForIris (`NovelTTS-Userscript`)

免费、无广告的移动端 & 桌面端网页小说**听书 + 纯净阅读模式**油猴脚本（Userscript），配合轻量自托管 Cloudflare Worker 代理微软 Edge TTS 神经拟人语音，断网或未配置节点时自动降级至浏览器原生语音（`Web Speech API`）。

> 面向支持油猴脚本的手机与桌面浏览器（如 iOS Safari + **Stay**、Android **Via / X浏览器 / Edge / Firefox**、桌面端 **Tampermonkey / Violentmonkey**），提供接近原生阅读 App 的连续听书与去广告阅读体验。

---

## 核心特性

### 1. 拟人语音听书与后台播放优化
- **双引擎 TTS**：
  - **主引擎（Edge TTS）**：经个人自部署的 Cloudflare Worker 中转微软 Edge TTS（实现 `Sec-MS-GEC v2` 签名与 403 时钟偏移自动校准），输出 `24kHz 48kbps MP3` 标准音频流。
  - **兜底引擎（Web Speech）**：未配置 Worker 地址或连续 2 句合成异常时，自动无缝切换至浏览器原生 `window.speechSynthesis` 朗读。
- **内置中文神经音色与语速**：支持晓晓（女声·标准）、云希（男声·生动）、云健（男声·沉稳）、晓伊（女声·灵动）4 种音色，支持 `1.0x / 1.2x / 1.5x / 2.0x` 四档语速（Edge TTS 经 SSML 合成，避免倍速变调）。
- **低卡顿预取 & 内存安全**：复用单个 `<audio>` 实例以适配移动端自动播放策略；自动并发预取 `N+1 / N+2` 句音频，缓存池硬限 3 条，播完立即 `URL.revokeObjectURL` 释放内存。
- **锁屏与防息屏**：集成 `Media Session API`（支持锁屏/耳机控制播放、暂停、上一句、下一句并展示章节进度）与 `Screen Wake Lock API`。
- **双通道网络请求**：TTS 与章节抓取均优先 `window.fetch`，受 CSP 或跨域限制时自动回退 `GM_xmlhttpRequest`（针对 Stay 等移动端扩展内置 `arraybuffer` 解析与 JS 硬超时保险丝）。

### 2. 沉浸式纯净阅读模式
- **Shadow DOM 完全隔离**：独立挂载并隔离原网页样式与底部浮层广告；进入阅读模式时自动同步 `theme-color` 与 `viewport-fit=cover`，支持 Fullscreen API 的浏览器可一键切换全屏。
- **个性化排版**：内置 4 套主题（日间 / 羊皮纸 / 护眼绿 / 夜间）、字号调节（`14px ~ 28px`）与行距预设（紧凑 `1.6` / 适中 `1.85` / 宽松 `2.1`）。
- **双击即播 & 实时高亮**：阅读模式中**双击任意句子**即可从该句即时起播或跳播；原网页模式与阅读模式均支持当前朗读句高亮与自动居中滚动（手动滑动后暂停跟随保护，不抢滚）。
- **智能自动进入**：开启「自动进入阅读模式」后，基于正文字数、段落数、专用小说容器、上下章/目录链接及章节标题等多维特征打分，仅在真正的小说章节页自动打开，避免误伤网站首页或普通网页。

### 3. 目录抽屉与无限滚动连读
- **目录识别与抽屉**：自动探测小说目录链接并抓取章节列表（自动过滤常见目录页顶部“最新章节”重复区），支持分页目录「加载更多」、正序/倒序切换、章节关键词搜索，以及无目录页时的「本次阅读记录」回退。
- **下滑无缝拼接章节**：阅读模式默认开启无限滚动，滑近末章底部时静默抓取并拼接下一章（最多保留 5 章滑动窗口、自动同步浏览器 URL 与标题）；自动探测并解码 `UTF-8 / GBK / GB2312 / GB18030` 编码。
- **反爬友好与重试诊断**：对超时、网络波动、`HTTP 429`、`5xx` 等瞬态错误自动退避重试；对 `HTTP 403`（反爬防火墙）/ `404` 精准提示不盲目重刷，并提供一键「直接跳转下一章 / 打开目录原页」兜底（跳转后自动恢复阅读模式）。

### 4. 轻量悬浮球 & 跨站配置
- 折叠态为可自由拖拽、自动吸边记忆位置的半透明悬浮球；支持在油猴脚本菜单中随时「显示/隐藏听书悬浮球」或「开启/关闭阅读模式」。
- 所有设置通过 `GM_getValue / GM_setValue` 跨站持久化（不支持时降级至 `localStorage`），内置 Worker「测试连接」一键诊断工具。

---

## 系统架构

```mermaid
flowchart LR
    Page["网页小说 DOM"] --> Extractor["正文/目录/翻页提取<br/>(Readability + 启发式兜底)"]
    Extractor --> Chunker["智能分句 (30~120字)"]
    Chunker --> Player["NovelPlayer 状态机<br/>单 audio 复用 + N+1/N+2 预取"]
    Extractor --> Reader["Shadow DOM 阅读模式<br/>目录抽屉 / 无限滚动 / 高亮"]
    Player <--> Reader

    Player -->|"主引擎: fetch / GM_xhr"| Worker["Cloudflare Worker<br/>GET /tts (Token 鉴权)"]
    Worker -->|"WebSocket + Sec-MS-GEC v2"| EdgeTTS["Microsoft Edge TTS"]
    Player -.->|"未配置或异常自动降级"| WebSpeech["浏览器原生 Web Speech API"]
```

---

## 快速开始

### 第一步：安装油猴脚本

1. 在手机或桌面浏览器中安装支持油猴脚本的环境：
   - **iOS**：Safari + [Stay](https://apps.apple.com/app/stay-for-safari/id1591620171)（或其他支持 `GM_xmlhttpRequest` 的 Safari 用户脚本扩展）
   - **Android**：Via 浏览器 / X浏览器 / Edge / Firefox（搭配 Tampermonkey）
   - **桌面端**：Chrome / Edge / Firefox + Tampermonkey / Violentmonkey
2. 打开以下直链导入安装构建好的脚本（无需本地编译）：
   ```text
   https://raw.githubusercontent.com/John-S-hall/ForIris/main/userscript/dist/novel-tts-userscript.user.js
   ```

> **零配置体验**：不部署 Worker 也可以直接使用纯净阅读模式、目录/无限滚动以及浏览器原生系统语音听书；若需微软 Edge 拟人神经音质及更稳定的移动端后台连播，请完成第二步。

---

### 第二步：自托管部署 Cloudflare Worker（推荐）

Cloudflare Worker 免费版每日提供 10 万次请求额度，完全满足个人日常听书使用。

```bash
cd worker
npm install

# 1. 登录 Cloudflare 账号
npx wrangler login

# 2. 设置你的私有访问密钥（强烈建议不要使用默认的 dev-secret）
npx wrangler secret put AUTH_TOKEN

# 3. 部署到 Cloudflare Workers
npm run deploy
```

部署成功后终端会输出类似 `https://novel-tts-worker.<your-subdomain>.workers.dev` 的地址。

#### 在脚本中配置 Worker
1. 打开任意网页，点击页面边缘的听书悬浮球展开控制条，点击右上角 **齿轮（设置）**（或在阅读模式底栏点击 **设置 → Worker**）。
2. 填入你的 **Worker 地址** 与 **Token**（与 `AUTH_TOKEN` 一致）。
3. 点击 **测试连接**，看到 `✅ 连接成功` 提示后点击 **保存** 即可生效。

---

## 交互说明

| 场景 | 操作 | 说明 |
| :--- | :--- | :--- |
| **原网页模式** | 拖拽悬浮球 | 自由调整位置并自动吸边记忆 |
| **原网页模式** | 点击悬浮球 | 展开 / 收起精简听书控制条，可点击「阅读」进入纯净阅读模式 |
| **阅读模式** | 单击正文区域 | 呼出 / 收起顶部栏与底部 4 键菜单（目录 / 听书 / 设置 / 下一章） |
| **阅读模式** | **双击任意句子** | 立即从该句开始朗读或跳播（支持连续多次双击切换） |
| **阅读模式** | 向上滑动至章末 | 无限滚动开启时自动静默抓取并拼接下一章 |
| **油猴扩展菜单** | 菜单命令 | 快捷「显示/隐藏听书悬浮球」「开启/关闭阅读模式」 |

---

## 项目结构

```text
ForIris/
├── worker/                                   # Cloudflare Worker (Edge TTS 代理服务)
│   ├── src/
│   │   ├── index.ts                          # /health & /tts 路由、鉴权、WebSocket 合成
│   │   └── drm.ts                            # Sec-MS-GEC v2 令牌签名与 MUID 生成
│   ├── wrangler.toml                         # Wrangler 部署配置
│   └── package.json
├── userscript/                               # 油猴脚本主体 (TypeScript + Vite)
│   ├── src/
│   │   ├── main.ts                           # 入口编排：多章窗口、目录联动、播放器绑定
│   │   ├── core/
│   │   │   ├── extractor.ts                  # Readability + 启发式正文/上下章识别与章节页打分
│   │   │   ├── tocExtractor.ts               # 目录链接探测与目录页解析（含分页与去重）
│   │   │   ├── chapterLoader.ts              # 同源 fetch + GM_xhr 双通道抓取、编码探测与重试
│   │   │   ├── chunker.ts                    # 按标点切分 30~120 字短句并保留段落映射
│   │   │   ├── player.ts                     # 音频状态机、预取队列、MediaSession、降级逻辑
│   │   │   ├── storage.ts                    # 跨站持久化配置 (GM_getValue / localStorage)
│   │   │   └── tts/
│   │   │       ├── types.ts                  # 统一接口契约
│   │   │       ├── edgeWorker.ts             # Edge Worker 双通道调用与连接诊断
│   │   │       └── webSpeech.ts              # Web Speech API 兜底实现
│   │   └── ui/
│   │       ├── floatingBar.ts                # Shadow DOM 悬浮球与控制条
│   │       ├── readerView.ts                 # Shadow DOM 沉浸式阅读模式与目录抽屉
│   │       ├── readerStyles.ts               # 阅读模式样式与多主题变量
│   │       ├── pageHighlighter.ts            # 原网页正文句级高亮与无痕还原
│   │       └── sharedControls.ts             # 共享音色、语速与测试连接逻辑
│   ├── tests/                                # Vitest + jsdom 单元测试套件
│   ├── dist/novel-tts-userscript.user.js     # 编译后的可直接安装油猴脚本
│   ├── vite.config.ts                        # vite-plugin-monkey 打包与元数据配置
│   └── package.json
└── SPEC.md                                   # 初始架构与设计规范
```

---

## 本地开发与调试

### 1. Worker 本地运行

```bash
cd worker
npm install
npm run check      # TypeScript 类型检查
npm run dev        # 启动本地 Worker，默认监听 http://localhost:8787
```

本地测试接口（默认 `wrangler.toml` 中 `AUTH_TOKEN = "dev-secret"`）：

```bash
# 健康检查
curl http://localhost:8787/health

# 鉴权校验（无 token 应返回 HTTP 401）
curl -i "http://localhost:8787/tts?text=你好&voice=zh-CN-XiaoxiaoNeural&rate=1.0"

# 正常合成 MP3
curl "http://localhost:8787/tts?text=你好测试语音&voice=zh-CN-XiaoxiaoNeural&rate=1.0&token=dev-secret" --output test.mp3
```

### 2. Userscript 开发、测试与构建

```bash
cd userscript
npm install
npm run typecheck  # TypeScript 类型检查
npm test           # 运行 Vitest 单元测试
npm run build      # 构建输出至 userscript/dist/novel-tts-userscript.user.js
```

---

## Worker API 说明

| 接口 | 方法 | 说明 |
| :--- | :--- | :--- |
| `/health` | `GET` | 健康检查，返回 `200 { "status": "ok" }` |
| `/tts` | `GET` | 语音合成，成功返回 `200 audio/mpeg`（`Cache-Control: private, max-age=86400`） |

**`/tts` 查询参数**：
- `text`（必填）：待合成文本，最大长度 `2000` 字符。
- `token`（必填）：需与 Worker 环境变量 `AUTH_TOKEN` 一致，否则返回 `401`。
- `voice`（可选）：Edge 音色名，默认 `zh-CN-XiaoxiaoNeural`。
- `rate`（可选）：语速倍率，范围 `0.5 ~ 2.5`，默认 `1.2`。

---

## 常见问题

- **部分网站加载下一章或目录提示 `HTTP 403`？**
  部分小说站点启用了 Cloudflare 或严格反爬防火墙，会拦截后台静默抓取请求。此时脚本会明确提示原因并提供「直接跳转下一章 / 打开目录原页」按钮，点击后会在跳转新页面时自动恢复阅读模式。
- **iOS Safari 首次点击没声音或锁屏中断？**
  iOS 要求音频必须在用户点击手势的同步调用栈内解锁；若提示“请再点一次播放解锁声音”，再次点击即可。此外，系统原生的 `Web Speech API` 在锁屏后较易被系统挂起，强烈建议配置自托管 Edge Worker 使用 `<audio>` 音频流播放。
- **进入阅读模式后 iOS Safari 底部地址栏仍可见？**
  受 iOS Safari 网页沙箱限制，网页脚本无法强制隐藏浏览器系统原生地址栏；脚本已通过 `theme-color`、`viewport-fit=cover` 与背景融合尽可能提升沉浸感，而在支持原生 Fullscreen API 的浏览器中可使用顶部全屏按钮进入真正全屏。

---

## 免责声明

本项目仅供个人学习、技术研究与无障碍辅助阅读使用：
- 请遵守所访问网站的服务条款与版权规范；
- Edge TTS 代理接口依赖微软非公开协议，不保证永久稳定可用；
- 自部署 Worker 时请务必更换默认 `AUTH_TOKEN`，切勿公开暴露个人节点以免触发滥用或限流。

---

## 开源协议

本项目基于 [MIT License](./LICENSE) 开源。
