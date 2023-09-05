![image](https://github.com/dream-num/univer/assets/12122021/1de27a95-51fe-4e7b-92b9-97851fe84050)

命令系统在 Univer 中的依赖注入 token 是 `ICommandService`。通过该 Service，上层模块可以将业务逻辑封装在一个个 Command 里，从而降低模块直接的耦合度。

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

* `COMMAND` 负责根据特定的业务逻辑创建、编排和执行 `MUTATION` 或 `OPERATION`，例如一个 **删除行 `COMMAND`** 会生成一个 **删除行 `MUTATION`** 和用于 redo 的一个 **插入行 `MUTATION`** 及一个 **设置单元格内容 `MUTATION`**
* `MUTATION` 是对落盘数据所做的变更，涉及协同编辑的冲突处理，例如插入行列，修改单元格内容，修改筛选范围等等操作
* `OPERATION` 是对不落盘数据（或称应用状态）所做的变更，不涉及冲突处理，例如修改滚动位置、修改侧边栏状态等等

`Command` 