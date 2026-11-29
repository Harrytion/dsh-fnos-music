# dsh-fnos-music V3

飞牛音乐（fnOS Music）的 DeepSeek Harness 插件。V3 把主面板重构成**原版飞牛音乐 Web 式交互**，并在纯本地曲库之上加入收听历史、统计、成员 profile、场景 BGM、连续本地 DJ、语音指令、Agent 审计与流量统计。当前补丁版本 **3.0.13** 识别 NAS 以 HTTP 200 JSON 返回的“resource not found”，自动探针并从队列移除失效曲目，避免把 JSON 当音频播放；3.0.12 在 NAS 兼容转码不可用时改由本机 ffmpeg 直接流式转码原始音频（边转边播）；3.0.11 修复自动播放被拦截：识别 NotAllowedError，点击页面任意位置即可继续播放；3.0.10 把设备连接信息保存到本机数据文件（并镜像到 DSH 凭据记录），DSH 重启后自动恢复；3.0.9 让“接下来”显示全部后续队列并可滚动；3.0.8 增强插件重载/旧页面恢复：失效音频只报错一次、SSE 自动重连、404/405 短暂路由窗口自动恢复；3.0.7 为队列 add/insert、播放 append/next 增加 trackId 去重；3.0.6 改为“单曲点开时：有当前歌曲则入队、无当前歌曲则播放”；3.0.5 增加无 ffmpeg Host 的 MSE 备用播放；3.0.4 修复了专辑/歌单“全部播放”参数映射；3.0.3 修复了 DTS/APE 等格式播放为噪音；3.0.2 修复了歌手页专辑点开后不显示歌曲；3.0.1 修复了最近播放重复与历史条目无法继续播放。

> V3 只连接你自己的 fnOS 曲库。**不内置、不提供任何在线音源**；可选在线源子插件不在本次交付中。普通格式由本机 DSH Host 同源 Range 中继直出；浏览器不支持的 DTS/APE 等格式由 fnOS 原生转码，Host 有 ffmpeg 时封装为可 seek 的 WebM，没有 ffmpeg 时使用浏览器 MSE 播放 Opus/fMP4。兼容音频仅在 Host 内存缓存、不外传。

## 1. 原版 Web 交互

主面板不再是 V2 的四 Tab，而是原版应用结构：

- **顶栏**：后退/前进、品牌、全局搜索、连接状态、设备胶囊、刷新、浏览器打开、悬浮播放器、成员头像、可选语音。
- **左侧导航**：首页、正在播放、最近播放；音乐库：歌曲、专辑、歌手、歌单、文件夹、我喜欢的音乐；工具：场景、统计、设置。
- **内容区**：首页 Hero/最近播放/为你推荐/最新专辑/歌手/歌单；歌曲表格；专辑/歌手/歌单卡片与详情；全局搜索；最近播放；统计；场景；设置。
- **右侧正在播放**：当前曲 + 接下来；窄容器自动隐藏。
- **底部播放栏**：封面/歌名/歌手、进度、上一首/播放暂停/下一首、红心、随机/循环/单曲、音量、队列、全屏、悬浮。
- **交互**：单击行播放、hover 播放、右键菜单（播放/下一首/加入队列/加入歌单/红心/打开专辑/歌手）、复选框多选、Shift 范围选择、批量加入队列/歌单/红心、`/` 聚焦搜索、`Alt+←/→` 后退/前进、`Esc` 关闭菜单。

视觉使用 DSH 主题 token（明暗主题跟随 DSH），不是旧版硬编码暖色的像素复刻；布局与操作路径对齐原版。旧版的 demo 曲库、全量加载、密码会话和硬编码主题没有带回来。

## 2. V3 本地能力

### 收听历史与统计
- 每成员独立的本地历史，记录曲目、歌手、专辑、封面、音质、时长、实际收听时长、完成状态、设备和来源。
- “最近播放”视图按 `trackId` 去重（同一首歌只保留最后一次播放），原始逐次播放记录继续保留给统计和 Agent 历史查询。
- 历史条目保存可重建的曲目快照；插件重启/曲库缓存失效后，点击旧历史仍可直接播放，不需要先搜索。
- 切歌/暂停/进度/结束都会更新；2 秒 debounce 原子写盘，损坏文件不阻塞播放。
- 7 天/30 天/全部：播放次数、收听时长、独立歌曲、活跃天数、每日/24 小时分布、Top 歌曲/歌手/专辑/流派、音质分布。
- 历史/统计可在设置或统计页清空；Agent 清空需要 confirmToken。

