## 🎁 节点的详细说明（推荐查看）
`xnode`


`File-Processing`


<details>
<summary><strong> XAudioSave </strong> | 🎵 音频保存</summary>

`♾️ Xz3r0/File-Processing`

音频保存节点，支持 WAV/FLAC 无损格式保存音频，支持压缩和
LUFS 标准化以及峰值限制

**功能**:
- 保存音频到 ComfyUI 默认输出目录
- 输出格式下拉菜单（默认：`FLAC`）
  - `WAV`: 无损格式 (PCM 32-bit float)
  - `FLAC`: 无损压缩格式，支持嵌入工作流元数据
    - `WAV` 无法嵌入工作流元数据
- 支持多种采样率 (44.1kHz, 48kHz, 96kHz, 192kHz)
- 可以使用压缩器 (acompressor 滤镜，三种预设：快速/平衡/缓慢)
- 支持自定义压缩比 (1.0-20.0)
- LUFS 音量标准化 (默认 -14.1 LUFS，可设置为 -70 禁用)
- 可以使用峰值限制 (True Peak)
- 支持自定义文件名和子文件夹
- 日期时间标识符替换 (%Y%, %m%, %d%, %H%, %M%, %S%)
- 路径安全防护 (防止路径遍历攻击)
- 自动添加序列号防止覆盖 (从 00001 开始)
- 批量音频保存支持：一次保存一批多条音频（例如列表数据），每条音频单独存成一个文件，文件名自动加序号不会互相覆盖
- 「保存路径」输出用分号 `;` 连接全部文件路径
- 没有声音的音频自动跳过响度处理，直接按目标格式存文件

**处理流程**:
1. 使用 FFmpeg 的压缩器 acompressor 滤镜 (如果启用) :
   - 选择预设模式 (快速/平衡/缓慢)
   - 可选使用自定义压缩比覆盖预设值
   - 对音频进行动态范围压缩
2. 使用 loudnorm 滤镜 双阶段处理进行 LUFS 标准化和限制峰值 (如果启用)
3. 最终测量音频信息验证结果

**压缩预设参数说明**:
- 阈值自适应计算：`threshold = actual_lufs + (actual_lufs - target_lufs) * 0.3 + base_offset`
- 快速：适合语音/播客，base_offset=6dB, ratio=3:1, attack=10ms, release=50ms
- 平衡：通用/音乐，base_offset=4dB, ratio=2:1, attack=20ms, release=250ms
- 缓慢：适合母带/广播，base_offset=2dB, ratio=1.5:1, attack=50ms, release=500ms
- 如果您不了解音频处理，简单来说，压缩器会让符合条件即超过音量阈值 (`threshold`) 的声音降低。选择快速预设时压缩器遇到符合的声音会反应迅速但工作时间短，适合处理音频中极短出现的声音 (比如：鼓的敲击声和双手的拍打声) 可以让其听起来不再那么尖锐。相反的，选择缓慢预设时压缩器遇到符合条件的声音反应会较慢但工作时间更长所以更适合处理持续时间更长的声音 (比如悠长的人声) 可以让其听起来更加紧凑。为了简化节点，对于阈值使用公式根据音频的响度 (LUFS) 以及压缩预设的偏移量 (`base_offset`) 来自动设置阈值
- 压缩比 (`ratio`) 是压缩器降低声音的幅度 (比例)，压缩比越高声音被降低得越多，预设带有压缩比，可以自定义
**峰值限制说明**:
- 使用 True Peak 方式 (广播标准，8x 过采样，精度高) 限制音量峰值来尽可能避免削波失真

**输入**:
- `audio` (AUDIO): 音频对象 (包含波形和采样率)
- `filename_prefix` (STRING): 文件名前缀 (默认：`ComfyUI_%Y%-%m%-%d%_%H%-%M%-%S%`)
- `subfolder` (STRING): 子文件夹名称 (默认：`Audio`)
- `format` (STRING): 输出格式 (默认：`FLAC`，可选：WAV, FLAC)
- `sample_rate` (STRING): 采样率 (默认：`48000`，可选：44100, 48000, 96000, 192000)
- `target_lufs` (FLOAT): 目标 LUFS 值 (默认：`-14.1`，范围 -70.0 到 0.0，-70 禁用)
- `enable_peak_limiter` (BOOLEAN): 是否启用峰值限制 (默认：True)
- `peak_limit` (FLOAT): 峰值限制值 (默认：`-1.1`，范围 -6.0 到 0.0)
- `enable_compression` (BOOLEAN): 是否启用压缩 (默认：False)
- `compression_mode` (STRING): 压缩预设模式 (默认：`Balanced`，可选：Fast, Balanced, Slow)
- `use_custom_ratio` (BOOLEAN): 是否使用自定义压缩比 (默认：False)
- `custom_ratio` (FLOAT): 自定义压缩比 (默认：`2.0`，范围 1.0 到 20.0)

**输出**:
- `processed_audio` (AUDIO): 处理后的音频 (重采样、压缩、LUFS 标准化、峰值限制)
- `save_path` (STRING): 保存的相对路径
</details>

<details>
<summary><strong> XImageSave </strong> | 🖼️ 图像保存</summary>

`♾️ Xz3r0/File-Processing`

图像保存节点，支持自定义文件名和子文件夹管理，支持图像和遮罩保存

**功能**:
- 支持保存图像（IMAGE）和遮罩（MASK），输入端口同时兼容两种类型
- 支持自定义文件名和子文件夹
- 日期时间标识符替换 (%Y%, %m%, %d%, %H%, %M%, %S%)
- 路径安全防护 (防止路径遍历攻击)
- 自动添加序列号防止覆盖 (从 00001 开始)
- 批量图像保存支持
- PNG 压缩级别可调节 (0-9)
- 元数据保存 (工作流提示词、种子值、模型信息等)
- `enable_preview` 开关可控制节点预览图是否显示

**输入**:
- `image_or_mask` (IMAGE/MASK): 输入图像或遮罩张量
- `filename_prefix` (STRING): 文件名前缀
- `subfolder` (STRING): 子文件夹名称
- `compression_level` (INT): PNG 压缩级别 (0-9，0=无压缩，9=最大压缩)
- `enable_preview` (BOOLEAN): 启用预览 (默认：`Enabled`，关闭后节点不显示预览图)

**隐藏输入**:
- `prompt` (PROMPT): 工作流提示词 (自动注入)
- `extra_pnginfo` (EXTRA_PNGINFO): 额外元数据 (自动注入)

**输出**:
- `image_or_mask` (IMAGE/MASK): 原始图像或遮罩 (透传)
- `save_path` (STRING): 保存的相对路径
</details>

<details>
<summary><strong> XLatentLoad </strong> | 📥 Latent 加载</summary>

`♾️ Xz3r0/File-Processing`

Latent 加载节点，支持从输入端口或文件加载 Latent

**功能**:
- 支持从上游节点输入 Latent (优先级最高)
- 支持从下拉菜单选择 Latent 文件
- 自动扫描 ComfyUI 默认输出目录及其子文件夹中的.latent 文件
- 文件存在性检查和错误提示
- 支持 Latent 格式版本自动检测
- 输出标准 Latent 格式字典
- Latent 基础验证：验证获取或加载的 Latent 是否符合 ComfyUI 规范

**输入**:
- `latent_input` (LATENT, 可选): 从上游节点接收的 Latent
- `latent_file` (STRING, 下拉选择): 从下拉菜单选择 Latent 文件

**输出**:
- `latent` (LATENT): Latent 字典

**优先级说明**:
1. 如果输入端口有 Latent，直接返回输入的 Latent
2. 如果输入端口为 None，则从下拉菜单选择的文件加载 Latent
3. 如果输入端口为 None 且文件不存在，弹出错误提示

**Latent 基础验证说明**:
- 类型验证：必须是字典 (dict)
- 键验证：必须包含 "samples" 键
- 张量验证：samples 必须是 torch.Tensor
- 维度验证：samples 必须是 4D [B,C,H,W] 或 5D [B,C,T,H,W]
- 兼容：图像、音频、3D、视频、Inpaint、批量处理等所有 ComfyUI 标准 4D 或 5D 的 Latent 类型
- 注意：节点不验证 Latent 可能带有的额外可选键（如 noise_mask、batch_index、type），这些由上游生成 Latent 的节点负责
</details>

<details>
<summary><strong> XLatentSave </strong> | 📤 Latent 保存</summary>

`♾️ Xz3r0/File-Processing`

Latent 保存节点，支持自定义文件名和元数据保存

**功能**:
- 保存 Latent 到 ComfyUI 默认输出目录
- 输出 Latent 端口可以传递到其他节点
- 支持自定义文件名和子文件夹
- 支持日期时间标识符 (%Y%, %m%, %d%, %H%, %M%, %S%)
- 自动检测同名文件并添加序列号 (从 00001 开始)
- 仅支持单级子文件夹创建
- 安全防护 (防止路径遍历攻击)
- 支持元数据保存 (工作流提示词、种子值、模型信息等)
- Latent 基础验证：验证获取的 Latent 是否符合 ComfyUI 规范

**输入**:
- `latent` (LATENT): 输入 Latent 张量
- `filename_prefix` (STRING): 文件名前缀
- `subfolder` (STRING): 子文件夹名称

**隐藏输入**:
- `prompt` (PROMPT): 工作流提示词 (自动注入)
- `extra_pnginfo` (EXTRA_PNGINFO): 额外元数据 (自动注入)

**输出**:
- `latent` (LATENT): 原始 Latent (透传)
- `save_path` (STRING): 保存的相对路径

**Latent 基础验证说明**:
- 类型验证：必须是字典 (dict)
- 键验证：必须包含 "samples" 键
- 张量验证：samples 必须是 torch.Tensor
- 维度验证：samples 必须是 4D [B,C,H,W] 或 5D [B,C,T,H,W]
- 兼容：图像、音频、3D、视频、Inpaint、批量处理等所有 ComfyUI 标准 4D 或 5D 的 Latent 类型
- 注意：节点不验证 Latent 可能带有的额外可选键（如 noise_mask、batch_index、type），这些由上游生成 Latent 的节点负责
</details>


<details>
<summary><strong> XMarkdownSave </strong> | 📝 Markdown 保存</summary>

`♾️ Xz3r0/File-Processing`

Markdown 保存节点，用来把头部、正文、尾部文本组合成一个
`.md` 文件保存到 ComfyUI 输出目录中。

**这个节点是做什么的**:
- 适合把提示词、说明文字、工作流结果、元数据摘要之类的内容
  保存成 Markdown 文档
- 你既可以直接在节点里手动输入文字，也可以从上游节点接收字符串
- 头部、正文、尾部之间可以控制是否自动插入换行，避免自己手动数空行

**功能**:
- 保存 Markdown 文件到 ComfyUI 默认输出目录
- 头部、正文、尾部都支持“输入端口优先，文本框回退”
- 支持正文前后插入换行分隔
- 支持自定义文件名和子文件夹
- 支持日期时间标识符 `%Y% %m% %d% %H% %M% %S%`
- 自动检测同名文件并追加序列号，避免覆盖旧文件
- 路径安全防护，避免非法路径写入
- 输出最终保存内容和相对保存路径

