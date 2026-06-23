# SVG Architecture Diagram Guidelines

## Recommended Color Palette

These are default recommendations. Adapt to project-specific branding or domain conventions where appropriate.

```
标题栏/Header:   #2C3E50 → #34495E (深蓝渐变)
容器背景:       #F8F9FA (浅灰) stroke #BDC3C7
内容区块:       #EBF5FB (浅蓝) stroke #85C1E9

正向/成功:      #D5F5E3 (浅绿) stroke #82E0AA / text #1E8449
警告/中间态:    #FDEBD0 (浅橙) stroke #F0B27A / text #7E5109
错误/阻断:      #FDEDEC (浅红) stroke #E74C3C / text #922B21
数据处理/API:   #D4E6F1 (中蓝) stroke #5DADE2 / text #1A5276
中间件/插件:    #F4ECF7 (浅紫) stroke #AF7AC5 / text #6C3483
存储/持久化:    #E8F8F5 (薄荷) stroke #1ABC9C / text #0E6655
配置/基础设施:  #F2F3F4 (中性灰) stroke #ABB2B9 / text #2C3E50
异步/后台:      #FCF3CF (浅黄) stroke #F1C40F / text #7D6608

主流程箭头:     #2980B9
成功分支箭头:   #27AE60
失败/终止箭头:  #E74C3C
虚线回传:       #2980B9 stroke-dasharray="5,3"
```

## SVG Structural Template

```xml
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 {width} {height}">
  <defs>
    <!-- Arrow markers -->
    <marker id="arrow" markerWidth="8" markerHeight="6" refX="8" refY="3" orient="auto">
      <polygon points="0 0, 8 3, 0 6" fill="#2980B9"/>
    </marker>
    <!-- Shadow filter for depth -->
    <filter id="shadow">
      <feDropShadow dx="1.5" dy="1.5" stdDeviation="2" flood-color="#00000012"/>
    </filter>
    <!-- Gradients for headers and special elements -->
    <linearGradient id="header" x1="0" y1="0" x2="1" y2="0">
      <stop offset="0%" stop-color="#2C3E50"/><stop offset="100%" stop-color="#34495E"/>
    </linearGradient>
  </defs>

  <!-- White background -->
  <rect width="{width}" height="{height}" fill="#FFFFFF" rx="8"/>

  <!-- Title bar -->
  <rect x="0" y="0" width="{width}" height="42" fill="url(#header)" rx="8"/>
  <rect x="0" y="21" width="{width}" height="21" fill="url(#header)"/>
  <text x="{center}" y="27" text-anchor="middle" fill="#FFF"
        font-family="Arial, sans-serif" font-size="16" font-weight="bold">
    Diagram Title
  </text>

  <!-- Content areas... -->
</svg>
```

## Layout Rules

1. **层次分区**: 用不同颜色的矩形框表示不同功能区域，嵌套表示包含关系
2. **流向**: 主流程自上而下（或自左而右），分支左右展开（或上下展开），回传用虚线
3. **标注**: 关键节点附文字说明，颜色与语义一致
4. **图例**: 底部或侧边放置颜色/符号图例
5. **字体**: Arial, sans-serif; 标题 14-16px, 正文 9-11px, 注释 7-8px
6. **间距**: 模块间 8-12px, 大区域间 15-20px
7. **viewBox**: 根据内容动态调整，默认起始 "0 0 800 600"

## Adaptive Coloring

When the project has domain-specific conventions, adapt the palette:

- **Finance / Stock**: Use 红色 for increase (涨), 绿色 for decrease (跌), following Chinese market convention
- **Security tools**: Use darker, more conservative palette (less bright colors)
- **Developer tools**: Standard palette above works well
- **Healthcare / Medical**: Consider accessibility-first palette (high contrast)
- **Gaming / Creative**: More vibrant colors acceptable

Always confirm domain convention before deviating from the default palette.
