# 储能电池数字孪生 · 开发指南

[使用说明](README.md) · [English](README.en.md)

## 运行路径

```mermaid
flowchart TD
    A["选择演示页面"] --> B["主场景与电芯分解"]
    A --> C["材料对照"]
    A --> D["工序定位"]
    B --> E["浏览器 WebGL 绘制"]
    C --> E
    D --> E
```

三个 HTML 文件独立运行。`index.html` 的 `STAGES`、`ROUTES` 与 `MACHINE_DEFS` 描述工序、路线和设备。`materials.html` 的 `comparison` 保存材料对照信息，`buildFactory` 生成对应场景。调整共用概念时要分别核查三个页面。

## 怎样验证改动

1. 从仓库根目录执行 `python3 -m http.server 8080 --bind 127.0.0.1`，访问本机 8080 端口。
2. 在主场景选择设备后拖动视角，检查高亮与说明仍对应。再进入 `materials.html`，依次切换两种材料。
3. 从 `overview.html` 的列表定位首尾两个工序。若出现空白画布，先查看模块加载和 WebGL 错误。

## 后续计划

- 把三个视图的同名工序映射整理为一份对照表。
- 为图形能力不足的设备增加静态工序浏览入口。
