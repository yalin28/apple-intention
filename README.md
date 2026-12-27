# Apple Intention

将 *Designed by Apple — Intention* 参考影片中的文字、圆点、细线与黑白转场，重建为滚动驱动的单页。可随时打开「对比原片」，同步查看参考视频和网页绘制结果。

[已发布版本](https://yalin28.github.io/apple-intention/) · [执行文档](docs/EXECUTION_PLAN.md) · [参考素材索引](reference/README.md) · [绘图预览说明](docs/previews/README.md)

![绘图预览：enhances each life](docs/previews/frames/078.000s-enhances-life.png)

> 上图保留初版绘图预览。当前实现的浏览器测试与原片对照见[验证记录](#验证记录)。

## 实现内容

- 单个 `index.html`，内联样式、动画逻辑、运动数据和字形图，无构建工具或后端。
- 使用 **Lenis 1.3.26 + GSAP 3.13.0 + ScrollTrigger 3.13.0**，从固定版本 CDN 加载。
- 20 个场景共用一条线性时间轴。相同的滚动距离对应相同的原片时长，正向、反向和跳转都按当前位置求值。
- 依据原片帧号记录开场描线、弹跳、双圆相交、粒子景深、放射线和圆盘的运动。内嵌一张透明字形图，按词组控制入场、移动、擦除与遮罩。
- 优先在 Web Worker 中使用 OffscreenCanvas 和 WebGL 2 批量绘制。主线程负责滚动，绘制繁忙时只保留最后一次位置。兼容主线程绘制和 Canvas 2D，画布像素预算约 520 万。
- 桌面以 1920×1080 为基准。竖屏收窄水平取景范围，调整偏左的句子，横竖屏切换时保留进度。移动端触摸沿用原生滚动。
- 保留完整英文稿，支持减少动态偏好、强制颜色模式和依赖加载失败时的静态回退。
- 普通滚动仅运行网页动画。首次开启对比时才加载 MP4，静音播放原片。两个模式使用同一套网页绘制代码。

普通滚动从第 32 帧首次出现的 `if` 到第 2169 帧的落款，帧号从 0 算起。总距离为视口高度的 31 倍，计算时最小高度取 640 像素。网页约 334 KiB，包含字形、轨迹和粒子数据。

## 对比原片

1. 点击右上角「对比原片」。在页面开头或结尾会从片头播放，中途打开则从当前画面继续。桌面左侧原片、右侧网页，手机上方原片、下方网页。对比始终保持 16∶9，包含片头和片尾黑帧。
2. 点击任一画面单独查看，再点一次返回双画面。底部可以暂停、继续和拖动进度。进度条获得焦点后可用左右方向键逐帧查看。
3. 点击「退出对比」回到对应滚动位置。`Esc` 会先退出单独查看，再退出对比。

## 本地运行

克隆仓库后，联网直接打开根目录的 `index.html` 即可。也可以用任意静态服务器，例如：

```bash
git clone https://github.com/yalin28/apple-intention.git
cd apple-intention
python3 -m http.server 8000
```

然后访问 [localhost:8000](http://localhost:8000)。向下滚动推进，向上滚动回退，停止滚动后画面随短暂惯性收敛。没有滚动吸附或强制整屏翻页。

仓库版通过 CDN 加载三个固定版本的动画库。需要对比时，请让 `reference/video/designed-by-apple-intention-1080p.mp4` 保持原来的相对路径。移走视频不影响普通滚动。

## 仓库结构

```text
apple-intention/
├── index.html                         # 单文件应用
├── README.md                          # 项目说明与原始提示词
├── .github/workflows/pages.yml        # GitHub Pages 发布
├── docs/
│   ├── EXECUTION_PLAN.md              # 分镜、实施与断点交接记录
│   ├── asset-manifest.json            # 素材路径、时间码、尺寸与 SHA-256
│   └── previews/
│       ├── README.md                 # 预览生成方式与验证边界
│       ├── frames/                   # 8 张精选网页绘图预览
│       └── contact-sheets/           # 2 张最终绘图联系表
└── reference/
    ├── README.md                     # 参考素材说明与索引
    ├── video/                        # 对比模式按需加载的原始 MP4
    ├── frames/                       # 24 张精选视频参考帧
    └── contact-sheets/                # 4 张全片总览 + 8 张转场细览
```

根据归档时的选择，只保留联系表和精选关键帧，共 **46 张图片**。视频与图片合计约 **14.55 MiB**；没有提交全部逐帧提取文件、下载的第三方库、临时脚本或模块缓存。

独立画面采用 `078.000s-enhances-life.png` 这样的名称：前三位为秒数，小数部分为毫秒，后缀描述画面。网页绘图预览的时间码表示对应的**参考影片时间**，不代表浏览器滚动位置或实际播放时间。

## 原始提示词

下面只记录本次项目的用户任务提示词与关键选择，不包含运行环境、账户信息或全局代理指令。第一条中的原始附件现归档于 [`reference/video/designed-by-apple-intention-1080p.mp4`](reference/video/designed-by-apple-intention-1080p.mp4)。

### 1. 先分析视频，输出执行文档

```text
根据 [designed_by_apple_-_intention (1080p).mp4] 视频，用 Lenis + GSAP + ScrollTrigger 实现鼠标滚动驱动的单网页（单个.html文件），让网页的交互和视频一致。做到合理的滚动触发，让交互丝滑性能优异，不用处理音频。

先整体梳理输出一个md 执行文档，方便后续我token不够任务中断的时候可以和根据文档继续执行。

先输出执行文档，不要写代码。
```

说明：为适应仓库目录，上述附件链接仅保留原文件名；任务正文保持原文。

### 2. 开始实现

```text
开始编写代码
```

### 3. 归档并发布

```text
https://github.com/yalin28/apple-intention

我创建了一个仓库，想要跑记录这次完成的内容。

1. 把本地文件夹名字和仓库名对应并关联仓库
2. 把刚才你处理的截图放入仓库，做好合理的命名和文件夹管理
3. 把我的提示词写到README中，写好合理的README
4. 把参考视频也放入到仓库中
5. 完成后提交并推送到远端把HTML构建为github pages

有不确定的和我对齐后开始行动
```

截图归档范围的确认：

```text
只保留联系表和精选关键帧，减少仓库文件数量
```

## 验证记录

在 Apple M3、无头 Chrome 159、1920×1080、DPR 1 下，对比初版（`f0a0655`）和新版。在全片 20 个位置各发送一次 ±120 像素滚轮输入，正反方向交替。两版在同一处均为静帧，其余 19 组以 Chrome 合成呈现时间计时。

| 指标 | 初版 | 当前实现 |
| --- | ---: | ---: |
| 输入至首次画面变化，中位数 | 35.30 ms | 26.81 ms |
| 输入至目标画面，中位数 | 934.09 ms | 74.89 ms |
| 输入至目标画面，平均值 | 852.92 ms | 76.03 ms |
| 输入至目标画面，第 95 百分位 | 938.81 ms | 86.79 ms |

输入到目标画面的中位延迟降至原来的约 1/12.47。主要改进来自缩短滚轮缓动尾段。首次画面变化的中位延迟改善约 1.32 倍。测试止于浏览器合成呈现，不含物理显示器响应。结果仅适用于该桌面测试路径。

Chrome 已检查完整同步播放、双画面切换、拖动与键盘步进、滚轮、模拟触摸、横竖屏切换、减少动态偏好、Worker 和 WebGL 回退。另以 7 种尺寸正反向检查绘图数据。粒子边缘、细线、景深和视频纹理仍有差异。未测手机真机、Safari 或 Firefox。详见[执行记录](docs/EXECUTION_PLAN.md#11-断点交接记录)。

## GitHub Pages

[`pages.yml`](.github/workflows/pages.yml) 使用 GitHub 官方 Pages Actions，在 `main` 上修改 `index.html`、原片或发布工作流时自动触发，也支持从 Actions 页面手动运行。

工作流将 `index.html`、对比用的 MP4 和 `.nojekyll` 打包到 `_site/`。参考图和文档只存放在仓库里。部署进度和结果可在 [Actions](https://github.com/yalin28/apple-intention/actions/workflows/pages.yml) 查看。

首次发布已成功：[部署记录](https://github.com/yalin28/apple-intention/actions/runs/34296794345)，发布源提交为 `e906462`。已通过 HTTP 确认线上页面返回 200，且 HTML 与本地文件逐字节一致。该上线检查不包含浏览器交互和帧率实测。

## 参考与致谢

- 参考影片：*Designed by Apple — Intention*。原始用户提供文件为 1920×1080、约 90.985 秒、23.976 fps，影片、文案和品牌归其权利人所有。本项目是学习与记录性质的独立技术复现，非 Apple 官方项目。
- [Lenis](https://github.com/darkroomengineering/lenis)
- [GSAP 与 ScrollTrigger](https://gsap.com/docs/v3/Plugins/ScrollTrigger/)
- [GitHub Pages 自定义工作流文档](https://docs.github.com/en/pages/getting-started-with-github-pages/using-custom-workflows-with-github-pages)
