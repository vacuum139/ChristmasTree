# ChristmasTree · 圣诞照片树

一个打开就能玩、无需构建的单文件 3D 粒子圣诞树：星星在冰湖上弹跳，光粒汇聚成圣诞树，配上极光、雪景和冬日代码流；支持自定义祝福语、照片挂饰和摄像头手势控制。

**在线体验：** <https://vacuum139.github.io/ChristmasTree/>（在仓库中启用 GitHub Pages 后生效）

> 原文件名为 `ChristmasTree.html`，为了能在 GitHub Pages 根路径直接访问，已重命名为 `index.html`。内容未改动。

## 功能

- **开场动画**：星星落在冰湖上，弹跳、发光，粒子在湖边汇聚成圣诞树
- **场景**：极光、星空、雪、冰湖、悬浮的冬日代码流；树体由大量 WebGL 粒子绘制
- **祝福语**：点击星星或右下角「祝福语」按钮显示，支持修改称呼和正文；成品默认保存在浏览器本地
- **照片挂饰**：最多 24 张照片，支持按钮选择或拖放；自动裁切为方形并压缩后存到浏览器本地
- **手势控制**：通过摄像头识别手掌；张开手掌散开粒子、握拳拼装树体、左右移动手掌旋转视角
- **互动**：拖动旋转、Shift + 拖动平移、滚轮缩放、双击复位、点击星星触发粒子爆散
- **自适应**：16:9 舞台，适配桌面和手机；手机支持单指旋转、双指捏合缩放
- **可访问性**：遵循系统的「减少动态效果」偏好；页面提供 ARIA 标签和操作反馈

## 操作方式

| 操作 | 效果 |
| --- | --- |
| 鼠标拖动 / 单指拖动 | 旋转视角 |
| Shift + 拖动 / 中键或右键拖动 | 平移画面 |
| 滚轮 / 双指捏合 | 缩放视角 |
| 双击（鼠标） | 复位视角 |
| 点击树顶星星 | 显示祝福语并触发粒子爆散 |
| 「祝福语」 | 修改称呼和祝福正文，「保存并展示」后写入本地 |
| 「照片」或拖入图片 | 添加照片挂饰，最多 24 张 |
| 「管理」 | 替换、删除或清空已添加的照片 |
| 「散开」/「拼装」 | 切换粒子的散开和拼装状态 |
| 「手势控制」 | 开启摄像头手势识别；再次点击关闭 |

手势开启后：张开手掌 → 散开；握拳 → 拼装；左右移动手掌 → 旋转视角。手势预览窗口会显示摄像头画面和识别到的关键点。

## 本地运行

核心动画和照片/祝福语功能都在 `index.html` 内，直接用现代浏览器打开即可。需要 **WebGL 2**（浏览器不支持时会自动回退到 Canvas 渲染）。

要让「手势控制」工作，请使用本地 HTTP 地址，因为摄像头需要安全上下文（`localhost` 或 HTTPS）：

```powershell
python -m http.server 8000
```

然后打开 <http://localhost:8000/>，首次点击「手势控制」时允许摄像头权限。用 `file://` 直接打开时，浏览器可能拒绝摄像头访问。

首次启用**手势控制**时，页面会联网加载 MediaPipe Hands 模型，来源按顺序为：

1. `registry.npmmirror.com`
2. `unpkg.com`
3. `fastly.jsdelivr.net`

加载失败时右下角会提示“手势模型加载失败，请检查网络”。不使用手势时，核心动画可以在离线状态运行。建议使用较新版本的 Chrome、Edge 或 Safari。

## 照片、祝福语保存在哪里

- 照片和自定义祝福语通过浏览器 `localStorage` 保存在**当前设备、当前浏览器**中，不会上传到服务器，也不会写进仓库。
- 因此，别人打开网页时**看不到你上传的照片和改过的祝福语**；他们需要自己上传照片。你也不会在网页代码里看到自己的照片。
- 如果要让所有访客看到固定的祝福语，请修改文件开头的 `window.XMAS_DEFAULT_BLESSING`：

```js
window.XMAS_DEFAULT_BLESSING = {
  to: 'To 纸梦：',
  text: '祝你缤纷，\n祝你乘风'
};
```

- 要换一组默认装饰图或让照片跟随网页发布，需要自行把图片资源放进仓库并改渲染逻辑；当前 `index.html` 里没有用户照片，只有程序生成的蓝白冰晶占位挂饰。

## 自定义

- **默认祝福语**：`index.html` 顶部附近的 `window.XMAS_DEFAULT_BLESSING`（当前默认称呼是 `To 纸梦：`）。
- **照片数量**：搜索 `var PHOTO_LIMIT = 24`。
- **渲染分辨率**：搜索 `var cap = 900`；调高更清晰、更耗性能。
- **粒子数量、动画节奏、配色**：文件开头的 `SETTINGS` 对象。
- **滤镜和画质**：搜索 `fitHd`、`createWebGLScene` 等函数。

## 目录结构

```text
ChristmasTree/
├── index.html      # 整个页面：HTML、CSS、JavaScript 全部内嵌
├── README.md       # 项目说明
├── LICENSE         # MIT 许可
└── .gitignore
```

不需要 `package.json`、构建脚本或 GitHub Actions。

## 部署到 GitHub Pages

1. 打开仓库的 **Settings → Pages**。
2. **Build and deployment → Source** 选择 **Deploy from a branch**。
3. Branch 选 `main`，目录选 `/ (root)`，点击 **Save**。
4. 等待约 1–3 分钟，访问 <https://vacuum139.github.io/ChristmasTree/>。

`index.html` 在根目录，启用后即可直接访问。手势控制需要 HTTPS 和摄像头权限，GitHub Pages 满足 HTTPS 要求。

## 技术说明

- 页面主体使用原生 HTML/CSS/JavaScript，用 WebGL 2 和 Canvas 2D 绘制粒子、冰湖、极光和文字效果。
- 手势识别按需加载 [`@mediapipe/hands`](https://www.npmjs.com/package/@mediapipe/hands) 0.4.1675469240；模型和运行时脚本来自第三方 CDN，摄像头画面在浏览器内交给识别器处理。摄像头功能本身不依赖项目后端（项目没有后端）。
- 页面中的「Merry Christmas」手写体使用 Pinyon Script 字形轮廓，字体以 SIL Open Font License 1.1 授权，许可文本已包含在 `index.html` 内。
- 默认中文祝福语使用系统自带的华文行楷/楷体等字体，不同操作系统上字形会略有差异；页面不加载外部中文字体文件。

## 许可

项目代码采用 [MIT License](LICENSE)。页面中嵌入的 Pinyon Script 字体轮廓继续遵循 SIL Open Font License 1.1；通过 CDN 加载的 MediaPipe Hands 遵循其自身许可。
