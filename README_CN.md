# BlueprintDoc - 蓝图文档导出器

**将你的虚幻引擎蓝图导出为可读的文档格式。**

> 最强大的蓝图文档工具，支持 Comment Box 分组、多种导出格式和 AI 集成。

[![Fab](https://img.shields.io/badge/Fab-Blueprint%20Doc-blue)](https://www.fab.com)
[![UE5](https://img.shields.io/badge/Unreal%20Engine-5.2%2B-orange)](https://www.unrealengine.com)

[English](README.md) | 简体中文

## 功能特性

### ▶ 核心功能
- **Comment Box 分组** - 自动按 Comment Box 分组逻辑
- **节点注释** - 保留内联节点注释
- **多种导出格式** - Text、JSON、Markdown、HTML、Mermaid 流程图
- **一键剪贴板** - 复制格式化文档供 AI 助手使用
- **批量导出** - 一次导出多个蓝图
- **双语支持** - 完整的中英文界面

### ▶ 导出格式

| 格式 | 说明 |
|------|------|
| **Text (.txt)** | 简洁可读的执行流程 |
| **JSON (.json)** | 带完整元数据的结构化数据 |
| **Markdown (.md)** | GitHub 风格文档 |
| **HTML (.html)** | 独立可浏览的报告 |
| **Mermaid** | 流程图可视化 |
| **剪贴板** | AI 优化格式 |

### ▶ 导出内容
- 执行流程（含分支：Branch、Sequence、ForEach）
- 变量（名称、类型、默认值、分类）
- 自定义函数（参数、返回类型）
- 组件列表
- 蓝图元数据（父类、接口）
- Comment Box 及其分组节点

## 安装

1. 从 [Fab 商城](https://www.fab.com) 购买并下载
2. 将 `BlueprintDoc` 文件夹复制到项目的 `Plugins` 目录
3. 重启虚幻编辑器
4. 在 编辑 → 插件 → Editor 中启用插件

## 使用方法

### ▶ 右键导出
1. 在内容浏览器中右键点击蓝图资产
2. 选择 **Export Blueprint Documentation**
3. 选择导出格式

### ▶ 工具栏按钮
1. 在蓝图编辑器中打开蓝图
2. 点击工具栏中的 **BlueprintDoc** 按钮
3. 选择导出选项

### ▶ 快捷键
- **Ctrl+Shift+E** - 快速导出到剪贴板

### ▶ 批量导出
1. 在内容浏览器中选择多个蓝图
2. 右键 → **Batch Export Documentation**
3. 选择输出文件夹和格式

## 配置

打开 **项目设置 → 插件 → BlueprintDoc** 进行配置：

- 默认导出格式
- 输出目录
- 包含/排除选项

## 输出示例

### Markdown 输出
```markdown
# BP_PlayerCharacter

**父类:** Character  
**接口:** BPI_Damageable

## 事件图表

### ▶ 初始化
#### Event BeginPlay
1. → **Set Timer by Function Name**
   - FunctionName: `"UpdateHUD"`
   - Time: `0.1`
2. → **Create Widget** (Class: `WBP_HUD`)
   - → **Add to Viewport**
```

### Mermaid 流程图
```mermaid
graph TD
    subgraph 初始化
        A[Event BeginPlay] --> B[Set Timer]
        A --> C[Create Widget]
        C --> D[Add to Viewport]
    end
```

## 支持的引擎版本

- Unreal Engine 5.2
- Unreal Engine 5.3
- Unreal Engine 5.4
- Unreal Engine 5.5

## 支持

- **Fab 商城:** [BlueprintDoc on Fab](https://www.fab.com)
- **问题反馈:** [GitHub Issues](https://github.com/ptb-xiaou/BlueprintDoc/issues)

## 许可证

本插件可用于商业和非商业项目。
详见 LICENSE 文件。

---

**由 [Meowkit](https://www.fab.com/sellers/Meowkit) 用 ❤ 制作**
