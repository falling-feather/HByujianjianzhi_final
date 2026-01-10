# Copilot 指南（河北蔚县剪纸网页）

## 项目概览
- 纯静态多页面 H5：页面多为单文件（内联 CSS/JS），无构建系统/打包器。
- 线上运行资源主要来自 `assets/`（页面以 `./assets/...` 相对路径引用）；工作区的 `素材/` 多为原始素材备份，通常不参与运行。

## 页面流转（以代码为准）
- 加载页：`index.html` / `loading.html`（预加载 + 进度条）→ 点击进入 `home.html`。
- 封面：`home.html` → `jieshao1.html` → `jieshao2.html` → `jieshao3.html`（也可用“跳过”按钮直达下一页）。
- 工艺流程：`jieshao3.html` → `Introduction.html`；其中可点击进入 `pen.html`（画样）或 `water.html`（浸水）。
- 后半交互：`pen.html` → `show.html`（题材选择）→ `water.html` → `finalstep.html`。

## 关键 UI/交互约定
- 竖屏 9:16 容器是核心：常见为 `.app-container { height: 100vh; width: 56.25vh; }` 并在 `@media (max-aspect-ratio: 9/16)` 下改为 `width: 100vw`（如 `index.html`/`home.html`/`Introduction.html`）。部分页使用 `aspect-ratio: 9/16`（如 `pen.html`/`show.html`）。
- 尺寸单位偏向 `vh` 保持比例一致；尽量沿用现有体系，避免把局部改成大量 `px`。
- 触控型交互页会禁用默认手势：如 `finalstep.html` 使用 `touch-action: none` 控制拖拽/绘制体验。
- 自定义光标：部分页 `cursor: none` 并用 `#custom-cursor` 跟随鼠标/触控（如 `Introduction.html`/`finalstep.html`）。改交互时不要移除该机制。
- 音频：`jieshao1-3.html` 通过 `play().catch(...)` + 用户首次点击恢复播放来适配自动播放限制；保持这一兼容模式。

## 资源与命名（非常重要）
- 资源路径包含大量中文目录/文件名（如 `assets/water/UI相关/`、`assets/jieshao/剪纸3/`）。路径大小写/字符必须完全一致；避免改名/挪目录。
- 某些页面会“动态拼接/批量引用”资源（例如加载页轮换 `assets/common/轮换剪纸/*.png`）；改动文件名/扩展名时需同步对应数组/拼接逻辑。
- `base64.txt`、`assets/jieshao/模块2_base64.txt` 属于大段数据备份，页面通常不直接引用；除非任务明确要求，不要把它们内联进 HTML。

## 改动策略与一致性检查
- 代码修改通常直接在对应页面的 `<style>` / `<script>` 内完成；不要引入构建链或框架化重构。
- “公共体验”改动要同步检查复用页面：加载逻辑在 `index.html` 与 `loading.html` 近似重复；`finalstep.html` 顶部栏/步骤条样式注明“复刻 water.html”，改 UI 时注意两页一致。
