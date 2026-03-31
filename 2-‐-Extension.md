## 🧩 网页扩展的详细说明（推荐查看）
`web`

<details>
<summary><strong> XDataHub </strong> | ♾️ 数据中心 & 浮动窗口</summary>

`ComfyUI Web Interface Extension - ComfyUI.Xz3r0.XDataHub`

XDataHub 是 ComfyUI 网页界面的独立浮动窗口数据中心，支持预览和发送文本、图片、视频、音频和 Lora 五种数据类型，配合专属接收节点使用。

**打开方式**:
- 点击 ComfyUI 网页界面顶部栏执行按钮左侧的粉红色 ♾️ 按钮（或按默认快捷键 `Alt + X`）
<img src="https://raw.githubusercontent.com/Xz3r0-M/Xz3r0/refs/heads/main/bl.png" alt="Button" width="500">

**配套节点**:
| 数据类型 | 接收节点 |
|---------|---------|
| 文本（历史记录）| `XStringGet` |
| 图片 | `XImageGet` |
| 视频 | `XVideoGet` |
| 音频 | `XAudioGet` |
| Lora | `XLoraGet` |

**数据发送方式（3 种）**:
- 拖拽数据卡片到节点（推荐）
- 滑动发送
- 多选发送（从「发送到节点」窗口选择目标节点）

**标签页**:
- 历史：来自 `XSeed`、`XAnyToString`、`XDataSave` 节点保存的文本数据
- 图片：从 ComfyUI `input`/`output` 文件夹（含子文件夹和软链接）中读取
- 视频：同上
- 音频：同上
- Lora：从 `models/loras` 文件夹（含子文件夹和软链接）中读取

**Lora 编辑功能**:
- 备注、模型强度、Clip 强度、触发词
- 支持从同目录中已存在的 `metadata.json`（ComfyUI-Lora-Manager）导入触发词

**数据库管理**:
- 清除历史记录和删除数据库文件
- 预设名称数据库被列为内置关键数据库，默认锁定防止误操作
- 配置文件（.json）和数据库文件（.db）保存在 `custom_nodes\ComfyUI-Xz3r0-Nodes\XDataSaved`

**XDataHub 控制面板内设置**:
- 明亮/暗黑模式切换
- 快捷键设置（默认 `Alt + X`）
- 卡片大小
- 显示/隐藏文件名
- 卡片标签显示切换
- 媒体播放相关设置
- 将 Lora 数据库保存位置切换到 `models/loras`
- 语言设置按钮（中文/English）——首次使用时会弹出语言选择

**ComfyUI 设置面板中的设置**:
- `XDataHub 关闭按钮行为`
  - `隐藏`（推荐）：仅隐藏显示，窗口状态保留，关闭后仍占用系统资源，重新打开快
  - `销毁`：完全关闭，重新打开稍慢
- `XDataHub 默认打开布局`
  - `默认`：视图居中，窗口大小为视图界面的 75%
  - `左靠边`（推荐）：最小窗口宽度靠左
  - `右靠边`：最小窗口宽度靠右
  - `最大化`
- 将 ♾️ XDataHub 置于 ComfyUI 界面组件之下
- 启用 ♾️ XDataHub（按钮）

**其他功能**:
- 自动轮询检测工作流是否正在执行（每 2 秒一次，使用 ComfyUI 官方 API），执行期间进入文件仅读取模式
- 窗口透明度调整 (20% - 100%)
- 窗口最大化按钮
- `Alt + 鼠标左键` 快捷拖动窗口
- 内嵌 `XMetadataWorkflow` 工作流元数据查看器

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

**三种使用方式**:
1. 在 ComfyUI 中使用（集成）: 点击 ComfyUI 页面顶部菜单栏的 ♾️ 按钮，可打开或关闭浮动窗口，已将此网页工具嵌入到该浮动窗口中
<img src="https://raw.githubusercontent.com/Xz3r0-M/Xz3r0/refs/heads/main/bl.png" alt="Open" width="500">

2. 在线使用：https://xz3r0-m.github.io/ComfyUI-Xz3r0-Nodes

3. 浏览器直接打开（独立）: 直接打开本项目中的 `web/xmetadataworkflow.html` 文件，在浏览器中单独使用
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
