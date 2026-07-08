# Claude 数据档案馆 · 核心功能技术架构

> 面向 `claude-data-archive.html` 的源码级技术架构说明。全文基于单文件实现（约 2500 行 HTML/CSS/JS）梳理，聚焦「数据如何进来、如何被解析、如何被渲染、如何被导出」这条主线。

---

## 1. 设计目标与总体约束

| 目标 | 实现方式 |
| --- | --- |
| **零后端、零上传** | 纯前端单 HTML 文件，所有解析在浏览器本地完成，数据不出本机 |
| **零安装、双击即用** | 单文件分发，无构建步骤、无 npm 依赖树 |
| **鲁棒地兼容多种导出格式** | 全程使用「宽松字段读取器」而非严格 schema |
| **可离线** | 仅 2 个 CDN 依赖（Mermaid、JSZip），首次联网缓存后即可离线 |

由此确立的核心架构风格是：**单文件 + 纯客户端 + 防御式数据解析 + 按需惰性渲染**。

整个文件的物理结构非常扁平：

```
claude-data-archive.html
├── <head>            CDN 依赖（mermaid@10, jszip@3.10.1）
├── <style>           全部 CSS（约 370 行，含设计令牌 :root 变量）
├── <body>            静态 DOM 骨架（侧栏 / 主区 / 统计全屏页）
└── <script>          全部应用逻辑（约 2000 行，单作用域，无模块化）
```

没有框架、没有虚拟 DOM，所有 UI 都通过**模板字符串拼接 HTML + `innerHTML` 注入**的方式渲染。

---

## 2. 分层架构总览

虽然代码写在同一个 `<script>` 里，但从职责上可以清晰地划分为六层：

```mermaid
flowchart TD
    A[输入层<br/>文件拖拽/选择] --> B[导入与分类层<br/>handleFile / loadZip / ingest]
    B --> C[规范化与数据模型层<br/>pick / conv* 读取器 / designChatToConv]
    C --> D[内容解析层<br/>msgParts / readArtifact / activePath / buildFileChain]
    D --> E[渲染层<br/>renderConv / renderMessageFlow / renderVisual / md]
    D --> F[统计分析层<br/>computeStats + 各类图表生成器]
    E --> G[导出层<br/>exportMarkdown / exportPDF / downloadVisual]

    subgraph 全局状态
    S[DATA / PROJECTS / view / sel / BRANCH_CHOICES / FILESTORE / UPLOADSTORE]
    end
    C -.写入.-> S
    D -.读取.-> S
    E -.读取.-> S
```

### 全局状态（`<script>` 顶部）

```494:498:claude-data-archive.html
let DATA=[], view=[], sel=null, selProj=null, sortKey="updated", projSortKey="updated", q="";
let _statTab="overview"; // active tab on the stats page
let PROJECTS=[]; // loaded project definitions (from projects/*.json)
let BRANCH_CHOICES={}; // parentUuid -> chosen sibling index, for the open conversation
let CSEARCH={matches:[], idx:-1}; // in-conversation search state
```

- `DATA`：全部对话对象（含 `_design` 标记的设计对话）。
- `view`：经搜索/排序后的当前可见列表（元素形如 `{c, _i}`，`_i` 是在 `DATA` 中的原始下标）。
- `PROJECTS`：项目定义数组。
- `sel` / `selProj`：当前打开的对话 / 项目下标。
- `BRANCH_CHOICES`：当前对话中每个分叉点选中的分支索引。
- 另有两个「资源仓库」`FILESTORE` 与 `UPLOADSTORE`（见 §7）。

这些是整个应用的**单一数据源（single source of truth）**，各层通过读写它们协作，没有事件总线或状态库。

---

## 3. 导入与分类层

### 3.1 入口分流

所有文件（点击选择、拖拽、粘贴图片）都汇聚到 `handleFile()`，按类型分三条路：

```2075:2084:claude-data-archive.html
function handleFile(f){
  if(!f) return;
  if(/^image\//i.test(f.type)||/\.(png|jpe?g|gif|webp|bmp|svg|heic|tiff?)$/i.test(f.name||"")){
    rememberUploadAsset(f.name,f);
    if(sel!=null)renderConv(sel);
    return;
  }
  if(isZipFile(f)){ loadZip(f); return; }
  const r=new FileReader(); r.onload=()=>ingest(r.result); r.readAsText(f);
}
```