**输入**:
- `filename_prefix` (STRING): 文件名前缀
- `subfolder` (STRING): 子文件夹名称，默认 `Markdown`
- `header_input` (STRING, 可选): 头部字符串输入端口，连接时优先
  使用它
- `header_text` (STRING, 多行): 头部文本框内容，未连接
  `header_input` 时使用
- `before_main_separator` (下拉选择): 头部和正文之间的分隔方式
  - `none`: 不插入分隔内容
  - `newline`: 插入换行
- `before_main_newline_count` (INT): 正文前的换行次数
- `main_text_input` (STRING, 可选): 正文字符串输入端口，连接时优先
  使用它
- `text_content` (STRING, 多行): 正文文本框内容，未连接
  `main_text_input` 时使用
- `after_main_separator` (下拉选择): 正文和尾部之间的分隔方式
  - `none`: 不插入分隔内容
  - `newline`: 插入换行
- `after_main_newline_count` (INT): 正文后的换行次数
- `footer_input` (STRING, 可选): 尾部字符串输入端口，连接时优先
  使用它
- `footer_text` (STRING, 多行): 尾部文本框内容，未连接
  `footer_input` 时使用

**优先级逻辑**:
- 头部：如果连接了 `header_input`，就使用输入端口内容；
  否则使用 `header_text`
- 正文：如果连接了 `main_text_input`，就使用输入端口内容；
  否则使用 `text_content`
- 尾部：如果连接了 `footer_input`，就使用输入端口内容；
  否则使用 `footer_text`

**输出**:
- `content` (STRING): 最终写入 Markdown 文件的完整内容
- `save_path` (STRING): 保存后的相对路径

**使用示例**:
```
filename_prefix = "PromptNotes_%Y%-%m%-%d%"
subfolder = "Markdown"
header_text = "# 本次生成记录"
before_main_separator = "newline"
before_main_newline_count = 2
text_content = "这里是正文内容"
after_main_separator = "newline"
after_main_newline_count = 2
footer_text = "---\n保存完成"

输出：
content = "# 本次生成记录\n\n这里是正文内容\n\n---\n保存完成"
save_path = "Markdown/PromptNotes_2026-03-11_00001.md"
```

**适合什么时候用**:
- 保存提示词记录、参数说明、生成备注
- 把 `XAnyToString` 转出来的字符串写成 Markdown 文件
- 把多个字符串节点整理后输出成可阅读的文档
</details>

<details>
<summary><strong> XVideoSave </strong> | 🎬 视频保存</summary>

`♾️ Xz3r0/File-Processing`

视频保存节点，使用 FFmpeg 将图像序列保存为视频

**功能**:
- 支持容器格式下拉菜单（默认：`MP4`）
  - `MKV`: 优先兼容无损与音频合并场景
  - `MP4`: 优先兼容 ComfyUI 网页端工作流元数据读取
- H.265/HEVC 编码，yuv444p10le 像素格式
- FPS 从视频对象自动获取 (由官方的 CreateVideo 创建视频节点设置)
- 音频支持 (自动从视频对象获取)
- 自定义 CRF (质量参数 0-40，0 为无损)
- 编码预设选择 (ultrafast 到 veryslow，平衡编码速度和压缩效率)
- 支持自定义文件名和子文件夹
- 日期时间标识符替换 (%Y%, %m%, %d%, %H%, %M%, %S%)
- 路径安全防护 (防止路径遍历攻击)
- 自动添加序列号防止覆盖 (从 00001 开始)

**输入**:
- `video` (VIDEO): 视频对象 (包含图像序列、音频和帧率)
- `filename_prefix` (STRING): 文件名前缀 (默认：`ComfyUI_%Y%-%m%-%d%_%H%-%M%-%S%`)
- `subfolder` (STRING): 子文件夹名称 (默认：`Videos`)
- `crf` (INT): 质量参数 (默认：`0`，范围 0-40，0 为无损，40 为最差质量)
- `preset` (STRING): 编码预设 (默认：`medium`，可选：ultrafast, superfast, veryfast, faster, fast, medium, slow, slower, veryslow)
- `container` (STRING): 容器格式 (默认：`MP4`，可选：MKV, MP4)

**输出**:
- 视频预览 (显示保存的视频)

**FFmpeg 参数**:
- vcodec: libx265 (H.265/HEVC 编码)
- pix_fmt: yuv444p10le (10 位 YUV 4:4:4 采样)
- crf: 可配置 (0=无损，40=最差质量)
- preset: 可配置 (ultrafast 到 veryslow)
- 容器格式：MKV 或 MP4（默认：MP4）
</details>

<details>
<summary><strong> XWorkflowSave </strong> | 📄 JSON 工作流元数据保存</summary>

`♾️ Xz3r0/File-Processing`

工作流保存节点，将 ComfyUI 工作流保存为 JSON 文件（适配 `XMetadataWorkflow`），支持 3 种保存模式、自定义文件名和子文件夹

**功能**:
- 保存工作流到 ComfyUI 默认输出目录
- 支持 3 种 JSON 保存模式：`Auto`, `Native`, `Prompt+FullWorkflow`
- 支持自定义文件名和子文件夹
- 日期时间标识符替换 (%Y%, %m%, %d%, %H%, %M%, %S%)
- 路径安全防护 (防止路径遍历攻击)
- 自动添加序列号防止覆盖 (从 00001 开始)
- 仅支持单级子文件夹创建
- 保存工作流元数据 (prompt 和 workflow)
- 工作流信息字符串输出，可检查保存状态
- 兼容子图（嵌套图）（v2.6.0）：子图内的 XWorkflowSave 节点现在也能正常工作

**JSON 保存模式说明**:

| 模式 | 说明 | 优点 | 缺点 |
|-----|------|------|------|
| `Auto` (默认) | 自动模式，优先使用 `Prompt+FullWorkflow`，不可用时回退到 `Native` | 智能选择最佳模式 | 依赖网页扩展 |
| `Native` | 使用 ComfyUI 官方后端 API 获取原生工作流格式（与官方 SaveImage 节点保存的元数据一致） | 使用官方后端 API | 缺少一些节点的元数据 |
| `Prompt+FullWorkflow` (推荐) | 结合标准 API 的 prompt 字段和网页扩展的完整 workflow 数据 | 所有模式中最完整的工作流元数据 | 依赖网页扩展，非官方原生支持 |

**注意**: `Prompt+FullWorkflow` 模式依赖 `ComfyUI.Xz3r0.XWorkflowSave` 网页扩展和 `xworkflowsave_api` 自定义 API

**工作原理**:
1. `ComfyUI.Xz3r0.XWorkflowSave` 网页扩展从 ComfyUI 前端网页捕获完整工作流元数据
2. `xworkflowsave_api` 自定义 API 接收网页扩展传来的数据
3. `XWorkflowSave` 节点通过 API 获取数据并保存为 JSON 文件

**输入**:
- `anything` (ANY): 任意输入类型，用于工作流连接。此输入不处理数据，仅用于将节点链接到工作流中
- `filename_prefix` (STRING): 文件名前缀 (默认：`ComfyUI_%Y%-%m%-%d%_%H%-%M%-%S%`)
- `subfolder` (STRING): 子文件夹名称 (默认：`Workflows`)
- `save_mode` (下拉选择): JSON 保存模式 (默认：`Auto`，可选：Auto, Native, Prompt+FullWorkflow)

**隐藏输入**:
- `prompt` (PROMPT): 工作流提示词 (自动注入)
- `extra_pnginfo` (EXTRA_PNGINFO): 额外元数据 (自动注入)

**输出**:
- `workflow_info` (STRING): 工作流保存信息，显示保存模式和状态
</details>

---

`Workflow-Processing`

<details>
<summary><strong> XAnyGate10 </strong> | 🚦 10 路任意类型门控</summary>

`♾️ Xz3r0/Workflow-Processing`

10 路任意类型数据门控节点，每一路独立开关控制，并提供可自定义顺序的递归输出端口。

**这个节点是做什么的**:
- 替代使用繁琐的 ComfyUI 原生 `bypass`/`unbypass` 功能，通过开关按钮直接控制每一路数据是否输出
- 适合多路候选数据的优先级透传与分流控制，例如：控制参考图是否输出到 `XKleinRefConditioning`，或按递归顺序从多个提示词中输出第一个有效值

**功能**:
- 10 路任意类型的独立输入/输出端口
  - `input_1 ~ input_10`
  - `output_1 ~ output_10`
- 每一路都有独立开关按钮 `enable_1 ~ enable_10`，关闭时对应输出为空值 (`None`)
- 递归输出端口 `recursive_output`，开启后按 `recursive_order` 指定顺序返回第一个有效输出
  - 如果所有通道均无有效输出，递归输出为空值 (`None`)
- 可自定义 `recursive_order` 递归顺序
  - 格式为 `-` 分隔的数字列表，仅允许 `1~10`，不允许重复
  - 支持跳号（例如：`1-3-5-7-9`）和插队（例如：`5-9-3-7-1`）

**输入**:
- `input_1 ~ input_10` (ANY, 可选): 各路任意类型输入
- `enable_1 ~ enable_10` (BOOLEAN): 各路输出开关（默认：`Enabled`）
- `enable_recursive` (BOOLEAN): 递归输出开关（默认：`Enabled`）
- `recursive_order` (STRING): 递归顺序列表（默认：`1-2-3-4-5-6-7-8-9-10`）

**输出**:
- `output_1 ~ output_10` (ANY): 各路原始数据输出（关闭时为 `None`）
- `recursive_output` (ANY): 按递归顺序找到的第一个有效输出（全部无效时为 `None`）

**使用示例**:
```
# 示例: 控制参考图是否传递
input_1 = 参考图A, enable_1 = Enabled
input_2 = 参考图B, enable_2 = Disabled
recursive_order = "1-2"

output_1 = 参考图A
output_2 = None
recursive_output = 参考图A（第一个有效值）
```
</details>

<details>
<summary><strong> XAnyToString </strong> | 🔤 任意数据转字符串</summary>

`♾️ Xz3r0/Workflow-Processing`

任意数据转字符串节点，用来把上游传来的各种数据转换成字符串，
同时保留原始数据继续往下传。

**这个节点是做什么的**:
- 有些节点只接受字符串，但上游给你的可能是数字、布尔值，
  或者其他类型的数据
- 这个节点会帮你把那些数据直接转成字符串，方便接到保存文本、
  拼接文本、写入 Markdown 等节点上
- 同时它还会把原始数据原样透传出去，这样你不需要为了转换字符串
  而中断原本的数据流

**功能**:
- 接收任意类型输入
- 使用 Python 的 `str()` 规则转换为字符串
- 同时输出原始输入数据
- 新增 预览输出的字符串功能（v2.6.0）：节点界面上直接显示转换后的文本内容
- 上游接的是列表输出时，节点面板按 [序号] 把每一条都显示出来，一眼看出共有几项
- 完整显示 开关：开启后节点面板显示完整内容，张量、数组这类数据会把每个元素都打印出来，不再用 `...` 省略中间部分（只管界面显示），默认关闭
- 完整输出（字符串） 开关：开启后 STRING 输出端口和 xdata 内容为完整文本，下游节点拿到完整内容（不影响面板显示），默认关闭
- 适合在工作流里做“数据转文本”的中转

