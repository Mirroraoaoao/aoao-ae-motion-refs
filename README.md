# aoao-ae-motion-refs｜小白也能抄作业的 AE 顶级动效参考库

> **一句话说清这是什么项目：**  
> 这是一份给**非专业后期 / AI 视频玩家**准备的**「AE 商业动效找参考 + 喂 AI 抄作业开源指南」**（不是 `.aep` 工程源码包，也不是盗版素材搬运库）。

## 这是什么项目？解决什么问题？

用 AI 做商业级视频特效时，90% 卡住不是模型不行，而是两个很现实的问题：
1. **没见过足够多顶级商业动效**，不知道还能做成什么样；
2. **嘴上形容不出“高级感”**，叫不出“液态铬”“径向动态模糊”“Match Cut”这些专业词，纯靠打字 AI 根本猜不透你要的光影和节奏。

最省事的解法，是**直接找一段 5 秒左右的顶级参考视频，拖进 Flova Koda 这类支持视频参考的 AI 后期 Agent 里让它看懂风格、替换成你的内容再局部微调**。

这个仓库就是为了帮你省去满世界找片和查术语的时间，里面整理了 4 样直接能用的干货：
- **11 个顶级商业动效参考神站导航**（5 大苹果/Nike 御用工作室官网 + 6 大技法/灵感库）
- **20 种外包最贵 AE 特效的中英找片词典**（照着英文词去搜，一搜一大把）
- **万能「拖视频复刻 + 时间线标注精修」口令公式**（直接复制填空用）
- **本次同模型实测对比预览**（Codex 纯代码 vs Flova Koda 实机战绩与抽帧对照）

> **版权与合规声明**：本仓库**不搬运、不存储任何第三方有版权的商业原片或付费模板文件**，所有参考入口均为正规官网外部导航链接；`demos/` 目录仅展示作者本人 100% 原创实测产出的静态抽帧对比图。

---

## 一、3 步极简抄作业工作流（零 AE 基础上手）

1. **找参考（1 分钟）**：从下方 11 个顶级工作室与动效神站里，按「20 种特效找片词典」搜英文关键词，挑一段 5 秒左右你觉得最帅的动效短片；
2. **喂 Agent（10 秒）**：直接把参考视频拖进 **Flova Koda**（或其他支持视频参考的 AI 后期工作台），套用下方「万能抄作业填空句式」，把原片文字/产品安全替换成你自己的内容；
3. **局部精修 + 质检（1 分钟）**：出初稿后不用推倒重来，直接在时间线上停帧**标注画框**说出哪里别扭，按 **`V` 键**秒切改前改后对比（支持保留 V1/V2/V3/V4/V5 版本历史），交片前跑一遍 Agent 自动质检查黑屏/爆音即可。

---

## 二、顶级 AE / C4D 商业动效参考神站导航（直接看百万级广告片！）

### A. 世界顶级商业动效工作室官网（苹果 / Nike 御用，审美上限最高！）
| 工作室 | 直达链接 | 拿手绝活（直接找 5 秒高能片段当参考！） |
| :--- | :--- | :--- |
| **ManvsMachine** | https://mvsm.com | **苹果官方御用动效工作室！** 极简硬核硬件微距、顶级材质光影与丝滑镜头编排 |
| **FutureDeluxe** | https://futuredeluxe.com | **液态铬 / 流动金属 / 光学流体天花板**，虹彩反光、流体动力学、科幻级视觉包装 |
| **Tendril** | https://tendril.studio | **超写实 3D 产品与玻璃金属光学大师**，极佳的景深、材质微距与情绪转场 |
| **Panoply** | https://panoply.co.uk | 顶级品牌 CGI 概念片与高级动态图形整合 |
| **Buck** | https://buck.co | 全球顶尖混合媒介与爆款动态排版（Kinetic Typography）、高频黑白快切与多格分屏 |

### B. 技法百科 & 精选动效灵感库
| 网站 | 直达链接 | 核心定位 & 怎么用最爽 | 推荐搜索关键词 |
| :--- | :--- | :--- | :--- |
| **Eyecannndy** | https://eyecannndy.com | **视觉技法大百科（首推！）**，按运镜/后期技法分类，循环动图一眼看懂特效名字 | `Match Cut`, `Motion Blur`, `Typography`, `Split Screen`, `Morphing` |
| **Art of the Title** | https://www.artofthetitle.com | **电影与发布会片头天花板**，学习顶级动态排版构图、字距留白与叙事转场节奏 | 浏览精选片头合集（Film / Conference Titles） |
| **Behance (3D / Motion)** | https://www.behance.net/galleries/3d-art | 全球独立 3D / AE 大神作品集，海量 C4D + Octane 液态金属与商业概念片 | `liquid chrome 3D typography`, `Apple motion design`, `C4D showreel` |
| **Motionographer** | https://motionographer.com | 全球动效行业权威策展站，每日精选顶级工作室 Showreel 与拆解 | 浏览首页精选或搜 `3D typography` / `commercial` |
| **Jitter Templates** | https://jitter.video/templates | **极简 2D 排版/UI 快切参考**（偏轻量扁平产品演示，适合快速抄卡点节奏） | `Text`, `Video titles`, `Devices`, `Ads` |
| **B 站 / YouTube（最快！）** | 直接站内搜 | 国内秒开，一搜一大把 3 万–30 万预算级商业 Showreel 与 C4D/AE 包装合集 | `C4D 液态金属 字体动画`、`三维动效 showreel`、`Apple Don't Blink`、`FutureDeluxe showreel` |