- **图片** → 存入资源仓库，用于与对话中「仅有文件名」的图片做本地对照（§7）。
- **ZIP** → `loadZip()` 用 JSZip 解压。
- **JSON / 文本** → 直接读文本交给 `ingest()`。

### 3.2 ZIP 解析（`loadZip`）

关键设计点：

1. 遍历所有条目，跳过目录与 `__MACOSX/` 垃圾；图片进 `assetEntries`，`.json` 进 `entries`。
2. **排序保证加载顺序**：项目文件先加载、`conversations.json` 最后加载，从而在打开首个对话时项目上下文已就绪，避免「先空后有」的闪烁。
3. 逐个以 `{silent:true}` 调用 `ingest()`，非对话 JSON（如 `users.json`）被自动识别并忽略。

```2060:2072:claude-data-archive.html
  entries.sort((a,b)=>{
    const ac=a.base==="conversations.json", bc=b.base==="conversations.json";
    if(ac!==bc) return ac?1:-1;            // conversations.json to the end
    const ap=/project/.test(a.path), bp=/project/.test(b.path);
    if(ap!==bp) return ap?-1:1;            // project files first
    return a.path.localeCompare(b.path);
  });
```

> 注：Claude 官方导出的中文被转义成 `\uXXXX`，`JSON.parse` 天然会把它们还原成可读字符——这正是本工具「让导出可读」的底层原理，无需额外解码步骤。

### 3.3 内容分类（`ingest`）

`ingest()` 是一个「一个入口、多种载荷」的分类器，按结构特征判定文件类型：

```mermaid
flowchart TD
    P[ingest raw JSON] --> Q{JSON.parse 成功?}
    Q -- 否 --> ERR[提示无效 JSON]
    Q -- 是 --> T{isProjectObj?<br/>含 prompt_template}
    T -- 是 --> PR[并入 PROJECTS<br/>renderProjects]
    T -- 否 --> D{有 messages 且带 role?}
    D -- 是 --> DC[designChatToConv<br/>转成对话形态]
    D -- 否 --> C{是对话数组?<br/>arr = json / .conversations / .data}
    C -- 是 --> M[按 uuid 去重并入 DATA]
    C -- 否 --> WARN[提示未找到对话或项目]
    DC --> AF[afterDataLoaded]
    M --> AF
```

四类载荷：(a) `conversations.json` 对话数组，(b) 单个项目对象，(c) 项目对象数组，(d) 设计对话 `design_chat`。合并时统一**按 `uuid` 去重**，因此「先加载项目、再加载对话」可增量叠加而不冲突。

`afterDataLoaded()` 负责在数据就绪后启用搜索/统计按钮、刷新侧栏分组、并自动打开首个对话。

---

## 4. 规范化与数据模型层

这是本项目**最具工程价值**的一层，用来吸收不同版本 Claude 导出格式的字段差异。

### 4.1 宽松字段读取器 `pick`

```501:501:claude-data-archive.html
const pick=(o,keys,d="")=>{for(const k of keys){if(o&&o[k]!=null&&o[k]!=="")return o[k]}return d};
```

在此之上封装了一整套语义化访问器，把「字段名的不确定性」隔离在一处：

```506:510:claude-data-archive.html
const convTitle = c => pick(c,["name","title","summary"],"") || "(无标题对话)";
const convCreated = c => pick(c,["created_at","create_time","createdAt"]);
const convUpdated = c => pick(c,["updated_at","update_time","updatedAt"]) || convCreated(c);
const convModel = c => pick(c,["model","model_slug",""]);
const convMsgs = c => pick(c,["chat_messages","messages","chatMessages"],[]) || [];
```

同类还有 `msgSender`、`convProjUuid`、`convProjName` 等。**上层代码永远不直接访问原始 JSON 字段**，一律通过这些读取器，从而对格式变动免疫。

### 4.2 「可渲染」过滤

