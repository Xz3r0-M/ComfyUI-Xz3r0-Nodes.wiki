## 🧩 网页扩展的详细说明（推荐查看）
`web`

<details>
<summary><strong> XDataHub </strong> | ♾️ 数据中心 & 浮动窗口</summary>

`ComfyUI Web Interface Extension - ComfyUI.Xz3r0.XDataHub`

XDataHub 是 ComfyUI 网页界面的独立浮动窗口数据中心，支持预览和发送文本、图片、视频、音频和 Lora 五种数据类型，配合专属接收节点使用。

**打开方式**:
- 点击 ComfyUI 网页界面顶部栏执行按钮左侧的粉红色 ♾️ 按钮（或按默认快捷键 `Alt + X`）
<img src="https://raw.githubusercontent.com/Xz3r0-M/Xz3r0/refs/heads/main/bl.png" alt="Button" width="500">

**界面基础按钮功能**:
- 前进、后退
- `🔁` 刷新按钮
  - 刷新按钮属于增量方式刷新，并非完全对所有文件重新建立数据信息
  - 首次使用 XDataHub 时，请点击一次刷新按钮建立数据库，否则文件列表视图不会显示目录内的文件
- 主目录
- 目录树侧栏
- 文件视图的卡片大小
- 文件搜索
- 文件排序方式
- 文件多选
  - `Ctrl/Cmd + 点击`：加减单个文件（按点选顺序排列，不受当前名称或时间排序影响）
  - `Shift + 点击`：选中一段连续的文件
  - `Ctrl/Cmd + A`：选中当前页的全部文件（只有鼠标悬停在 XDataHub 窗口里、窗口可见未收起时才可触发）
  - 全屏预览右上角有「选择当前文件」和「加入多选 / 移出多选」按钮，选中的文件在底部列表里会同步标出（文本文件的全屏预览没有加入/移出多选按钮）
- 已收藏文件的视图列表切换
  - 显示已收藏的媒体文件（图片、视频、音频） 和 Lora
- 更多操作
  - 完全重建当前索引（重新扫描所有文件夹中的文件重新创建数据库）
  - 打开数据库文件夹（调用系统文件管理器打开数据库存放地址）
    - 配置文件（.json）和数据库文件（.db）保存在 `custom_nodes\ComfyUI-Xz3r0-Nodes\XDataSaved`
- 设置（面板）
- 上、下页
- 页跳转（输入）

**标签页**:
- 图片：从 ComfyUI `input`/`output` 以及 自定义文件夹中读取
- 视频：同上
- 音频：同上
- Lora：默认从 `models/loras` 文件夹中读取
- 历史：来自 `XSeed`、`XAnyToString`、`XDataSave` 节点保存的文本数据
- 收藏：显示历史标签页中已收藏的文本数据内容

****

**配套节点**:
| 数据类型 | 接收节点 |
|---------|---------|
| 图片 | `XImageGet` |
| 视频 | `XVideoGet` |
| 音频 | `XAudioGet` |
| Lora | `XLoraGet` |
| 文本（历史记录）| `XStringGet` |
| 批量媒体文件（图片、视频、音频）| `XMediaListGet` |

**数据发送方式（2 种）**:
- 鼠标左键按住拖拽列表中的文件数据卡片到配套节点的窗口（推荐）

https://github.com/user-attachments/assets/7df6ccab-7372-402f-b247-c4984ad9f2ce

- 选择发送（从「发送」窗口中选择目标节点）

https://github.com/user-attachments/assets/5f99963e-4139-47c7-82f3-26055770d71d

- 多文件发送：
  - 发送多个媒体文件到已有文件的 `XMediaListGet` 时，「发送」会变成「追加」和「替换」两个按钮，按钮上显示共追加几个（基于 `XMediaListGet` 已启用的文件数量，也显示其中有多少个以禁用状态加入），替换前会提示将被清理的文件
  - 发送时节点列表只列出合适的节点类型（例如 LoRA 和文本不会出现 `XMediaListGet`）
  - 支持多选 LoRA 拖拽或发送到 `XLoraGet`

**Lora 编辑功能**:
- 备注、模型强度、Clip 强度、触发词
- 支持从同目录中已存在的 `metadata.json`（ComfyUI-Lora-Manager）导入触发词
- 封面编辑功能
  - 编辑 Lora 时可直接从电脑选择一张图片（png / jpg / jpeg / webp / bmp / gif）作为封面，封面文件放在模型旁边，换电脑或拷贝模型文件夹时会一起跟走
  - 支持视频封面（mp4 / webm / mov，单个文件不超过 100MB）：卡片上只显示第一帧，点预览才播放（可拖动进度条）；同一目录下的同名视频也会被自动当成封面
  - 覆盖或删除封面时会先弹确认框并列出将被改动的文件名；只读目录、格式不支持、文件过大都会给出明确提示