---

## 三、20 种外包最贵 AE 特效中英找片词典

> 看到帅特效不知道怎么搜？直接复制表里的 **英文搜片词** 去上面 11 个站一搜一大把：

### 1. 复杂光学材质与滤镜（传统需 Element 3D / Optical Flares / RSMB）
| # | 中文俗称 | 英文搜片关键词 | 传统 AE 痛点 | 优先去哪找参考 |
| :-: | :--- | :--- | :--- | :--- |
| 1 | 液态铬流动金属字 | `Liquid Chrome Typography` | 需 C4D/E3D 环境贴图 + 流动法线贴图 | FutureDeluxe / Behance |
| 2 | 霓虹熔流/熔蜡垂滴 | `Melting Neon / Fluid Type` | 流体模拟 + 辉光多层叠色，渲染极慢 | Eyecannndy / Behance |
| 3 | 玻璃折射与光学色散 | `Glass Refraction / Chromatic Aberration` | 置换图（Displacement Map）+ RGB 分离微调 | Tendril / FutureDeluxe |
| 4 | 径向动态模糊穿镜 | `Radial Zoom Blur Transition` | 需 RSMB + 速度曲线对齐，极易生硬发糊 | Eyecannndy / FutureDeluxe |
| 5 | 电影横条镜头光斑 | `Anamorphic Lens Flare` | 需 Optical Flares 精细控光防过曝 | Art of the Title / ManvsMachine |

### 2. 真实 3D 空间遮挡与硬件微距（最容易拉出“高级感”）
| # | 中文俗称 | 英文搜片关键词 | 传统 AE 痛点 | 优先去哪找参考 |
| :-: | :--- | :--- | :--- | :--- |
| 6 | 3D 物体绕字前后遮挡 | `3D Orbit Text Occlusion` | 需 Z 轴深度通道 / 双层遮罩逐帧抠合 | Behance / Motionographer |
| 7 | 浅景深微距擦镜飞掠 | `Shallow Depth of Field Macro Flyby` | 需开启 3D 摄像机光圈焦距与前景分层虚化 | ManvsMachine / Tendril |
| 8 | 3D 空间弧形画面墙 | `3D Curved Video Wall` | 几十个图层 3D 空间弧度排布 + 摄像机穿行 | Panoply / Buck |
| 9 | 3D 翻转卡片与展开 | `3D Flip Card UI Motion` | 多层父子级联 + 真实背光阴影同步 | Jitter / Buck |
| 10 | 实拍空间贴合追踪 HUD | `3D Camera Tracking HUD` | 3D 摄像机反求追踪 + 透视贴合极耗时 | Eyecannndy / Behance |

### 3. 高频动态排版与卡拍剪辑（Apple《Don't Blink》灵魂）
| # | 中文俗称 | 英文搜片关键词 | 传统 AE 痛点 | 优先去哪找参考 |
| :-: | :--- | :--- | :--- | :--- |
| 11 | 高频 Match Cut 同形转场 | `Match Cut Transition / Graphic Match` | 每 0.25 秒精准对位中心锚点与圆形轮廓 | Buck / Eyecannndy |
| 12 | 多格同步分屏矩阵 | `Multi-Grid Split Screen Sync` | 4 格/16 格独立动画 + 全员严格踩鼓点 | Buck / Eyecannndy |
| 13 | 巨物极速排版穿字 | `Oversized Kinetic Type Zoom` | 超大矢量防锯齿 + 穿入字母空洞平滑接镜 | Jitter / Art of the Title |
| 14 | 网页/弹窗高频快切 | `UI Window Rapid Cut` | 几十个弹窗图层错峰入场与弹性曲线 | Jitter / Buck |
| 15 | 速度曲线骤停冲刺 | `Speed Ramp / Graph Editor Snap` | 需在 AE 曲线编辑器反复手搓极陡贝塞尔坡度 | Eyecannndy / Motionographer |

### 4. 情绪反转、粒子动力学与商业收尾
| # | 中文俗称 | 英文搜片关键词 | 传统 AE 痛点 | 优先去哪找参考 |
| :-: | :--- | :--- | :--- | :--- |
| 16 | 两段式极静→爆发反转 | `Silence to Drop Contrast Edit` | 音画抽真空倒吸 + 临界帧爆发精准卡拍 | Eyecannndy / Art of the Title |
| 17 | 粒子/光流 3D 汇聚定标 | `Particle Logo Convergence` | 需 Particular/Form 粒子反演动力学解算 | Panoply / Tendril |
| 18 | 故障毛刺信号干扰 | `RGB Glitch / Signal Distortion` | 置换噪波 + 扫描线 + 音频失真同步 | Eyecannndy / Behance |
| 19 | 磨砂玻璃质感字幕条 | `Frosted Glassmorphism Title` | 背景实时模糊遮罩 + 细描边微光防发脏 | Jitter / Behance |
| 20 | 金属拉丝扫光定版 | `Brushed Metal Light Sweep` | 高光斜向扫掠 + 边缘反光衰减克制收尾 | ManvsMachine / FutureDeluxe |