并非所有消息都值得展示（有些是纯系统/空块）。`msgHasRenderableContent` 决定一条消息是否有内容，`convDisplayMsgs` / `convDisplayMsgCount` / `convHasMessages` 据此过滤，保证列表计数与实际可见内容一致。

### 4.3 设计对话适配（`designChatToConv`）

Claude 的 `design_chat`（role/content 结构）与常规对话（sender/chat_messages）结构不同，通过一组 `design*` 转换函数把它**归一化成同一套对话形态**，使后续解析/渲染完全复用。转换后的对象打上 `_design:true` 标记，在侧栏单独归入「Design」分组。

---

## 5. 内容解析层（核心中的核心）

### 5.1 消息解析 `msgParts`

一条消息的 `content` 通常是一个「内容块（block）数组」，`msgParts` 把它拆解、归类为结构化产物，供渲染层直接消费：

```mermaid
flowchart LR
    MSG[message.content 块数组] --> PARSE[msgParts 遍历]
    PARSE --> TEXT[text 正文<br/>含 citations 引用注入]
    PARSE --> THINK[think 思考过程]
    PARSE --> TOOLS[tools 工具调用摘要]
    PARSE --> VIS[visuals 图表/SVG/HTML 组件]
    PARSE --> FILES[files 产出文件]
    PARSE --> SRCH[searches 网页搜索]
    PARSE --> FLOW[flow 有序时间线<br/>保留思考↔正文↔图表的先后]
```

要点：

- **`flow` 数组**保留内容块的**原始时序**（thinking → text → visual 交替），使渲染能忠实还原「Claude 边想边答」的过程，而不是把思考全部堆到顶部。
- **引用（citations）** 被编码成私有哨兵字符 `\u0001CITE...\u0002...\u0003` 内嵌进文本，延后到渲染阶段再由 `citeChips()` 转成可悬停的来源角标——把「数据」与「呈现」解耦。
- 对 `tool_use` / `server_tool_use` / `tool_result` 分别处理：图表类工具（`visualize`/`imagine`/`show_widget`）尝试提取为可渲染组件，其余归纳成一句工具摘要（`summariseTool`）。

### 5.2 产物识别 `readArtifact`

`readArtifact` 判断一个块是否是可视化产物，返回 `{kind, code, title, lang}`，`kind ∈ svg | mermaid | html | code | file`。它统一了 artifact、widget、tool 输入等多种承载形式，是渲染层「画什么」的依据。

### 5.3 分支与时间线 `activePath`

Claude 对话支持编辑重发，形成**树状分支**（通过 `parent_message_uuid` 关联）。`activePath` 把这棵树还原为一条可显示的线性路径：

```594:628:claude-data-archive.html
function activePath(c, choices){
  const msgs=convMsgs(c);
  if(!msgs.length) return [];
  const hasParent=msgs.some(m=>m&&"parent_message_uuid" in m);
  if(!hasParent) return msgs.map(m=>(m._branch=null,m)); // flat conversation, no tree
  ...
  function walk(siblings, parentKey){
    if(!siblings||!siblings.length) return;
    let idx = siblings.length-1; // default: newest sibling
    if(choices && parentKey in choices) idx=Math.max(0,Math.min(choices[parentKey],siblings.length-1));
    const chosen=siblings[idx];
    chosen._branch = siblings.length>1 ? {count:siblings.length, index:idx, parent:parentKey} : null;
    path.push(chosen);
    walk(children[chosen.uuid], chosen.uuid);
  }
  walk(roots, "__root__");
  return path;
}
```

- **兼容平铺结构**：若没有 `parent_message_uuid`，直接原样返回。
- **默认取最新分支**（`idx = siblings.length-1`），可被 `BRANCH_CHOICES` 覆盖。
- 在分叉点为消息挂上 `_branch` 元数据（当前第几/共几个），渲染层据此显示「← 1/3 →」切换控件，`switchBranch` 修改 `BRANCH_CHOICES` 后局部重渲并尽量保持滚动锚点。

### 5.4 文件状态重建 `buildFileChain`

