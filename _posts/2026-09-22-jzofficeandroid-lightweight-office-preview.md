---
layout: post
title: "JZOfficeKit（原 JZOfficeAndroid）：轻量级跨平台 Office 文档离线预览库"
date: 2026-09-22 10:00:00 +0800
categories: [技术, Android, HarmonyOS, macOS]
tags: [Android, HarmonyOS, macOS, Rust, Office, 开源]
description: "JZOfficeKit（原 JZOfficeAndroid）基于同一套 Rust 解析核心，支持在 Android、HarmonyOS NEXT 和 macOS 应用内离线预览 DOCX、PPTX、XLSX 及 CSV/TSV。0.19.0 版本核心产物体积控制在 1.4–2.3 MiB，本文介绍其架构取舍、格式能力、三端接入方式与选型边界。"
---

> 更新说明（2026 年 12 月）：本文最初写于 0.3.0，当时项目名为 JZOfficeAndroid，仅覆盖 Android 端基础预览。截至 **0.19.0**（2026 年 11 月 24 日发布），项目已更名为 **JZOfficeKit**，在同一套 Rust 解析核心之上扩展至 Android、HarmonyOS NEXT 与 macOS，全文内容与接入示例均已按 0.19.0 更新，文章原始链接保持不变。

在客户端里做 Office 文档预览，常见的两条路线各有明显痛点：接入微软在线预览或自建云端转换，点开附件往往要经历上传、转换和等待加载的过程；改用重型商业 SDK 或完整排版引擎，包体积增量和跨平台维护成本又会迅速失控。

