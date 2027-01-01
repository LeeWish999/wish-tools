# 小巧思（wish Tools）

「微室」的一些小巧思源码。展示在 leewish.xyz 和 (???)leewish.xyz 的「小巧思」页。

## 收录内容

| 文件 | 是什么 | 在线使用 |
| --- | --- | --- |
| `sprite2gif.html` | 精灵图（动作分解图）→ GIF 工具 | 站内提供在线版 |
| `deepseek-kit.html` | DeepSeek 工具箱（搜索/抓取/OCR/ASR/TTS/用量） | 站内提供在线版；需在页内填自己的 DeepSeek API Key |
| `file_cleaner.pyw` | 文件清理助手（Windows 磁盘清理 + AI 分析/主对话） | 下载后运行（需 Python 3） |
| `namer.html` | 有机物命名助手（画结构 ⇄ 系统命名） | 站内提供在线版；名称→结构需在页内自填大模型 Key |
| `pindou.html` | 拼豆图纸工具（.ase / 图片 → 拼豆色号图纸） | 站内提供在线版 |
| `mp4-wav.html` | MP4 ⇄ WAV 互转（本地音视频小工具） | 站内提供在线版 |
| `organic_color_tuner.html` | 有机元素配色调试器（化学结构图调色） | 站内提供在线版 |
| `inorganic_color_tuner.html` | 无机元素配色调试器（元素周期表 + 3D 晶体结构调色） | 站内提供在线版 |
| `periodic_table.py` | A3 元素周期表生成器（可打印） | 下载后本地运行 |
| `folder_launcher.py` | 文件夹快捷启动器（Windows 小工具） | 下载后本地运行 |
| `ocr-center/` | 书籍数字化工具集（PDF↔图片、OCR 转 Markdown） | 下载后本地运行 |
| `sd-tools/` | SD 素材工具链（RPG Maker 像素素材） | 下载后本地运行 |
| `folder_size.bat` | 文件夹大小排序器（Windows） | 下载后本地运行 |
| `wifi_password_viewer.bat` | WiFi 密码查看器（Windows） | 下载后本地运行 |

## sprite2gif.html —— 精灵图转 GIF 工具

把角色的"动作分解图"（单列 / 单行 / 多行×多列网格）一键合成循环播放的 GIF。

- 自动识别帧数与网格；细武器 / 特效跨行不粘连
- 智能去背（边缘漫水，不会误伤白色衣物）；帧延时、放大倍数、播放方向可调
- 支持批量：一次拖入多张图、逐组导出
- 单文件、免安装、免上传：全程本地处理，断网也能用
- 用法：用 Chrome / Edge 打开 → 拖入 / 粘贴图片 → 选动作 → 生成 → 下载

## mp4-wav.html —— MP4 ↔ WAV 转换工具

纯浏览器本地处理，不上传任何文件：MP4 / M4A / MOV / WebM 转 WAV，WAV 加画面封装成 MP4。

- MP4 → WAV：可探测原始采样率，输出 48000 / 44100 Hz，16-bit PCM 或 32-bit float WAV
- WAV → MP4：支持 PCM 8/16/24/32-bit、IEEE float 32/64-bit 与 WAVE_FORMAT_EXTENSIBLE；输出 1280×720 25fps H.264 + AAC-LC，可加封面图
- 解码与编码使用浏览器原生 Web Audio / WebCodecs，封装使用内联的 mp4-muxer
- 单文件、离线可用：用 Chrome / Edge 打开即可


## organic_color_tuner.html —— 有机元素配色调试器

给化学结构式配图调色的单文件小工具：顶栏切换黑底（微室定稿色）/ 白底（RDKit 原色）两套模式，点元素卡片改颜色，内置颜色选择器（HEX / RGB / CMYK / HSV / HSL），7 张分子预览实时重算，可复制配色 JSON。

- 黑底默认：O #ff1904、N #00a1ff、F #e0ff00、Cl #00ff00、Br #ff6e00、I #7000ff、S #ffd501、P #ff9a00
- 白底默认：RDKit 原色；两套配色各自独立可调
- 单文件、离线可用：用 Chrome / Edge 打开即可


