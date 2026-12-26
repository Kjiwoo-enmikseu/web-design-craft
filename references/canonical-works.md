# 参考作品库 · 2022–2026 真实顶尖网页评选

评选口径不是「获奖最多」，而是三条：**造型语言不可替代 / 内容与形式咬合 / 系统细节做到极致**。奖项与色值均来自 Awwwards、FWA、Webby 官方页面与公开案例报道。

## 先说结论：它们真正的共性

| 共性 | 数据 / 证据 | 对设计的意义 |
|---|---|---|
| **一个不可替代的母题** | KPR＝一个按住手势；Igloo＝一种冰的材质；Bruno＝一辆可驾驶的卡车；Pangram＝字形本身；Obys＝留白与字形权威 | 先有母题，再有页面；不是先选版式再填内容 |
| **色彩极窄** | KPR 1 色 `#6D64A3`；Lando Norris 2 色；Igloo 2 色；Mana 2 色；Obys 严格单色；Pangram 3 色 | 不是「颜色搭得和谐」，是**克制到只剩一个决断** |
| **尺度极端** | Obys / Pangram / Lando 的展示字号与正文形成 10 倍以上差距，留白大到成为主体 | 平均值＝AI 味；极端才产生记忆 |
| **交互即叙事** | KPR 的 click-and-hold 切换两个世界；Persepolis 的滚动路径复刻使臣入城路线 | 动效不是「让页面活起来」，而是内容本身 |
| **反面警示** | 2025 年 47 个 Awwwards SOTD 中 89% 用 GSAP、76% 用 Three.js/WebGL、62% 用平滑滚动 | 盲目抄获奖站＝掉进「WebGL 滚动叙事」这套新行业模板 |

## 九个精选作品

### 第一梯队 · 概念与造型原创

**1. KPR — Resn（Awwwards SOTY 2022，SOTD 7.98）**
- URL：`https://awwwards.com/sites/kpr`
- 色板：单色 `#6D64A3`
- 母题：**click-and-hold（按住即切换世界）**。一个手势同时驱动 WebGL 几何、空间音频、镜头与叙事层。
- 造型：未来主义海报 + 漫画分镜，高留白网格、粗体字，定制变宽与 ink-trap 字体 ABC Whyte；Stencil Buffer 让一个 3D 场景遮罩另一个。
- 可迁移：把一个核心动作做成整个站点的语法，其余全部围绕它服务。

**2. Bruno Simon folio-2025（FWA of the Year 2025 + People's Choice，25 年来首个单人双料）**
- URL：`https://bruno-simon.com`
- 母题：**作品集就是一辆可驾驶的红色玩具卡车与物理游乐场**。
- 造型：玩具感开放世界、天气、昼夜、赛道、成就；Three.js + TSL 一套代码跑 WebGPU/WebGL，Rapier 物理，Blender 建模 + 实例化剔除，MIT 全开源。
- 可迁移：重新发明「载体」而不是装饰「载体」。简历不必是列表，可以是可进入的空间。

**3. Persepolis Reimagined — Monks × Getty（2022 Awwwards SOTY + FWA FOTY + Webby）**
- URL：`https://awwwards.com/sites/persepolis-reimagined`
- 色板：`#987654` / `#D14836` / `#ECD06F`
- 母题：**考古级 WebGL 重建，滚动路径复刻古代使臣进入波斯波利斯的真实路线**。
- 造型：与 Getty 策展人、历史学家历时数月共创；铭文音频朗读、文物回嵌原房间、全局地图非线性探索；光照与表面细节烘焙进贴图以兼顾移动端性能。
- 可迁移：技术预算的全部投入都指向同一个文化事实，而不是炫技。

### 第二梯队 · 造型权威与系统克制（最值得「去 AI 味」借鉴）

**4. Obys Agency（及其 2026 SOTM《Grids》、Kopetzki 等作品）**
- URL：`https://obys.agency`
- 色板：严格单色 `#000000` / `#FFFFFF` / `#C9C9C9`
- 造型：Didone 衬线巨大紧密展示字 + 11px 正文；**0 圆角、0 阴影、1px 黑白实线**；极端垂直留白；`cubic-bezier(.16,1,.3,1)` 的 clip-path 与 transform 动效。
- 可迁移：证明完全不用 3D、渐变、卡片，也能靠尺度、留白、字形建立压倒性设计权威。这是「伪编辑风」最好的解药。

**5. Pangram Pangram Foundry — Locomotive（Awwwards SOTY 2021）**
- URL：`https://awwwards.com/sites/pangram-pangram-foundry`
- 色板：`#000000` / `#9C9C9C` / `#FFFFFF`
- 母题：**字体本身即全部视觉**，字形被放大到建筑尺度，交互演示字重与可变轴。
- 可迁移：内容即形式的最纯粹示范。删掉所有装饰后，还剩下什么？剩下那个最强的东西就够了。

**6. Lando Norris — OFF+BRAND.（2025 Awwwards SOTY + 2026 Webby Sports）**
- URL：`https://www.awwwards.com/sites/lando-norris`
- 色板：仅两色 `#D2FF00` + `#111112`
- 造型：实时 glTF 头盔、深度图视差、shader 动态遮罩、手势交互、赛车仪表数据（圈速/名次/赛道）；SOTD 8.18，创意分 8.71 高于可用性 7.9。
- 可迁移：两色撞色 + 人物能量可以撑起整个系统；评审愿意为「有性格」牺牲一点点保守可用性。

### 第三梯队 · 材质与系统细节

**7. Igloo Inc — abeto（Awwwards SOTY 2024，SOTD 7.92）**
- URL：`https://awwwards.com/sites/igloo-inc`
- 色板：`#b6bac5` / `#383e4e`
- 母题：**一种被完全掌控的「冰」材质**——折射、菲涅尔、霜冻、焦散自定义 shader；一次滚动即一段相机旅行，把公司故事写进场景本身。
- 可迁移：选一种材质，吃透它，让全站只说这一件事。

**8. Mana Yerba Mate — Louis Paquet（2023 Awwwards E-commerce SOTY，SOTD 8.03）**
- URL：`https://www.awwwards.com/sites/mana-yerba-mate`
- 色板：`#FFD372` + `#F15B40`
- 造型：泡泡转场、3D 滚动动画、彩色文字动效、Super Mario 式页脚。
- 可迁移：把产品的「能量感」转译成整个界面的物理性格，连页脚都在说同一件事。

**9. Google Fonts Redesign / Spotify Web Player（2024 Webby Best UI / Best UX）**
- 非 3D 路线的天花板：字体本身作主视觉、变量字体交互预览；深色高对比、渐进揭示、研究驱动的无障碍与层级。
- 可迁移：「开拓性」不等于 WebGL。系统级严谨本身就是顶级设计。

## 如何真正「参考」而不是「抄」

1. **先写下页面任务与限制**，再选 1–2 个结构对得上的作品，不要按好看程度收藏截图。
2. **只借母题与决策逻辑，换上自己的材料**：借 KPR 的「一个手势切两层」，不借紫色；借 Obys 的「0 圆角 + 极端留白」，不借具体字形；借 Pangram 的「内容即主视觉」，不借黑白。
3. **拆出参数再重组**：色数、字号比、留白比、圆角、动效曲线、信息层级——先定这几个数，再写第一行代码。
4. **警惕获奖公式**：不要默认上 GSAP + WebGL + Lenis + 滚动叙事；内容不需要时，它们只是更贵的噪音。
