---
layout: post
title: "AndroidScreenAdapt：面向折叠屏、多窗口与 Android 14+ 的屏幕适配库"
date: 2026-11-30 17:00:00 +0800
categories: [技术, Android]
tags: [Android, Kotlin, 屏幕适配, 折叠屏, 开源]
description: "字节跳动提出的 DisplayMetrics 动态适配公式在国内 Android 开发中被广泛采用，但以 AndroidAutoSize 为代表的传统全局缓存实现，在折叠屏、平行视界、分屏与 Android 14+ 非线性字体放大下容易产生密度残留与旋转竞态。AndroidScreenAdapt 保留动态 DisplayMetrics 适配公式，以当前 Window 为唯一事实来源，并结合仅锁 fontScale 的局部 Context 与 Compose LocalDensity 隔离收口多形态适配。"
---

在 Android 开发里，基于「[字节跳动屏幕适配方案](https://mp.weixin.qq.com/s/d9QCoBP6kV9VSWvVldVVwA)」（2018 年《一种极低成本的Android屏幕适配方式》，后来以 [AndroidAutoSize](https://github.com/JessYanCoding/AndroidAutoSize) 为代表广泛普及）改写 `DisplayMetrics.density` 的做法，已经是大家最熟知的屏幕适配方案：用当前屏幕像素除以设计稿 `dp` 算出目标 `density`，再同步调整 `densityDpi` 和 `scaledDensity`。

这套公式本身并没有过时，真正撑不住的是当年实现这套方案时的工程假设——单窗口直板机、进程级静态缓存屏幕宽高、靠 `ContentProvider` 自动初始化，以及认为改了 `scaledDensity` 就能线性控制 `sp`。一旦把应用放到折叠屏展开、华为平行视界、分屏小窗、Android 14+ 非线性字体放大以及 View 与 Jetpack Compose 混排的环境里，旧实现的局限就会集中暴露：横竖屏切换时密度计算与窗口尺寸不同步、配置变更或部分系统行为会重置 `DisplayMetrics`、关闭系统字体缩放后在 Android 14+ 上依然被非线性放大穿透。

[AndroidScreenAdapt](https://github.com/donglua/AndroidScreenAdapt) 是基于字节跳动方案思路与这些工程问题重构出的开源屏幕适配库（Maven 坐标为 `io.github.donglua.adapt:autosize:0.2.0`，支持 Android 6.0 / API 23 及以上）。它的核心判断是：**现代 Android 屏幕适配不需要推翻 `DisplayMetrics` 动态改写公式，但必须拿掉进程级共享宽高缓存，也不宜在 `attachBaseContext` 里暴力改写 `Configuration.densityDpi`；更稳妥的做法，是以当前 `Window` 为唯一事实来源，用一套统一的动态 `DisplayMetrics` 机制管理密度，再把「仅锁 `fontScale` 的 `Context` 包装」和「Compose `LocalDensity` 局部接管」作为可控的隔离补充。**

## 为什么不直接用 attachBaseContext 改全局 densityDpi

讨论重构方案时，最常见的想法是彻底放弃运行时修改 `DisplayMetrics`，改在 `Activity#attachBaseContext` 中通过 `createConfigurationContext` 修改 `Configuration.densityDpi`。这个思路听起来更符合系统原生资源机制，但在真实工程中会踩中三个问题：

1. **整型 `densityDpi` 会引发资源分桶漂移。** `DisplayMetrics.density` 是高精度 `Float`，而 `Configuration.densityDpi` 是 `Int`。一旦直接修改 `densityDpi`，系统命中的资源限定符桶就会发生变化，例如原本应命中 `xxhdpi` 的图片或 `sw600dp` 的布局可能因为整数取整掉入相邻档位。
2. **`attachBaseContext` 阶段尚无真实 `Window` 尺寸。** Activity 在执行 `attachBaseContext` 时还未关联到窗口，分屏、自由小窗以及折叠屏动态拖拽场景下都拿不到真实可用宽高，而且窗口大小在运行时变化时也不会重新走回 `attachBaseContext`。
3. **全量覆盖 `Configuration` 存在兼容风险。** 在 `attachBaseContext` 中修改整套 `Configuration`，容易与 `AppCompatDelegate` 的深色模式（`uiMode`）、应用内语言切换以及部分机型 `WebView` 的资源加载产生冲突。

因此，AndroidScreenAdapt 没有把适配逻辑搬进 `attachBaseContext`，而是保留一套统一的动态 `DisplayMetrics` 机制来协调各页面密度，只从 `Context` 隔离路线中吸收两项边界清楚的能力：

- **仅锁定 `fontScale`**：`ScreenAdapt.wrapContext` 与 `ScreenAdapt.applyOverrideConfiguration` 会构造一个只设置 `fontScale` 的空增量 `Configuration`（当启用 `excludeFontScale` 或 `privateFontScale` 时固定为 `1.0f`），绝不触碰 `densityDpi`、`uiMode` 或窗口尺寸。这样既避免资源分桶漂移，又能从系统源头关闭 Android 14+ 的非线性 `FontScaleConverter`，让 `sp` 继续按 `DisplayMetrics.scaledDensity` 线性计算。
- **Compose 局部接管 `LocalDensity`**：核心库不引入 Compose 运行时依赖，只暴露只读计算接口 `ScreenAdapt.resolveTargetMetrics`，由 Compose 页面自行通过 `CompositionLocalProvider(LocalDensity provides ...)` 接管密度与字体缩放。

## 核心设计：窗口变化、旋转竞态与多窗口隔离

为了把计算逻辑和 Android 生命周期拆开，项目在发布模块 `:autosize` 中划分为两层：`cn.jingzhuan.adapt.autosize.core` 是纯 JVM 计算包（由 Gradle 任务 `verifyCoreIsolation` 强制检查不得导入 `android.*` 与 `androidx.*`），负责公式计算与状态协调；`cn.jingzhuan.adapt.autosize.engine` 则是基于生命周期与事件回调的运行时协调层（`ScreenAdaptEngine`）。

```mermaid
flowchart TD
    A["Lifecycle / Configuration / OnGlobalLayout"] --> B["WindowBoundsResolver<br/>读取当前 Window 宽高与 Insets"]
    B --> C{"解析 AdaptDirective<br/>优先级逐层回退"}
    C -- "Native / NoAdapt" --> D["仅恢复 Activity 原生快照<br/>绝不写入 Application"]
    C -- "Skip" --> E["保留当前 DisplayMetrics"]
    C -- "Width / Height / ShortSide" --> F["AdaptCalculator.calculate"]
    F -- "orientation 与宽高冲突" --> G["标记 DEFERRED<br/>等待 OnGlobalLayout 稳定"]
    F -- "计算成功" --> H["MetricsApplier 写入 Activity<br/>仅单窗口前台时同步 Application"]
```

### 以当前 Window 作为唯一事实来源

旧版方案的典型问题之一，是把屏幕宽高缓存在进程级静态变量中。一旦页面发生跨方向跳转、不重建旋转，或者用户开启了分屏与平行视界，全局缓存里的旧宽高就会被带进新窗口。

AndroidScreenAdapt 移除了全局共享宽高缓存，每次适配都通过 `WindowBoundsResolver` 获取目标 `Activity` 的当前窗口边界：在 API 30 及以上读取 `windowManager.currentWindowMetrics`，扣除导航栏与刘海挖孔区域（`WindowInsets.Type.navigationBars() or WindowInsets.Type.displayCutout()`）；在低版本回退到 `Display#getMetrics`；需要判断物理屏幕时再读取 `ScreenMetrics.getRealDisplaySize`。同时，库不再通过 `AndroidManifest.xml` 注册 `InitProvider`（由 `verifyAarPackaging` 任务校验打包产物不含 `<provider>`），初始化完全交由宿主显式调用 `ScreenAdapt.init`。

### 旋转竞态的 DEFERRED 延后与 ResumeCoordinator

在支持不重建切换方向的页面或跨方向跳转瞬间，系统经常出现状态不同步：`requestedOrientation` 或 `Configuration.orientation` 已经变成竖屏，但 `WindowMetrics` 返回的依然是横屏的 `widthPx > heightPx`。如果此时直接套用公式，竖屏页面会按横屏像素算出一套过大的 `density`。

`AdaptCalculator` 在非多窗口模式下会校验期望方向与窗口宽高比是否冲突。一旦发生冲突且未强制应用，计算结果会返回 `AdaptStatus.DEFERRED`，暂时跳过写入；随后当 `OnGlobalLayout` 回调观察到窗口宽高与方向恢复一致时，再重新触发计算。同时，`ResumeCoordinator` 约束了 `onResume` 时的执行顺序：页面回到前台时先刷新当前窗口边界，若尺寸发生变化则立刻重算；若仍处于 `DEFERRED` 则标记 `resumeFallbackPending`，待后续布局回调仍未收敛时以 `forceApplyOnConflict = true` 归一化宽高后执行保底写入并请求 `decorView.requestLayout()`；只有窗口未变且满足前台同步条件时，才会把已缓存的结果同步到前台。

### 前台安全同步 Application 与严格的 Native 语义

多页面、多窗口共存时，是否同步修改 `Application.resources.displayMetrics` 是一个容易引发互相覆盖的环节。AndroidScreenAdapt 通过 `canSyncApplication` 收紧了同步条件：当页面处于原生模式、处于多窗口/受限窗口（`isInMultiWindowMode` 或窗口长短边任一小于物理对应边的 `85%`），或者页面尚未进入前台而已有其他 `Activity` 处于 `Resumed` 状态时，禁止回写 `Application`；只在常规单窗口已进入前台，或首次创建且当前无其他前台 `Activity` 时同步。

同时，库把「退出适配」和「保持现状」拆成了两个语义明确的指令：

- `AdaptDirective.Native`（以及 `NoAdapt`、`cancelTargets`、`ScreenAdapt.applyNative`）：读取并恢复当前 `Activity` 自身的原生快照，**绝不写入 `Application`**，确保退回原生渲染的页面不会把系统密度反向覆盖给后台的已适配页面。
- `AdaptDirective.Skip`：跳过本次计算与写入，保持当前 `DisplayMetrics` 不变。如果页面在不重建的情况下从竖屏旋转进入横屏或平行视界，策略里绝不能用 `Skip` 代替 `Native`，否则竖屏密度会继续残留在新窗口中造成裁切。

### 事件驱动纠偏与 O(1) 快速校验

部分厂商系统或生命周期切换会重置 `Activity` 的 `DisplayMetrics`，因此不少工程习惯在 `Activity#getResources()` 里直接重新写入一次密度。但每次读取资源都无条件重算、写入甚至反射改写字段，不仅有额外开销，也容易在策略或窗口解析未就绪时引发重入问题。

`AndroidScreenAdapt` 采用生命周期回调、API 29+ `ComponentCallbacks` 配置监听与 `OnGlobalLayout` 配合进行事件驱动纠偏；对于需要在 `Resources` 读取阶段防重置的基类，库提供了零分配的 `ScreenAdapt.ensureApplied(activity)` 供 `Activity#getResources()` 调用。它会以 O(1) 复杂度比对当前 `DisplayMetrics`（含 MIUI `MiuiResources` / `XResources` 反射获取的 `mTmpMetrics`）及 `Configuration` 是否与当前会话快照一致，仅在发生漂移或配置变化时才触发恢复或重算，并通过 `isAdapting`、`isResolvingWindow` 等重入标记防止递归死循环。

## 快速接入与多形态设备分档示例

在模块级 `build.gradle.kts` 中引入依赖（仓库启用 `mavenCentral()`）：

```kotlin
dependencies {
    implementation("io.github.donglua.adapt:autosize:0.2.0")
}
```

### 基础接入：显式初始化、Activity 基类与 Compose

在 `Application#onCreate` 中显式初始化，也可根据设备形态条件跳过（独立工具类 `ScreenMetrics` 在未初始化时依然可安全调用）：

```kotlin
class App : Application() {
    override fun onCreate() {
        super.onCreate()
        ScreenAdapt.init(this) {
            designSize(360f, 640f)
            excludeFontScale(true)
            customFragment(true)
        }
    }
}
```

在 `BaseActivity` 中接入字体隔离和防重置校验：

```kotlin
open class BaseActivity : AppCompatActivity() {
    override fun attachBaseContext(newBase: Context) {
        super.attachBaseContext(ScreenAdapt.wrapContext(newBase))
    }

    override fun getResources(): Resources {
        ScreenAdapt.ensureApplied(this)
        return super.getResources()
    }
}
```

对于纯 Compose 页面，可以让 `Activity` 实现 `NoAdapt` 保持原生，再通过 `ScreenAdapt.resolveTargetMetrics` 局部注入 `LocalDensity`：

```kotlin
class ComposePageActivity : ComponentActivity(), NoAdapt {
    override fun attachBaseContext(newBase: Context) {
        super.attachBaseContext(ScreenAdapt.wrapContext(newBase))
    }

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            val context = LocalContext.current
            val configuration = LocalConfiguration.current
            val target = remember(context, configuration) {
                ScreenAdapt.resolveTargetMetrics(context, AdaptDirective.Width(360f))
            }
            val density = target?.let { Density(it.density, it.fontScale) } ?: LocalDensity.current
            CompositionLocalProvider(LocalDensity provides density) {
                // Composable UI
            }
        }
    }
}
```

### 折叠屏、阔折叠与平行视界的策略分档

当应用运行在折叠屏、阔折叠、平板或平行视界设备时，单靠全局 `Width(375f)` 会出现三类典型失效：矮胖外屏高度被压扁，高 PPI 阔折叠内屏因短边超过 `1500px` 而误落入平板档导致字号骤降，以及高分屏设备上写死设计宽让目标 `density` 冲过原生、把页面整体放大并压扁纵向空间（下文策略分档的第 2、4 档已对此做封顶处理）。在 `strategy` 回调执行前，`ScreenAdapt` 已经刷新好当前窗口信息，策略中可以直接读取 `ScreenAdapt.getWindowInfo(activity)`、`ScreenAdapt.getNativeDensity(activity)` 以及不会被本库改写的原生 `smallestScreenWidthDp` 来做分档：

```kotlin
ScreenAdapt.init(this) {
    designSize(375f, 667f)
    excludeFontScale(true)
    strategy { _, activity ->
        val info = ScreenAdapt.getWindowInfo(activity) ?: return@strategy null
        val w = info.widthPx
        val h = info.heightPx
        if (w <= 0 || h <= 0) return@strategy null

        val shortPx = minOf(w, h)
        val longPx = maxOf(w, h)
        val realShort = minOf(info.realWidthPx, info.realHeightPx)
        val realLong = maxOf(info.realWidthPx, info.realHeightPx)
        val ratio = w.toFloat() / h.toFloat()

        // 识别分屏、自由小窗及平行视界（部分平行视界下 isInMultiWindowMode 仍可能为 false）
        val isSubWindow = info.inMultiWindow ||
            (realShort > 0 && shortPx < realShort * 0.85f) ||
            (realLong > 0 && longPx < realLong * 0.85f)

        val swDp = activity.resources.configuration.smallestScreenWidthDp
        val nativeDensity = ScreenAdapt.getNativeDensity(activity)
        val isTabletDevice = swDp >= 600 && (realLong.toFloat() / realShort.coerceAtLeast(1)) > 1.2f

        when {
            // 1. 近似方形折叠屏展开态：扩大设计宽度，避免按 375dp 过度放大
            !isSubWindow && w > 1500 && ratio in 0.85f..1.15f ->
                AdaptDirective.Width(750f)

            // 2. 平板 / 三折叠全屏（排除平行视界与小窗）：750dp 起步并封顶密度，或直接返回 AdaptDirective.Native
            !isSubWindow && (
                (isTabletDevice && shortPx >= 1500) ||
                    (shortPx >= 1500 && nativeDensity in 0.1f..2.5f) ||
                    shortPx >= 2000
                ) -> AdaptDirective.ShortSide(750f, useRealDisplay = false, maxDensityScale = 1.1f)

            // 3. 高密阔折叠内屏展开态：按短边 600dp，避免误落入平板档导致字号骤缩
            !isSubWindow && shortPx >= 1500 ->
                AdaptDirective.ShortSide(600f, useRealDisplay = false)

            // 4. 平行视界、分屏与自由小窗：以当前窗口短边 375dp 为下限适配（不触发短屏保护），同样封顶密度
            isSubWindow ->
                AdaptDirective.ShortSide(375f, useRealDisplay = false, maxDensityScale = 1.1f)

            // 5. 直板手机与阔折叠小外屏：375dp 基准 + 短屏保护（最高放宽至 420dp）
            else -> {
                val effectiveShortDp = ((shortPx.toFloat() / longPx.toFloat()) * 667f)
                    .coerceIn(375f, 420f)
                AdaptDirective.ShortSide(effectiveShortDp, useRealDisplay = true)
            }
        }
    }
}
```

这里有三个容易踩错的细节：

- **平行视界下 `isInMultiWindowMode` 可能仍为 `false`**：因此判断子窗口 `isSubWindow` 时，除了 `info.inMultiWindow`，还需要同时检查窗口短边或长边是否低于物理对应边的 `85%`（`AdaptCalculator.isWindowConstrained` 内部也采用相同的 `0.85f` 比例作为多窗口约束判定）。
- **短屏保护不套用在子窗口上**：上下分屏或自由小窗的高度变矮时，窗口宽度未必缩窄；若对 `isSubWindow` 套用短屏保护，反而会错误放大设计宽度并拉低 `density`。
- **不重建切换需要声明 `configChanges`**：如果希望折叠展开、平行视界或旋转时不重建 `Activity`，需要在 `AndroidManifest.xml` 为对应页面配置 `android:configChanges="orientation|screenSize|smallestScreenSize|screenLayout"`，`ScreenAdapt` 会在配置和布局变更时按新窗口重算密度。

另外，策略优先级从高到低依次为：`cancelTargets > customTargets > NoAdapt > AdaptTarget > AdaptStrategy > 全局默认`。当 `customFragment` 开启时，`ScreenAdapt` 还会自动监听 AndroidX `Fragment` 生命周期，支持 `Fragment` 级别的 `AdaptTarget` 或 `NoAdapt` 覆盖，并在其销毁后恢复宿主 `Activity` 的配置。

### 写死设计宽的另一类失效：目标密度冲过原生

分档里写死的设计宽（平板 `750dp`、子窗口 `375dp`）都有一个隐含前提：它们是按某个像素尺度标定的。`750dp` 对应的其实是短边约 `1600px`、原生 `density` 约 `2.1` 的平板——`1600 / 750 ≈ 2.13`，与原生基本一致；可一旦换成短边 `2136px` 的 `3200×2136` 平板，`2136 / 750 = 2.85`，已经是原生 `2.16` 的 `1.32` 倍，整个页面被等比放大。子窗口档更严重：这类平板被系统塞进居中兼容窗时窗口宽约 `1400px`，按 `375dp` 算出的 `density` 高达 `3.73`，是原生的 `1.73` 倍；窗口的 dp 高度同时从原生下的约 `949dp` 掉到 `549dp`，低于页面按 `667dp` 设计的高度——固定高度的模块先把弹性区域（图表、列表）压扁，再往上裁切内容。

修法是给目标 `density` 加一个相对原生的上限，而不是继续调设计宽常量：**目标 density 不超过原生 density 的 1.1 倍**。库里有两种等价用法：`ShortSide` 的 `maxDensityScale` 参数（默认 `0f` 表示不封顶；大于 `0` 时计算器在得出原始目标密度后取 `min(原始值, 原生 × 倍率)`），以及供策略自行计算设计宽时使用的 `AdaptCalculator.capDesignSizeDp(basePx, minDesignDp, nativeDensity, maxDensityScale)`，即 `max(下限, basePx / (原生 × 倍率))`。

封顶只收走过冲的部分：算出的倍率在 `1.1` 以内的设备，行为与之前完全一致（手机自由小窗与窄分屏仍是 `375dp`，原本就在 `1.1` 倍以内的平板仍是 `750dp`）；超出的才被拉回。上面那台 `3200×2136` 平板，全屏 `density` 从 `2.85` 回到 `2.38`，居中兼容窗的可用高度从 `549dp` 回到约 `863dp`；而且同一设备的全屏与兼容窗两种状态，`density` 收敛到同一个值，窗口形态切换时不再跨档跳变。该能力已合入主线，随下一版本发布。

## 总结

字节跳动提出的 `DisplayMetrics` 动态适配公式在今天依然成立，真正需要重构的是围绕它构建的运行时状态模型。`AndroidScreenAdapt` 把旧方案里的全局宽高缓存、系统重置密度、多窗口互相覆盖、目标密度过冲以及 Android 14+ 字体缩放穿透统一收口到一套运行时机制中：计算逻辑留在纯 JVM 核心包，窗口尺寸实时取自当前 `Window`，`fontScale` 锁定与 Compose `LocalDensity` 各走独立的局部隔离路径，退出适配则严格恢复当前 `Activity` 原生快照而不污染 `Application`。

项目支持 Android 6.0（`minSdk 23`）及以上，Kotlin 优先并兼容 Java 调用，完整源码、API 文档与示例工程已开源在 [GitHub 仓库](https://github.com/donglua/AndroidScreenAdapt)（Apache-2.0 许可证，在 `NOTICE` 中致谢原开源项目 [JessYan/AndroidAutoSize](https://github.com/JessYanCoding/AndroidAutoSize)）。