### 成员 profile
- 最多 8 个本地成员；历史、统计、推荐按成员隔离，播放队列共享。
- **不是身份认证**：成员切换只是本地 UI 隔离，DSH Profile 仍是安全边界。
- 顶部头像菜单/设置里切换、创建、重命名、删除；删除最后一个会被拒绝。

### 推荐、场景与连续 DJ
- 画像由当前成员历史 + 收藏派生，推荐本地曲目；无历史时回退收藏/无损/曲库首页。
- 场景：`auto`（按本地时间）、晨间、专注、夜晚、深夜、纯音乐。场景只使用本地时间、画像和元数据；**不请求天气/定位/在线内容**。
- 场景会替换队列并启用连续本地 DJ；不会在后台自动启动。
- 连续 AI DJ：模型可用 `fnos_music_dj` 提供本地 trackIds 池或场景；Host 在队尾自动续播/按场景/画像补货，不需要模型每首回复聊天。插件内部不调用 LLM、不生成音频。

### 语音指令（可选）
- 默认关闭；开启且浏览器支持 `SpeechRecognition` 时显示麦克风。
- 只发送识别出的文本到同源 `/voice`，由 Host 的确定性意图解析执行：暂停/继续/上一首/下一首/静音/音量/随机/循环/收藏/播放某曲/打开歌词/打开悬浮。
- 插件不保存 transcript；音频可能由浏览器/系统语音服务处理，开启前请阅读设置里的提示。不支持 ASR 的浏览器直接隐藏麦克风。

### Agent 权限与审计
- 设置可关闭“允许 Agent 写操作”：Agent 仍可搜索/播控/队列，但不能改歌单、红心、智能歌单、历史或成员。
- 所有 Agent 写操作写入本地审计（工具、动作、目标、结果），不记录曲库内容、token、Cookie 或完整参数。
- UI 自身的写操作不经过 Agent 开关，仍始终有 UI 确认。

### 流量统计
- 传输层记录请求数、错误、响应字节、耗时、实际路径（`fnid`/`direct`/`unix`/`auto`）。
- 不记录 query、Cookie、token；`traffic.json` 保留 60 天；音频流字节按 content-length 近似。
- 设置可关闭统计；UI 统计页可清空。

### 大曲库
- 所有列表服务端分页，单页 50；首页只取小页；不把整个曲库加载进浏览器。
- 歌曲表使用 `content-visibility` + 自动加载哨兵，滚动接近底部时加载下一页。
- 过滤/文件夹/歌手扫描仍受 10 页上限约束并返回 `scanned/truncated`。

### V2 能力保留
- FNID 中继、局域网直连、Unix Socket、自动择优；三档连接探测。
- 歌单完整 CRUD、批量添加/移除、插件 JSON/M3U8 导入导出。
- 歌词（服务端 LRC；双语/逐字内容存在时）、频谱、MediaSession、全局快捷键、悬浮播放器。
- 后台设备探测、请求日志、封面/歌词缓存、token 失效提示。
- V2 的 12 个工具和 V3 新增的 4 个工具共 **16 个**。

## 3. 安装与启用

插件作为 DSH Profile bundle 安装/链接；`package.json` 版本 `3.0.13`。

安装前可先检查 Host 能力：

```bash
node scripts/preflight.mjs
# 无 ffmpeg 时仍可安装；插件会使用浏览器 MSE 备用
```

ffmpeg 是兼容播放的首选后端；没有 ffmpeg 时，DTS/APE 等格式使用 fnOS Opus/fMP4 + 浏览器 MSE。普通 FLAC/MP3/PCM WAV 不依赖 ffmpeg。

排障时可用 `DSH_FNOS_COMPAT_FORCE_MSE=1 node scripts/preflight.mjs` 模拟无 ffmpeg 环境。

```bash
# 在 DSH 的插件管理/Profile 中启用 dsh-fnos-music
# 或本地开发：
cd /path/to/dsh-fnos-music
pnpm build
```

启用后左侧栏出现“飞牛音乐”。首次进入在连接页添加 FNID 或局域网地址；也可以在设置里添加/切换设备。凭证只保存在当前 DSH Profile 的 credential store，浏览器拿不到 token。

## 4. 数据与隐私

