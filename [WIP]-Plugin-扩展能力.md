Univer 的架构上遵循“小核心”+“多插件”的模式。核心代码（主要是 core package）以及 plugin 均可以向其他插件提供扩展点以丰富 Univer 的功能，扩展点以 service 的方式提供。各个 package 提供的能力如下：

* core package 提供核心能力
  * 命令系统 command service
    * 注册 command / mutation / operation
    * 监听 command 的执行
    * 在 command 派发 mutation 时允许 plugin 补充 mutation
  * 日志 log service
    * 打印不同基本的日志
    * 控制日志的存储和上报方式
  * 国际化 i18n service
  * 权限 permission service
    * 控制 command 的执行权限
    * 控制文档的权限
* base-ui 提供基础的操作和 UI 能力
  * 基础组件
    * 弹出对话框或通知 dialog service / notification service
    * 提供基础的 React 组件
  * 工具栏和菜单 menu service
    * 在不同的位置注册菜单项 toolbar / context menu 等
  * 快捷键 shortcut service
    * 注册快捷键
    * 获取快捷键
  * 组件挂载点 panel service / popover service 等
    * 在指定位置渲染自定义内容
  * 复制粘贴
    * 复制到剪贴板时补充写入剪贴板内容，从剪贴板粘贴时补充 mutation 或者修改 mutation
* base-render 提供基础的渲染能力
  * 渲染自定义
  * 处理鼠标交互
  * 渲染富文本内容
* base-sheet 实现 sheet 基本功能 / 模型 / 命令 / 渲染
  * 数据加载和落盘 data service
    * 写入功能数据到 snapshot 的扩展逻辑，以及从 snapshot 读取数据到内存中初始化的扩展逻辑
  * 协同编辑
    * 补充 mutation 冲突处理的协同编辑算法
  * 数据获取
    * 干预单元格的展示值
    * 干预数据写入 cell data 的过程
    * 干预行列显示隐藏的状态
    * 干预行筛选状态
  * 权限 permission service
    * 按照文档内部的结构来控制权限，例如 sheet 的子表和单元格