**输入**:
- `anything` (ANY): 任意输入数据

**输出**:
- `anything` (ANY): 原始输入数据，原样透传
- `string` (STRING): 转换后的字符串结果
- `xdata_string` (xdata_string): 字符串 xdata 协议输出，可链接 `XDataSave` 节点的 `xdata_input` 端口将转换后的字符串内容保存到数据库

**使用示例**:
```
输入：
anything = 123

输出：
anything = 123
string = "123"
```

**适合什么时候用**:
- 把数字转成字符串后拿去保存到文本文件
- 把上游节点结果转成字符串后接到 `XStringGroup`
- 把任意数据转成字符串后接到 `XMarkdownSave`
- 把转换结果通过 `xdata_string` 接到 `XDataSave` 保存到历史数据库
</details>

<details>
<summary><strong> XAudioProcess </strong> | 🎛️ 音频处理</summary>

`♾️ Xz3r0/Workflow-Processing`

音频处理节点，提取自 `XAudioSave` 节点的音频处理功能。如果你只需要对音频做处理、不需要保存成音频文件，用这个节点就够了。

**这个节点是做什么的**:
- 在工作流里只想处理音频（比如把采样率转低、把音量调均匀）而不想保存文件时使用
- 一个节点可以只做单个处理环节，也可以选择「完整链」模式把多个处理步骤一次做完

**功能**:
- 处理模式下拉菜单（`mode`）
    - 单个效果模式：每次只做一个处理
    - 完整链模式：勾选下面的开关，把多个步骤一次组合执行
- 批量处理：一次处理一批多条音频（例如列表数据），每条分别处理后一起输出；输出前会检查这批音频长度是否一致，对不齐时会提示改成逐条处理
- 没有声音的音频自动跳过效果处理，原样返回（重采样照常执行，与有没有声音无关）
- 重采样（转换采样率）
    - 可选 44.1kHz / 48kHz / 96kHz / 192kHz
- 压缩（动态范围压缩）
    - 与 `XAudioSave` 相同的压缩预设：快速 / 平衡 / 缓慢
    - 可选自定义压缩比覆盖预设
- 标准化（LUFS 响度标准化）
    - 默认目标 -14.1 LUFS，可设置为 -70 禁用
- 限制峰值（True Peak）
    - 防止声音过载削波失真

**输入**:
- `audio` (AUDIO): 要处理的音频（包含波形和采样率）
- `mode` (下拉选择): 处理模式（单个效果或完整链）
- 完整链模式下各处理开关（默认均开启）：
    - `chain_resample` (BOOLEAN): 重采样
    - `chain_compress` (BOOLEAN): 压缩
    - `chain_normalize` (BOOLEAN): 标准化
    - `chain_limit` (BOOLEAN): 限制峰值

**输出**:
- `processed_audio` (AUDIO): 处理完成后的音频（透传给下游节点）

**适合什么时候用**:
- 把采样率过高的音频转成较低采样率再接入其他节点
- 把音量忽大忽小的音频标准化后再保存或播放
- 想用与 `XAudioSave` 一致的处理效果但不保存文件
</details>

<details>
<summary><strong> XController </strong> | 🎛️ 通用控制组件</summary>

`♾️ Xz3r0/Workflow-Processing`

通用控制组件节点，一个节点就能提供多种手动控制组件，通过下拉菜单切换：旋钮、横向滑块、竖向推子、开关、按压按钮、XY 坐标面板。

**这个节点是做什么的**:
- 在工作流里放一个「手动操控面板」，用鼠标拖动/点击就能改变输出值
- 适合用来实时调整参数（比如强度、数量、位置），不需要每次都打开数值输入框
- 一个节点 = 一种控件，按需切换，省去在工作流里摆一堆不同节点

**功能**:
- 控件类型下拉菜单（`control_type`）
    - 旋钮（Knob）
    - 横向滑块（Horizontal Fader）
    - 竖向推子（Vertical Fader）
    - 开关（Toggle）
    - 按压按钮（Button）
    - XY 坐标面板（XY Pad）
- 数值模式（`value_mode`）：控制 0-1 位置如何变成输出数值
    - 范围（Range）：在最小值和最大值之间输出
    - 步进（Steps）：按自定义数值列表跳档输出
    - 百分比（Percentage）：以基础值为基准按百分比偏移
- 每种控件都有对应的外观和参数设置（旋钮形状、开关样式、按钮模式、十字线/网格显示等）
- 设置区的折叠/展开状态随工作流保存，重新打开工作流时保持上次的样子（默认展开）
- 输出端口：`FLOAT` 数值、`INT` 整数、`BOOLEAN` 开关状态，XY 面板额外输出 `X` / `Y` 坐标

**输入**（按所选控件类型显示相应参数）:
- `control_type` (下拉选择): 控件类型
- `value_mode` (下拉选择): 数值输出模式
- `min` / `max` / `step` / `default_value` (FLOAT): 范围模式的数值范围、步进和默认值
- `steps` (STRING): 步进模式的数值列表
- `base_value` / `pct_min` / `pct_max` / `default_pct` (FLOAT): 百分比模式的基础值和偏移范围
- `default_state` (BOOLEAN): 开关的默认状态
- `x_min` / `x_max` / `y_min` / `y_max` (FLOAT): XY 面板的坐标范围

**输出**:
- `FLOAT` (FLOAT): 当前控件值（范围/百分比模式）
- `INT` (INT): 当前控件值（步进模式）
- `BOOLEAN` (BOOLEAN): 开关状态（开关控件）
- `X` / `Y` (FLOAT): XY 坐标（XY 面板）

**注意事项**:
- 该节点目前仍在开发完善中（WIP）
</details>

<details>
<summary><strong> XControlPanel </strong> | 🕹️ 控制面板</summary>

`♾️ Xz3r0/Workflow-Processing`

纯面板控制节点，提供手动激活的即时操作功能，无需输入输出端口。

**这个节点是做什么的**:
- 在工作流中放置一个控制面板，通过前端按钮手动触发 ComfyUI 级别的操作
- 当前提供：重启 ComfyUI、更换 ComfyUI 版本

**功能**:
- 重启 ComfyUI 按钮
    - 点击后 ComfyUI 服务会重新启动
    - 适合在长时间运行后刷新环境、清理累积的资源占用
    - 确认重启后画布中央弹出「正在重启 ComfyUI…」弹窗与转圈图标，显示已等待的秒数；重启完成或等待超时后弹窗切换为对应状态并提供「刷新网页」按钮（点一下即刷新，等同手动刷新）
- 更换 ComfyUI 版本
    - 显示当前使用的 ComfyUI 版本
    - 从 ComfyUI 官方 GitHub 仓库拉取正式版或开发版代码
    - 执行流程：拉取代码 → 当前 ComfyUI 的 Python 进程退出（只退它自己，不影响其它进程）→ 新命令行窗口安装依赖 → 依赖装好后自动启动 ComfyUI
- 纯前端面板交互，工作流执行时不产生任何输出
- 节点标记为 `not_idempotent`，每次执行都被视为有副作用

**输入**:
- 无

**输出**:
- 无

**注意事项**:
- 该节点不参与工作流数据流，仅作为控制面板使用
- 重启和切换版本操作会中断当前所有正在运行的任务
- 节点的所有功能均由前端按钮触发，后端仅提供 API 端点支持
</details>

<details>
<summary><strong> XDateTimeString </strong> | 📅 日期时间标识符字符串</summary>

`♾️ Xz3r0/Workflow-Processing`

日期时间字符串节点，生成包含日期时间标识符的格式化字符串

**功能**:
- 支持自定义格式模板
- 支持多种日期时间占位符 (%Y%, %m%, %d%, %H%, %M%, %S%)
- 支持添加前缀和后缀
- 实时生成当前日期时间字符串
- 用于链接给本身不支持日期标识符的节点作为文件名

**支持的占位符**:
- `%Y%` - 四位年份 (如：2026)
- `%m%` - 两位月份 (01-12)
- `%d%` - 两位日期 (01-31)
- `%H%` - 两位小时 (00-23)
- `%M%` - 两位分钟 (00-59)
- `%S%` - 两位秒数 (00-59)

**输入**:
- `prefix` (STRING): 前缀字符串，添加到日期时间之前
- `format_template` (STRING): 格式模板 (默认：`%Y%-%m%-%d%_%H%-%M%-%S%`)
- `suffix` (STRING): 后缀字符串，添加到日期时间之后

**输出**:
- `datetime_string` (STRING): 格式化后的日期时间字符串

**使用示例**:
```
prefix="Image_",
format_template="%Y%-%m%-%d%_%H%-%M%-%S%",
suffix="_v1"
输出："Image_2026-02-21_14-30-52_v1"
```
</details>

<details>
<summary><strong> XImageCompare </strong> | 🔍 图像/遮罩 A/B 对比</summary>

`♾️  Xz3r0/Workflow-Processing`

交互式 A/B 图像或遮罩对比节点，提供 4 种对比模式的预览。
图像和遮罩直通输出到下游节点，节点本身不对图像内容做任何处理。

**这个节点是做什么的**:
- 在工作流中想要直观对比两张生成图、两个遮罩、或同一张图处理前后的差异
- 不需要在工作流外使用其他图片查看工具就能在节点内交互式对比
- 输入和输出端口支持 IMAGE 和 MASK 类型
- 输入端口为可选，未连接时对应输出端口输出 `None`

**功能**:
- 4 种对比模式（工具栏按钮一键切换，状态持久化到工作流）:
- **滑动对比** (Slide): 分割线滑动
    - 鼠标左键点击画布任意位置立刻移动分割线到该处并进入拖拽模式
    - 可使用 切换方向按钮 来切换横向与纵向分割线
- **聚光对比** (Spotlight): 圆形聚光区域显示 B，其余区域显示 A
    - 聚光圈跟随鼠标指针实时移动
    - 鼠标离开画布时聚光圈消失
    - 圆形半径根据图像对角线自动计算范围（约 3%~60%）
- **混合对比** (Blend): 全局透明度叠加，A 为底图 B 以指定透明度覆盖
- **乒乓混合** (Ping-Pong Blend): 自动循环透明度动画
    - 4 种不同的循环曲线
        - 正弦（平滑，默认使用）
        - 缓出（两端保持时间略微加长，过程略微缩短）
        - 保持（两端保持时间加长，过程缩短）
        - 长保持（两端保持时间更长，过程更短）
    - 切换到此模式时自动启动，切换到其他模式自动停止
    - 速度可调（最慢约 8s/周期，最快约 0.5s）
- 工具栏参数滑块（分割位置/聚光半径/透明度/速度）
- 画布滚动 开关按钮
    - 开启时，鼠标指针在图像区域可以直接使用鼠标滚轮控制上方的数值滑块
    - 关闭时，鼠标滚轮正常缩放 ComfyUI 画布界面
    - 默认为：关闭
