# ToDoList

> A personal cross-device to-do list web app built with **Gemini Enterprise**, modularized with **DeepSeek Harness**, and synced across desktop & mobile via **Cloudflare**.

这是一个个人自用的跨端待办清单网页应用（无第三方依赖、纯原生实现）。项目主体功能与交互主要由 **Gemini Enterprise** 生成与迭代，并通过 **DeepSeek Harness** 完成了样式与结构的模块化拆分；日常搭配 **Cloudflare（Workers + KV）** 进行云端数据存储，实现手机端与电脑端的无缝数据互通。

---

## 功能特点

- **电脑端三栏工作台**：左栏管理待办类型（支持自定义颜色、轻点菜单删除、长按三点丝滑拖拽排序）与前后七天快捷导航；中栏为连续多日待办流；右栏为月度日历，日期下方按待办类型优先级层叠展示彩色圆点。
- **手机端双标签（Tabs）布局**：自动适配小屏单手操作，顶部将待办类型收起为紧凑横条（点击弹窗新增或修改），底部提供 **「待办流」** 与 **「日历视图」** 双标签切换，并针对移动端防误触与防下拉缩放做了专门优化。
- **细节日程管理**：内置 iOS 风格的 24 小时制时间滚轮（支持按时间自动前置排序），每条事项支持记录标题、类型、日期、时间、地点与详细内容，并可通过右侧竖排两点菜单随时修改或跨日改期。
- **多端无冲突云同步**：常用 **Cloudflare Workers + KV**（通过 `REST API JSON` 模式）存储个人待办数据，支持启动与切回前台时自动拉取合并、增删改查后自动异步推送；密钥仅保存在本地浏览器，未配置云端时自动回退至 `localStorage` 单机使用。

---

## 文件结构说明

项目采用无构建（Zero-Build）的轻量级三层拆分结构，核心逻辑与外观配置互不干扰：

```text
├── index.html               # 核心主文件（页面结构 + 全部 Main Functions 业务逻辑）
├── theme.css                # 外观总开关（背景图片、面板透明度、全局主题配色）
├── style.css                # 布局与组件样式层（桌面三栏、手机双 Tab 响应式及动画，仅消费变量）
└── TodoListBackground.jpg   # 默认背景壁纸（可随时替换）
```

- **`index.html`**：承载应用的全部核心功能（Main Functions），包括待办增删改查、24 小时滚轮时间选择、分类拖拽排序动画、手机端 Tab 切换，以及基于时间戳与删除墓碑（Tombstone）的多端云同步合并逻辑。
- **`theme.css`**：专门负责视觉风格配置。想换背景照片、调磨砂模糊度、改面板通透感或整体换一套主题色，**只需要修改这一个文件**。
- **`style.css`**：纯结构与响应式排版样式，不硬编码具体色值，统一读取 `theme.css` 中定义的 CSS 变量。

---

## 自定义风格与更换背景图（`theme.css`）

如果需要更换背景图或调整界面配色，直接打开 `theme.css` 修改顶部的 `:root` 变量即可：

1. **更换背景图片**  
   将新图片放到与 `index.html` 同一文件夹下（注意 GitHub 上文件名区分大小写），修改 `--bg-image`：
   ```css
   --bg-image: url("TodoListBackground.jpg"); /* 改成你的图片文件名，设为 none 则使用纯色背景 */
   --bg-image-opacity: 0.88;                  /* 背景图显示浓度（0 ~ 1） */
   ```

2. **调整面板通透度与磨砂感**  
   数值越小面板越透，背景图越明显：
   ```css
   --alpha-canvas: 0.68;   /* 中间待办流与右侧日历区的透明度 */
   --alpha-sidebar: 0.78;  /* 左侧分类栏与手机顶部横条透明度 */
   --alpha-surface: 0.94;  /* 弹窗与悬浮菜单透明度 */
   ```
   若想开启磨砂玻璃效果，可同时调整 `--bg-image-filter: blur(10px);` 与 `--bg-image-overflow: 20px;`。

3. **刷新浏览器缓存**  
   修改样式并推送到 GitHub 后，若手机浏览器仍显示旧样式，只需将 `index.html` 头部引用中的版本号数字 `+1`（例如 `theme.css?v=8` 改为 `theme.css?v=9`）即可强制刷新。

---

## 电脑与手机数据互通配置

应用无需复杂的注册登录后端，日常通过 **Cloudflare Workers + KV** 实现跨设备同步：

1. 打开网页右上角的 **⚙️（云同步设置）** 按钮。
2. **存储与同步方式**选择：`REST API JSON（Cloudflare KV / JSONBin 等）`。
3. 填入个人专属的 Cloudflare Worker 接口完整 URL，保持请求方法为 `PUT`、鉴权 Header 为 `Authorization`，并在密钥栏填入 `Bearer 你的同步密码` 后点击**保存配置**。
4. 在手机浏览器打开同一部署链接（推荐先通过「分享 -> 添加到主屏幕」生成桌面图标），填入相同的云同步配置，即可实现电脑与手机端的双向实时互通。
*(注：同步面板亦兼容 WebDAV 与 GitHub Gist 模式。)*

---

## 本地使用与部署

- **本地单机运行**：将仓库文件下载到本地同一个文件夹中，直接用现代浏览器打开 `index.html` 即可离线使用。
- **线上部署**：将仓库推送至 GitHub，在 `Settings -> Pages` 中选择从 `main` 分支根目录（`/root`）部署，即可获得专属 HTTPS 访问链接，供电脑与手机随时访问。