---

## 四、万能「拖参考视频抄作业」公式（适用于 Flova Koda 等后期 Agent）

### 1. 拖入参考视频后的一句话万能填空模板
```text
参考这条视频的【保留项：如 光学材质质感 / 极简黑白高反差 / 镜头运动速度曲线 / 128 BPM 卡点节奏】，
帮我全新制作一段【时长，如 6 秒】、16:9（1920x1080）的原创动效：
把画面主体与文字完全替换为【你的文字/产品/Logo】，
整体配色改为【你的主色调，如 纯黑+液态铬银蓝 / 纯黑+纯白+电光蓝】，
保留高端商业广告质感，不要照搬原片文字、商标或具体画面内容，同步配上契合节奏的音效。
```

### 2. 出初稿后的 3 句高频「时间线标注画框精修 & 质检」口令
- **消除分镜拼接感 / 做连续运镜**（时间线停帧标注）：
  `这里到下一镜的过渡还有点素材拼接感，改成连续推进的同轴运镜过渡，保持暗部边界自然融合，注意动效丝滑度和 BGM 鼓点卡拍。`
- **救塑料感 / 升级商业金属材质**（停帧框选主体）：
  `把框选区域升级为拉丝钛金属或液态铬质感，增加随镜头游走的冷蓝+银白高光反射和边缘微弱光学色散，背景保持纯黑干净不发灰。`
- **交片前一键防翻车质检**：
  `对整条成片执行交付前全片质检：自动排查异常黑屏帧、音画不同步、爆音削波、字幕过暗或被遮挡、以及转场穿帮问题，定位到时间码并直接修复。`

---

## 五、本次真机实测战绩预览（Codex vs Flova Koda · 同用 6.3 Astra）

> 以下均为作者在 **Flova Koda（`Flova 6.3 Astra Max`）** 实机跑通的 100% 原创实测数据，对照组为此前用 **Codex（`GPT-6.3 Astra Ultra`）** 纯代码直出的旧片与同题复刻：

| 实测案例 | 底层模型 | 实际耗时 | 核心攻克 AE 难点 |
| :--- | :--- | :---: | :--- |
| 旧片对照：`Apple-Aoao`（30.5s） | Codex · GPT-6.3 Astra Ultra | **16 分 27 秒** | 纯 Python/OpenGL 素模偏塑料，无时间线，改 1 处细节需重写重跑代码 |
| 超帅动效 1：`光圈脉冲 · FAST/SHARP/PURE/PRO`（6s） | Flova Koda · 6.3 Astra Max | 拖参考片直出 | 极速黑白反相快切 + 光学光圈微距 + 点阵声波 + 4×4 棋盘格同步矩阵 |
| 超帅动效 2：`SOUND · 钛金属声腔`（6s） | Flova Koda · 6.3 Astra Max | **11 分 49 秒** | 拉丝钛金细密网罩 + 暖橙冷银声学光丝穿镜 + 旋转动态模糊 + 液态铬虹彩大字 `SOUND` |
| 超帅动效 3：`NEXT LEVEL · 电光蓝`（6s） | Flova Koda · 6.3 Astra Max | **7 分 04 秒** | 电光蓝黑白撞色 + 高速横向动态模糊残影 + 不对称高密度多格分屏排版 |
| 零文字主片：`《Apple · 一转之间》V5`（15s） | Flova Koda · 6.3 Astra Max | **约 10 分钟出初版**（V1→V5 局部精修） | 全片零文字，只用苹果硬件与纯色背景，滚花表冠/蓝宝石镜组/阳极铝壳 + **三圆合一纵向三材质无缝拼合** |

### 新旧苹果宣传片 5 组同画面视觉反差（Codex 旧片 vs Flova Koda《一转之间》V5）

![Codex 旧片 vs Flova Koda V5 视觉反差](demos/codex_vs_koda_v5_contrast.jpg)

### 3 组「拖参考视频直出」AE 特效实测抽帧

| 超帅动效 1｜光圈脉冲（4×4 棋盘格快切） |
| :---: |
| ![Demo 1](demos/demo1_aperture_pulse.jpg) |

| 超帅动效 2｜SOUND 钛金属声腔（11 分 49 秒） |
| :---: |
| ![Demo 2](demos/demo2_sound_titanium.jpg) |

| 超帅动效 3｜NEXT LEVEL 电光蓝（7 分 04 秒） |
| :---: |
| ![Demo 3](demos/demo3_next_level.jpg) |

---

*整理维护：[@aoaoao](https://x.com/aoaoao)｜如果这个参考库帮你省下了外包费或学 AE 的头发，欢迎点个 **Star ⭐**，也欢迎提 Issue 补充你私藏的免费动效神站！*