- A/B 分辨率显示与匹配指示:
- 工具栏显示 A 和 B 的分辨率（格式：`A: [Width × Height]` `B: [Width × Height]`）
- 中间彩色圆点：绿色 = 分辨率一致，红色 = 分辨率不一致
- 两张图分辨率不一致时以较小尺寸为基准对比
- 仅接入单张图片时不显示指示圆点
- 保存位置切换 (`save_to_output`):
- 关闭（默认）: 保存到 ComfyUI 临时缓存，重启可能丢失
- 开启: 保存到 `output/XImageCompare/` 持久存储
- 开启后只要文件不删除，重启浏览器或 ComfyUI 也能恢复显示
- 交换 A/B (`swap_ab`):
- 同时交换画布显示和输出端口的 A/B 顺序
- 状态持久化: 对比模式、参数值、图片信息随工作流保存和恢复
- 实时预览功能
    - 采样器节点在生成图片过程中显示的阶段性预览图也会在 XImageCompare 中实时显示
    - 让你在采样过程中就能第一时间对比 A/B 差异
- 自定义界面组件颜色跟随 ComfyUI 主题配色自动切换浅色/深色
- 中英文界面本地化，跟随 ComfyUI 语言设置
- 显示图像区域尺寸上限（v2.6.0）：放大视图时预览区域不再卡顿

**输入**:
- `image_a` (IMAGE/MASK, 可选): A 对比图像或遮罩
- `image_b` (IMAGE/MASK, 可选): B 对比图像或遮罩
- `save_to_output` (BOOLEAN): 保存位置切换（默认：`Temp Cache`，开启：`To Output (Persistent)`）
- `swap_ab` (BOOLEAN): 交换 A/B 显示和输出位置（默认：`A → A  B → B`）

**输出**:
- `A` (IMAGE/MASK): 直通输出 A（swap_ab 开启时输出 B）
- `B` (IMAGE/MASK): 直通输出 B（swap_ab 开启时输出 A）

**保存文件格式**:
- 格式: PNG
- 命名: `xcompare_{time}_a.png` / `xcompare_{time}_b.png`
- 路径: `output/XImageCompare/`（开启持久存储时）或 ComfyUI 临时缓存目录

**注意事项**:
- A 和 B 输入端口均为可选，可以只接一张图片进行预览
- 对比画布中两张图片以较小尺寸为基准，保证两张图都可完整显示
- 此节点的后端不缩放图像张量本身，仅用于保存对比预览图，透传的张量为原始数据

</details>

<details>
<summary><strong> XImagePreview </strong> | 🖼️ 图像/遮罩预览</summary>

`♾️ Xz3r0/Workflow-Processing`

图像/遮罩预览节点，基于官方预览功能实现。没有输入时可以独立执行，有输入时预览并原样透传。

**这个节点是做什么的**:
- 在工作流里找个地方查看图像或遮罩的预览效果
- 没有图像或遮罩数据输入时（空值 `None`）也可以正常执行，不会像 ComfyUI 原生的图像预览节点那样执行报错
- 有输入时预览并原样传给下游节点，不打断数据流

**功能**:
- 可选输入：图像（IMAGE）或遮罩（MASK）
- 图像使用图像预览，遮罩使用遮罩预览
- 无输入 / 空值时不报错
- 透传输出：输入是什么就输出什么
- 节点界面小巧，适合放进空间紧张的工作流

**输入**:
- `images` (IMAGE/MASK, 可选): 要预览的图像或遮罩

**输出**:
- `image_or_mask` (IMAGE/MASK): 透传输入，无输入时为 `None`
</details>

<details>
<summary><strong> XImageResize </strong> | 🔎 图像缩放</summary>

`♾️ Xz3r0/Workflow-Processing`

全自动图像缩放节点，支持智能图像缩放功能

**功能**:
- 自动识别横屏/竖屏/正方形
- 按长边或短边缩放（可切换）
- 按百万像素缩放（精确控制输出像素数）
- 按条件缩放（总是 / 仅图像大于目标时 / 仅图像小于目标时）
- 保持原始宽高比，永不变形
- 整除调整功能 - 使分辨率可被指定整数整除
- 分辨率偏移功能 - 在最终分辨率上添加偏移值
- 补边（Pad）功能：补到指定的画面比例，也可以手填画布宽高；选比例时画布会自动恰好容纳整张图，不会裁掉画面；补边颜色可自定义；关闭补边时不做任何校验，不影响原来的用法
- 补边遮罩输出：新补出来的那一圈是 1，原图是 0
- 补边的四项设置会一起写进「缩放设置」输出
- 支持批量图像处理（图片序列）
- 带进度条显示
- 支持多种插值算法（双线性/双三次/最近邻/区域/Lanczos）

**输入**:
- `images` (IMAGE): 输入图像张量
- `scale_mode` (下拉选择): 插值算法
  - `Nearest-exact`: 精确最近邻插值（速度最快）
  - `Bilinear`: 双线性插值（速度快，质量中等）
  - `Area`: 区域插值（适合缩小，质量好）
  - `Bicubic`: 双三次插值（速度中等，质量高）
  - `Lanczos`: Lanczos 插值（速度较慢，质量最高）
- `edge_mode` (下拉选择): 缩放基准
  - `Long`: 以长边为基准（横屏的宽，竖屏的高）
  - `Short`: 以短边为基准（横屏的高，竖屏的宽）
  - `Megapixels`: 以百万像素为基准（忽略 目标边长 `target_edge`）
  - `Scale Multiplier`: 以缩放倍率为基准（忽略 目标边长 `target_edge`）
  - `None`: 不缩放（保持原始尺寸，只做整除、偏移和补边）
  - `Width`: 按宽度
  - `Height`: 按高度
- `resize_condition` (下拉选择): 缩放触发条件
  - `Always`: 总是缩放
  - `Only if Larger`: 仅当图像大于目标时缩放
  - `Only if Smaller`: 仅当图像小于目标时缩放
- `target_edge` (INT): 目标边长（范围 64-8192，步进为 1，可精确设置）
- `megapixels` (FLOAT): 百万像素数（范围 0.1-100，默认 1.0，仅在 Megapixels 模式下使用）
- `scale_multiplier` (FLOAT): 缩放倍率（范围 0.1-10）
- `divisible` (INT): 整除数（默认：16，范围 1-128）
- `divisible_mode` (下拉选择): 取整方式（默认：Disabled）
  - `Disabled`: 禁用整除调整
  - `Nearest`: 取最接近的倍数
  - `Up`: 向上取整
  - `Down`: 向下取整
- `width_offset` (INT): 宽度偏移（范围 -128 到 128）
- `height_offset` (INT): 高度偏移（范围 -128 到 128）
- `resize_setting_in` (RESIZE_SETTING, 可选): 上游 `XImageResize` 节点传递来的缩放设置参数包，连接后可使用上游传递的所有缩放设置参数
- `use_passed_settings` (BOOLEAN): 是否使用上游传递的缩放设置参数（默认：`Enabled`，关闭后忽略上游传递，继续使用自身参数）
- `output_resize_settings` (BOOLEAN): 是否向下游继续传递缩放设置参数（默认：`Enabled`，关闭后 `resize_setting_out` 输出为空值 `None`）
- `skip_on_empty` (BOOLEAN): 无输入时跳过（v2.6.0 新增，默认：`Disabled`）
    - 开启后，没有连接输入图像时直接输出空值（`None`）而不是报错
    - 方便使用 Gate 门控节点搭建可选分支
    - 该开关可以随缩放设置链传递到下游 `XImageResize` 节点

**输出**:
- `Processed_Images` (IMAGE): 缩放后的图像
- `width` (INT): 输出分辨率宽度
- `height` (INT): 输出分辨率高度
- 补边遮罩（MASK）：新补出来的那一圈是 1，原图是 0
- `resize_setting_out` (RESIZE_SETTING): 向下游 `XImageResize` 节点传递的缩放设置参数包（当 `output_resize_settings` 关闭时输出为空值 `None`）

**使用示例**:
```
# 示例 1: 横屏图片按长边缩放
输入：1920x1080, edge_mode="Long", target_edge=1280
输出：1280x720

# 示例 2: 竖屏图片按长边缩放
输入：1080x1920, edge_mode="Long", target_edge=1280
输出：720x1280

# 示例 3: 按短边缩放
输入：1920x1080, edge_mode="Short", target_edge=720
输出：1280x720

# 示例 4: 百万像素模式（精确控制）
输入：1920x1080 (2.07MP), edge_mode="Megapixels", megapixels=1.0
输出：1334x750 (1.0MP)

# 示例 6: 带整除调整
输入：1920x1080, target_edge=1280, divisible=16, divisible_mode="Up"
输出：1280x720

# 示例 7: 带分辨率偏移（+1）
输入：1920x1080, target_edge=1280, width_offset=1, height_offset=1
输出：1281x721

# 示例 8: 倍率模式（放大 2 倍）
输入：1024x1024, edge_mode="Scale Multiplier", scale_multiplier=2.0
输出：2048x2048

# 示例 9: 条件缩放（仅当图像大于目标时）
输入：1024x768, edge_mode="Long", target_edge=1280, resize_condition="Only if Larger"
输出：1024x768（不按比例缩放；若启用整除或偏移，仍会继续应用）
```

**注意事项**:
- 节点自动保持原始宽高比，不会导致图像变形
- `edge_mode="Megapixels"` 或 `"Scale Multiplier"` 时 `target_edge` 参数被忽略
- `edge_mode="Scale Multiplier"` 时，使用 `scale_multiplier` 作为缩放倍率
- `resize_condition` 缩放条件仅作用于 `Long` / `Short` / `Megapixels` 长边/短边/百万像素 模式
- `edge_mode="Scale Multiplier"` 缩放倍率模式时会忽略 `resize_condition` 缩放条件
- 当条件不满足时，会跳过缩放，但整除与偏移仍会继续执行
- 整除调整在尺寸计算之后应用
- 分辨率偏移在整除调整之后应用
- `edge_mode="Megapixels"` 时必须设置 `megapixels > 0`
- `edge_mode="Scale Multiplier"` 时必须设置 `scale_multiplier > 0`
- 偏移值范围：-128 到 128，确保最终分辨率 ≥ 1
- `edge_mode="None"` 不缩放时，整除、偏移和补边照常执行
- 节点只处理图像缩放；如需处理遮罩，请使用官方的遮罩分离/合并相关节点组合工作流

**批处理限制说明**:
- 批处理按整批统一目标尺寸计算和缩放（与官方缩放节点风格一致）
</details>

<details>
<summary><strong> XKleinRefConditioning </strong> | 🧠 FLUX.2-klein 参考条件链路合并</summary>

`♾️ Xz3r0/Workflow-Processing`

FLUX.2-klein 工作流的参考条件链路节点，用来把多张参考图自动编码并同时追加到
正面条件与负面条件两条链路。

**这个节点是做什么的**:
- 你不需要为参考图手动重复搭建多组 `VAE Encode + ReferenceLatent` 了
- 只要把参考图接进来，节点会自动按顺序处理并追加到正负条件
- 适合需要在 文生图/单图编辑/多图编辑 模式来回切换的工作流场景，保持工作流结构便捷和稳定
- 没有输入参考图时正面和负面条件会直接透传，即文生图模式