对话里 Claude 常通过 `create_file`、`str_replace`、`bash`（含 `cat << EOF` heredoc、`cp`/`mv`、内嵌 Python `.replace`/`re.sub`）逐步修改文件。`buildFileChain` **在浏览器里"重放"这些操作**，从初始内容出发依次套用编辑，算出每个文件的**最终状态**，从而渲染出「完整的成品文件」而非零散的 diff。辅助函数包括 `applyPyEdits`、`pyStr`、`extractHeredocFiles`、`absPath`——本质上是一个极简的「操作重放引擎」。

---

## 6. 渲染层

### 6.1 渲染主流程 `renderConv`

```mermaid
flowchart TD
    OC[openConv i] --> RC[renderConv]
    RC --> AP[activePath 得到线性消息路径]
    RC --> BFC[buildFileChain 重建文件状态]
    AP --> LOOP[逐条消息]
    LOOP --> MP[msgParts 解析]
    MP --> RMF[renderMessageFlow 按 flow 顺序渲染]
    MP --> RU[renderUploads / renderFiles]
    MP --> RV[renderVisual 图表组件]
    MP --> RS[renderSearches 搜索来源]
    RMF --> HTML[拼接 HTML 注入 #thread]
    HTML --> POST[后处理:<br/>mermaid.run + iframe 自适应高度]
```

- `renderMessageFlow` 依据 `flow` 顺序交错输出思考块、正文、内联图表；`renderThinkingBlock` 把思考渲染成可折叠区块并带标题（`thinkingTitle` 生成摘要标题）。
- 正文经 `md()` 渲染后再由 `citeChips()` 注入引用角标。

### 6.2 内置 Markdown 渲染器 `md`

项目**不引入 markdown 库**，而是手写了一个约 50 行的轻量渲染器（`md`），支持标题、代码块（占位保护后再还原）、表格（含对齐）、以及行内的粗体/斜体/行内代码/链接。所有输入先经 `esc()` 转义，杜绝 HTML 注入。

### 6.3 可视化与沙箱隔离 `renderVisual` / `iframeFor`

这是渲染层的安全关键点。HTML 组件和 SVG 都被放进**带 `sandbox` 的 iframe**，通过 `srcdoc` 注入，并预先注入 Claude 的 `--color-*` 设计令牌，使组件配色正确：

```1616:1616:claude-data-archive.html
  return `<iframe class="vhtml ${cls||''}" sandbox="allow-same-origin" scrolling="no" srcdoc="${doc.replace(/"/g,'&quot;')}"></iframe>`;
```

- `sandbox="allow-same-origin"` 隔离脚本能力，防止对话中的 HTML 产物影响主页面。
- `autosizeIframes` 在加载后测量内容高度并回写 iframe 高度，避免出现内部滚动条。
- `fallbackCss` 为组件里未识别的 class 生成兜底配色，保证观感不崩坏。

### 6.4 Mermaid 图表

在消息注入 DOM 之后，惰性初始化并渲染 Mermaid：

```1995:1998:claude-data-archive.html
    if(window.mermaid){
      mermaid.initialize({startOnLoad:false,securityLevel:"loose",theme:"neutral"});
      const nodes=$("#thread").querySelectorAll(".mermaid");
      if(nodes.length)mermaid.run({nodes}).catch(()=>{});
    }
```

采用 `startOnLoad:false` + 手动 `run`，因为内容是动态注入的；`.catch(()=>{})` 保证个别图表语法错误不影响整页。

---

## 7. 资源管理（Blob 生命周期）

两个仓库集中管理运行期创建的对象 URL，避免内存泄漏：

| 仓库 | 用途 | 注册函数 | 清理函数 |
| --- | --- | --- | --- |
| `FILESTORE` | 对话产出文件（供下载/打开） | `registerFile` | `clearFileStore` |
| `UPLOADSTORE` | ZIP 内图片 & 用户本地补充图片 | `rememberUploadAsset` | `clearUploadStore` |

设计亮点是**图片对照回填**：当对话里的图片只保留了文件名（导出未含二进制）时，渲染出「选择图片」按钮，用户从本地选图后 `rememberUploadAsset` 以别名登记，再局部重渲即可就地显示（`uploadKeysFor` / `lookupUploadAsset` 负责多别名匹配）。

---

## 8. 搜索

分两级，互不干扰：

- **全局搜索**（`apply` + `snippet`）：在侧栏对标题与正文做子串匹配，过滤 `view` 并生成命中片段，`highlightList` 高亮列表关键词。搜索、排序、分组共用同一条 `apply → drawList` 管线。
- **对话内搜索**（`runCSearch` / `focusMatch`）：用 `TreeWalker` 遍历 `#thread` 的文本节点，把命中包裹进 `<mark class="csearch">`，支持上一个/下一个跳转与当前项高亮；`clearCSearch` 通过 unwrap + `normalize` 干净地还原 DOM。

