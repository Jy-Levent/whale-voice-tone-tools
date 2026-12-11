# 语音语气 · voice-tone

给鲸鲸发出去的语音加上**语气音效**（叹气、冷笑、哼鼻子、喊叫…），并按你选的预设控制「怎么说」。
只适用于 **Breeze TTS**。

| 项 | 值 |
|---|---|
| 插件 ID | `voice-tone` |
| 版本 | 4.3 / 4.99+ → **2.1.1**（Node 4 级）；4.1.x → **1.0.3**（Node 4 级） |
| 运行时 | `node-full`（4 级，需要完整系统权限） |
| 扩展点 | `chat.prompt@1`、`chat.before_send@1`；4.3+ 额外读 `voice.settings@1` |
| 适用 | Breeze TTS（`api.breeze.blue`），不支持其它 TTS 服务商 |

---

## 它能做什么

1. **按规则插音频标签**：命中的那句话带上官方标签，比如
   - 「烦死了，怎么又来。」→ `[哼鼻子] 烦死了，怎么又来。`
   - 「你烦死人了，滚。」→ `[喊叫] 你烦死人了，滚。`
2. **控制这句发语音还是文字**：每套预设有自己的 `voiceChance`（0–100），按它掷骰子；你明确要语音时必发（「发语音」「想听你说话」「别打字了直接说」）。
3. **每轮带语气指令**：把预设的 `instructions` 交给宿主（4.3+ 走 `voice.delivery + voice.instructions` 返回值，4.1.x 同步到 `voice-send.json`）。
4. **只让模型用官方标签**：往 system prompt 追加「只能用这 34 个标签」的规范，减少它自造 `[撒娇]` 这类词。

**它不做什么**：不自己发消息、不替换你的语音配置、不改 Breeze 的音色。

---

## 安装

1. 启动器 →「插件市场」→ 右上角「**从本地安装**」
2. 选对应的 zip：
   - 鲸鲸 **4.3 / 4.99+**：`voice-tone-2.1.1.zip`
   - 鲸鲸 **4.1.x**：`voice-tone-1.0.3.zip`
3. 启用 → 同意权限（4 级完整系统权限；4.3+ 会单独再要一次「读取语音设置」的授权）
4. 重启鲸鲸

---

## 设置项（插件市场 → 已安装 → 语音语气 → 设置）

4.3 / 4.99+ 的设置是一个 **JSON 编辑框**（不是表单），直接粘下面这段：

```json
{
  "enabled": true,
  "preset": "",
  "voiceChanceOverride": -1,
  "injectTagRules": true
}
```

| 字段 | 类型 | 默认 | 说明 |
|---|---|---|---|
| `enabled` | 布尔 | `true` | 总开关，关掉后完全不干预 |
| `preset` | 文本 | `""` | 用哪套预设；留空 = 跟随 `voice-presets.json` 的 `active` |
| `voiceChanceOverride` | 数字 | `-1` | `-1` 用预设自带的 `voiceChance`；`0~100` 统一按这个概率（`0` = 只在明确要语音时发） |
| `injectTagRules` | 布尔 | `true` | 是否把官方标签规范写进 system prompt |
| `presetsJson` | 文本 | 无 | **4.3+ 新增**：直接粘整份预设 JSON。**填了就以它为准，文件被忽略** |

> 只贴要改的字段也行，缺的自动用默认值，例如 `{"voiceChanceOverride": 25}`。

---

## 切换预设

内置五套：`irritable`（暴躁）/ `adorkable`（呆萌）/ `normal`（普通）/ `gentle`（温柔）/ `cold`（冷酷）。

**方式一（设置页）**：`"preset": "gentle"`

**方式二（文件）**：改 `data/voice-presets.json` 最上面的 `"active": "gentle"`，保存后发一条消息即生效（4.1.x 需要发消息触发同步；4.3+ 每轮读取）。
前提：设置页的 `presetsJson` 留空。

---

## 标签位置规则

