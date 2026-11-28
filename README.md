# PicPDF

<img width="512" height="512" alt="logo" src="https://github.com/user-attachments/assets/a705ea1a-e5fd-442c-8090-3b60dd2321e8" />


> 把散乱的图片按文件名整理成一份 PDF，或把体积过大的图片批量压缩到指定尺寸。
> 同一套代码，同时运行在 **macOS** 与 **Windows**。

- **作者**：©️JohnJHZhang
- **版本**：1.2.0（跨平台版）
- **支持平台**：macOS 11+（Apple 芯片 / Intel）· Windows 10/11（x64 / arm64）

---

## 一、关于这个版本

1.1.0 是纯 SwiftUI 的 macOS 原生应用。为了让 Windows 用户也能用上同样的功能，1.2.0 用 **Electron + Chromium** 重写为跨平台版本，两个平台共用同一份代码与同一套界面。

功能与原生版一致，并做了几处针对性增强：

| 项目 | 说明 |
| --- | --- |
| 一套代码双平台 | 图像解码 / 缩放 / 编码全部走 Chromium 的 canvas，不依赖任何原生模块，两个平台行为一致 |
| 格式覆盖不减 | 原生版能读的 HEIC、TIFF，在跨平台版里通过内置解码器补齐，Windows 上同样可读 |
| 预览更准 | 预览按与 PDF 完全相同的版面几何计算，所见即所得，不是缩略图拼接 |
| 安装包更友好 | Windows 提供带安装向导的 `.exe` 与免安装 `.zip`，macOS 提供 `.dmg` 与 `.zip` |

---

## 二、界面预览

左侧为二级菜单，可在两个功能间切换。

| 图片合并 PDF | 图片压缩 |
| --- | --- |
| <img width="1380" height="852" alt="preview-merge" src="https://github.com/user-attachments/assets/9b4684db-3c31-4156-b2ec-9b7ba2a15da2" /> |<img width="1380" height="852" alt="preview-compress" src="https://github.com/user-attachments/assets/6dfa12bc-76a2-4252-b64a-6089c8d051bd" />|

---

## 三、功能特性

### 3.1 图片合并 PDF

**按文件名排序，一图一页，实时预览，一键导出。**

| 特性 | 说明 |
| --- | --- |
| 多格式支持 | JPG、PNG、HEIC、TIFF、BMP、GIF、WebP |
| 文件名排序 | 系统自然排序（`img1` < `img2` < `img10`），支持升序 / 降序 |
| 手动排序 | 队列内拖动调整顺序，导出按当前顺序生成 |
| 自动转正 | 读取 EXIF 方向，竖拍照片不会横着进 PDF |
| 透明处理 | 透明图片自动合成白底，不会出现黑底 |
| 页面尺寸 | 自适应图片、A4（595×842 pt）、Letter（612×792 pt），横图自动用横版 |
| 页面边距 | 0–48 pt 可调（步进 2），默认 16 pt |
| 输出压缩 | 可开关，质量 40%–100%，默认 86% |
| 实时预览 | 参数或队列变动后自动重排，显示真实页码与页面尺寸 |
| 概览统计 | 图片数量、PDF 页数、素材体积、输出体积 |

### 3.2 图片压缩

**批量瘦身、按目标体积逼近、可转格式、可自定义命名。**

| 特性 | 说明 |
| --- | --- |
| 多格式支持 | JPG、PNG、GIF、SVG、HEIC、TIFF、BMP、WebP |
| 矢量图识别 | SVG 标记为「矢量」，保持原格式时直接透传，只缩不放 |
| 动图保护 | GIF 动图保持原格式时不重编码，避免只留首帧 |
| 压缩强度 | 四档预设，也可单独微调画质与尺寸 |

**压缩强度预设**

| 预设 | 定位 | 画质 | 最大边长 |
| --- | --- | --- | --- |
| 轻度 | 画质优先 | 92% | 4096 px |
| 标准 | 日常推荐 | 78% | 2560 px |
| 强力 | 体积优先 | 60% | 1920 px |
| 极限 | 极限瘦身 | 40% | 1280 px |

**精细化参数**

- **画质**：10%–100% 连续调节；
- **最大边长**：不限制，或 4096 / 2560 / 1920 / 1600 / 1280 / 1080 / 800 px；
- **目标文件大小**：设定「KB / 每张」上限（内置 100 KB / 300 KB / 500 KB / 1 MB 快捷档），自动二分搜索画质，仍超出则逐级缩小尺寸逼近目标；
- **无损保底**：PNG 等无损格式重新编码变大时会逐级降采样，仍无收益则沿用原文件并标注「已是最优」。

**输出格式**

| 选项 | 适用场景 |
| --- | --- |
| 保持原格式 | 按源文件类型输出，混合队列最省心 |
| JPG | 有损，体积最小，透明区自动补白底 |
| PNG | 无损，保留透明通道 |
| WebP | 高压缩比，支持透明（Windows / macOS 通用） |
| GIF | 兼容性好，仅 256 色 |

> 跨平台版用 **WebP** 替代原生版的 HEIC 输出。原因：HEIC 编码依赖系统组件，Windows 无对应实现；WebP 在两个平台都能编码，且压缩效率同样出色。HEIC 仍可作为**输入**格式正常读取。

**保存路径**