| 数据 | 位置 | 说明 |
| --- | --- | --- |
| 设备/FNID/token、成员、设置 | DSH credential store `<profile>` | 不进入浏览器 |
| 收听历史 | `$DSH_HOME/data/dsh-fnos-music/<profile>/history-<listener>.json` | 每成员一份，最多 5000 条 |
| 审计 | 同目录 `audit.json` | 最多 1000 条 |
| 流量 | 同目录 `traffic.json` | 最多 60 天 |
| 封面/歌词缓存 | `$DSH_HOME/cache/dsh-fnos-music/<profile>` | 清缓存不会删历史/审计/流量 |

- 不写 NAS 数据库、不改文件、不下载音频、不把音频/曲库元数据发到外部。
- 卸载插件后本地历史/审计/流量文件仍保留；需要彻底清理时手动删除上述 data 目录。历史、审计、流量分别有 UI/接口清理入口。
- 在线源和天气适配都不在本版本。

## 5. Agent 工具（16）

| 工具 | 用途 |
| --- | --- |
| `fnos_music_status` | 设备/连接/播放器状态 |
| `fnos_music_devices` | 列设备/切换/探测 |
| `fnos_music_search` | 本地曲库搜索（有界分页/过滤） |
| `fnos_music_play` | 播放单曲/搜索/歌单/专辑；专辑详情无曲目时自动回退专辑名搜索 |
| `fnos_music_control` | 暂停/继续/切歌/seek/音量/静音/模式 |
| `fnos_music_queue` | 查看/追加/插入/移除/清空/移动队列 |
| `fnos_music_playlist` | 歌单 CRUD/批量添加移除 |
| `fnos_music_smart_playlist` | 按模型选择的曲目或本地过滤建歌单 |
| `fnos_music_recommend` | 本地相似/随机/无损推荐 |
| `fnos_music_dj` | 连续本地 DJ：start/stop/status/enable/disable，支持曲目池/场景 |
| `fnos_music_favorite` | 红心列表/添加/移除/批量移除 |
| `fnos_music_lyrics` | 拉取服务端 LRC |
| `fnos_music_stats` | 本地收听统计（7d/30d/all） |
| `fnos_music_history` | 本地历史列表/清空 |
| `fnos_music_scene` | 本地场景 start/stop/status |
| `fnos_music_profile` | 本地成员 list/create/switch/rename/delete |

Agent 写工具受 `agentWrites` 开关与审计约束；高危工具仍需要 `confirmToken`。

## 6. 安全边界

- 浏览器只访问同源 `/fnos-music/*`；token 只在 Host 内存/credential store。
- 所有 Web 路由有 DSH 会话鉴权围栏；流媒体/封面/歌词通过 Host 同源中继。
- 自签名证书只对单个设备显式允许；不关闭全局 TLS 校验。
- 歌单导入只解析 JSON/M3U8 文本，不读任意文件路径；大小/数量有限制。
- 流量/审计不记录敏感 query/cookie/token；语音只接收文本、不存 transcript。
- 成员 profile 不是鉴权；在线源子插件若未来引入，必须作为独立 opt-in 包单独安全/版权评审。

## 7. 已知限制

- 官方 fnOS API 没有播放器状态/队列/控制接口；官方 App 与 DSH 的实时播放状态不互通，插件维护自己的共享队列。
- 专辑/歌手详情在部分固件的 `/album/detail` 中不含曲目；3.0.2 改用 `track/album-detail/list` 与 `track/artist-detail/list` 获取曲目，避免依赖曲库前 500 首扫描。
- DTS WAV、APE 等格式浏览器不能直接解码；3.0.5 使用 fnOS `track/transcode` 生成 Opus/fMP4。Host 有 ffmpeg 时优先转成 WebM；**没有 ffmpeg 时自动使用浏览器 MSE 播放 fMP4**，不会因为缺少 ffmpeg 直接失败。首次兼容转换约 10–30 秒（取决于 NAS 转码和 FNID 带宽），之后同一曲目命中内存缓存。
- 官方网页端不支持扫码登录；本插件用 FNID/局域网直连 token。
- 部分固件的 `/album/detail` 不含曲目；3.0.2 优先使用 `track/album-detail/list`，仅老固件回退专辑名搜索。不同固件字段仍可能不同。
- 不读取 NAS 本地 LRC 文件；歌词依赖服务端 LRC。
- 歌单无官方文件格式、无 reorder/move、无法改封面；插件 JSON/M3U8 不保证官方 App 可导入。
- 在线音源、天气场景、官方 App 双向同步不在本版本。
- 语音识别依赖浏览器能力；不支持时只保留文本/Agent 操作。
- 大曲库目前是分页 + 自动加载 + `content-visibility`，没有建立全库本地索引；过滤扫描有 10 页上限。

## 8. 开发与验证