**功能**:
- 支持 `image_1` 到 `image_4` 四个可选参考图输入
- 只处理实际连接的图片输入口
- 每张图编码一次，同时追加到正面与负面条件
- 没有接参考图时，正负条件原样透传
- 缺少正面或负面条件时抛出英文错误提示

**输入**:
- `positive_conditioning` (CONDITIONING): 正面条件输入
- `negative_conditioning` (CONDITIONING): 负面条件输入
- `vae` (VAE): 用于把参考图编码为 latent 的 VAE
- `image_1` (IMAGE, 可选): 参考图 1
- `image_2` (IMAGE, 可选): 参考图 2
- `image_3` (IMAGE, 可选): 参考图 3
- `image_4` (IMAGE, 可选): 参考图 4

**输出**:
- `positive_conditioning` (CONDITIONING): 已追加参考信息的正面条件
- `negative_conditioning` (CONDITIONING): 已追加参考信息的负面条件

**多图传递逻辑**:
1. 按顺序检查 `image_1 -> image_2 -> image_3 -> image_4`
2. 对每张已连接图片执行一次 VAE 编码
3. 将该图片的 latent 同时追加到正面和负面条件链
4. 重复直到所有已连接图片处理完成

**使用示例**:
```
输入:
positive_conditioning = P
negative_conditioning = N
image_1, image_3 已连接（image_2, image_4 未连接）

输出:
positive_out = P + ref(image_1) + ref(image_3)
negative_out = N + ref(image_1) + ref(image_3)
```
</details>

<details>
<summary><strong> XKleinRefListConditioning </strong> | 🧠 多参考图 Klein 条件</summary>

`♾️ Xz3r0/Workflow-Processing`

使用图像列表输入的 Klein 参考条件节点，把多张参考图转换为 FLUX.2-klein 的参考条件，并追加到正面和负面条件链。

**这个节点是做什么的**:
- 和 `XKleinRefConditioning` 类似，但输入的是「一组参考图」（列表形式），而不是单张图
- 适合一次给模型多张参考图来控制生成效果，比如多视角参考、多张风格参考
- 配合 `XListCreate` 可以把多个输入端口打包成参考图列表接进来

**功能**:
- 参考图列表（IMAGE 列表）按顺序处理
- 每张参考图编码为 FLUX.2-klein 参考 latent，依次加入条件链
- 图片批次会自动拆成单张处理
- 最多应用 50 张参考帧
- 不连接参考图列表时，条件链原样透传

**输入**:
- `positive_conditioning` (CONDITIONING): 正面条件
- `negative_conditioning` (CONDITIONING): 负面条件
- `vae` (VAE): 用于编码参考图的 VAE
- `image_list` (IMAGE 列表, 可选): 参考图列表，可连接 `XListCreate` 的列表输出或任意 IMAGE 列表

**输出**:
- `positive_conditioning` (CONDITIONING): 追加了参考条件后的正面条件
- `negative_conditioning` (CONDITIONING): 追加了参考条件后的负面条件
</details>

<details>
<summary><strong> XLinker </strong> | 🔗 数据透传</summary>

`♾️ Xz3r0/Workflow-Processing`

数据透传节点，与知名的 Set/Get 节点用法大致相同，但需要手动进行端口链接。提供笔记文本、标题同步、端口名称同步和连线显隐控制。

**这个节点是做什么的**:
- 在工作流中透传任意类型数据，同时保留用户自由笔记
- 与 Set/Get 节点的关键区别：XLinker 需要手动连接端口，避免自动连接方式的一些弊端
- 提供丰富的节点界面控制功能，帮助整理复杂工作流

**功能**:
- 一路任意类型数据透传输入输出端口
    - 当输入端口更改了数据类型，其对应的输出端口不会自动断开其连接线，而是出现警告效果（连接线变为黑白相间以及边缘红色闪烁）
- 多行文本输入框，用于用户自由笔记
- 标题同步 按钮
    - 启用时，自动将文本输入框内的内容作为节点的标题名称
    - 默认为：关闭
    - 按钮状态保存在工作流中
- 端口名称同步 按钮
    - 启用时，自动将文本输入框内的内容作为节点的输入和输出端口名称
    - 默认为：关闭
    - 按钮状态保存在工作流中
- 隐藏端口连接线 按钮（4 态切换）
    - 不隐藏（默认）
    - 仅隐藏 接收端口（左）连接线
    - 仅隐藏 输出端口（右）连接线
    - 全部隐藏
    - 按钮状态保存在工作流中
- 连接线高亮 按钮
    - 连接线变为 5 段彩色
    - 默认为：关闭
    - 按钮状态不会保存（彩色效果会增加页面性能消耗，这是用来找问题的临时效果功能）

**输入**:
- `any_input` (ANY, 可选): 任意类型输入数据，透传到输出
- `note_text` (STRING, 多行): 自由笔记文本，不参与计算
- `type_warning` (BOOLEAN): 类型不兼容警告（v2.6.0 新增，默认：`Enabled`）
    - 关闭后隐藏连接线的类型警告效果（黑白相间 + 红色闪烁）

**输出**:
- `any_output` (ANY): 透传输出，数据类型与输入保持一致

**其他功能（v2.6.0 新增）**:
- 端口右键菜单转换
    - 在任意节点的已有连接的输入或输出端口上点击右键，弹出列表中选择对应选项
    - 可以把该端口的连接一键转换为 XLinker 节点进行中继

**使用示例**:
```
# 基础透传
any_input = 上游图片, note_text = "这是参考图 A"
any_output = 上游图片（透传不变）

# 标题同步：启用后，note_text 内容自动成为节点标题
# 端口名同步：启用后，note_text 内容自动成为输入输出端口名称
```
</details>

<details>
<summary><strong> XListCreate </strong> | 📋 数据列表生成</summary>

`♾️ Xz3r0/Workflow-Processing`

数据列表生成节点，把多个已连接的输入打包成一条紧凑列表，空端口自动跳过。

**这个节点是做什么的**:
- 把多路数据收成「一条列表」往下传，方便后续统一批量处理（比如一批图片一起缩放）
- 只打包已连接的内容，空端口自动跳过，不会塞入空值
- 与 `XListPull` 搭配可以把列表拆回独立端口，与 `XListRestore` 搭配可以还原位置

**功能**:
- 输入端口可动态增减（最多 50 个），连接多少就有多少
- 输出紧凑列表：只包含已连接的值，按端口顺序排列
- 输出数量：列表中元素的个数
- 输出位置记录（slot_map）：记录每个元素原本来自哪个端口，供 `XListRestore` 还原位置
- 配合 `XListPull` 使用，把数量输出接到它的数量端口即可自动展开输出端口

**输入**:
- `input1 ~ input50` (ANY, 动态增减): 要打包进列表的数据，空端口自动跳过

**输出**:
- `list` (ANY 列表): 紧凑列表，只含已连接的值，顺序与端口顺序一致
- `count` (INT): 列表中的元素个数
- `slot_map` (位置记录): 每个元素原本来自哪个端口（仅供 `XListRestore` 使用）

**注意**:
- 每个输入端口应连接单个值；如果某个端口接入了多值列表，位置还原（`XListRestore`）无法把多个元素放回同一个端口，计划还原位置时请把列表拆成单值接入
</details>

<details>
<summary><strong> XListPull </strong> | 🎏 数据列表拉取</summary>

`♾️ Xz3r0/Workflow-Processing`

数据列表拉取节点，把一条列表拆成一个个独立的输出端口——每个元素都有自己的端口（数据 1、数据 2……）。

**这个节点是做什么的**:
- 把 `XListCreate` 打包的列表重新拆回独立端口，方便把列表里的每个元素分别接给不同的下游节点
- 接上列表后，用数量值决定显示多少个输出端口

**功能**:
- 输出端口动态展开：数量值是多少就显示多少个端口（最多 50 个）
- 数量可以通过两种方式提供：
    - 手动在数量输入框里填（始终可见）
    - 连接数量端口自动控制（连接后覆盖手动输入），推荐直接接 `XListCreate` 的数量输出
- 每个元素有自己独立的端口，互不干扰

**输入**:
- `list_input` (ANY 列表): 要拆分的列表，接 `XListCreate` 的列表输出或其他任意列表
- `count_display` (INT): 手动设置显示多少个输出端口（默认 1，范围 1-50）
- `count` (INT, 可连接): 从上游自动控制端口数量，连接后优先于手动输入

**输出**:
- `Data 1 ~ Data 50` (ANY): 列表中的各个元素（只在数量 >= 序号时有效）
</details>

<details>
<summary><strong> XListRestore </strong> | ♻️ 数据列表还原</summary>

`♾️ Xz3r0/Workflow-Processing`

数据列表槽位还原节点，把批量处理后的列表元素放回原来的位置。

**这个节点是做什么的**:
- 批量处理流程的最后一步「归位」：先用 `XListCreate` 把只接通的输入压缩成紧凑列表，批量处理完成后，再由本节点按位置记录把每个元素还原回原来的端口位置
- 没有被占用的位置自动变成空值（`None`），下游按位置读取的节点始终对齐，不会错位

**功能**:
- 按位置记录（slot_map）把列表元素还原到原来的端口位置
- 输出带空位的列表：空位为 `None`
- 输出总槽位数（包括空位），可接 `XListPull` / `XListToPipe` 展开端口

**使用示例**:
- A: `XListCreate` 图像数据列表 → B: `XImageResize` 缩放后的图像数据列表 → C: `XListRestore`，再把 A 的位置记录端口连接到 C 的位置记录端口，缩放后的图片就能放回各自原来的位置

**输入**:
- `list_input` (ANY 列表): 要还原的紧凑列表，通常是批量处理节点（如 `XImageResize`）的输出
- `slot_map` (位置记录): `XListCreate` 保存的位置记录（每个元素原本在哪个端口）

**输出**:
- `list` (ANY 列表): 还原后的列表，元素回到原位置，空位为 `None`
- `count` (INT): 总槽位数（包括空位）
</details>

<details>
<summary><strong> XListToPipe </strong> | 📦 列表转管道束</summary>

`♾️ Xz3r0/Workflow-Processing`

列表转管道束节点，把列表装进 XPipe 数据束（数据束 = 一次打包传一整组数据+名字的容器），让它能接入 XPipe 家族节点继续传递。

**这个节点是做什么的**:
- 列表数据属于「一条线传一组数据」的形态，XPipe 数据束是另一种形态；这个节点负责把列表装进数据束
- 列表元素依次填入第 1..N 个端口位置（最多 50 个），没填的位置保持为空（`None`）
- 数量输入决定数据束有多少个端口位置

**功能**:
- 把列表转成合法的 XPipe 数据束
- 数量可以通过两种方式提供：
    - 手动在数量输入框里填
    - 连接数量端口自动控制（连接后优先），推荐直接接 `XListCreate` / `XListRestore` 的数量输出
- 名称输入端口：接收 `XMediaListGet` 节点的图片名称、视频名称、音频名称输出，把文件名随数据束传递
- 不连接列表也可以生成一个空数据束

