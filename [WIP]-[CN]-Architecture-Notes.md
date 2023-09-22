## Univer 架构设计的核心需求

这些设计的需求部分来自于 Univer 的产品规划，部分来自于团队成员参与别的项目研发所得到的 learning

1. 100% 拥抱 web 技术栈。我们需要运行在相当多的环境里，要满足快速的迭代需求并让我们的客户、第三方 ISV、社区有二次开发的能力，能满足这些需求的只有以 web 技术为核心的技术栈。
2. 插件化和高度可扩展性。Univer 的各个模块应当尽可能地以插件的方式存在，尽可能解耦插件之间的耦合关系，做到降低适配不同的用户需求、不同的运行环境的成本，同时降低二次开发的门槛。
3. 单向依赖。Univer 的模块之间不允许循环依赖，这使得我们可以按照不同环境的需要加载所需的模块。
4. 面向多平台做设计。解耦代码和具体运行环境的耦合关系，方便迁移到不同的运行环境当中。
5. 面向高可测试性做设计。

## 插件系统

![plugin](https://github.com/dream-num/univer/assets/12122021/7c7706f7-39a2-46e2-8840-2b0acd14c42d)

* 插件的目的
  * Univer 应用的功能按照业务类型（Sheet / Doc / Slide）、关注面（配置管理 / UI / 快捷键 / canvas 渲染）、功能（Sheet 基本操作 / Sheet 条件格式 / Sheet 筛选）等因素综合考虑，拆分成各个插件（plugin），组合成为一个 Univer 应用，以满足不同的运行环境（PC browser / Node / 移动端）、不同的功能集合需要、不同的配置要求、二次开发、三方插件等需求
* 插件的内容
  * 要求：一个插件向其他插件提供的能力需要封装成 public dependency，一个 public dependency 应该有相对稳定的接口
  * 插件内部的模块可以按照实际需要划分，例如一个实现 sheet 某项功能的插件可能需要定义一些 Controller 来处理业务逻辑
  * public dependency 通过 DI 暴露给其他 plugin 内部的 module
  * 如果熟悉 Angular 的话，很容易发现这跟 NgModule 的概念非常相似
* 插件依赖关系的管理
  * 插件的依赖关系由它们对 public dependency 的依赖关系所表达，不直接在 plugin之间直接建立依赖关系
  * 一个插件需要将它的 public dependency 注册到注入器中；实际编码中建议插件直接将其所有子模块（无论是否 public）都注入到注入器中，由于其他插件无法拿到内部模块的依赖注入 token，因此内部模块对于其他插件来说是不可见的
  * 注入器有两层，一层由 Univer 根对象所持有，注入到这一层的插件应该是业务无关的；一层由 Univer 业务根对象持有，注入到这一层的插件应该和业务相关

## 层次结构

![layers](https://github.com/dream-num/univer/assets/12122021/0e0e2bf6-6d2a-4897-ad64-e981ac897102)

模块应当归属于以下不同的层次：

* model 存储业务数据
* state 存储应用内部状态
* service 按照关注点封装功能给上层模块使用
* controller 封装业务逻辑
* command 通过命令模式执行业务逻辑
* UI 处理渲染和光标交互

## 生命周期

Univer 应用有如下这些生命周期：

```ts
export const enum LifecycleStages {
    Starting,
    Ready,
    Rendered,
    Steady,
}
```

* `Starting` 注册插件，插件向 Univer 注入自己的 services 和 controllers
* `Ready` Univer 业务实例已经创建，此时插件可以执行各自的初始化逻辑
* `Rendered` UI 完成第一次渲染，此时插件可以访问 UI 并执行 UI 相关的逻辑
* `Steady` 将会在 `Rendered` 生命周期后一段时间到达，如果一些逻辑可以延迟进行，则可以选择这个周期

插件如果想要在某个生命周期事件执行对应的逻辑，可以使用如下的方法：

第一种方法是注入生命周期服务 `LifeycleService`

```ts
export class YourService {
    constructor(
        @Inject(LifecycleService) private _lifecycleService: LifecycleService,
    ) {
        super();

        this._lifecycleService.lifecycle$.subscribe((stage) => this._initModulesOnStage(stage));
    }
}
```

第二种方法是通过 plugin 的生命周期勾子

第三种办法是通过 `OnLifecycle` 装饰器

```ts
 */
@OnLifecycle(LifecycleStages.Rendered, YourInjectionToken)
export class YourInjectionDependency {
}
```

## 命令系统

![command](https://github.com/dream-num/univer/assets/12122021/1de27a95-51fe-4e7b-92b9-97851fe84050)

命令系统在 Univer 中的依赖注入 token 是 `ICommandService`，通过该 Service，上层模块可以将业务逻辑封装在 Command 里，从而降低模块直接的耦合度。并且基于 `ICommandService` 可以实现协同编辑、操作录制合回放等等能力。

`Command` 一共有三种类型

```ts
export const enum CommandType {
    /** Command could generate some operations or mutations. */
    COMMAND = 0,
    /** An operation that do not require conflict resolve.  */
    OPERATION = 1,
    /** An operation that need to be resolved before applicated on peer client. */
    MUTATION = 2,
}
```

* `COMMAND` 负责根据特定的业务逻辑创建、编排和执行 `MUTATION` 或 `OPERATION`，例如一个 **删除行 `COMMAND`** 会生成一个 **删除行 `MUTATION`** 和用于 undo 的一个 **插入行 `MUTATION`** 及一个 **设置单元格内容 `MUTATION`**
  * `COMMAND` 是业务逻辑的主要承载者，如果对于一个 _用户操作行为_ 需要根据应用的状态来触发不同的 _底层行为_ —— 例如 _用户点击加粗文字按钮_ 时 需要根据当前选区范围来决定 _加粗操作的生效范围_ —— 相应的判断应该由 `COMMAND` 完成
  * 可以派发其他 `COMMAND` `OPERATION` `MUTATION`
* `MUTATION` 是对落盘数据所做的变更，涉及协同编辑的冲突处理，例如插入行列，修改单元格内容，修改筛选范围等等操作
  * 不可以再派发其他任何命令
* `OPERATION` 是对不落盘数据（或称应用状态）所做的变更，不涉及冲突处理，例如修改滚动位置、修改侧边栏状态等等
  * 不可以再派发其他任何命令

### 协同编辑

`ICommandService` 提供事件监听接口，插件可监听哪些命令被执行了，以及执行的参数是什么。实际上，命令执行后会派发这样一个事件：

```ts
/**
 * The command info, only a command id and responsible params
 */
export interface ICommandInfo<T extends object = object> {
    id: string;

    type: CommandType;

    /**
     * Args should be serializable.
     */
    params?: T;
}
```

对于协同编辑而言 collaboration-plugin 可以监听所有 `MUTATION` 类型命令，并通过协同编辑算法将 `MUTATION` 发送到其他协同端，再通过 `ICommandService` 重新执行这些 `MUTATION`。

### 操作录制和回放

通过监听 `OPERATION` 和 `MUTATION` 的执行，插件可以将用户的操作行为记录下来，并且可以在此基础上实现：

* 协同光标
* 类似于飞书视频的 Magic Share
* 宏录制
* AppScript

等等。

## [WIP] Plugin 扩展能力 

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