[JZOfficeKit](https://github.com/donglua/JZOfficeKit) 试图在这两个极端之间给出一个克制的折中方案。它用同一套 Rust 解析核心 `jz-office-core` 统一处理 OOXML（DOCX、PPTX、XLSX）和 CSV / TSV，再由 **Android、HarmonyOS NEXT 和 macOS** 各自用系统原生组件与 Canvas / CoreGraphics 完成排版绘制，不依赖服务端转换、WebView、外部 Office 应用或内置字体。

在 0.19.0 中，这种「解析收口在 Rust、绘制留在原生」的分工把单端产物体积控制在 **1.4–2.3 MiB**，同时覆盖了跨端一致的样式继承、图表、浮动图形、全文检索与选区复制。但它的前提也很明确：**定位始终是轻量、离线、只读的内容预览**，并不追求与桌面端 Microsoft Office 逐像素一致；如果业务强依赖精确打印分页、复杂公式求值或文档编辑，仍应选择具备完整办公引擎的方案。

## 为什么选「Rust 核心 + 原生绘制」

做跨端文档预览时，常见误判有两种：一是用 WebView 把 Office 转成 HTML 来省事，结果首屏启动、内存占用和表格交互手势难以控制；二是把三端渲染也全部做成自绘引擎，虽然统一了绘制，但包体积、字体栈、无障碍与系统选区交互会立刻变成长期负担。

JZOfficeKit 选择把「平台无关的复杂逻辑」下沉到 Rust，把「与系统和手势强相关的绘制与交互」留在各端原生层：

```mermaid
flowchart LR
    Core["jz-office-core (Rust)"]
    Core --> JNI["JNI"]
    Core --> NAPI["Node-API"]
    Core --> CABI["C-ABI"]
    JNI --> Android["Android · viewer / viewer-online"]
    NAPI --> OHOS["HarmonyOS NEXT · @jzdy/office"]
    CABI --> macOS["macOS · JZOffice Swift Package"]
```

这种边界划分在演进到三端之后，主要体现在三个具体设计上：

**计算下沉，绘制保留原生。** OOXML（基于 ZIP 容器的开放办公文档 XML 格式）里最容易导致三端行为不一致的，是样式继承链、主题色明暗计算、共享图表坐标，以及电子表格的行列偏移和合并区域几何。0.19.0 中，XLSX 的列宽偏移、行高偏移、可见索引与合并单元格矩形（`SheetGeometry`）在 Rust 端一次性预计算，三端直接消费同一份结果；而图片不随 JSON 模型跨 FFI 传递，只传递包内路径，由平台层按可见视口异步解码并通过 LRU 缓存复用（Android 端像素预算约 800 万像素 / 30.5 MiB），避免大文档打开时出现内存尖峰。

**轻量路径与解析缓存复用。** 实际业务里，同一份文档常常会依次经历「列表显示格式和页数 → 生成封面缩略图 → 点开全文预览」三个步骤。如果三步各自从头解析整份文件，等待时间会成倍放大。JZOfficeKit 为此拆出三条路径：无头元数据接口 `OfficeMetadata` 只读取判定格式与页数所需的少量 ZIP 部件；离屏缩略图接口 `OfficeThumbnail` 只走首屏范围解析（PPTX 仅解析首张幻灯片，XLSX 仅解析首个工作表，DOCX 排版到首屏底部即止）；同时底层维护一份按「文件路径 + 大小 + 修改时间」命中的解析缓存，更完整的解析结果可直接复用给缩略图请求，文件被替换后按大小和修改时间自动失效。

**交互模型三端同构。** 文本划词和电子表格区域选择最容易在不同平台上出现边界分叉。项目在 Java、TypeScript 与 Swift 中各自维护零 UI 依赖的纯逻辑模型 `TextSelectionModel` 和 `SheetSelectionModel`，统一处理跨块文本选区、合并单元格不动点闭包扩张（选区碰到任意合并区域即自动扩张至完整范围，避免把合并单元格切开）、冻结窗格四象限命中以及 RFC 4180 转义的 TSV 输出，并由同构断言集合交叉校验。

## 产物体积：从单端 782 KiB 到三端 1.4–2.3 MiB

0.3.0 时，Android 核心 AAR 约 782 KiB。演进到 0.19.0 后，核心层陆续加入了跨格式共享图表引擎、DOCX 浮动图形与文字环绕、XLSX 工作表绘图与扩展数字格式、CSV/TSV 字符编码识别及全文检索索引，核心体积随之增长，但仍保持在不打包字体与 Demo 样例的克制范围内。

以下为 **0.19.0** Release 构建产物的实测大小（1 KiB = 1024 字节），发布附件以 [v0.19.0 Release](https://github.com/donglua/JZOfficeKit/releases/tag/v0.19.0) 为准：

| 平台 | 产物 | 文件大小 | 说明 |
| --- | --- | --- | --- |
| Android | `viewer-0.19.0.aar` | **约 1443 KiB** | DOCX / PPTX / XLSX / CSV / TSV 核心预览，含 `arm64-v8a` 与 `armeabi-v7a` |
| Android | `viewer-online-0.19.0.aar` | **约 22.2 KiB** | 可选的在线下载与缓存模块，配合 `viewer` 使用，零额外网络库依赖 |
| HarmonyOS NEXT | `jzdy-office-0.19.0.har` | **约 1725 KiB** | 鸿蒙 NEXT 核心预览 HAR（`@jzdy/office`），含 `arm64-v8a` 与 `x86_64` |
| macOS | `CJZOffice-0.19.0.xcframework.zip` | **约 2.3 MiB** | macOS 原生核心 XCFramework，含 `arm64` 与 `x86_64` 双架构静态库 |

这里统计的是归档产物大小。接入到具体应用后，实际安装包增量取决于 ABI 过滤策略、R8 或混淆裁剪以及原生库打包方式，评估时应以目标项目的 Release 构建对比为准。通过 Maven Central 或 OHPM 接入预编译产物时，宿主工程不需要安装 Rust 或 NDK。

## 四种格式的支持范围与通用交互

Word、PPT 和 Excel 的阅读习惯完全不同，JZOfficeKit 为它们保留了各自的浏览形态，同时把缩放、检索和复制做成跨格式的统一体验。

**DOCX 按连续滚动流展示。** 覆盖段落与样式继承、显式字体族与混排脚本回退、字号颜色与粗斜体下划线、行距与缩进、16 种常见自动编号、内嵌与浮动图片、DrawingML 形状和文本框、文字环绕（四周、上下、衬于文字下方、浮于文字上方）、内嵌与浮动图表、支持合并单元格及独立四边边框/底纹/垂直对齐的表格、随内容滚动的页眉页脚，以及连续流静态预览的脚注与尾注。它不复现 Word 的精确分页，`pageCount` 固定为 1；`tight` / `through` 紧密轮廓环绕按外接矩形近似，也不包含数学公式排版。

**PPTX 按幻灯片顺序展示。** 保留页面尺寸与元素位置，支持文本框对齐与已保存的自动缩字（`normAutofit`）、内嵌图片与背景图、26 种预设几何图形（箭头、星形、流程图框、标注气泡等）、自定义路径、虚线描边与连接线箭头端点、线性渐变、嵌套组合变换、含合并单元格的表格、共享 DrawingML 图表（折线、面积、柱状、条形，含堆叠与 3D 扁平化、饼图、环形图、散点图、雷达图、组合图与次坐标轴，支持基础数据标签与图例自适应），以及带缓存绘制的 SmartArt（`diagramDrawing`）和内嵌 OLE 缓存预览图。动画、WordArt 和无缓存绘制的 SmartArt / OLE 不在支持范围内。

**XLSX 按工作表网格展示。** 支持多工作表切换、行列标题、冻结窗格（含视口比例保护与分割线）、合并单元格、行高列宽、对齐/缩进/自动换行与自动缩字、双向平滑滚动与缩放。数值显示覆盖货币、会计格式、单位字面量、千分位缩放逗号、科学计数法、常见自定义日期时间模板及 `t="d"` ISO 8601 日期单元格；公式显示文件保存时写入的缓存值，不在端侧求值。0.18.0 与 0.19.0 进一步补齐了工作表内嵌图表、浮动图片（含裁剪与旋转翻转）、DrawingML 形状、连接线和最多 16 层的组合图形。宏、条件格式、数据透视表、单元格内嵌图（`richData` / `cellimages`）与旧版 VML 批注会被忽略。

**CSV / TSV 复用 XLSX 表格模型。** 0.19.0 新增纯文本表格解析，自动识别 UTF-8（含或不含 BOM）、UTF-16LE/BE（带 BOM）以及 GB18030 / GBK，支持 Excel `sep=<char>` 指令、`,` / `;` / `\t` 分隔符探测与 RFC 4180 引号跨行转义，并直接复用三端表格渲染与区域复制能力。完整解析最多读取 16 MiB 原始文本，超出部分截断并告警。

下面是项目仓库提供的 Android Demo 内置样例截图，用来直观展示三种 OOXML 格式的预览形态；具体文档的实际呈现仍以目标版本和真机实测为准（点击可查看大图）：

<table>
  <thead>
    <tr><th>DOCX</th><th>PPTX</th><th>XLSX</th></tr>
  </thead>
  <tbody>
    <tr>
      <td><a href="https://raw.githubusercontent.com/donglua/JZOfficeKit/49f9a7b1536d84c8b1ae95513b7503569c07d9bc/docs/images/preview-docx.png"><img src="https://raw.githubusercontent.com/donglua/JZOfficeKit/49f9a7b1536d84c8b1ae95513b7503569c07d9bc/docs/images/preview-docx.png" alt="JZOfficeKit DOCX 预览：文字样式、图片与表格" width="220" loading="lazy"></a></td>
      <td><a href="https://raw.githubusercontent.com/donglua/JZOfficeKit/49f9a7b1536d84c8b1ae95513b7503569c07d9bc/docs/images/preview-pptx.png"><img src="https://raw.githubusercontent.com/donglua/JZOfficeKit/49f9a7b1536d84c8b1ae95513b7503569c07d9bc/docs/images/preview-pptx.png" alt="JZOfficeKit PPTX 预览：组合图形与图表" width="220" loading="lazy"></a></td>
      <td><a href="https://raw.githubusercontent.com/donglua/JZOfficeKit/49f9a7b1536d84c8b1ae95513b7503569c07d9bc/docs/images/preview-xlsx.png"><img src="https://raw.githubusercontent.com/donglua/JZOfficeKit/49f9a7b1536d84c8b1ae95513b7503569c07d9bc/docs/images/preview-xlsx.png" alt="JZOfficeKit XLSX 预览：单元格样式、数字格式与工作表标签" width="220" loading="lazy"></a></td>
    </tr>
  </tbody>
</table>

在基础浏览之外，0.19.0 还补齐了一组应用落地时经常需要重复造轮子的配套能力：

- **手势与缩放**：双指捏合 1:1 跟随手指，触及缩放边界后按抵抗曲线让步并在松手时以 220 ms 减速动画回弹；支持双击缩放与代码控制 `setZoom()` / `resetZoom()`。
- **文本与表格选区复制**：DOCX / PPTX 支持长按选词、拖拽手柄扩选与浮动复制气泡；XLSX 支持选中单元格或矩形区域、冻结窗格四象限高亮与行列标头同步高亮，导出标准 TSV（自动跳过隐藏行列、处理合并单元格与引号转义），可直接粘贴至 Excel、WPS 或飞书表格。三端统一暴露 `selectAll`、`clearSelection`、`hasSelection`、`getSelectedText` 与 `copySelection`。
- **全文检索与标准组件**：底层按需延迟构建全文检索索引，三端均支持关键词检索与命中跳转，Android 与 HarmonyOS NEXT 提供可直接挂载的 `OfficeSearchBar`；多工作表切换提供 `OfficeSheetTabs`（非表格文档自动隐藏）；Android 与 HarmonyOS NEXT 同时支持读屏无障碍。

## 三端快速接入（0.19.0）

下面给出 0.19.0 在三个平台的最小接入方式，具体完整 Demo 分别位于仓库的 `demo/`、`demo-ohos/` 与 `viewer-macos/`。

### Android（API 23+）

在启用 `mavenCentral()` 后按需添加依赖。仅本地预览引入 `viewer`；需要在线 URL 下载预览时引入 `viewer-online`（它会自动传递依赖同版本 `viewer`）：

```kotlin
dependencies {
    // 仅本地文档预览
    implementation("io.github.donglua.office:viewer:0.19.0")

    // 包含在线下载与缓存 + 本地预览
    implementation("io.github.donglua.office:viewer-online:0.19.0")
}
```

如果此前接入过 0.3.0 或更早版本，注意 groupId 为 `io.github.donglua.office`，Java 包名 `cn.jingzhuan.lib.office` 保持不变。

本地预览直接接收应用有权读取的 `content://` 或 `file://` URI，不需要把 `content://` 转成真实文件路径。UI 方法在主线程调用，解析与图片解码在后台线程执行：

```kotlin
import cn.jingzhuan.lib.office.OfficeMetadata
import cn.jingzhuan.lib.office.OfficePreviewView
import cn.jingzhuan.lib.office.OfficeThumbnail
import cn.jingzhuan.lib.office.widget.OfficeSheetTabs

val preview = OfficePreviewView(context)
val sheetTabs = OfficeSheetTabs(context).apply { attachTo(preview) }
container.addView(preview)
container.addView(sheetTabs)

preview.open(uri, object : OfficePreviewView.Listener {
    override fun onLoaded(info: OfficePreviewView.Info) {
        // info.format、info.pageCount、info.warnings、info.sheetNames
    }

    override fun onError(error: Exception) {
        showError(error.message)
    }
})

// 文档列表页可直接无头读取元数据或离屏生成封面，无需创建 PreviewView
OfficeMetadata.readAsync(context, uri, metadataCallback)
OfficeThumbnail.load(context, uri, 300, 300, thumbnailCallback)
```

在 `Activity.onDestroy()` 或 `Fragment.onDestroyView()` 中应调用 `preview.clear()`，释放图片缓存并清理临时文件。如果文档来自网络，`viewer-online` 提供的 `RemoteOfficeLoader` 会把文件下载至应用私有缓存目录（`cacheDir/office-preview/`）再交给 `OfficePreviewView` 渲染，默认基于 `HttpURLConnection`（支持替换为自定义 `RemoteOfficeDownloader`），跨源重定向会自动剥离自定义请求头并禁止 HTTPS 降级至 HTTP；当前不支持边下边看或断点续传。

### HarmonyOS NEXT（API 12+）

鸿蒙端包名为 `@jzdy/office`，通过 OHPM 安装：

```shell
ohpm install @jzdy/office
```

向 `OfficePreviewView` 传入应用沙箱内的文档绝对路径，通过 `OfficePreviewController` 控制跳页、切换工作表和缩放，并可组合 `OfficeSheetTabs`、`readOfficeMetadata` 与 `renderOfficeThumbnail`：

```typescript
import {
  OfficePreviewController,
  OfficePreviewInfo,
  OfficePreviewView,
  OfficeSheetTabs,
  readOfficeMetadata,
  renderOfficeThumbnail
} from '@jzdy/office';

@Entry
@Component
struct PreviewPage {
  @State filePath: string = '';
  private controller: OfficePreviewController = new OfficePreviewController();

  build() {
    Column() {
      OfficePreviewView({
        filePath: this.filePath,
        controller: this.controller,
        onLoaded: (info: OfficePreviewInfo) => {
          console.info(`Loaded ${info.format}, pages: ${info.pageCount}`);
        },
        onError: (error: Error) => {
          console.error(`Preview error: ${error.message}`);
        }
      })
        .layoutWeight(1)
        .width('100%')

      OfficeSheetTabs({ controller: this.controller })
    }
    .width('100%')
    .height('100%')
  }
}

// 无头元数据读取与离屏缩略图（PixelMap 使用完毕后需调用 release()）
// const meta = await readOfficeMetadata(filePath);
// const pixelMap = await renderOfficeThumbnail(filePath, 240, 320);
```

### macOS（macOS 14.0+）

macOS 端位于 `viewer-macos`，以 Swift Package `JZOffice` 提供与移动端对称的组件接口。在源码仓库中运行 `./scripts/build-macos.sh` 可自动构建通用二进制 `CJZOffice.xcframework` 并运行测试，也可在 `viewer-macos` 目录下执行 `swift run JZOfficeMacDemo` 启动演示应用：

```swift
import SwiftUI
import JZOffice

struct DocumentPreviewScreen: View {
    let fileURL: URL
    @StateObject private var controller = OfficePreviewController()

    var body: some View {
        VStack(spacing: 0) {
            OfficePreviewView(
                fileURL: fileURL,
                controller: controller,
                onLoaded: { info in
                    print("Loaded \(info.format), pages: \(info.pageCount)")
                },
                onError: { error in
                    print("Preview error: \(error.localizedDescription)")
                }
            )
            OfficeSheetTabs(controller: controller)
        }
    }
}

// 无头元数据与离屏缩略图
// let meta = try await OfficeMetadata.readAsync(from: fileURL)
// let thumbnail = try await OfficeThumbnail.renderAsync(from: fileURL, maxSize: CGSize(width: 240, height: 320))
```

## 选型前必须核对的边界与检查清单

任何轻量级离线解析库都无法回避取舍。把 JZOfficeKit 放进生产项目前，先核对以下硬边界，出现不满足项应直接停下并改选其他方案：

1. **格式与加密边界**：不支持旧版二进制 `.doc`、`.ppt`、`.xls`（仅改后缀无效），不支持加密文档、ZIP64/分卷压缩包，也不提供文档编辑能力。
2. **版式与计算边界**：使用系统字体，换行与版式可能与桌面端 Microsoft Office 存在差异；DOCX 不保证精确分页，PPTX 不支持动画，XLSX 不执行公式计算。如果业务核心诉求是合同精确打印版式或动态公式重算，本库不适用。
3. **资源与安全预算**：为防止 Zip 炸弹或畸形文档拖垮内存，核心层设置了明确阈值——单文件上限 **128 MiB**，ZIP 累计解压预算 **256 MiB / 4,096 条目**，单 XML 上限 **4 MiB / 60,000 节点 / 64 层嵌套**；DOCX 文本上限 **8 MiB**、表格上限 **5,000** 单元格；PPTX 最多 **100 页**、单图表最多 **8 系列 / 4,096 数据点**；XLSX 最多 **32 张表**、单表 **10,000 行 × 256 列**、全表 **50,000** 存储单元格与 **5,000** 个绘制元素；CSV / TSV 原始文本上限 **16 MiB**；单图压缩数据上限 **16 MiB**、最长边 **4,096 px**。文件小于 128 MiB 并不保证一定能完整打开，被跳过的特性或截断会通过 `Info.warnings` 上报。

决定接入前，建议按下面四步用业务真实样本做一次最小验证，而不是只看扩展名或 Demo 截图：

- 抽取业务里最常见和最复杂的真实文档（特别是合同、财务报表与多页汇报 PPT），用对应平台的 Demo 实际打开；
- 检查 `Info.warnings` 中是否出现业务无法接受的省略项（例如无缓存值的公式、条件格式、未缓存的 SmartArt）；
- 在真机上记录从调用打开到首屏可读的耗时，并验证表格滚动、缩放、搜索与复制粘贴到外部表格应用的结果；
- 在相同的 Release 构建与 ABI 配置下，对比接入前后的安装包体积增量，确认落在项目预算内。

JZOfficeKit 采用 **Apache License 2.0** 开源。源码与各端 Demo 见 [GitHub 仓库](https://github.com/donglua/JZOfficeKit)，0.19.0 完整变更记录见 [CHANGELOG](https://github.com/donglua/JZOfficeKit/blob/v0.19.0/CHANGELOG.md)，预编译产物见 [v0.19.0 Release](https://github.com/donglua/JZOfficeKit/releases/tag/v0.19.0) 与 [Maven Central](https://central.sonatype.com/artifact/io.github.donglua.office/viewer/0.19.0)。