**输入**:
- `list_input` (ANY 列表, 可选): 要装进数据束的列表，接 `XListCreate` 的列表输出或其他任意列表
- 名称 输入端口（可选）：接收 `XMediaListGet` 的图片名称、视频名称、音频名称输出
- `count_display` (INT): 手动设置数据束槽位数（默认 1，范围 1-50）
- `count` (INT, 可连接): 从上游自动控制槽位数，连接后优先于手动输入

**输出**:
- `xpipe_out` (xpipe): 装好列表元素的数据束（第 1..N 槽位，空位为 `None`），可接入 `XPipe` / `XPipeGate` 等节点
</details>

<details>
<summary><strong> XMath </strong> | 🔢 数学运算</summary>

`♾️ Xz3r0/Workflow-Processing`

基础数学运算节点，支持双输出格式 (整数 + 浮点数)

**功能**: 加法、减法、乘法、除法、幂运算、取模、最大值、最小值
- 支持输入端口和基础值两种输入方式
- 可独立切换 A 和 B 的输入来源
- 支持 A 和 B 值交换功能
- 自动处理除零和溢出等边界情况

**输入**:
- `input_a` (INT/FLOAT): 输入数值 A (接收上游节点，可选)
- `input_b` (INT/FLOAT): 输入数值 B (接收上游节点，可选)
- `basic_a` (FLOAT): 基础数值 A (默认值)
- `basic_b` (FLOAT): 基础数值 B (默认值)
- `operation`: 运算方式 (下拉选择)
- `use_input_a` (BOOLEAN): 是否使用输入端口数值 A
- `use_input_b` (BOOLEAN): 是否使用输入端口数值 B
- `swap_ab` (BOOLEAN): 是否交换 A 和 B 的值

