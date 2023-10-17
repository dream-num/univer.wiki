Univer 的架构上遵循 “小核心” + “多插件” 的模式。核心代码（主要是 core package）以及 plugin 均可以向其他插件提供扩展点，用来丰富 Univer 的功能。

像在[架构概要](https://github.com/dream-num/univer/wiki/%5BWIP%5D-%5BCN%5D-Architecture-Notes-%E6%9E%B6%E6%9E%84%E6%A6%82%E8%A6%81) 一节中介绍的一样，插件的扩展点应该以公有模块的形式加入到依赖注入系统中。

下面部分简要介绍 Univer 核心 package 以及主要的一些 plugin 暴露出的扩展点。

> 之后我们会通过文档生成工具生成详细的 API 文档

## core package

core 作为最底层的 pacakge 提供了容器类型 `Univer` 以及核心扩展点，包括：

* 命令系统 `ICommandService`
  * 注册 command / mutation / operation
  * 监听 command 的执行
* 上下文 `IContextService`
  * 记录应用运行过程中的状态信息
* 配置管理 `IConfigService`
* 生命周期 `LifecycleService`
* 日志 `ILogService`
  * 打印不同基本的日志
  * 控制日志的存储和上报方式
* 国际化 `ILocaleService`
* 权限 `IPermissionService`
  * 控制 command 的执行权限
  * 控制 Univer 文档的权限
* 撤销重做 `IUndoRedoService`

## base-ui 

提供基础的操作和 UI 能力

* 提供基础的 React 组件
* 全局交互
  * 弹出对话框或通知 `INotificationService` / `IMessageService`
* 工具栏和菜单 `IMenuService`
    * 在不同的位置注册菜单项 toolbar / context menu 等
* 快捷键 `IShortcutService`
    * 注册快捷键
    * 获取一个 Command 所对应的快捷键
* 组件挂载点 `IDesktopUIController`
    * 在指定位置渲染自定义内容
* 复制粘贴 `IClipboardService`
    * 复制到剪贴板时补充写入剪贴板内容，从剪贴板粘贴时补充 mutation 或者修改 mutation
* 焦点管理 `IFocusService`

## base-render

提供基础的渲染能力

* 渲染自定义
* 处理鼠标交互
* 渲染富文本内容