---

## 9. 统计分析层

`computeStats` 单遍扫描全部对话，聚合出丰富指标（消息/字符总量、人机分布、日/周/月/小时/星期活跃度、连续使用天数 streak、对话深度分桶、模型分布、中英文高频词云等）。中文以「双字词」切分并配合中英文停用词表过滤噪声。

结果由一组**纯 SVG/HTML 图表生成器**（无图表库）渲染：`svgLineChart`（趋势折线）、`barChart`（柱状）、`donutChart`（环形）、`splitBar`（占比条）、`weekdayStrip`（星期热力）。统计页是一个覆盖全屏的独立面板（`#statspage`），内部用 tab 切换 Overview / 时间 / 内容 / 排行等分区。

---

## 10. 导出层

| 功能 | 实现 | 说明 |
| --- | --- | --- |
| 导出 Markdown | `exportMarkdown` | 沿 `activePath` 遍历，复用 `msgParts` 提取文本，把引用哨兵还原为 `[文本](url)`，生成 Blob 下载 |
| 导出 PDF | `exportPDF` | 拼装干净的 HTML 到 `window.open` 新窗口并触发浏览器打印，另存为 PDF |
| 下载图表 | `downloadVisual` / `svgToPng` | Mermaid/SVG 经 `inlineSvgComputedStyles` 内联计算样式后转 PNG；HTML 组件下载源码 |

导出与渲染**共享同一套解析结果**（`msgParts` / `activePath`），因此导出内容与界面所见严格一致（WYSIWYG）。

---

## 11. 关键设计权衡小结

1. **单文件 vs 可维护性**：牺牲模块化，换取「一个文件即全部、可离线双击运行」的极致分发体验。
2. **防御式解析 vs 严格校验**：用 `pick` + 结构特征分类替代 schema 校验，最大化兼容 Claude 各版本导出差异。
3. **手写渲染 vs 引入库**：自研 `md` 渲染器与纯 SVG 图表，除必需的 Mermaid/JSZip 外零依赖，减小体积与联网需求。
4. **sandbox iframe 渲染富组件**：在展示 Claude 生成的 HTML/SVG 的同时，隔离其脚本能力，兼顾还原度与安全。
5. **解析/呈现解耦**：引用用哨兵内嵌、分支用元数据标记、导出复用解析结果，使同一份解析驱动「浏览 / 搜索 / 统计 / 导出」多种消费方。

---

## 附：核心函数速查

| 阶段 | 关键函数 |
| --- | --- |
| 导入分类 | `handleFile` · `loadZip` · `ingest` · `afterDataLoaded` |
| 数据模型 | `pick` · `conv*` 读取器 · `msgHasRenderableContent` · `designChatToConv` |
| 内容解析 | `msgParts` · `readArtifact` · `activePath` · `buildFileChain` · `summariseTool` |
| 渲染 | `renderConv` · `renderMessageFlow` · `renderThinkingBlock` · `renderVisual` · `iframeFor` · `md` · `citeChips` |
| 资源 | `registerFile` · `rememberUploadAsset` · `lookupUploadAsset` |
| 搜索 | `apply` · `snippet` · `runCSearch` · `focusMatch` |
| 统计 | `computeStats` · `renderStats` · `svgLineChart` · `barChart` · `donutChart` |
| 导出 | `exportMarkdown` · `exportPDF` · `downloadVisual` · `svgToPng` |