- Lora 卡片和详情预览使用图片缓存缩略图（卡片 300 像素、详情顶部预览 720 像素，跟随图片缓存缩略图设置；全屏预览仍使用原图）

**XDataHub 控制面板内设置**:
- 主题模式切换
  - 浅色
  - 深色
  - 主题颜色配置页
    - 深色和浅色两套分别调整，互不影响
    - 颜色按 窗口 / 文字 / 线条 / 强调 / 全屏预览 五组排列，共 26 项
    - 支持导入 `ComfyUI` 官方导出的主题 JSON
    - 支持把自己的配色导出为 JSON（非 `ComfyUI` 官方主题格式）
    - 单项 / 整组 / 全部 都可以恢复默认
    - 右侧是全屏预览的真实组件样张，改一个颜色立刻能看到
  - 配套节点（`XImageGet`、`XMediaListGet`、`XLoraGet` 等）的界面改为直接使用 `ComfyUI` 主题颜色，不再跟随 `XDataHub`
- 启动时显示 XDataHub
- XDataHub 快捷键（默认 `Alt + X`）
- 默认打开布局
  - XDataHub 窗口默认打开布局位置
    - 上次的位置（默认，位置数据保存在浏览器）
      - 首次使用 XDataHub 的用户会回退到居中
    - 居中
      - 视图居中位置，窗口大小为视图界面的 75%（不会小于 XDataHub 窗口最小尺寸）
    - 左靠边
      - 最小窗口宽度在视图界面左侧贴边
    - 右靠边
      - 最小窗口宽度在视图界面右侧贴边
    - 最大化
- XDataHub 关闭行为（按钮或快捷键）
  - 隐藏（推荐）
    - 仅隐藏窗口显示，窗口状态会保持，但会持续占用系统资源，重新打开速度快
  - 销毁
    - 完全关闭 XDataHub，窗口状态不会保持，关闭后不再占用系统资源，重新打开稍慢
- 贴边隐藏（滑出）
- 工作中时禁止操作界面
- 悬停时定位节点
  - 在节点发送栏，鼠标悬停在节点列表里的节点名称上时，网页画布视角会自动定位到当前页面中对应的节点位置
  - 如果节点不在当前页面（比如在其他子图中）则不会自动定位
    - 默认 关闭
  - 防抖延迟 (ms)
    - 悬停多久才会开始移动视角进行定位
    - 默认 300ms
- 图片缓存缩略图
- 视频缓存缩略图
  - 调用用户系统中安装的 `FFmpeg` 生成视频的缓存缩略图
  - XDataHub 设置面板中添加对应的开关按钮和检测 FFmpeg 的文字提示
    - 默认为：关闭
  - 如果没有在系统中安装 FFmpeg 并配置到系统环境（PATH），此功能不可用
    - 与 XAudioSave 和 XVideoSave 节点一样需要依赖系统中的 FFmpeg 才能正常工作
- 媒体播放相关设置
- Lora 数据库文件保存到 `models/loras`
  - 启用后，Lora 的数据库文件 `loras_data.db` 将不再保存于 `custom_nodes\ComfyUI-Xz3r0-Nodes\XDataSaved`
  - 启用时，现有的 Lora 数据库文件会自动移动到 `models/loras`
- 添加媒体文件自定义文件夹（路径）
- 拖放文件到画布自动创建节点（默认为：开启）
  - 拖放多选媒体文件（图片、视频、音频）到画布空白处，快捷创建 `XMediaListGet` 节点
  - 拖放单选/多选 LoRA 到画布空白处，快捷创建 `XLoraGet` 节点
  - 拖放文本到画布空白处，快捷创建 `XStringGet` 节点

**ComfyUI 设置面板中的设置**:
- 将 ♾️ XDataHub 置于 ComfyUI 界面组件之下
  - 会被 ComfyUI 网页界面组件遮盖，请谨慎开启
- 启用 ♾️ XDataHub（v2.5.0：拆分为 2 个独立开关）
  - 是否启用 XDataHub
  - 入口按钮显示（顶部栏 ♾️ 按钮）

