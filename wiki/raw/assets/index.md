---
okf_version: "0.1"
type: index
title: Raw Assets
description: 源材料引用的图片、图表
timestamp: 2026-06-20T00:00:00Z
---

# Raw Assets

原始资料引用的图片、图表等静态资源。

## 目录结构

```
assets/
├── images/      # 图片
├── diagrams/    # 图表
└── figures/    # 图表源文件
```

## 资源引用

在文档中使用相对路径引用：

```markdown
![图 1](./assets/images/figure-1.png)
```

## 命名规范

- 图片: `<source>-<description>-<date>.<ext>`
- 示例: `transformer-attention-mechanism-2026.png`