```bash
pnpm check   # tsc --noEmit
pnpm build
pnpm test    # node --test test/*.test.mjs
```

3.0.5 交付验证：

- **87 个测试通过**，覆盖传输、队列、播放器、歌单、歌词、历史/统计/最近播放去重、旧历史播放回退、专辑/歌手原生曲目端点、DTS/APE 兼容转码（HLS 解析、ffmpeg 封装、MSE 备用、codec/channels 持久化）、专辑/歌单 legacy 参数兼容、成员、场景/DJ、语音意图、审计、流量、mock NAS Host 路由与 Agent 读只写守卫。
- 真实 fnOS NAS（FNID 中继）已验证：连接、2,353 首曲库搜索、播放、历史、统计、专辑详情回退、场景、DJ 池、16 个工具。
- 桌面 Web 面板在真实 DSH UI 中验证：4 个 slot、首页/歌曲/专辑/歌手/歌单/文件夹/收藏/正在播放/场景/统计/设置渲染，搜索/详情/右键/多选/统计图无控制台异常；最近播放按歌曲去重，刷新后点击旧历史可直接播放。
- 3.0.3 的真实 NAS 验证：DTS WAV 与 APE 的 `/compat` 均生成有效 WebM/Opus（DTS 285.9s、APE 259.7s）；真实 Chrome 的 `<audio>` 对 `/compat` 触发 `loadedmetadata`/`canplaythrough`，可正常播放且 `currentTime` 持续推进；客户端会请求 `/compat` 而不是直连 `/stream`，普通 FLAC 仍由 `/stream` 直出。
- 3.0.4 的真实 NAS 验证：专辑《最炫民族风》26 首，使用 legacy `album` 字段与规范 `albumId` 字段执行“全部播放”均成功入队 26 首，不再返回 `bad_request`。
- 3.0.13 的失效曲目处理：`/stream` 不再把 `application/json` 的 NAS 错误当音频；新增 `/stream-probe`，客户端确认曲目已不存在后从队列移除并继续下一首。
- 3.0.12 的兼容播放回退：NAS `/track/transcode` 因缓存路径失败时，本机 ffmpeg 从 `/track/stream` 读取原始 DTS/APE 等音频，边转码边输出 WebM/Opus，播放约 3 秒内开始；同时把 NAS 转码错误原因显示到界面。
- 3.0.11 的自动播放：区分 NotAllowedError 与普通播放失败；被拦截时监听页面下一次点击/按键，自动恢复播放并同步 Host 播放状态，提示改为“点击页面任意位置即可继续播放”。
- 3.0.10 的本地存储：设备、token、设置写入 `~/.dsh/data/dsh-fnos-music/<profile>/vault.json`（0600），同时镜像到 DSH 凭据记录；两者任一存在即可在重启后恢复，无需重新填写连接信息。
- 3.0.9 的队列展示：侧栏“接下来”不再固定只显示 6 首，显示当前歌曲之后的全部队列歌曲，超出高度时侧栏内部滚动。
- 3.0.8 的稳定性：流地址失效不再反复请求、EventSource 断线指数退避重连、启动状态请求失败自动重试、404/405 路由窗口内播放请求重试一次。
- 3.0.7 的队列去重：add/insert、播放 append/next 按 trackId 跳过已有曲目；批量内重复也只保留第一次；全部重复时队列和 revision 不变。
- 3.0.6 的单曲打开：有当前歌曲时追加到队列末尾、不打断播放；没有当前歌曲时立即播放；历史曲目也能从本地快照入队。
- 3.0.5 的兼容播放：有 ffmpeg 时继续 WebM；强制无 ffmpeg 时 `/compat` 返回 Opus/fMP4，Headful Chrome MSE 实测 `readyState=4`、`duration≈285.9`、`currentTime` 持续推进。
- 仍需实机确认：真实音频声卡/MediaSession、频谱支持、不同浏览器语音识别、真实官方 App 状态、极端大曲库（>10k）长列表、更多 DTS/APE 文件样本。
- 最近播放去重只影响视图，不重写历史文件；统计仍按真实播放次数计算。

## 9. 在线音源（明确不在 V3.0）

原始路线图里的“可选在线音源子插件”需要用户自行部署合法外部桥，涉及版权、SSRF、音频转发和独立安全评审。V3.0 **不实现、不内置、不提供任何音源 provider**。未来如做 `dsh-fnos-music-online`，必须是独立 opt-in 包、用户自建合法源、单独审批，不能把在线音频混进本插件。

## 10. License

MIT。