**其他功能**:
- 自动和轮询检测工作流是否正在执行以进入文件仅读取模式
    - 使用 ComfyUI 官方 API
- 右上角窗口透明度调整按钮
- 界面本地化
    - 基于 ComfyUI 界面选择的语言
    - 提供 中文 和 英文 本地化
        - 简体中文 和 繁体中文 显示为中文本地化
        - 其他语言显示为英文本地化

</details>

<details>
<summary><strong> XFitView </strong> | 🔍 工作流和子图页面自动适应视图</summary>

`ComfyUI Web Interface Extension - ComfyUI.Xz3r0.XFitView`

打开 ComfyUI 网页界面或载入新工作流时，自动执行 ComfyUI 网页界面原生的 *适应视图* 功能，确保工作流内容完整显示在画布可视区域内。支持主工作流和子图 (Subgraph) 页面的自动适应。

**功能**:
- 页面首次加载适应：页面首次加载完成后自动适应视图
- 工作流加载适应：监听工作流加载事件，新工作流载入后自动适应视图
- 子图页面适应：进入或退出子图页面时自动适应视图，支持嵌套子图
- 智能去重机制：基于工作流/子图特征生成唯一标识
- 防抖控制：同一工作流/子图 200ms 内多次触发只执行一次，不同工作流之间立即触发

**设置选项**:
- Workflow Enter Mode (工作流进入模式): 主工作流加载时（页面加载、加载工作流文件）
  - `First` (仅首次): 同一会话中相同工作流只适应一次（推荐，页面刷新后重置）
  - `Always` (每次都适应): 每次加载都适应视图
  - `Never` (从不): 禁用自动适应（默认）
- Workflow Exit Mode (工作流退出模式): 从子图退出到主工作流时
  - `First` (仅首次): 同一会话中只适应一次
  - `Always` (每次都适应): 每次退出都适应视图
  - `Never` (从不): 禁用自动适应（默认）
- Subgraph Enter Mode (子图进入模式): 进入子图时
  - `First` (仅首次): 同一会话中相同子图只适应一次
  - `Always` (每次都适应): 每次进入都适应视图
  - `Never` (从不): 禁用自动适应（默认）
- Subgraph Exit Mode (子图退出模式): 退出子图（返回上级子图或主工作流）时
  - `First` (仅首次): 同一会话中只适应一次
  - `Always` (每次都适应): 每次退出都适应视图
  - `Never` (从不): 禁用自动适应（默认）
- Fit View Delay (适应视图延迟): 延迟时间 0-2000ms 可调，默认 300ms
  - 如果视图适应不正确，可适当调整延迟时间

**设置位置**:
- ComfyUI 网页界面 ➡️ 设置 (齿轮图标) ➡️ ♾️ Xz3r0 ➡️ XFitView
<img src="https://raw.githubusercontent.com/Xz3r0-M/Xz3r0/refs/heads/main/XFitView.png" alt="XFitView" width="700">

**工作原理**:
- 使用 ComfyUI 扩展 API 注册扩展
- 监听 `app.graph.onConfigure` 和 `app.loadGraphData` 事件检测工作流变化
- 使用 `MutationObserver` 监听面包屑导航变化检测子图进入/退出
- 基于节点类型、连接拓扑生成工作流/子图唯一标识
- 使用 cyrb53 哈希算法生成 64 位哈希值，显著降低冲突概率
- 通过触发 ComfyUI 页面右下角的原生 Fit View 按钮实现适应视图功能
</details>

<details>
<summary><strong> XMetadataWorkflow </strong> | 📊 工作流元数据可视化查看</summary>

`🌐 web/xmetadataworkflow.html`

简易且独立的工作流元数据的可视化查看网页工具，将多种包含有工作流元数据的文件在网页视图中以 ComfyUI 相似的节点界面风格进行展示

**功能**:
- 支持多种文件格式：PNG 图片、Latent 文件、JSON 工作流文件
- 三种元数据解析模式（位于网页工具视图顶部）:
  - `📋 Native` 原生模式 - 仅基于元数据中的 Workflow 字段数据进行解析
  - `🔗 Native (Merged)` 原生合并模式 - 基于元数据中的 Prompt 和 Workflow 双字段进行合并解析
  - `🔗 P+FW` Prompt 和 Full Workflow 模式 - 基于元数据中的 Prompt 和 Full Workflow 双字段进行合并解析（专门用于解析 `XWorkflowSave` 节点保存模式 `Prompt+FullWorkflow` 的 JSON）