## inorganic_color_tuner.html —— 无机元素配色调试器

给无机晶体结构配图调色的单文件小工具（内联 3Dmol.js 与 CIF 结构数据）：118 格元素周期表（镧系/锕系另排、按类别区分纹理），点元素调色，内置 3D 晶体结构预览（可拖动旋转、球棍/空间填充/线框/晶胞框、自动旋转），黑底/白底双模式，改色实时重算，可复制配色 JSON。

- 黑底默认：Jmol/CPK 常见色；白底默认：同色但 H 用灰色；两套配色独立可调
- 单文件、离线可用：用 Chrome / Edge 打开即可


## namer.html —— 有机物命名助手

画有机结构 ↔ 系统命名互转（Reactio Draw 外壳单文件）：

- 系统命名三版切换：英文 IUPAC（Octet Draw / OPSIN 回验）、旧版中文 1980、新版中文 2017
- 名称 → 结构、立体化学 R/S、E/Z、费歇尔投影
- 模型供应商：DeepSeek（默认）、OpenAI、Claude、自定义 OpenAI 兼容接口；Key 存在浏览器 localStorage，首次使用需自行填写
- 黑底 / 白底双配色（可整体切换，也可分别调画布 / 侧栏 / 元素配色）
- 单文件 HTML：用 Chrome / Edge 打开即可

## file_cleaner.pyw —— 文件清理助手

Windows 桌面磁盘清理助手（单文件 .pyw，只用 Python 标准库 + tkinter）：

- 资源管理器式浏览 / Ctrl 多选 / 右键菜单 / F2 重命名 / 复制文件名与路径；扫描文件夹大小、按大小排序（点表头切换升降序）
- AI 分析：DeepSeek / OpenAI GPT / Claude / 自定义 OpenAI 兼容供应商，逐项给出 是什么 / 保留·可删·建议迁移 / 理由；信息不足时会先反问（最多 3 轮），可多会话并行
- 迁移：复制→核对大小→删源，后台线程执行，校验目标盘空间、防嵌套、重名自动加后缀
- 删除：可选移到回收站或直接删除（盘根与 Windows 目录有保护）
- 标记 ★ 与监视 ◉：监视文件/文件夹变化，留快照与 diff 文件，重启自动恢复
- 右上「主对话」：用中文直接下指令让 AI 调程序动作（列目录/扫描/排序/AI 分析/迁移/删除/标记/监视/PowerShell 命令等），权限模式可选「逐次确认」或「完全访问」
- 运行：Windows + Python 3（带 tkinter），双击运行；首次运行在脚本同目录生成 `cleaner_data/`，右下角「AI 设置」里填自己的 API Key（本地保存，不在代码里）

## deepseek-kit.html —— DeepSeek 工具箱

浏览器直连 DeepSeek API（`https://api.deepseek.com/v1/tools/*`）的单文件工具箱：

- 六页：搜索 / 抓取 / OCR / ASR / TTS / 用量统计；API Key 存 localStorage（ws_dsk_key）
- 批量：抓取多行 URL、OCR 多选文件、ASR 多选音频、TTS 长文本
- 突破上限：ASR 在浏览器里解码为 16kHz 单声道 PCM，按 ≤115 秒在安静点切片逐段请求再合并（突破 8 MiB / 120 s）；TTS 计费字符超过 10000 时按句读切段并发合成后拼成单个 wav
- OCR rich 模式按返回的 box 坐标用 canvas 裁图
- 单文件 HTML：用 Chrome / Edge 打开即可

## pindou.html —— 拼豆图纸工具

把 Aseprite 工程（.ase / .aseprite）或图片变成拼豆图纸的单文件工具：按所选色卡逐格匹配最接近的拼豆色号。

