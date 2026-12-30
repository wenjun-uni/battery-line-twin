# 储能电池数字孪生

![Battery Line Twin](showcase/cover.svg)

[English](README.en.md) · [架构、开发与路线图](DEVELOPMENT.md) · [自动测试](https://github.com/wenjun-uni/battery-line-twin/actions/workflows/checks.yml) · **[在线演示](https://wenjun-uni-projects.wenjunzeng.chatgpt.site/demo/battery-line-twin/)** · [发布版本](https://github.com/wenjun-uni/battery-line-twin/releases)

在浏览器里沿着储能电池生产线，查看设备、工艺流程和电芯内部结构。

![Battery Line Twin · 示例画面](showcase/preview.png)

## 选择视图

| 入口 | 内容 |
| --- | --- |
| [主场景](index.html) | 314Ah 方形电芯产线与逐层拆解 |
| [材料对照](materials.html) | 切换 LFP 和 NCM，查看内部结构 |
| [工序浏览](overview.html) | 从设备列表定位生产工序 |

启动后点击场景中的设备，拖动旋转视角，用滚轮缩放。要查看另两个版本，在同一网址后追加 `materials.html` 或 `overview.html`。

## 运行

在仓库根目录执行以下命令。需要 Python 3 和支持 WebGL 的现代浏览器，无需安装 npm 依赖。

```sh
python3 -m http.server 8080 --bind 127.0.0.1
```

访问 [本地演示](http://127.0.0.1:8080/)，在终端按 Ctrl+C 停止服务。首次加载会从 jsDelivr 获取 Three.js 和对应版本的扩展。若画面空白，请检查 CDN 访问、浏览器硬件加速与显卡支持。

## 使用边界

场景由代码生成。设备读数、工艺参数与运行状态用于交互演示，没有连接工厂控制器，不能用于生产调度或设备操作。

## 相关项目

[Nexus Energy](https://github.com/wenjun-uni/nexus-energy) · [Stellar Steel](https://github.com/wenjun-uni/stellar-steel) · [作品目录](https://github.com/wenjun-uni/wenjun-uni)

## 许可范围

本项目的原创代码采用 [MIT 许可](LICENSE)。上游代码、第三方数据、素材和商标分别遵循原有条款。