- `💾 Convert XWorkflowSave JSON` 转换功能 - 用于转换 `XWorkflowSave` 所保存的 JSON 数据为可被 ComfyUI 网页界面加载的格式
- `🔄️` 重置网页按钮 - 位于网页工具视图右上角，用于快速重置工具状态
- 支持显示 `note` 和 `markdown note` 节点内容
- 基于加载文件的元数据，自动选择简单的自动层级布局算法或元数据中节点位置信息来排列节点
- 显示节点参数和连接关系
- 子图 (Subgraph) 自动颜色标记
- 支持缩放、平移、自适应视图
- 折叠/展开节点参数
- 选中节点高亮相关连接
- 左边栏隐藏/展开功能
- `Ctrl + Left mouse button` 框选多个节点并移动 (双击空白处 或 按 `ESC` 键取消框选)
- 节点内长内容滚动条支持
- 超长内容虚拟滚动优化性能

**解析模式支持的文件类型**:

| 解析模式 | 支持的文件类型 |
|---------|--------------|
| Native 原生 | ComfyUI 官方节点保存的图片、`XImageSave` 节点保存的图片、`XLatentSave` 节点保存的 Latent、ComfyUI 网页界面保存 (Save/Save As) 的 JSON、`XWorkflowSave` 节点 `Native` 模式保存的 JSON |
| Native (Merged) 原生合并 | ComfyUI 官方节点保存的图片、`XImageSave` 节点保存的图片、`XLatentSave` 节点保存的 Latent、`XWorkflowSave` 节点`Native` 模式保存的 JSON |
| P+FW | `XWorkflowSave` 节点 `Prompt+FullWorkflow` 模式保存的 JSON |

**技术说明**:
- 优先使用完整工作流数据 (如果 JSON 中包含)
- 子图通过节点 ID 中的 ":" 识别 (如 "18:8" 表示子图 18 中的节点 8)
- 节点位置使用简单的自动排列算法
- 对于使用自行创建前端界面的第三方自定义节点可能不兼容 (只显示存在于元数据中的内容)
- `💾 Convert XWorkflowSave JSON` 转换功能说明：
  - `XWorkflowSave` 节点保存的 JSON 数据有着嵌套结构所以无法被 ComfyUI 网页界面直接加载，数据的嵌套是为了让网页工具在解析时可以分清楚数据中哪个部分属于 Prompt 字段以及哪个部分属于 (Full)Workflow。
  - 使用转换功能删除嵌套后的 JSON 可以被 ComfyUI 网页界面加载，但是只能使用 `Native` 原生模式解析了

**使用方式**:

1. 在线使用：https://xz3r0-m.github.io/ComfyUI-Xz3r0-Nodes

2. 浏览器直接打开（独立）: 直接打开本项目中的 `web/xmetadataworkflow.html` 文件，在浏览器中单独使用
</details>

<details>
<summary><strong> XWorkflowSave Extension </strong> | 📋 捕获完整工作流元数据</summary>

`ComfyUI Web Interface Extension - ComfyUI.Xz3r0.XWorkflowSave`

从 ComfyUI 网页直接捕获完整工作流元数据，为 `XWorkflowSave` 节点提供 `Prompt+FullWorkflow` 模式所需的数据

**功能**:
- 捕获前端网页中的完整工作流元数据（包括 `note` 和 `markdown note` 节点）
- 通过 `xworkflowsave_api` 自定义 API 将数据传递给 `XWorkflowSave` 节点
- 数据完整性与 ComfyUI 网页界面原生的 `Save` 和 `Save As` 功能一致

**工作流程**:
1. 网页扩展 (`ComfyUI.Xz3r0.XWorkflowSave`) 在 ComfyUI 前端捕获完整工作流数据
2. 自定义 API (`xworkflowsave_api`) 接收并缓存来自网页扩展的数据
3. `XWorkflowSave` 节点调用 API 获取数据并保存为 JSON 文件

**使用方式**:
- 扩展和 API 会自动加载，无需手动操作
- 在 `XWorkflowSave` 节点选择 `Prompt+FullWorkflow` 模式时自动使用
  - 如果扩展未加载或 API 不可用，`XWorkflowSave` 节点的 `Auto` 模式会自动回退到 `Native` 模式

**注意事项**:
- 此扩展和 API 非 ComfyUI 官方原生支持，如果 ComfyUI 官方将来改动相关代码可能会导致出错
- 扩展加载后会在浏览器控制台输出日志信息
</details>