- 读 .ase / .aseprite（32/16/8 bpp、zlib cel、多帧、图层可见性合成）；图片（.png .jpg .webp .gif .bmp）自动切帧转成单图层多帧 .ase，可选纯色去底，可下载 .ase
- 内置 4 套 MARD 色卡（221 主流 / 221 源码 / 291 / 295），可编辑、导入导出 JSON；CIEDE2000 / ΔE76 / RGB 三种匹配；透明阈值、最大色号数、透明豆（H1 / T1）、存疑色差阈值
- 缩小图纸（倍数 n 或目标格数；平均色 / 众数色号；空块阈值）；多帧（帧选择器、按行分组帧预览、处理多帧、多帧导出 ZIP）；批量处理（混选 .ase / 图片，汇总 CSV / ZIP）
- 导出：色号清单 CSV、映射 JSON、色块 PNG；带色号 PNG / SVG / PDF（整图或分块 ZIP + 坐标图，每格 12–48 px）
- 黑底 / 白底主题；豆径 / 拼板规格与预计实际大小；首次打开自动弹出使用指南，之后右下角「?」可再看
- 单文件、离线可用：用 Chrome / Edge 打开即可

## periodic_table.py —— A3 元素周期表生成器

生成 A3 横向（420 × 297 mm）可打印的元素周期表：PDF + PNG。

- 内容：原子序数、中文名、元素符号、英文名、电子排布（惰性气体原子实缩写）、相对原子质量
- 版式：周期 1–7、新旧族号（IA…VIIIA 与 1–18）、s / d / p / f 区标注、镧系 / 锕系独立两行、按族着色图例
- 依赖：matplotlib（`pip install matplotlib`）
- 用法：`python periodic_table.py`，脚本同目录生成 `periodic_table_A3.pdf` 与 `.png`
- 打印：A3 横向、缩放 100%、彩色
- 中文名自动匹配系统字体；如个别字缺字形，可安装 Noto Sans CJK

## folder_launcher.py —— 文件夹快捷启动器

把常用文件夹收进一个小窗口：单击即开，再也不用一层层翻路径（Windows）。

- 主界面是一列文件夹按钮，单击即在资源管理器打开；「＋ 添加文件夹」选择目录，「按名称排序」一键整理
- 装了可选组件 tkinterdnd2 还能直接把文件夹拖进窗口（`pip install tkinterdnd2`）
- 右键快捷方式：打开 / 重命名（仅改显示名）/ 复制路径 / 删除（不会删除磁盘上的文件夹）
- 数据保存在 `folders.json`：优先放 exe 同目录（整个文件夹拷贝即携带）；目录不可写时自动退回 `%APPDATA%`
- 依赖：Python 自带 tkinter，无需安装
- 用法：`python folder_launcher.py`
- 打包：先 `pip install pyinstaller`，再 `pyinstaller --onefile --windowed --clean --name FolderLauncher folder_launcher.py`（装了 tkinterdnd2 追加 `--collect-all tkinterdnd2`），成品可固定到任务栏 / 开始菜单

## ocr-center/ —— 书籍数字化工具集

把纸质书 / 扫描版 PDF 变成可编辑文稿的一套 Windows 小工具：PDF 与图片互转、OCR 转 Markdown（公式、表格、版面尽量保留）。

