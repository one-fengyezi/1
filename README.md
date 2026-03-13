# 真·3D 彩色饼图演示

本项目提供一个可在本地浏览器运行的 **真·3D 彩色饼图**，每个扇区均具有可见的立体厚度，基于 [Highcharts](https://www.highcharts.com/) 及其 3D 插件实现。

---

## 文件结构

```
/
├── index.html        # 演示页面
├── highcharts.js     # Highcharts 基础库（需手动下载，见下方说明）
├── highcharts-3d.js  # Highcharts 3D 插件（需手动下载，见下方说明）
└── README.md
```

---

## 第一步：获取依赖文件

> **重要**：`highcharts.js` 和 `highcharts-3d.js` **不包含在本仓库中**，需要你自行下载并放置在与 `index.html` **相同的目录**下。

在浏览器中分别打开以下链接，右键 → **另存为**，将文件保存到本项目根目录（与 `index.html` 同级）：

| 文件 | 下载地址 |
|------|----------|
| `highcharts.js` | https://code.highcharts.com/11.3.0/highcharts.js |
| `highcharts-3d.js` | https://code.highcharts.com/11.3.0/highcharts-3d.js |

> 如果上述地址访问较慢，也可使用国内镜像：
> - https://cdn.bootcdn.net/ajax/libs/highcharts/11.3.0/highcharts.js
> - https://cdn.bootcdn.net/ajax/libs/highcharts/11.3.0/highcharts-3d.min.js（另存为 `highcharts-3d.js`）

---

## 第二步：本地预览

1. 确认目录中同时存在以下三个文件：
   - `index.html`
   - `highcharts.js`
   - `highcharts-3d.js`
2. 用文件管理器找到 `index.html`，**双击**用系统浏览器（Chrome / Edge / Firefox）打开。
3. 正常情况下，页面将显示每个扇区带有立体高度的真·3D 彩色饼图。

---

## 排查建议

| 现象 | 可能原因 | 解决方法 |
|------|----------|----------|
| 页面显示红色警告"3D 模块未能加载" | `highcharts-3d.js` 不在同目录或文件名有误 | 检查文件名拼写，确保两个 JS 文件与 `index.html` 在同一文件夹 |
| 图表显示为扁平 2D 饼图 | 3D 插件加载顺序有误，或文件内容不完整 | 重新下载 `highcharts-3d.js`，刷新页面 |
| 在编辑器内置预览窗口中打开看不到效果 | 部分编辑器（如 VS Code Simple Browser）会限制脚本执行 | 改用系统真实浏览器（双击 HTML 文件打开） |
| 文件夹路径含中文字符 | 极少数浏览器版本对中文路径支持不佳 | 将整个文件夹移动到纯英文路径下（如 `C:\projects\pie`）再打开 |
| 下载的文件带有 `(1)` 等后缀 | 浏览器重复下载自动重命名 | 将文件重命名为 `highcharts.js` / `highcharts-3d.js` |