- 可选任意文件夹，或一键使用「默认下载」；
- 未选择时在导出时弹窗询问，不会静默写入。

**文件命名**

| 模式 | 结果示例 |
| --- | --- |
| 保留原文件名 | `01_封面.jpg` |
| 原名 + 后缀 | `01_封面_compressed.jpg` |
| 前缀 + 序号 | `compressed_01.jpg` |
| 自定义名 + 序号 | `pic_01.jpg` |

序号支持自定义起始值与补零位数；目标目录已有同名文件时自动追加 `-2`、`-3`，**不会覆盖已有数据**。

**批量与反馈**

- 列表逐行显示 `源体积 → 预计体积`、变化百分比、尺寸变化与备注；
- 概览卡实时汇总源体积、预计输出与节省比例；
- 导出完成提示可直接打开文件夹。

---

## 四、通用能力

### 4.1 四种导入方式

1. **按钮导入**：点击「添加图片」；
2. **拖拽导入**：从资源管理器 / 访达拖入单个、多个文件，或整个文件夹；
3. **文件夹导入**：选择目录后自动扫描所有支持的图片；
4. **打开方式**：用 PicPDF 打开图片文件。

自动过滤重复项。

### 4.2 键盘快捷键

Windows 下 `Ctrl` 对应 macOS 的 `⌘`。

| 快捷键 | 功能 |
| --- | --- |
| `⌘/Ctrl + 1` | 切换到「图片合并 PDF」 |
| `⌘/Ctrl + 2` | 切换到「图片压缩」 |
| `⌘/Ctrl + O` | 添加图片到合并队列 |
| `⌘/Ctrl + Shift + O` | 添加图片到压缩队列 |
| `⌘/Ctrl + E` | 导出 PDF |
| `⌘/Ctrl + Shift + E` | 导出压缩后的图片 |
| `⌘/Ctrl + Shift + Backspace` | 清空当前队列 |

### 4.3 平台差异

| 项目 | macOS | Windows |
| --- | --- | --- |
| 标题栏 | 隐藏式，红绿灯内嵌于侧边栏顶部 | 系统标准标题栏 |
| 菜单栏 | 顶部系统菜单 | 窗口内菜单栏 |
| 字体 | PingFang SC | Microsoft YaHei |
| 打开文件夹 | 访达 | 资源管理器 |

---

## 五、安装与运行

### macOS

**方式一：dmg**
下载 `PicPDF-1.2.0-arm64.dmg`，双击挂载后把 PicPDF 拖进 Applications。

**方式二：zip**
解压 `PicPDF-1.2.0-arm64-mac.zip`，将 `PicPDF.app` 拖入 Applications。

> 应用为 ad-hoc 签名。首次打开若被系统拦截，右键点击应用选「打开」即可。

### Windows

**方式一：安装包（推荐）**
运行 `PicPDF-1.2.0-win-x64.exe`，按向导安装（可选安装目录，会创建桌面与开始菜单快捷方式）。

**方式二：免安装**
解压 `PicPDF-1.2.0-win-x64.zip`，直接双击 `PicPDF.exe` 运行。

> Windows arm64 设备可用 `PicPDF-1.2.0-win-arm64.zip`。
> 未做代码签名，首次运行 Windows SmartScreen 可能提示，点「更多信息 → 仍要运行」即可。

---

## 六、从源码构建

```bash
cd PicPDF-Cross
npm install

npm start              # 本地运行
npm run pack:mac       # 打包 macOS .app（不生成安装包）
npm run dist:mac       # 生成 dmg + zip
npm run pack:win       # 打包 Windows 目录
npm run dist:win       # 生成 exe + zip
```

> 在 macOS 上可以直接交叉构建 Windows 包（electron-builder 会自动下载对应运行时），无需 Windows 机器。

**验收脚本**（开发用）：

```bash
# 截图两页界面
node_modules/.bin/electron tools/verify.js --page merge --seed <图片目录> --out /tmp/ui.png
node_modules/.bin/electron tools/verify.js --page compress --seed <图片目录> --out /tmp/ui2.png

# 回归：PDF 导出
node_modules/.bin/electron tools/verify.js --seed <目录> --export-pdf /tmp/out.pdf

# 回归：压缩导出（目标 200KB、转 JPG）
node_modules/.bin/electron tools/verify.js --page compress --seed <目录> \
  --export-compress /tmp/outdir --target-kb 200 --format jpg
```

---

## 七、技术信息

| 项目 | 内容 |
| --- | --- |
| Bundle ID / App ID | `com.johnjhzhang.picpdf` |
| 运行时 | Electron 33（Chromium 130） |
| 技术栈 | Electron · 原生 JS/HTML/CSS · Canvas · pdf-lib |
| 第三方依赖 | pdf-lib、libheif-js（HEIC 解码）、utif（TIFF 解码）、gifenc（GIF 编码） |
| 网络请求 | 无（全部本地处理，图片不会离开你的电脑） |
| 数据收集 | 无 |

**为什么不用原生模块？**
图像处理全部交给 Chromium 的 canvas 完成，PDF 用纯 JS 的 pdf-lib 生成。这样两个平台共用同一份编译产物逻辑，不需要为 Windows 与 macOS 各维护一套原生扩展，也避免了原生模块的 ABI 兼容问题。

---

<sub>©️JohnJHZhang · PicPDF 1.2.0</sub>