- 「OCR 中心」`ocr_center.pyw`：图形界面一站式完成 —— ① PDF→图片 ② 图片→PDF ③ OCR→Markdown ④ 全自动流水线（单个 / 批量均可）
- 三个 worker 脚本：`pdf2png_worker.py`、`img2pdf_worker.py`、`ocr_worker.py`（界面与 .bat 都调用它们，也可单独命令行使用）
- 三个快捷入口：`pdf_to_png.bat`、`img_to_pdf.bat`、`ocr_latex.bat`（命令行菜单，不想开图形界面时用）
- 输出统一到本文件夹的 `output\`：分 `pdf-to-png` / `img-to-pdf` / `ocr` 三个子文件夹；可用环境变量 `OCR_OUT_ROOT` 更换位置
- 解释器查找顺序：环境变量 `OCR_PYTHON` → 本文件夹下 `.venv` / `venv` → 系统 Python
- 安装：`pip install pypdfium2 pillow python-docx`；OCR 功能另需 PaddleX（PaddleOCR-VL 产线，首次运行自动下载模型，建议 NVIDIA 显卡环境）
- 用法：下载本文件夹 → 在装好依赖的环境中双击 `ocr_center.pyw`
- 提示：OCR 推理比较吃显存，运行前建议退出其它占用显存的程序
- 从零安装教程（Python / PaddleX 配置全流程）：[ocr-center/install_guide.md](ocr-center/install_guide.md)

## sd-tools/ —— SD 素材工具链

面向 RPG Maker 像素素材的一套本地 AI 生产工具链：文生图 / 重绘 / 草图法出图，去底、拼装、质检一条龙，配套完整风格库文档。个人项目，开发中途暂停；已完成工具链可独立复用。

- 生成三件：`sd_gen.py`（文生图）、`sd_img2img.py`（参考图重绘）、`sd_cn.py`（ControlNet 草图法，跑完自动存 info.json 可验证）
- 行走图线：`chroma_remove.py` / `remove_bg.py`（去底）、`fill_holes.py`（补洞）、`make_sheet.py`（拼 3×4 行走图，48 / 96px）
- 图块线：`tile_pack.py`（拼 768×768 图块表）、`tile_quant.py`（限量色）、`tile_qa.py`（逐格体检）、`tile_zoom.py`（格子放大目检）
- 风格库 `style_guide.md`：底模 / LoRA 分工、提示词与参数基准、三大生产流程、质检体系与踩坑记录（建议先读）
- `examples/`：4 份任务模板（行走 / 高清行走 / 纹理 / 物件）＋ 草图范例 `sketch_desk.png`
- 依赖：Python（`pip install pillow requests`）；出图脚本需本地 Stable Diffusion WebUI（A1111 / 绘世）保持运行、开启 API（`http://127.0.0.1:7860`），草图法另需对应 ControlNet 模型
- 用法：`python sd_gen.py examples/task_tile_desk.json --out 输出目录`；完整流程见 [sd-tools/style_guide.md](sd-tools/style_guide.md)

## folder_size.bat —— 文件夹大小排序器

把任意文件夹里的子文件夹按占用空间从大到小排出来，清理磁盘时先拿它找出「大头」（Windows）。

- 双击运行 = 统计本文件所在的文件夹；把目标文件夹拖到 .bat 上 = 统计它
- 实时显示扫描进度；权限不足、读不全的目录会在「备注」列标出来，不漏不瞒
- 用系统自带 robocopy 快速统计，异常时自动降级重扫，几十万文件的大目录也能扛
- 零依赖、免安装：Windows 10 / 11 自带组件直接运行，不需要 Python
- 建议右键「以管理员身份运行」，结果更完整（系统保护目录除外）
- 用法示例：复制到 `C:\Users\你的用户名` 下双击，一眼看清哪块最占地方

## wifi_password_viewer.bat —— WiFi 密码查看器

忘了 WiFi 密码？把电脑上保存过的密码一条条翻出来（Windows 7 ~ 11）。

- 列出本机保存过的所有 WiFi（当前未连接的也能查）：输入编号，直接显示密码
- 输入 `D` 查看完整配置详情；`S` 扫描周围 WiFi 信号（名称 / 信号强度 / 加密 / 信道）；`M` 返回列表、`0` 退出
- 中英文系统自动适配（「关键内容 / Key Content」均可提取）；零依赖、免安装，双击即用
- 全程本地：密码从本机系统读取，不联网、不上传
- 说明：只能查看本机保存过密码的网络；没连过、没保存过的网络看不到密码（密码本来就不在这台电脑上）
- Windows 11 24H2 及以后：netsh 查询 WLAN 信息需要系统「定位服务」开启；若提示「Access is denied / 需要位置权限」，到「设置 → 隐私和安全性 → 位置」打开定位即可（系统限制，与本工具无关）

## 说明

仅供学习交流，转载请注明出处。