| 类型 | 位置 | 例子 |
|---|---|---|
| 表演型：`[喊叫]` `[耳语]` | 整句最前 | `[喊叫] 你烦死人了，滚。` |
| 反应型：`[冷笑]` `[哼鼻子]` `[叹气]` `[啧嘴]` `[吸气]` | 紧贴触发词前面 | `行了行了，[叹气] 懒得理你。` |

一句最多一个标签；`breaks`（插在哪个标点后）自 4.3 起由插件固定，不再读预设里的该字段。

---

## 配套工具（可视化编辑器）

不想手改 JSON 可以用编辑器：选目录 → 改规则 → 保存；**4.3+ 还能一键「复制 presetsJson」** 直接粘进设置页。

- 工具仓库：**https://github.com/Jy-Levent/whale-voice-tone-tools**
- 编辑器下载：**https://github.com/Jy-Levent/whale-voice-tone-tools/blob/main/voice-preset-editor.html**
  （在页面点 `Download raw file`，双击用 Edge / Chrome 打开）
- 使用说明：仓库里的 `语音预设编辑器-使用说明.txt`
- 另有「一键启动」本地服务版（`一键启动工具/`），双击 bat 免选目录

---

## 常见问题

**Q：设了概率却不发语音？**
A：查两处——① `data/voice-send.json` 的 `Probability` 是否为 0（0 = 不自动语音）；② 预设的 `voiceChance` 是否 > 0。4.3+ 由插件按 `voiceChance` 掷骰子，不再改全局概率。

**Q：改了预设没反应？**
A：① 设置页 `presetsJson` 是否填了（填了它优先，文件被忽略）；② 4.1.x 要发一条消息触发同步；③ `active` 的 key 是否拼对。

**Q：标签没插上 / 插错位置？**
A：看预设的 `tags` 规则是否命中触发词（`words` 是关键词，`pattern` 是正则），以及句子长度（少于 2 字不加）。

**Q：她说了 `[撒娇]` 这种标签？**
A：那是模型自造的，不在官方 34 个标签里。4.3+ 靠 `injectTagRules` 的提示词约束；Breeze 不会把它念出来。想要更强约束就把标签规则写进预设。

**Q：语音发出去了但没声音？**
A：Breeze 原生发送要求「微信目标聊天窗口在前台」，不在前台会回退成文字（不丢消息）。

---

## 权限说明

- 4 级完整系统权限（4.1.x 与 4.3+ 都需要）
- 读取：`data/voice-presets.json`、`data/voice-send.json`（4.3+ 只能通过 `voice.settings@1` 读，地址/密钥/设备不出宿主）
- 写入：4.1.x 会同步 `voice-send.json` 的 `Instructions` 和（按需）`Probability`；**4.3+ 不写任何宿主机配置文件**
- 浏览器类/网络类能力：无

---

## 版本对照

| 鲸鲸版本 | 插件版本 | 控通道方式 | 语气指令 | 自定义预设 |
|---|---|---|---|---|
| 4.1.x | 1.0.3 | 改 `voice-send.json` 的 `Probability`（有临时覆盖，靠 `chat.dispatched` 还原） | 写 `voice-send.json` | 读文件 |
| 4.3 / 4.99+ | 2.1.1 | 返回值 `voice.delivery` | 返回值 `voice.instructions` | `presetsJson` 或文件 |

---

## 变更记录

- **2.1.1**（4.3+）：升到 4 级 Node，接 `voice.settings@1`；用 `voice.delivery / voice.instructions` 返回值控通道与语气，不再写宿主配置；恢复自定义预设（`presetsJson`）。
- **2.1.0**（4.3）：受限 Wasm（3 级），只能注入提示词 + 给草稿加标签；预设内置、概率失效。
- **1.0.3**（4.1.x）：修 `Probability` 卡在临时值（改用 `chat.dispatched` 还原）；扩大语音意图识别；市场设置项。
- **1.0.2**（4.1.x）：退出自己发送（修消息丢失）；概率接管；`chat.prompt` 注入标签规范。