**优先级逻辑**:
- 如果 `use_input_a` 为 True，使用 `input_a` (如果未连接到其他节点则回退到 `basic_a`
- 如果 `use_input_b` 为 True，使用 `input_b` (如果未连接到其他节点则回退到 `basic_b`

**输出**:
- `int_result` (INT): 整数结果 (截断小数)
- `float_result` (FLOAT): 浮点数结果 (精确值)
</details>

<details>
<summary><strong> XMemoryCleanup </strong> | 🧹 内存/显存清理</summary>

`♾️ Xz3r0/Workflow-Processing`

内存与显存资源占用清理节点，提供三种可选清理动作，可独立执行或接入工作流透传数据。

**这个节点是做什么的**:
- 在工作流的指定位置手动触发 Python 级别的资源清理
- 支持清理内存（Python GC）、清理节点模型占用（卸载已加载模型）和清理显存缓存
- 由于使用 Python 提供的清理方式（相对安全），在工作流执行过程中可能无法完全清理所有占用

**功能**:
- 三种清理动作，均由独立开关按钮控制，默认全部关闭
  - `cleanup_memory`: 执行 Python 垃圾回收（`gc.collect`）
  - `cleanup_node_usage`: 卸载已加载模型并运行模型清理（通常为最大占用项）
  - `cleanup_vram`: 清空设备缓存（`soft_empty_cache`）
- 手动清理按钮（前端交互，与 `ComfyUI-Manager` 的手动清理按钮等效）
    - 清理所有模型
    - 清理工作流节点结果缓存
    - 清理所有模型 + 清理工作流节点结果缓存
- 可选数据透传输入/输出端口（MatchType，自动保持类型一致）
- 可独立执行（不需要任何输入）

**输入**:
- `anything` (ANY, 可选): 透传输入，不处理数据，仅用于工作流连接
- `cleanup_memory` (BOOLEAN): 执行 Python GC（默认：`Disabled`）
- `cleanup_node_usage` (BOOLEAN): 卸载模型（默认：`Disabled`）
- `cleanup_vram` (BOOLEAN): 清理显存缓存（默认：`Disabled`）

**输出**:
- `anything` (ANY): 原始输入数据，原样透传
</details>

<details>
<summary><strong> XPipe </strong> | 🎛️ 高级数据管道束</summary>

`♾️ Xz3r0/Workflow-Processing`

高级数据管道束节点，可能是 ComfyUI 目前（相对）最复杂的管道束节点。将最多 50 路任意类型数据与名称打包成一根管道束线传输，同时保留独立输入输出端口。

**这个节点是做什么的**:
- 与经典的管道束节点用法大致相同，通过一根管道束线在 XPipe 节点之间传递全部数据组
- 适合复杂工作流中的数据归集与分发，减少连接线杂乱
- 支持多个 XPipe 节点的管道束集合到单个 XPipe 节点进行分发

**功能**:
- 管道束端口
    - `xpipe_in`（接收）和 `xpipe_out`（发送）管道束端口
    - 用于 XPipe 节点之间相互连接传递全部 50 路数据与名称
- 50 个动态增减（视觉）的数据透传输入输出端口（v2.6.0：从 20 路升级到 50 路）
    - 端口在连接时端口名称自动命名：通过连接线进行连接时，自动同步为所连接的上游节点端口名称
    - 支持连接 `xpipe_in`，以实现多个 XPipe 节点的管道束集合到单个 XPipe 节点进行分发
    - 当输入端口更改了数据类型，其对应的输出端口不会自动断开其连接线，而是出现警告效果（连接线变为黑白相间以及边缘红色闪烁）
- 50 个数据透传端口对应的名称输入栏
    - 端口名称会自动同步对应的输入栏内容
    - 输入栏手动输入的内容优先级高于自动命名
    - 清空输入栏内容会退回自动命名
- 隐藏管道束端口连接线 按钮（4 态切换）
    - 不隐藏（默认）
    - 仅隐藏 xpipe_in 端口（左）连接线
    - 仅隐藏 xpipe_out 端口（右）连接线
    - 全部隐藏
    - 按钮状态保存在工作流中
- 隐藏 50 个端口连接线 按钮（4 态切换）
    - 不隐藏（默认）
    - 仅隐藏 接收端口（左）连接线
    - 仅隐藏 输出端口（右）连接线
    - 全部隐藏
    - 按钮状态保存在工作流中
- 刷新 按钮
    - 如果上游节点端口名称在已连接端口后进行了修改导致名称不一致，可以使用刷新按钮进行手动同步
- 类型不兼容警告 开关（v2.6.0 新增）
    - 关闭后隐藏连接线的类型警告效果（黑白相间 + 红色闪烁）
    - 默认为：开启
- 端口名称相关的自定义界面组件已改为 ComfyUI 原生控件（v2.6.0）
    - 因为动态端口和端口名称功能非常复杂并且 ComfyUI 的前端界面本身限制较多导致容易出现 Bug，继而使用原生控件来尽量减少节点界面 Bug 的出现

**合并语义**:
- 单独输入覆盖管道束：某槽位连接了单独输入时使用该输入值，否则回退到管道束中的同槽位值

**输入**:
- `xpipe_in` (xpipe, 可选): 上游 XPipe 管道束输入
- `value_1 ~ value_50` (ANY, 可选): 50 路任意类型数据输入
- `type_warning` (BOOLEAN): 类型不兼容警告（默认：`Enabled`）
- `port_names` (STRING, 隐藏): 序列化的 JSON 名称表，由前端命名面板管理

**输出**:
- `xpipe_out` (xpipe): 下游 XPipe 管道束输出（包含全部 50 路数据与名称）
- `value_1 ~ value_50` (ANY): 50 路透传输出（优先独立输入，回退管道束同槽位值）

**注意事项**:
- 端口名称相关的界面组件已改为 ComfyUI 原生控件，尽量减少节点界面 Bug 的出现
</details>

<details>
<summary><strong> XPipeGate </strong> | 🚦 管道束门控</summary>

`♾️ Xz3r0/Workflow-Processing`

管道束门控节点，最多 50 路通道的开关面板，每路可以独立启用或关闭。

**这个节点是做什么的**:
- 在数据束流动的中间放一个「开关面板」，需要哪路输出就开哪路，不需要就关掉
- 每路的值可以来自接入的 XPipe 数据束，也可以来自它自己的直连输入
- 关闭的通道不输出（`None`），也不会触发上游计算

**功能**:
- 最多 50 路通道，每路独立开关（默认全部开启）
- 每路取值优先级：直连输入 > 数据束同槽位
- 不连接数据束时也可以直接使用直连输入
- 即使没有接入数据束，输出端也始终输出一个合法的数据束
- 类型不兼容警告 开关
    - 通道输出连接到不兼容的输入类型时显示视觉警告
    - 默认为：开启
- 前端可动态收缩显示通道数量

**输入**:
- `xpipe_in` (xpipe, 可选): 上游 XPipe 数据束
- `input_1 ~ input_50` (ANY, 可选): 各路直连输入
- `enable_1 ~ enable_50` (BOOLEAN): 各路开关（默认：`Enabled`）
- `type_warning` (BOOLEAN): 类型不兼容警告（默认：`Enabled`）

**输出**:
- `xpipe_out` (xpipe): 包含所有开启通道值的数据束
- `output_1 ~ output_50` (ANY): 各路输出（关闭或空时为 `None`）
</details>

<details>
<summary><strong> XPipeRecursive </strong> | 🔁 管道束递归取数</summary>

`♾️ Xz3r0/Workflow-Processing`

管道束递归节点，按你自定义的取数顺序扫描 XPipe 数据束，返回第一个找到的值。

**这个节点是做什么的**:
- 从一个数据束里按「优先级」挑值：你指定先看哪个槽位、再看哪个槽位，先扫到有值就返回它
- 适合多路候选数据按优先级取值的场景，比如「有 A 用 A，没有就用 B，再没有就用 C」

**功能**:
- 取数顺序用 `-` 分隔的端口序号写，例如 `1-3-5`（先看槽位 1，再看 3，再看 5）或 `50-1-2`（从槽位 50 开始倒着看）
- 顺序仅允许 1~50 的槽位号，不允许重复
- 空字符串视为空 开关
    - 开启后，把完全为空的字符串也当成空值继续往后找
    - 默认为：关闭
- 全部槽位都无值时输出 `None`

**输入**:
- `xpipe_in` (xpipe): 要扫描的 XPipe 数据束
- `empty_string_as_none` (BOOLEAN): 空字符串视为空值继续扫描（默认：`Disabled`）
- `recursive_order` (STRING): 取数顺序，`-` 分隔的槽位号（默认：`1-2-3-...`）

**输出**:
- `recursive_output` (ANY): 按指定顺序找到的第一个非空值（全部为空时为 `None`）
</details>

<details>
<summary><strong> XPrimitiveCombo </strong> | 🔗 下拉选择桥接</summary>

`♾️ Xz3r0/Workflow-Processing`

下拉选择桥接节点，把下拉选择框的选中值直接作为文本输出。

**这个节点是做什么的**:
- 在画布上放一个「手动下拉选择」，选中的选项既会同步给目标节点的下拉框，也会作为文字输出传给下游节点
- 适合在想把选项通过字符串进行保存或传递给其他节点的情况下使用，比如用下拉框切换提示词片段、模式名称

**功能**:
- 自带下拉选择框，选中值双向同步
- COMBO 输出端口：连接到目标节点的下拉选择框控件上，选择会同步到目标控件
- STRING 输出端口：把选中值作为文字传给下游节点

**输入**:
- `combo_string` (STRING, 隐藏): 当前选中值（由前端扩展管理）

**输出**:
- `COMBO` (通配): 连接到目标节点的下拉选择框控件，传递选中值
- `STRING` (STRING): 当前选中值作为文本
</details>

<details>
<summary><strong> XResolution </strong> | 📐 分辨率设置</summary>

`♾️ Xz3r0/Workflow-Processing`

分辨率设置节点，提供标准分辨率预设、自定义缩放和整除调整功能

**功能**:
- 尺寸模式 下拉：决定分辨率的计算方式
    - `Resolution`：直接给宽高
    - `Megapixels`：画面比例 + 总像素数
    - `Width only`：只填宽度，高度按比例算
    - `Height only`：只填高度，宽度按比例算
- 画面比例 下拉：决定宽高比例来源
    - `Custom` 自定义：手填 宽 : 高
    - `From image` 从图像：用所接图像的比例
    - 默认：1:1
- 标准分辨率预设 (16:9, 4:3, 1:1, 16:10, 21:9 等)
- 倍率缩放功能
- 宽高互换功能
- 整除调整功能 - 使分辨率可被指定整数整除（常用值：8、16、32、64）
- 分辨率偏移功能 - 在最终分辨率上添加偏移值（范围：-128 到 128）
- 参数验证 (最小 1×1)

**输入**:
- `preset` (下拉选择): 预设分辨率
- `width` (INT): 自定义宽度（仅在 preset 为 Custom 且未连接 `image_or_mask` 时生效）
- `height` (INT): 自定义高度（仅在 preset 为 Custom 且未连接 `image_or_mask` 时生效）
- `scale` (FLOAT): 缩放倍率
- `swap` (BOOLEAN): 是否交换宽高
- `divisible` (INT): 整除数（默认：16，范围 1-128）
- `divisible_mode` (下拉选择): 取整方式（默认：Disabled）
  - `Disabled`: 禁用整除调整
  - `Nearest`: 取最接近的倍数
  - `Up`: 向上取整
  - `Down`: 向下取整
- `width_offset` (INT): 宽度偏移（默认：0，范围 -128 到 128）
- `height_offset` (INT): 高度偏移（默认：0，范围 -128 到 128）
- `image_or_mask` (IMAGE/MASK, 可选): 图像或遮罩输入，连接后优先使用其分辨率作为基础宽高，优先级高于预设和自定义宽高

**取整方式说明**:
- `Disabled` - 禁用整除调整功能（默认）
- `Nearest` - 取最接近的倍数（余数 ≤ 除数 /2 时向下，否则向上）
- `Up` - 向上取整到下一个倍数
- `Down` - 向下取整到上一个倍数

**输出**:
- `width` (INT): 最终宽度
- `height` (INT): 最终高度

**使用示例**:
```
# 示例 1: 基础使用
preset="1920×1080 (16:9)", scale=1, swap=False
输出：width=1920, height=1080

# 示例 2: 启用整除调整（向上取整到 16 的倍数）
preset="1920×1080 (16:9)", divisible=16, divisible_mode="Up"
输出：width=1920, height=1088 (1080→1088)

# 示例 3: 禁用整除调整
preset="1920×1080 (16:9)", divisible=16, divisible_mode="Disabled"
输出：width=1920, height=1080 (保持原样)

# 示例 4: 带分辨率偏移（+1）
preset="1920×1080 (16:9)", width_offset=1, height_offset=1
输出：width=1921, height=1081

# 示例 5: 带分辨率偏移（-1）
preset="1024×1024 (1:1)", width_offset=-1, height_offset=-1
输出：width=1023, height=1023

# 示例 6: 整除调整 + 分辨率偏移
preset="1920×1080 (16:9)", divisible=16, divisible_mode="Up", width_offset=1, height_offset=1
输出：width=1921, height=1089 (1920x1088 + 偏移)
```
</details>

<details>
<summary><strong> XSeed </strong> | 🎲 种子值生成</summary>

`♾️ Xz3r0/Workflow-Processing`

种子值生成节点，使用自定义种子控件管理种子值，并提供位数截断功能，以及 `xdata_seed` 协议输出端口用于接入数据保存流程。

**功能**（v2.6.0 重写）:
- 种子值改为自定义控件管理：
    - 随机生成按钮
    - 手动输入种子值
    - 执行时随机 开关（每次执行自动使用新随机值）
    - 使用上次执行的种子 按钮（一键恢复上一次实际使用的种子）
- 数值位数上限截断（默认 10 位数值，超过时取低位截断）
- `xdata_seed` 输出端口，可链接 `XDataSave` 节点的 `xdata_input` 端口将种子值保存到历史数据库

**输入**:
- `digits` (INT): 位数上限（1 到 20，默认 10）
- `random_on_execute` (BOOLEAN): 执行时随机（默认：`Disabled`）

**输出**:
- `seed_int` (INT): 经过截断处理的最终种子整数
- `xdata_seed` (xdata_seed): 种子 xdata 协议输出，可链接 `XDataSave` 保存到数据库
</details>

<details>
<summary><strong> XStringGroup </strong> | 🔗 字符串组合</summary>

`♾️ Xz3r0/Workflow-Processing`

字符串组合节点，支持多行输入和自定义分隔符

**功能**:
- 支持最多 5 个多行字符串输入
- 每个字符串之间可选择不同的分隔方式 (无、换行、空格、逗号、逗号 + 空格、句号、句号 + 空格)
- 输出组合后的完整字符串
- 支持选择单个字符串输出 (1-5)
- 支持每个字符串的原始输出
- 空值兼容（v2.6.0）：输入端口收到空值（`None`）时按空字符串处理，兼容上游节点关闭输出后的情况
- 空内容输出 None 开关（v2.6.0 新增）
    - 开启时，字符串为空输出空值（`None`）；关闭时输出空字符串
    - 默认为：开启

**输入**:
- `select_string` (下拉选择): 选择要输出的字符串编号 (1-5)
- `none_on_empty` (BOOLEAN): 空内容输出 None（默认：`Enabled`）
- `string_1` (STRING, 多行): 第一个字符串
- `separation_method_1_2` (下拉选择): 字符串 1 和 2 之间的分隔方式
- `string_2` (STRING, 多行): 第二个字符串
- `separation_method_2_3` (下拉选择): 字符串 2 和 3 之间的分隔方式
- `string_3` (STRING, 多行): 第三个字符串
- `separation_method_3_4` (下拉选择): 字符串 3 和 4 之间的分隔方式
- `string_4` (STRING, 多行): 第四个字符串
- `separation_method_4_5` (下拉选择): 字符串 4 和 5 之间的分隔方式
- `string_5` (STRING, 多行): 第五个字符串

**分隔方式选项**:
- `none`: 无分隔
- `newline`: 换行符 (`\n`)
- `space`: 空格 (` `)
- `comma`: 逗号 (`,`)
- `comma_space`: 逗号 + 空格 (`, `)
- `period`: 句号 (`.`)
- `period_space`: 句号 + 空格 (`. `)

**输出**:
- `total_string` (STRING): 组合后的完整字符串 (带有分隔方式)
- `selected_string` (STRING): 由选择字符串栏所选择的输出
- `string_1` (STRING): 字符串 1 的原始输出
- `string_2` (STRING): 字符串 2 的原始输出
- `string_3` (STRING): 字符串 3 的原始输出
- `string_4` (STRING): 字符串 4 的原始输出
- `string_5` (STRING): 字符串 5 的原始输出

**使用场景**:
- 构建复杂提示词组合
- 生成多行文本描述
- 创建带格式化的文本输出
- 工作流中的文本处理和组合
</details>

<details>
<summary><strong> XStringWrap </strong> | 🎀 自动分隔包装字符串</summary>

`♾️ Xz3r0/Workflow-Processing`

自动带前后分隔符的单字符串节点，仅当文本有内容时才会应用分隔符，适合将上游传入的 Lora 触发词包装后输出。

**这个节点是做什么的**:
- 对输入文本按照所选分隔方式自动添加前缀和/或后缀分隔符
- 仅在文本有内容时才应用分隔符；文本为空时输出空字符串，分隔符不会添加
- 适合在工作流中接收 `XLoraGet` 的触发词输出后自动加上分隔，再接入提示词组合节点

**功能**:
- 前后分隔符与 `XStringGroup` 的分隔方式一致
  - 可选：`none`、`newline`、`space`、`comma`、`comma_space`、`period`、`period_space`
- 分隔生效模式：
  - `both`: 前后都生效
  - `prefix_only`: 仅前分隔生效
  - `suffix_only`: 仅后分隔生效
- 节点开关（`enabled`）：关闭时输出空值（`None`）（v2.6.0：从输出空字符串改为输出 None）
- 空内容输出 None 开关（v2.6.0 新增）
    - 开启时，文本为空输出空值（`None`）；关闭时输出空字符串
    - 默认为：开启

**输入**:
- `enabled` (BOOLEAN): 节点开关（默认：`Enabled`，关闭时输出 `None`）
- `none_on_empty` (BOOLEAN): 空内容输出 None（默认：`Enabled`）
- `apply_mode` (下拉选择): 分隔生效模式（默认：`both`）
- `prefix_separator` (下拉选择): 前分隔方式（默认：`none`）
- `text` (STRING, 多行): 要包装的主文本
- `suffix_separator` (下拉选择): 后分隔方式（默认：`none`）

**输出**:
- `wrapped_text` (STRING): 包装后的字符串结果

**使用示例**:
```
text = "masterpiece, best quality"
apply_mode = "both"
prefix_separator = "comma_space"
suffix_separator = "comma_space"

输出：", masterpiece, best quality, "
（文本为空时输出 None，不添加分隔符）
```
</details>

---

`♾️ Xz3r0/XDataHub`

<details>
<summary><strong> XAudioGet </strong> | 🎵 音频数据接收</summary>

`♾️ Xz3r0/XDataHub`

与 XDataHub 配套的音频数据接收节点，接收从 XDataHub 发送的音频文件并输出为 AUDIO 类型。

**功能**:
- 支持 XDataHub 的 2 种数据发送方式接收音频数据
- 音频波形进度条
    - 可以点击波形任意位置进行播放
- 循环播放 开关按钮
- 音量增强功能（锁定按钮）
    - 可超过 100% 音量
- 在节点前端显示音频播放器和文件名
- 使用节点 ID 和颜色作为唯一性区分
- 清空已接收数据按钮
- 前端组件的中英文本地化显示基于 ComfyUI 的界面语言选择
    - 提供 中文 和 英文 本地化
        - 简体中文 和 繁体中文 显示为中文本地化
        - 其他语言显示为英文本地化

**输出**:
- `audio` (AUDIO): 从 XDataHub 接收并解码的音频对象
</details>

<details>
<summary><strong> XDataSave </strong> | 💾 文本历史数据保存</summary>

`♾️ Xz3r0/XDataHub`

接收 `xdata_seed` 或 `xdata_string` 类型数据并保存到本地 SQLite 数据库文件，可在 XDataHub 的历史标签页中查看。

**这个节点是做什么的**:
- 配合 `XSeed`（`xdata_seed` 输出）和 `XAnyToString`（`xdata_string` 输出）使用，将生成过程中的种子值或字符串内容持久化存储
- 数据库文件存储在 `custom_nodes\ComfyUI-Xz3r0-Nodes\XDataSaved`
- 每个数据库最多保存 500 条历史记录，超过后覆盖最早的条目

**功能**:
- 保存类型（数据库文件名）可选：
  - `Custom`（默认）：自定义文件名.db
  - `Seed`：固定写入 `seed_data.db`
  - `String`：固定写入 `string_data.db`
- 可选「自定义文件名」输入（选择 Custom 时生效，为空时报错）
  - 支持外部字符串输入端口（优先级高于文本框）
- 可选「额外头部信息」（最多 120 字符）
  - 推荐：将提示词连接 `xdata_input`，将种子值转字符串后连接额外头部信息
  - 支持外部字符串输入端口（优先级高于文本框）
- `enabled` 开关按钮：关闭时不会执行保存

**输入**:
- `xdata_input` (xdata_seed/xdata_string): xdata 复合输入，接收上游的 xdata 协议数据
- `save_type` (下拉选择): 保存类型（Custom / Seed / String）
- `custom_filename_input` (STRING, 可选): 自定义文件名输入端口
- `custom_filename_text` (STRING): 自定义文件名文本框（备用）
- `extra_header_input` (STRING, 可选): 额外头部信息输入端口
- `extra_header_text` (STRING): 额外头部信息文本框（备用）
- `enabled` (BOOLEAN): 启用保存开关（默认：`Enabled`）

**限制**:
- 每个数据库最多 500 条历史记录
- 额外头部信息最多 120 字符
- 单条记录最大 64KB
- 自定义文件名最多 64 字符
</details>

<details>
<summary><strong> XImageGet </strong> | 🖼️ 图片数据接收</summary>

`♾️ Xz3r0/XDataHub`

与 XDataHub 配套的图片数据接收节点，接收从 XDataHub 发送的图片文件并输出为 IMAGE 和 MASK 类型。

**功能**:
- 支持 XDataHub 的 2 种数据发送方式接收图片数据
- 在节点前端显示图片内容和文件名
- 编辑遮罩 功能按钮
    - 使用专用 XMaskEditor 遮罩编辑工具
        - <img src="https://github.com/Xz3r0-M/Xz3r0/blob/main/XME.png" alt="XMaskEditor" width="600">
    - 遮罩文件保存在 `input\clipspace` 与官方一致
    - XMaskEditor 支持颜色区域反转和遮罩区域反转按钮：画过的地方和没画的地方互换，反转保留画笔的柔边过渡
    - 遮罩区域 反色效果显示按钮：仅视觉显示，不影响实际选择应用的遮罩颜色
- 占位黑图输出开关：开启后无图片数据时使用 1×1 像素黑色图片作为输出而非空值
- 使用节点 ID 和颜色作为唯一性区分
- 清空已接收数据按钮
- 前端组件的中英文本地化显示基于 ComfyUI 的界面语言选择
    - 提供 中文 和 英文 本地化
        - 简体中文 和 繁体中文 显示为中文本地化
        - 其他语言显示为英文本地化

**输入**:
- `output_placeholder` (BOOLEAN): 无图片时输出占位黑图（默认：`Disabled`）

**输出**:
- `image` (IMAGE): 从 XDataHub 接收的图片张量
- `mask` (MASK): 遮罩数据（来自 MaskEditor 编辑结果；未编辑时为空值）
</details>

<details>
<summary><strong> XMediaListGet </strong> | 🗂️ 媒体批量列表接收</summary>

`♾️ Xz3r0/XDataHub`

与 XDataHub 配套的媒体批量列表接收节点，从 XDataHub 接收图片、视频、音频媒体文件列表并批量加载。

**这个节点是做什么的**:
- 把 XDataHub 里的媒体文件（图片、视频、音频）批量收进一个节点，按类型列表加载
- 适合一次给工作流多张参考图、多个视频、多段音频，省去逐个接单个接收节点
- 配合 `XListPull` 用数量端口展开，配合 `XListToPipe` 用名称端口传递文件名

**功能**:
- 输出（合并）：图片列表、图片遮罩列表、图片数量、视频列表、视频数量、音频列表、音频数量、图片名称、视频名称、音频名称
    - 数量端口供 `XListPull`，名称端口供 `XListToPipe`
    - 对应类型无文件时输出 `None`
- 文件开关与上限：每个文件独立开关，每类型最多启用 50 个（与 `XPipe` / `XList` 上限一致）
- 遮罩编辑器：图片遮罩按图片顺序一同输出；未编辑的遮罩以纯黑遮罩输出
- 自动类型加载：按输出端口是否连接判断启用或禁用对应类型加载
- 全屏媒体预览：点击缩略图进入；`←` / `→` 切换文件、滚轮以鼠标位置缩放、拖动平移、双击复位、`Esc` 关闭；底部列出当前分类全部文件并标出启用顺序；右上角有预览文件启用/禁用开关和遮罩编辑器按钮（图片）；视频和音频用与 `XVideoGet` / `XAudioGet` 同一播放器（含 300% 音量放大），静音、自动播放、循环的默认状态跟随 `XDataHub` 设置
- 拖放插入/替换：类型不匹配时提示，鼠标移到正确分类按钮自动切换
- 面板功能：撤销/重做、全部启用/禁用/反转、清空当前分类列表、刷新（重新检查文件是否还在）
- 分组功能：
    - 「创建分组」按钮把选中的未分组文件放进一个新组
    - 也可以把文件直接拖到某个组的组头上放进那个组
    - 组里最后一个文件被移除时，这个组自动取消分组
    - 组头箭头收起/展开组内文件、序列号、双击改名、14 种可选颜色（不含红色）、设置按钮（改名、换色、解散分组、连同组内文件一起移除）、按住组头拖动整组一起移动、单击组头让 `✔ ✖ ⇄` 只作用这一组再点一下取消
    - `✔ ✖ ⇄` 作用范围有三档：未分组 / 全部 / 已分组，当前档位保存在工作流中
- 列表内拖拽：按住文件上下拖动调整顺序；文件可在组之间拖动，拖出组就回到未分组

**输出**:
- 图片列表 / 图片遮罩列表 / 图片数量（IMAGE / MASK / INT）
- 视频列表 / 视频数量（VIDEO / INT）
- 音频列表 / 音频数量（AUDIO / INT）
- 图片名称 / 视频名称 / 音频名称（STRING）：已启用文件名，供 `XListToPipe` 名称端口
- 对应类型无文件时输出 `None`
</details>

<details>
<summary><strong> XLoraGet </strong> | 🧬 Lora 数据接收与加载</summary>

`♾️ Xz3r0/XDataHub`

与 XDataHub 配套的 Lora 数据接收和加载节点，支持多条 Lora 按列表顺序加载（可从 XDataHub 拖入或发送多个 LoRA），并提供触发词汇总输出。

**功能**:
- 前端显示 Lora 加载列表，按住 LoRA 卡片上下拖动调整加载顺序（加载顺序从上至下）
- 每条 Lora 可独立开关（取消勾选后仅显示在列表中，不实际加载）
- 首/尾位置锁定按钮
- 分组功能
  - 「创建分组」按钮把选中的未分组文件放进一个新组
  - 也可以把文件直接拖到某个组的组头上放进那个组
  - 组里最后一个文件被移除时，这个组自动取消分组
  - 组头箭头收起/展开组内文件、序列号、双击改名、14 种可选颜色（不含红色）、设置按钮（改名、换色、解散分组、连同组内文件一起移除）、按住组头拖动整组一起移动、单击组头让 ✔ ✖ ⇄ 只作用这一组再点一下取消
  - ✔ ✖ ⇄ 作用范围有三档：未分组 / 全部 / 已分组，当前档位保存在工作流中
- Lora 文件名鼠标悬停浮动提示窗：显示缩略图（支持视频封面）、文件名和备注（来自 XDataHub 编辑的 Lora 信息）
- 模型强度（M）和 Clip 强度（C）输入框（数值默认加载自 XDataHub 的 Lora 编辑信息）
- 单独调整 Clip 强度勾选开关：关闭时 Clip 强度与模型强度保持一致
- 触发词显示区域：
  - 默认加载自 XDataHub Lora 编辑信息中保存的触发词
  - 支持鼠标点击以开启/关闭单个触发词
  - 多触发词显示栏按钮（超过 3 个触发词时显示 +数字 按钮）
  - 刷新按钮：重新从 XDataHub 获取触发词和备注
  - 触发词快捷复制：点触发词胶囊右端的图标复制这个词
  - 多触发词输出时使用 `, ` 分隔

**输入**:
- `model` (MODEL): 基础模型输入（必填）
- `clip` (CLIP, 可选): CLIP 输入（未连接时 Clip 强度设置无效）

**输出**:
- `model` (MODEL): 已按顺序应用全部启用 Lora 的模型
- `clip` (CLIP): 已应用 Lora 的 CLIP（无 CLIP 输入时透传 `None`）
- `trigger_words` (STRING): 已启用触发词汇总（多个触发词用 `, ` 分隔）
- `lora_info` (STRING): 实际加载的 Lora 列表及强度信息摘要
</details>

<details>
<summary><strong> XStringGet </strong> | 📝 文本数据接收</summary>

`♾️ Xz3r0/XDataHub`

与 XDataHub 配套的文本数据接收节点，接收从 XDataHub 发送的历史记录文本并分别输出正文内容和头部信息。

**功能**:
- 支持 XDataHub 的 2 种数据发送方式接收文本数据
- 在节点前端显示正文内容和额外头部信息
- 空内容输出 None 开关（v2.6.0 新增）
    - 开启时，没有内容时输出空值（`None`）；关闭时输出空字符串
    - 默认为：开启
- 使用节点 ID 和颜色作为唯一性区分
- 清空已接收数据按钮
- 前端组件的中英文本地化显示基于 ComfyUI 的界面语言选择
    - 提供 中文 和 英文 本地化
        - 简体中文 和 繁体中文 显示为中文本地化
        - 其他语言显示为英文本地化

**输出**:
- `Content` (STRING): 接收的主要文本内容（开启开关且无内容时输出 `None`，以兼容 XAnyGate10 的递归功能判断）
- `Header` (STRING): 接收的额外头部信息（开启开关且无内容时输出 `None`）
</details>

<details>
<summary><strong> XVideoGet </strong> | 🎞️ 视频数据接收</summary>

`♾️ Xz3r0/XDataHub`

与 XDataHub 配套的视频数据接收节点，接收从 XDataHub 发送的视频文件并输出为 VIDEO 类型。

**功能**:
- 支持 XDataHub 的 2 种数据发送方式接收视频数据
- 循环播放 开关按钮
- 音量增强功能（锁定按钮）
    - 可超过 100% 音量
- 在节点前端显示视频播放器和文件名
- 使用节点 ID 和颜色作为唯一性区分
- 清空已接收数据按钮
- 前端组件的中英文本地化显示基于 ComfyUI 的界面语言选择
    - 提供 中文 和 英文 本地化
        - 简体中文 和 繁体中文 显示为中文本地化
        - 其他语言显示为英文本地化

**输出**:
- `video` (VIDEO): 从 XDataHub 接收的视频对象
</details>