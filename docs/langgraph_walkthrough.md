# start.ipynb：从构图到返回的完整源码走读

以本地 LangGraph 1.2.24 和 start.ipynb 第一单元格为准。实际执行核对结果：
`{"answer":"node2","logs":["node1 entered","node2 entered"]}`。

正文按 17 个阶段解释；各阶段紧接实际关键调用的完整参数与返回值。
全部 538 次 LangGraph/业务节点 Python 调用另见 [逐次调用附录](langgraph_call_arguments.md)，原始数据见 [JSON](langgraph_full_trace.json)。
附录保留默认参数、self、空值、空集合、*args、**kwargs、入口对象字段、返回对象字段及关键参数退出快照。
导入、display、Python 标准库、第三方 langchain_core 内部和 C 层调用不在这个追踪范围，不能将 538 次当成整个解释器的全部调用。

JSON 中 `null` 即 Python None；`$tuple`、`$set`、`$deque`、`$dict_values` 保留容器类型；
`$ref: R编号` 表示同一个实际对象，正文中的对象标识对应附录对象目录。
默认值是进入函数后观察到的绑定结果，不代表调用方显式写了这个参数。
入口字段快照对应调用当时，目录 final_state 对应这次运行结束时，两个时刻不能混用。
生成器 yield 和 resume 与一次新 call 分别记录；call 编号按进入方法的顺序，父方法返回会晚于嵌套方法。


## 示例代码

```python
from typing import TypedDict, Annotated
from langgraph.graph import StateGraph, START, END
from operator import add

class MyState(TypedDict):
    answer: str
    logs: Annotated[list[str], add]

def node1(state: MyState) -> MyState:
    print("node1 start")
    return {"answer": "node1", "logs": ["node1 entered"]}

def node2(state: MyState) -> MyState:
    print("node2 start")
    return {"answer": "node2", "logs": ["node2 entered"]}

builder = StateGraph(MyState)
builder.add_node(node1)
builder.add_node(node2)

builder.add_edge(START, "node1")
builder.add_edge("node1", "node2")
builder.add_edge("node2", END)

graph = builder.compile()
display(graph)

result = graph.invoke({"answer": ""})
print(result)

```

```mermaid
flowchart TD
  A["输入 answer=''"] --> B["__start__ 通道"]
  B --> C["START writer"]
  C --> D["状态通道 answer / logs"]
  C --> E["branch:to:node1"]
  E --> F["node1：读状态 → 执行函数 → writer"]
  D -.读取.-> F
  F --> G["after_tick：合并更新"]
  G --> D
  G --> H["branch:to:node2 → node2"]
  D -.读取.-> H
  H --> I["after_tick → 最终 values → invoke 返回"]
```


<a id="step-1"></a>

## 第 1 步：定义状态与业务函数

Python 先建立 `MyState` 类型与 `node1`、`node2` 函数对象。此时两个函数体尚未执行。
`answer: str` 没有 reducer；`logs: Annotated[list[str], add]` 附带列表拼接 reducer。
`TypedDict` 是字典结构的类型描述，这个例子运行时传入节点的仍然是普通 dict。
导入、类型定义、`display(graph)` 不属于本次框架运行跟踪范围。业务函数的两次实际调用见第 13、15 步。

<a id="step-2"></a>

## 第 2 步：StateGraph(MyState)：创建构建器并注册通道

构造函数接收 `state_schema=MyState`，其余 schema 默认 None，随后将 input_schema、output_schema 回退成 MyState。
`_add_schema` 调 `_get_channels`，后者逐字段调 `_get_channel`。
`answer` 落到 `LastValue(str, key="answer")`；`logs` 经 `_is_field_binop` 识别 `add`，构造 `BinaryOperatorAggregate(list[str], add)`。
logs 通道初始化值为 `[]`，answer 尚无值。构建器的 `channels` 是编译定义；后面执行时会复制成运行实例。
`_add_schema(MyState)` 后续重复调用会复用已有 schema，不会反复注册出多套字段。
`__init__` 返回 None；构造表达式本身返回新 StateGraph 对象，赋给 builder。

本阶段完整逐次范围：调用 1–26；下面展开与状态、调度直接相关的调用，其余辅助调用在附录。

<a id="call-1"></a>

### 调用 1：StateGraph.__init__

定义：[state.py:L216](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/graph/state.py#L216)；调用位置：[start.ipynb:L17](file:///Users/bytedance/Study/learn-langgraph/start.ipynb#L17)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "self": {
    "$ref": "R1"
  },
  "state_schema": {
    "$ref": "R2"
  },
  "context_schema": null,
  "input_schema": null,
  "output_schema": null,
  "kwargs": {}
}
```

return，位置：[state.py:L270](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/graph/state.py#L270)。

```json
null
```

[查看调用 1 的入口对象字段](langgraph_call_arguments.md#call-1)。

<a id="call-2"></a>

### 调用 2：StateGraph._add_schema

定义：[state.py:L343](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/graph/state.py#L343)；调用位置：[state.py:L268](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/graph/state.py#L268)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "self": {
    "$ref": "R1"
  },
  "schema": {
    "$ref": "R2"
  },
  "allow_managed": true
}
```

return，位置：[state.py:L366](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/graph/state.py#L366)。

```json
null
```

[查看调用 2 的入口对象字段](langgraph_call_arguments.md#call-2)。

<a id="call-4"></a>

### 调用 4：_get_channels

定义：[state.py:L1819](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/graph/state.py#L1819)；调用位置：[state.py:L346](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/graph/state.py#L346)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "schema": {
    "$ref": "R2"
  }
}
```

return，位置：[state.py:L1835](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/graph/state.py#L1835)。

```json
{
  "$tuple": [
    {
      "answer": {
        "$ref": "R5"
      },
      "logs": {
        "$ref": "R10"
      }
    },
    {},
    {
      "answer": {
        "$ref": "R4"
      },
      "logs": {
        "$ref": "R7"
      }
    }
  ]
}
```

[查看调用 4 的入口对象字段](langgraph_call_arguments.md#call-4)。

<a id="call-5"></a>

### 调用 5：_get_channel

定义：[state.py:L1854](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/graph/state.py#L1854)；调用位置：[state.py:L1831](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/graph/state.py#L1831)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "name": "answer",
  "annotation": {
    "$ref": "R4"
  },
  "allow_managed": true
}
```

return，位置：[state.py:L1877](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/graph/state.py#L1877)。

```json
{
  "$ref": "R5"
}
```

[查看调用 5 的入口对象字段](langgraph_call_arguments.md#call-5)。

<a id="call-8"></a>

### 调用 8：_is_field_binop

定义：[state.py:L1908](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/graph/state.py#L1908)；调用位置：[state.py:L1871](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/graph/state.py#L1871)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "typ": {
    "$ref": "R4"
  }
}
```

return，位置：[state.py:L1926](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/graph/state.py#L1926)。

```json
null
```

[查看调用 8 的入口对象字段](langgraph_call_arguments.md#call-8)。

<a id="call-9"></a>

### 调用 9：LastValue.__init__

定义：[last_value.py:L27](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/channels/last_value.py#L27)；调用位置：[state.py:L1875](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/graph/state.py#L1875)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "self": {
    "$ref": "R5"
  },
  "typ": {
    "$ref": "R4"
  },
  "key": ""
}
```

return，位置：[last_value.py:L29](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/channels/last_value.py#L29)。

```json
null
```

[查看调用 9 的入口对象字段](langgraph_call_arguments.md#call-9)。

<a id="call-11"></a>

### 调用 11：_get_channel

定义：[state.py:L1854](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/graph/state.py#L1854)；调用位置：[state.py:L1831](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/graph/state.py#L1831)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "name": "logs",
  "annotation": {
    "$ref": "R7"
  },
  "allow_managed": true
}
```

return，位置：[state.py:L1873](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/graph/state.py#L1873)。

```json
{
  "$ref": "R10"
}
```

[查看调用 11 的入口对象字段](langgraph_call_arguments.md#call-11)。

<a id="call-17"></a>

### 调用 17：_is_field_binop

定义：[state.py:L1908](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/graph/state.py#L1908)；调用位置：[state.py:L1871](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/graph/state.py#L1871)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "typ": {
    "$ref": "R7"
  }
}
```

return，位置：[state.py:L1921](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/graph/state.py#L1921)。

```json
{
  "$ref": "R10"
}
```

[查看调用 17 的入口对象字段](langgraph_call_arguments.md#call-17)。

<a id="call-18"></a>

### 调用 18：BinaryOperatorAggregate.__init__

定义：[binop.py:L78](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/channels/binop.py#L78)；调用位置：[state.py:L1921](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/graph/state.py#L1921)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "self": {
    "$ref": "R10"
  },
  "typ": {
    "$ref": "R7"
  },
  "operator": {
    "$ref": "R8"
  }
}
```

return，位置：[binop.py:L91](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/channels/binop.py#L91)。

```json
null
```

[查看调用 18 的入口对象字段](langgraph_call_arguments.md#call-18)。

<a id="call-25"></a>

### 调用 25：StateGraph._add_schema

定义：[state.py:L343](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/graph/state.py#L343)；调用位置：[state.py:L269](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/graph/state.py#L269)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "self": {
    "$ref": "R1"
  },
  "schema": {
    "$ref": "R2"
  },
  "allow_managed": false
}
```

return，位置：[state.py:L344](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/graph/state.py#L344)。

```json
null
```

[查看调用 25 的入口对象字段](langgraph_call_arguments.md#call-25)。

<a id="call-26"></a>

### 调用 26：StateGraph._add_schema

定义：[state.py:L343](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/graph/state.py#L343)；调用位置：[state.py:L270](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/graph/state.py#L270)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "self": {
    "$ref": "R1"
  },
  "schema": {
    "$ref": "R2"
  },
  "allow_managed": false
}
```

return，位置：[state.py:L344](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/graph/state.py#L344)。

```json
null
```

[查看调用 26 的入口对象字段](langgraph_call_arguments.md#call-26)。

<a id="step-3"></a>

## 第 3 步：add_node：保存节点定义，包装函数

两次 `add_node` 分别接收函数 node1、node2；本次未显式传 action、input_schema、destinations、retry_policy 等参数。
方法从函数名取得节点名，从第一个形参 `state: MyState` 推断输入 schema；`coerce_to_runnable` 将函数包装为 RunnableCallable。
最后保存 StateNodeSpec 到 `builder.nodes`，两次方法都返回 builder，允许链式调用。
本次 StateNodeSpec.ends 的实际值是空元组 `()`，因此编译时 `_control_static(())` 确实被调用；不能把它写成 None。
此时还未建立 PregelExecutableTask，也没有执行业务函数。

本阶段完整逐次范围：调用 27–42；下面展开与状态、调度直接相关的调用，其余辅助调用在附录。

<a id="call-27"></a>

### 调用 27：StateGraph.add_node

定义：[state.py:L667](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/graph/state.py#L667)；调用位置：[start.ipynb:L18](file:///Users/bytedance/Study/learn-langgraph/start.ipynb#L18)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "self": {
    "$ref": "R1"
  },
  "node": {
    "$ref": "R12"
  },
  "action": null,
  "defer": false,
  "metadata": null,
  "input_schema": null,
  "retry_policy": null,
  "cache_policy": null,
  "error_handler": null,
  "destinations": null,
  "timeout": null,
  "trace_policy": null,
  "kwargs": {}
}
```

return，位置：[state.py:L926](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/graph/state.py#L926)。

```json
{
  "$ref": "R1"
}
```

[查看调用 27 的入口对象字段](langgraph_call_arguments.md#call-27)。

<a id="call-30"></a>

### 调用 30：coerce_to_runnable

定义：[_runnable.py:L582](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/_internal/_runnable.py#L582)；调用位置：[state.py:L897](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/graph/state.py#L897)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "thing": {
    "$ref": "R12"
  },
  "name": "node1",
  "trace": false
}
```

return，位置：[_runnable.py:L601](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/_internal/_runnable.py#L601)。

```json
{
  "$ref": "R14"
}
```

[查看调用 30 的入口对象字段](langgraph_call_arguments.md#call-30)。

<a id="call-33"></a>

### 调用 33：RunnableCallable.__init__

定义：[_runnable.py:L334](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/_internal/_runnable.py#L334)；调用位置：[_runnable.py:L601](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/_internal/_runnable.py#L601)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "self": {
    "$ref": "R14"
  },
  "func": {
    "$ref": "R12"
  },
  "afunc": {
    "$ref": "R15"
  },
  "name": "node1",
  "tags": null,
  "trace": false,
  "recurse": true,
  "explode_args": false,
  "kwargs": {}
}
```

return，位置：[_runnable.py:L373](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/_internal/_runnable.py#L373)。

```json
null
```

[查看调用 33 的入口对象字段](langgraph_call_arguments.md#call-33)。

<a id="call-35"></a>

### 调用 35：StateGraph.add_node

定义：[state.py:L667](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/graph/state.py#L667)；调用位置：[start.ipynb:L19](file:///Users/bytedance/Study/learn-langgraph/start.ipynb#L19)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "self": {
    "$ref": "R1"
  },
  "node": {
    "$ref": "R17"
  },
  "action": null,
  "defer": false,
  "metadata": null,
  "input_schema": null,
  "retry_policy": null,
  "cache_policy": null,
  "error_handler": null,
  "destinations": null,
  "timeout": null,
  "trace_policy": null,
  "kwargs": {}
}
```

return，位置：[state.py:L926](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/graph/state.py#L926)。

```json
{
  "$ref": "R1"
}
```

[查看调用 35 的入口对象字段](langgraph_call_arguments.md#call-35)。

<a id="call-38"></a>

### 调用 38：coerce_to_runnable

定义：[_runnable.py:L582](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/_internal/_runnable.py#L582)；调用位置：[state.py:L897](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/graph/state.py#L897)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "thing": {
    "$ref": "R17"
  },
  "name": "node2",
  "trace": false
}
```

return，位置：[_runnable.py:L601](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/_internal/_runnable.py#L601)。

```json
{
  "$ref": "R18"
}
```

[查看调用 38 的入口对象字段](langgraph_call_arguments.md#call-38)。

<a id="call-41"></a>

### 调用 41：RunnableCallable.__init__

定义：[_runnable.py:L334](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/_internal/_runnable.py#L334)；调用位置：[_runnable.py:L601](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/_internal/_runnable.py#L601)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "self": {
    "$ref": "R18"
  },
  "func": {
    "$ref": "R17"
  },
  "afunc": {
    "$ref": "R19"
  },
  "name": "node2",
  "tags": null,
  "trace": false,
  "recurse": true,
  "explode_args": false,
  "kwargs": {}
}
```

return，位置：[_runnable.py:L373](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/_internal/_runnable.py#L373)。

```json
null
```

[查看调用 41 的入口对象字段](langgraph_call_arguments.md#call-41)。

<a id="step-4"></a>

## 第 4 步：add_edge：记录三条静态边

依次接收 `("__start__", "node1")`、`("node1", "node2")`、`("node2", "__end__")`。
边先存入 builder.edges 集合；它们还没有变成触发通道写入。
START 和 END 是框架的虚拟节点名称，允许不经过 add_node 直接使用。三次 add_edge 都返回 builder。

本阶段完整逐次范围：调用 43–45；下面展开与状态、调度直接相关的调用，其余辅助调用在附录。

<a id="call-43"></a>

### 调用 43：StateGraph.add_edge

定义：[state.py:L928](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/graph/state.py#L928)；调用位置：[start.ipynb:L21](file:///Users/bytedance/Study/learn-langgraph/start.ipynb#L21)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "self": {
    "$ref": "R1"
  },
  "start_key": "__start__",
  "end_key": "node1"
}
```

return，位置：[state.py:L967](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/graph/state.py#L967)。

```json
{
  "$ref": "R1"
}
```

[查看调用 43 的入口对象字段](langgraph_call_arguments.md#call-43)。

<a id="call-44"></a>

### 调用 44：StateGraph.add_edge

定义：[state.py:L928](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/graph/state.py#L928)；调用位置：[start.ipynb:L22](file:///Users/bytedance/Study/learn-langgraph/start.ipynb#L22)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "self": {
    "$ref": "R1"
  },
  "start_key": "node1",
  "end_key": "node2"
}
```

return，位置：[state.py:L967](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/graph/state.py#L967)。

```json
{
  "$ref": "R1"
}
```

[查看调用 44 的入口对象字段](langgraph_call_arguments.md#call-44)。

<a id="call-45"></a>

### 调用 45：StateGraph.add_edge

定义：[state.py:L928](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/graph/state.py#L928)；调用位置：[start.ipynb:L23](file:///Users/bytedance/Study/learn-langgraph/start.ipynb#L23)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "self": {
    "$ref": "R1"
  },
  "start_key": "node2",
  "end_key": "__end__"
}
```

return，位置：[state.py:L967](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/graph/state.py#L967)。

```json
{
  "$ref": "R1"
}
```

[查看调用 45 的入口对象字段](langgraph_call_arguments.md#call-45)。

<a id="step-5"></a>

## 第 5 步：compile：创建 CompiledStateGraph、PregelNode、writer

compile 默认 checkpointer/cache/store 均为 None，先校验图，再创建 CompiledStateGraph。
这个对象继承 Pregel，所以后面的 invoke、stream 使用 Pregel 的实现。
`input_channels="__start__"`；输出字段为 `["answer", "logs"]`；编译图还加入 START、任务及 branch 通道。
`attach_node` 创建三个 PregelNode：内部 START、node1、node2。
node1/node2 的 channels 为 `["answer","logs"]`，triggers 分别是 `["branch:to:node1"]`、`["branch:to:node2"]`；bound 是用户函数包装对象。
state.py L1498-1509 的两个 ChannelWriteTupleEntry 分别负责返回值拆成状态更新、从 Command 等控制返回值提取路由更新。
普通 dict 返回值经 `_control_branch` 不产生动态路由写入；这个例子的路由由静态 add_edge 产生。
state.py L1542 的 `writers=[ChannelWrite(write_entries)]` 将上述规则绑定到节点。
随后 `attach_edge` 在源节点追加 `ChannelWriteEntry("branch:to:目标", None)`；指向 END 的边直接返回，不追加触发 END 的 writer。
`Pregel.validate` 构造反向索引：
`{"__start__":["__start__"],"branch:to:node1":["node1"],"branch:to:node2":["node2"]}`。
compile 返回 graph；compile 阶段仍未执行 node1/node2。

本阶段完整逐次范围：调用 46–104；下面展开与状态、调度直接相关的调用，其余辅助调用在附录。

<a id="call-46"></a>

### 调用 46：StateGraph.compile

定义：[state.py:L1177](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/graph/state.py#L1177)；调用位置：[start.ipynb:L25](file:///Users/bytedance/Study/learn-langgraph/start.ipynb#L25)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "self": {
    "$ref": "R1"
  },
  "checkpointer": null,
  "cache": null,
  "store": null,
  "interrupt_before": null,
  "interrupt_after": null,
  "debug": false,
  "name": null,
  "transformers": null
}
```

return，位置：[state.py:L1401](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/graph/state.py#L1401)。

```json
{
  "$ref": "R22"
}
```

[查看调用 46 的入口对象字段](langgraph_call_arguments.md#call-46)。

<a id="call-57"></a>

### 调用 57：CompiledStateGraph.__init__

定义：[state.py:L1413](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/graph/state.py#L1413)；调用位置：[typing.py:L1335](file:///Users/bytedance/.pyenv/versions/3.13.16/lib/python3.13/typing.py#L1335)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "self": {
    "$ref": "R22"
  },
  "builder": {
    "$ref": "R1"
  },
  "schema_to_mapper": {},
  "kwargs": {
    "context_schema": null,
    "nodes": {},
    "channels": {
      "answer": {
        "$ref": "R5"
      },
      "logs": {
        "$ref": "R10"
      },
      "__start__": {
        "$ref": "R21"
      }
    },
    "input_channels": "__start__",
    "stream_mode": "updates",
    "output_channels": [
      "answer",
      "logs"
    ],
    "stream_channels": [
      "answer",
      "logs"
    ],
    "checkpointer": null,
    "interrupt_before_nodes": [],
    "interrupt_after_nodes": [],
    "auto_validate": false,
    "debug": false,
    "store": null,
    "cache": null,
    "node_error_handler_map": {},
    "name": "LangGraph",
    "stream_transformers": null
  }
}
```

return，位置：[state.py:L1422](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/graph/state.py#L1422)。

```json
null
```

[查看调用 57 的入口对象字段](langgraph_call_arguments.md#call-57)。

<a id="call-58"></a>

### 调用 58：Pregel.__init__

定义：[main.py:L764](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/main.py#L764)；调用位置：[state.py:L1420](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/graph/state.py#L1420)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "self": {
    "$ref": "R22"
  },
  "nodes": {},
  "channels": {
    "answer": {
      "$ref": "R5"
    },
    "logs": {
      "$ref": "R10"
    },
    "__start__": {
      "$ref": "R21"
    }
  },
  "auto_validate": false,
  "stream_mode": "updates",
  "stream_eager": false,
  "output_channels": [
    "answer",
    "logs"
  ],
  "stream_channels": [
    "answer",
    "logs"
  ],
  "interrupt_after_nodes": [],
  "interrupt_before_nodes": [],
  "input_channels": "__start__",
  "step_timeout": null,
  "debug": false,
  "checkpointer": null,
  "store": null,
  "cache": null,
  "retry_policy": {
    "$tuple": []
  },
  "cache_policy": null,
  "context_schema": null,
  "config": null,
  "trigger_to_nodes": null,
  "node_error_handler_map": {},
  "name": "LangGraph",
  "stream_transformers": null,
  "deprecated_kwargs": {}
}
```

return，位置：[main.py:L841](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/main.py#L841)。

```json
null
```

[查看调用 58 的入口对象字段](langgraph_call_arguments.md#call-58)。

<a id="call-62"></a>

### 调用 62：CompiledStateGraph.attach_node

定义：[state.py:L1444](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/graph/state.py#L1444)；调用位置：[state.py:L1373](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/graph/state.py#L1373)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "self": {
    "$ref": "R22"
  },
  "key": "__start__",
  "node": null
}
```

return，位置：[state.py:L1513](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/graph/state.py#L1513)。

```json
null
```

[查看调用 62 的入口对象字段](langgraph_call_arguments.md#call-62)。

<a id="call-65"></a>

### 调用 65：ChannelWrite.__init__

定义：[_write.py:L53](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_write.py#L53)；调用位置：[state.py:L1517](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/graph/state.py#L1517)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "self": {
    "$ref": "R26"
  },
  "writes": {
    "$tuple": [
      {
        "$namedtuple": "ChannelWriteTupleEntry",
        "fields": {
          "mapper": {
            "$ref": "R27"
          },
          "value": {
            "$ref": "R28"
          },
          "static": null
        }
      },
      {
        "$namedtuple": "ChannelWriteTupleEntry",
        "fields": {
          "mapper": {
            "$ref": "R29"
          },
          "value": {
            "$ref": "R28"
          },
          "static": null
        }
      }
    ]
  },
  "tags": null
}
```

return，位置：[_write.py:L66](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_write.py#L66)。

```json
null
```

[查看调用 65 的入口对象字段](langgraph_call_arguments.md#call-65)。

<a id="call-67"></a>

### 调用 67：PregelNode.__init__

定义：[_read.py:L153](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_read.py#L153)；调用位置：[state.py:L1513](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/graph/state.py#L1513)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "self": {
    "$ref": "R33"
  },
  "channels": "__start__",
  "triggers": [
    "__start__"
  ],
  "mapper": null,
  "writers": [
    {
      "$ref": "R26"
    }
  ],
  "tags": [
    "langsmith:hidden"
  ],
  "metadata": null,
  "trace_policy": null,
  "bound": null,
  "retry_policy": null,
  "cache_policy": null,
  "is_error_handler": false,
  "error_handler_node": null,
  "subgraphs": null,
  "timeout": null
}
```

return，位置：[_read.py:L199](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_read.py#L199)。

```json
null
```

[查看调用 67 的入口对象字段](langgraph_call_arguments.md#call-67)。

<a id="call-70"></a>

### 调用 70：CompiledStateGraph.attach_node

定义：[state.py:L1444](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/graph/state.py#L1444)；调用位置：[state.py:L1375](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/graph/state.py#L1375)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "self": {
    "$ref": "R22"
  },
  "key": "node1",
  "node": {
    "$ref": "R16"
  }
}
```

return，位置：[state.py:L1535](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/graph/state.py#L1535)。

```json
null
```

[查看调用 70 的入口对象字段](langgraph_call_arguments.md#call-70)。

<a id="call-71"></a>

### 调用 71：_control_static

定义：[state.py:L1782](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/graph/state.py#L1782)；调用位置：[state.py:L1505](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/graph/state.py#L1505)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "ends": {
    "$tuple": []
  }
}
```

return，位置：[state.py:L1791](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/graph/state.py#L1791)。

```json
[]
```

[查看调用 71 的入口对象字段](langgraph_call_arguments.md#call-71)。

<a id="call-75"></a>

### 调用 75：ChannelWrite.__init__

定义：[_write.py:L53](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_write.py#L53)；调用位置：[state.py:L1542](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/graph/state.py#L1542)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "self": {
    "$ref": "R37"
  },
  "writes": {
    "$tuple": [
      {
        "$namedtuple": "ChannelWriteTupleEntry",
        "fields": {
          "mapper": {
            "$ref": "R38"
          },
          "value": {
            "$ref": "R28"
          },
          "static": null
        }
      },
      {
        "$namedtuple": "ChannelWriteTupleEntry",
        "fields": {
          "mapper": {
            "$ref": "R29"
          },
          "value": {
            "$ref": "R28"
          },
          "static": []
        }
      }
    ]
  },
  "tags": null
}
```

return，位置：[_write.py:L66](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_write.py#L66)。

```json
null
```

[查看调用 75 的入口对象字段](langgraph_call_arguments.md#call-75)。

<a id="call-77"></a>

### 调用 77：PregelNode.__init__

定义：[_read.py:L153](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_read.py#L153)；调用位置：[state.py:L1535](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/graph/state.py#L1535)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "self": {
    "$ref": "R41"
  },
  "channels": [
    "answer",
    "logs"
  ],
  "triggers": [
    "branch:to:node1"
  ],
  "mapper": null,
  "writers": [
    {
      "$ref": "R37"
    }
  ],
  "tags": null,
  "metadata": null,
  "trace_policy": null,
  "bound": {
    "$ref": "R14"
  },
  "retry_policy": null,
  "cache_policy": null,
  "is_error_handler": false,
  "error_handler_node": null,
  "subgraphs": null,
  "timeout": null
}
```

return，位置：[_read.py:L197](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_read.py#L197)。

```json
null
```

[查看调用 77 的入口对象字段](langgraph_call_arguments.md#call-77)。

<a id="call-82"></a>

### 调用 82：CompiledStateGraph.attach_node

定义：[state.py:L1444](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/graph/state.py#L1444)；调用位置：[state.py:L1375](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/graph/state.py#L1375)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "self": {
    "$ref": "R22"
  },
  "key": "node2",
  "node": {
    "$ref": "R20"
  }
}
```

return，位置：[state.py:L1535](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/graph/state.py#L1535)。

```json
null
```

[查看调用 82 的入口对象字段](langgraph_call_arguments.md#call-82)。

<a id="call-83"></a>

### 调用 83：_control_static

定义：[state.py:L1782](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/graph/state.py#L1782)；调用位置：[state.py:L1505](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/graph/state.py#L1505)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "ends": {
    "$tuple": []
  }
}
```

return，位置：[state.py:L1791](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/graph/state.py#L1791)。

```json
[]
```

[查看调用 83 的入口对象字段](langgraph_call_arguments.md#call-83)。

<a id="call-86"></a>

### 调用 86：ChannelWrite.__init__

定义：[_write.py:L53](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_write.py#L53)；调用位置：[state.py:L1542](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/graph/state.py#L1542)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "self": {
    "$ref": "R43"
  },
  "writes": {
    "$tuple": [
      {
        "$namedtuple": "ChannelWriteTupleEntry",
        "fields": {
          "mapper": {
            "$ref": "R44"
          },
          "value": {
            "$ref": "R28"
          },
          "static": null
        }
      },
      {
        "$namedtuple": "ChannelWriteTupleEntry",
        "fields": {
          "mapper": {
            "$ref": "R29"
          },
          "value": {
            "$ref": "R28"
          },
          "static": []
        }
      }
    ]
  },
  "tags": null
}
```

return，位置：[_write.py:L66](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_write.py#L66)。

```json
null
```

[查看调用 86 的入口对象字段](langgraph_call_arguments.md#call-86)。

<a id="call-88"></a>

### 调用 88：PregelNode.__init__

定义：[_read.py:L153](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_read.py#L153)；调用位置：[state.py:L1535](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/graph/state.py#L1535)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "self": {
    "$ref": "R47"
  },
  "channels": [
    "answer",
    "logs"
  ],
  "triggers": [
    "branch:to:node2"
  ],
  "mapper": null,
  "writers": [
    {
      "$ref": "R43"
    }
  ],
  "tags": null,
  "metadata": null,
  "trace_policy": null,
  "bound": {
    "$ref": "R18"
  },
  "retry_policy": null,
  "cache_policy": null,
  "is_error_handler": false,
  "error_handler_node": null,
  "subgraphs": null,
  "timeout": null
}
```

return，位置：[_read.py:L197](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_read.py#L197)。

```json
null
```

[查看调用 88 的入口对象字段](langgraph_call_arguments.md#call-88)。

<a id="call-95"></a>

### 调用 95：CompiledStateGraph.attach_edge

定义：[state.py:L1555](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/graph/state.py#L1555)；调用位置：[state.py:L1392](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/graph/state.py#L1392)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "self": {
    "$ref": "R22"
  },
  "starts": "node2",
  "end": "__end__"
}
```

return，位置：[state.py:L1558](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/graph/state.py#L1558)。

```json
null
```

[查看调用 95 的入口对象字段](langgraph_call_arguments.md#call-95)。

<a id="call-96"></a>

### 调用 96：CompiledStateGraph.attach_edge

定义：[state.py:L1555](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/graph/state.py#L1555)；调用位置：[state.py:L1392](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/graph/state.py#L1392)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "self": {
    "$ref": "R22"
  },
  "starts": "node1",
  "end": "node2"
}
```

return，位置：[state.py:L1559](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/graph/state.py#L1559)。

```json
null
```

[查看调用 96 的入口对象字段](langgraph_call_arguments.md#call-96)。

<a id="call-97"></a>

### 调用 97：ChannelWrite.__init__

定义：[_write.py:L53](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_write.py#L53)；调用位置：[state.py:L1560](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/graph/state.py#L1560)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "self": {
    "$ref": "R48"
  },
  "writes": {
    "$tuple": [
      {
        "$namedtuple": "ChannelWriteEntry",
        "fields": {
          "channel": "branch:to:node2",
          "value": null,
          "skip_none": false,
          "mapper": null
        }
      }
    ]
  },
  "tags": null
}
```

return，位置：[_write.py:L66](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_write.py#L66)。

```json
null
```

[查看调用 97 的入口对象字段](langgraph_call_arguments.md#call-97)。

<a id="call-99"></a>

### 调用 99：CompiledStateGraph.attach_edge

定义：[state.py:L1555](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/graph/state.py#L1555)；调用位置：[state.py:L1392](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/graph/state.py#L1392)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "self": {
    "$ref": "R22"
  },
  "starts": "__start__",
  "end": "node1"
}
```

return，位置：[state.py:L1559](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/graph/state.py#L1559)。

```json
null
```

[查看调用 99 的入口对象字段](langgraph_call_arguments.md#call-99)。

<a id="call-100"></a>

### 调用 100：ChannelWrite.__init__

定义：[_write.py:L53](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_write.py#L53)；调用位置：[state.py:L1560](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/graph/state.py#L1560)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "self": {
    "$ref": "R51"
  },
  "writes": {
    "$tuple": [
      {
        "$namedtuple": "ChannelWriteEntry",
        "fields": {
          "channel": "branch:to:node1",
          "value": null,
          "skip_none": false,
          "mapper": null
        }
      }
    ]
  },
  "tags": null
}
```

return，位置：[_write.py:L66](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_write.py#L66)。

```json
null
```

[查看调用 100 的入口对象字段](langgraph_call_arguments.md#call-100)。

<a id="call-102"></a>

### 调用 102：Pregel.validate

定义：[main.py:L1011](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/main.py#L1011)；调用位置：[state.py:L1401](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/graph/state.py#L1401)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "self": {
    "$ref": "R22"
  }
}
```

return，位置：[main.py:L1026](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/main.py#L1026)。

```json
{
  "$ref": "R22"
}
```

[查看调用 102 的入口对象字段](langgraph_call_arguments.md#call-102)。

<a id="call-104"></a>

### 调用 104：_trigger_to_nodes

定义：[main.py:L4389](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/main.py#L4389)；调用位置：[main.py:L1025](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/main.py#L1025)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "nodes": {
    "__start__": {
      "$ref": "R33"
    },
    "node1": {
      "$ref": "R41"
    },
    "node2": {
      "$ref": "R47"
    }
  }
}
```

return，位置：[main.py:L4395](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/main.py#L4395)。

```json
{
  "__start__": [
    "__start__"
  ],
  "branch:to:node1": [
    "node1"
  ],
  "branch:to:node2": [
    "node2"
  ]
}
```

[查看调用 104 的入口对象字段](langgraph_call_arguments.md#call-104)。

<a id="step-6"></a>

## 第 6 步：invoke：进入 Pregel.invoke，再进入 stream

用户显式只传 `input={"answer": ""}`。invoke 的完整默认参数见下面的实际记录。
invoke 默认 stream_mode="values"，但内部调用 stream 时请求 `["updates","values"]`，用来同时处理更新及 interrupt 语义。
本次没有 interrupt，invoke 在迭代过程中保存最后一条 values，最终返回它。
stream 是生成器；调用创建生成器对象，真正执行函数体发生在 invoke 开始迭代时。

本阶段完整逐次范围：调用 105–106；下面展开与状态、调度直接相关的调用，其余辅助调用在附录。

<a id="call-105"></a>

### 调用 105：Pregel.invoke

定义：[main.py:L3948](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/main.py#L3948)；调用位置：[start.ipynb:L28](file:///Users/bytedance/Study/learn-langgraph/start.ipynb#L28)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "self": {
    "$ref": "R22"
  },
  "input": {
    "answer": ""
  },
  "config": null,
  "context": null,
  "stream_mode": "values",
  "print_mode": {
    "$tuple": []
  },
  "output_keys": null,
  "interrupt_before": null,
  "interrupt_after": null,
  "durability": null,
  "control": null,
  "version": "v1",
  "kwargs": {}
}
```

return，位置：[main.py:L4067](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/main.py#L4067)。

```json
{
  "answer": "node2",
  "logs": [
    "node1 entered",
    "node2 entered"
  ]
}
```

[查看调用 105 的入口对象字段](langgraph_call_arguments.md#call-105)。

<a id="call-106"></a>

### 调用 106：Pregel.stream

定义：[main.py:L2767](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/main.py#L2767)；调用位置：[main.py:L4025](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/main.py#L4025)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "self": {
    "$ref": "R22"
  },
  "input": {
    "answer": ""
  },
  "config": null,
  "context": null,
  "stream_mode": [
    "updates",
    "values"
  ],
  "print_mode": {
    "$tuple": []
  },
  "output_keys": [
    "answer",
    "logs"
  ],
  "interrupt_before": null,
  "interrupt_after": null,
  "durability": null,
  "control": null,
  "subgraphs": false,
  "debug": null,
  "version": "v1",
  "kwargs": {}
}
```

运行事件：`StopIteration: `。此类事件也可能是框架捕获的通道未初始化异常。

yield，位置：[main.py:L3091](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/main.py#L3091)。

```json
{
  "$tuple": [
    "values",
    {
      "answer": "",
      "logs": []
    }
  ]
}
```

运行事件：`StopIteration: `。此类事件也可能是框架捕获的通道未初始化异常。

yield，位置：[main.py:L3091](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/main.py#L3091)。

```json
{
  "$tuple": [
    "updates",
    {
      "node1": {
        "answer": "node1",
        "logs": [
          "node1 entered"
        ]
      }
    }
  ]
}
```

yield，位置：[main.py:L3091](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/main.py#L3091)。

```json
{
  "$tuple": [
    "values",
    {
      "answer": "node1",
      "logs": [
        "node1 entered"
      ]
    }
  ]
}
```

运行事件：`StopIteration: `。此类事件也可能是框架捕获的通道未初始化异常。

yield，位置：[main.py:L3108](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/main.py#L3108)。

```json
{
  "$tuple": [
    "updates",
    {
      "node2": {
        "answer": "node2",
        "logs": [
          "node2 entered"
        ]
      }
    }
  ]
}
```

yield，位置：[main.py:L3108](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/main.py#L3108)。

```json
{
  "$tuple": [
    "values",
    {
      "answer": "node2",
      "logs": [
        "node1 entered",
        "node2 entered"
      ]
    }
  ]
}
```

运行事件：`StopIteration: `。此类事件也可能是框架捕获的通道未初始化异常。

return，位置：[main.py:L3134](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/main.py#L3134)。

```json
null
```

[查看调用 106 的入口对象字段](langgraph_call_arguments.md#call-106)。

<a id="step-7"></a>

## 第 7 步：stream、SyncPregelLoop：建立本次运行环境

ensure_config 补齐 tags、metadata、callbacks、recursion_limit、configurable。
本版本实际默认 recursion_limit=10007；_defaults 将 durability 解析成 "async"，中断列表解析成 []。
没有 checkpointer 也会建立内存中的 checkpoint 元数据；这不代表有持久化保存。
stream 创建 Runtime、流输出协议、SyncPregelLoop，再由 with 调 `__enter__(self=loop)`。
`as loop` 绑定的是 __enter__ 的返回对象，本例返回 self。
__enter__ 建立 BackgroundExecutor，并调用 channels_from_checkpoint 从编译规格创建本次运行的通道。
graph.channels 与 loop.channels 对象不同。本次 answer 无值、logs=[]，内部 START/branch 通道尚不可用。
完整 loop 构造入参含 nodes/specs、反向索引、manager、重试与缓存策略，全部列在下方。

本阶段完整逐次范围：调用 107–156；下面展开与状态、调度直接相关的调用，其余辅助调用在附录。

<a id="call-108"></a>

### 调用 108：ensure_config

定义：[_config.py:L334](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/_internal/_config.py#L334)；调用位置：[main.py:L2862](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/main.py#L2862)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "configs": {
    "$tuple": [
      null,
      null
    ]
  }
}
```

return，位置：[_config.py:L436](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/_internal/_config.py#L436)。

```json
{
  "tags": [],
  "metadata": {},
  "callbacks": null,
  "recursion_limit": 10007,
  "configurable": {}
}
```

[查看调用 108 的入口对象字段](langgraph_call_arguments.md#call-108)。

<a id="call-109"></a>

### 调用 109：Pregel._defaults

定义：[main.py:L2664](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/main.py#L2664)；调用位置：[main.py:L2875](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/main.py#L2875)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "self": {
    "$ref": "R22"
  },
  "config": {
    "tags": [],
    "metadata": {},
    "callbacks": null,
    "recursion_limit": 10007,
    "configurable": {}
  },
  "stream_mode": [
    "updates",
    "values"
  ],
  "print_mode": {
    "$tuple": []
  },
  "output_keys": [
    "answer",
    "logs"
  ],
  "interrupt_before": null,
  "interrupt_after": null,
  "durability": null
}
```

return，位置：[main.py:L2716](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/main.py#L2716)。

```json
{
  "$tuple": [
    {
      "$set": [
        "values",
        "updates"
      ]
    },
    [
      "answer",
      "logs"
    ],
    [],
    [],
    null,
    null,
    null,
    "async"
  ]
}
```

[查看调用 109 的入口对象字段](langgraph_call_arguments.md#call-109)。

<a id="call-125"></a>

### 调用 125：SyncPregelLoop.__init__

定义：[_loop.py:L1689](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_loop.py#L1689)；调用位置：[main.py:L3012](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/main.py#L3012)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "self": {
    "$ref": "R68"
  },
  "input": {
    "answer": ""
  },
  "stream": {
    "$ref": "R66"
  },
  "config": {
    "tags": [],
    "metadata": {},
    "callbacks": null,
    "recursion_limit": 10007,
    "configurable": {
      "__pregel_runtime": {
        "$ref": "R65"
      }
    }
  },
  "store": null,
  "cache": null,
  "checkpointer": null,
  "nodes": {
    "__start__": {
      "$ref": "R33"
    },
    "node1": {
      "$ref": "R41"
    },
    "node2": {
      "$ref": "R47"
    }
  },
  "specs": {
    "answer": {
      "$ref": "R5"
    },
    "logs": {
      "$ref": "R10"
    },
    "__start__": {
      "$ref": "R21"
    },
    "__pregel_tasks": {
      "$ref": "R23"
    },
    "branch:to:node1": {
      "$ref": "R35"
    },
    "branch:to:node2": {
      "$ref": "R42"
    }
  },
  "trigger_to_nodes": {
    "__start__": [
      "__start__"
    ],
    "branch:to:node1": [
      "node1"
    ],
    "branch:to:node2": [
      "node2"
    ]
  },
  "durability": "async",
  "manager": {
    "$ref": "R69"
  },
  "interrupt_after": [],
  "interrupt_before": [],
  "input_keys": "__start__",
  "output_keys": [
    "answer",
    "logs"
  ],
  "stream_keys": [
    "answer",
    "logs"
  ],
  "migrate_checkpoint": {
    "$ref": "R70"
  },
  "retry_policy": {
    "$tuple": []
  },
  "cache_policy": null,
  "has_graph_lifecycle_callbacks": false
}
```

return，位置：[_loop.py:L1746](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_loop.py#L1746)。

```json
null
```

[查看调用 125 的入口对象字段](langgraph_call_arguments.md#call-125)。

<a id="call-127"></a>

### 调用 127：SyncPregelLoop.__enter__

定义：[_loop.py:L1847](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_loop.py#L1847)；调用位置：[main.py:L3012](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/main.py#L3012)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "self": {
    "$ref": "R68"
  }
}
```

return，位置：[_loop.py:L1932](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_loop.py#L1932)。

```json
{
  "$ref": "R68"
}
```

[查看调用 127 的入口对象字段](langgraph_call_arguments.md#call-127)。

<a id="call-133"></a>

### 调用 133：channels_from_checkpoint

定义：[_checkpoint.py:L458](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_checkpoint.py#L458)；调用位置：[_loop.py:L1914](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_loop.py#L1914)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "specs": {
    "answer": {
      "$ref": "R5"
    },
    "logs": {
      "$ref": "R10"
    },
    "__start__": {
      "$ref": "R21"
    },
    "__pregel_tasks": {
      "$ref": "R23"
    },
    "branch:to:node1": {
      "$ref": "R35"
    },
    "branch:to:node2": {
      "$ref": "R42"
    }
  },
  "checkpoint": {
    "v": 4,
    "id": "1f1f1319-8f86-6458-bffe-a3824e145341",
    "ts": "2026-12-06T04:57:54.730383+00:00",
    "channel_values": {},
    "channel_versions": {},
    "versions_seen": {}
  },
  "saver": null,
  "config": {
    "tags": [],
    "metadata": {},
    "callbacks": null,
    "recursion_limit": 10007,
    "configurable": {
      "checkpoint_ns": "",
      "__pregel_runtime": {
        "$ref": "R65"
      }
    }
  }
}
```

return，位置：[_checkpoint.py:L499](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_checkpoint.py#L499)。

```json
{
  "$tuple": [
    {
      "answer": {
        "$ref": "R79"
      },
      "logs": {
        "$ref": "R80"
      },
      "__start__": {
        "$ref": "R81"
      },
      "__pregel_tasks": {
        "$ref": "R82"
      },
      "branch:to:node1": {
        "$ref": "R83"
      },
      "branch:to:node2": {
        "$ref": "R84"
      }
    },
    {}
  ]
}
```

[查看调用 133 的入口对象字段](langgraph_call_arguments.md#call-133)。

<a id="call-136"></a>

### 调用 136：LastValue.from_checkpoint

定义：[last_value.py:L50](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/channels/last_value.py#L50)；调用位置：[_checkpoint.py:L497](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_checkpoint.py#L497)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "self": {
    "$ref": "R5"
  },
  "checkpoint": {
    "$ref": "R6"
  }
}
```

return，位置：[last_value.py:L54](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/channels/last_value.py#L54)。

```json
{
  "$ref": "R79"
}
```

[查看调用 136 的入口对象字段](langgraph_call_arguments.md#call-136)。

<a id="call-139"></a>

### 调用 139：BinaryOperatorAggregate.from_checkpoint

定义：[binop.py:L117](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/channels/binop.py#L117)；调用位置：[_checkpoint.py:L497](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_checkpoint.py#L497)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "self": {
    "$ref": "R10"
  },
  "checkpoint": {
    "$ref": "R6"
  }
}
```

return，位置：[binop.py:L125](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/channels/binop.py#L125)。

```json
{
  "$ref": "R80"
}
```

[查看调用 139 的入口对象字段](langgraph_call_arguments.md#call-139)。

<a id="step-8"></a>

## 第 8 步：_first：外部输入先写进 __start__ 通道

__enter__ 内调用 `_first(input_keys="__start__", updated_channels=None)`。
`map_input("__start__", {"answer":""})` yield `("__start__", {"answer":""})`，由 deque 收集。
包装成 PregelTaskWrites，name="__input__"，path=()，writes=deque([("__start__",{"answer":""})])，triggers=[]。
`apply_writes` 把输入更新写到运行中的 START 通道，并增加通道版本。
当前 START 的值是整个输入 dict；answer 字段通道还没被写入。
apply_writes 返回 `{"__start__"}`，成为 loop.updated_channels；这一集合随后每步重新赋值。
初次 prepare_next_tasks 是清理/检测已有任务的调用，本次返回 {}；第 0 步真实 START 调度在下一步。

本阶段完整逐次范围：调用 157–178；下面展开与状态、调度直接相关的调用，其余辅助调用在附录。

<a id="call-157"></a>

### 调用 157：PregelLoop._first

定义：[_loop.py:L931](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_loop.py#L931)；调用位置：[_loop.py:L1925](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_loop.py#L1925)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "self": {
    "$ref": "R68"
  },
  "input_keys": "__start__",
  "updated_channels": null
}
```

return，位置：[_loop.py:L1273](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_loop.py#L1273)。

```json
{
  "$set": [
    "__start__"
  ]
}
```

[查看调用 157 的入口对象字段](langgraph_call_arguments.md#call-157)。

<a id="call-159"></a>

### 调用 159：map_input

定义：[_io.py:L81](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_io.py#L81)；调用位置：[_loop.py:L1152](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_loop.py#L1152)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "input_channels": "__start__",
  "chunk": {
    "answer": ""
  }
}
```

yield，位置：[_io.py:L89](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_io.py#L89)。

```json
{
  "$tuple": [
    "__start__",
    {
      "answer": ""
    }
  ]
}
```

return，位置：[_io.py:L89](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_io.py#L89)。

```json
null
```

[查看调用 159 的入口对象字段](langgraph_call_arguments.md#call-159)。

<a id="call-161"></a>

### 调用 161：prepare_next_tasks

定义：[_algo.py:L393](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_algo.py#L393)；调用位置：[_loop.py:L1157](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_loop.py#L1157)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "checkpoint": {
    "v": 4,
    "id": "1f1f1319-8f86-6458-bffe-a3824e145341",
    "ts": "2026-12-06T04:57:54.730383+00:00",
    "channel_values": {},
    "channel_versions": {},
    "versions_seen": {}
  },
  "pending_writes": [],
  "processes": {
    "__start__": {
      "$ref": "R33"
    },
    "node1": {
      "$ref": "R41"
    },
    "node2": {
      "$ref": "R47"
    }
  },
  "channels": {
    "answer": {
      "$ref": "R79"
    },
    "logs": {
      "$ref": "R80"
    },
    "__start__": {
      "$ref": "R81"
    },
    "__pregel_tasks": {
      "$ref": "R82"
    },
    "branch:to:node1": {
      "$ref": "R83"
    },
    "branch:to:node2": {
      "$ref": "R84"
    }
  },
  "managed": {},
  "config": {
    "tags": [],
    "metadata": {},
    "callbacks": null,
    "recursion_limit": 10007,
    "configurable": {
      "__pregel_runtime": {
        "$ref": "R65"
      }
    }
  },
  "step": -1,
  "stop": 10007,
  "for_execution": true,
  "store": null,
  "checkpointer": null,
  "manager": null,
  "trigger_to_nodes": null,
  "updated_channels": null,
  "retry_policy": {
    "$tuple": []
  },
  "cache_policy": null
}
```

return，位置：[_algo.py:L514](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_algo.py#L514)。

```json
{}
```

[查看调用 161 的入口对象字段](langgraph_call_arguments.md#call-161)。

<a id="call-164"></a>

### 调用 164：apply_writes

定义：[_algo.py:L235](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_algo.py#L235)；调用位置：[_loop.py:L1178](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_loop.py#L1178)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "checkpoint": {
    "v": 4,
    "id": "1f1f1319-8f86-6458-bffe-a3824e145341",
    "ts": "2026-12-06T04:57:54.730383+00:00",
    "channel_values": {},
    "channel_versions": {},
    "versions_seen": {}
  },
  "channels": {
    "answer": {
      "$ref": "R79"
    },
    "logs": {
      "$ref": "R80"
    },
    "__start__": {
      "$ref": "R81"
    },
    "__pregel_tasks": {
      "$ref": "R82"
    },
    "branch:to:node1": {
      "$ref": "R83"
    },
    "branch:to:node2": {
      "$ref": "R84"
    }
  },
  "tasks": [
    {
      "$namedtuple": "PregelTaskWrites",
      "fields": {
        "path": {
          "$tuple": []
        },
        "name": "__input__",
        "writes": {
          "$deque": [
            {
              "$tuple": [
                "__start__",
                {
                  "answer": ""
                }
              ]
            }
          ],
          "maxlen": null
        },
        "triggers": []
      }
    }
  ],
  "get_next_version": {
    "$ref": "R72"
  },
  "trigger_to_nodes": {
    "__start__": [
      "__start__"
    ],
    "branch:to:node1": [
      "node1"
    ],
    "branch:to:node2": [
      "node2"
    ]
  }
}
```

return，位置：[_algo.py:L346](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_algo.py#L346)。

```json
{
  "$set": [
    "__start__"
  ]
}
```

[查看调用 164 的入口对象字段](langgraph_call_arguments.md#call-164)。

<a id="call-169"></a>

### 调用 169：EphemeralValue.update

定义：[ephemeral_value.py:L55](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/channels/ephemeral_value.py#L55)；调用位置：[_algo.py:L320](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_algo.py#L320)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "self": {
    "$ref": "R81"
  },
  "values": [
    {
      "answer": ""
    }
  ]
}
```

return，位置：[ephemeral_value.py:L68](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/channels/ephemeral_value.py#L68)。

```json
true
```

[查看调用 169 的入口对象字段](langgraph_call_arguments.md#call-169)。

<a id="step-9"></a>

## 第 9 步：第 0 步：tick 准备内部 START 任务

主循环调用 loop.tick；tick 进入 `_prepare_tasks_and_emit_checkpoint`，再调 prepare_next_tasks。
此时 step=0，updated_channels={"__start__"}，反向索引选出内部 START 节点。
调用 `prepare_single_task(("__pregel_pull","__start__"), None, ...)`；第二个位置参数就是 task_id_checksum。
`_triggers` 确认 START 触发通道可用且有新版本；`_proc_input` 读取 START 通道，得到 {"answer":""}。
`PregelNode.node` 访问 cached_property：内部 START 的 bound 为默认透传，最终执行对象是合并后的 ChannelWrite。
创建 PregelExecutableTask，name="__start__"，input={"answer":""}，writes 初始为空 deque。
任务 config 注册 `__pregel_send` 为该任务 writes.extend，后面 writer 写的是任务缓冲区。
prepare_next_tasks 返回以 task.id 为 key 的任务字典，存入 loop.tasks；tick 返回 True。

本阶段完整逐次范围：调用 179–213；下面展开与状态、调度直接相关的调用，其余辅助调用在附录。

<a id="call-180"></a>

### 调用 180：PregelLoop.tick

定义：[_loop.py:L658](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_loop.py#L658)；调用位置：[main.py:L3081](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/main.py#L3081)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "self": {
    "$ref": "R68"
  }
}
```

return，位置：[_loop.py:L706](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_loop.py#L706)。

```json
true
```

[查看调用 180 的入口对象字段](langgraph_call_arguments.md#call-180)。

<a id="call-182"></a>

### 调用 182：prepare_next_tasks

定义：[_algo.py:L393](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_algo.py#L393)；调用位置：[_loop.py:L787](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_loop.py#L787)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "checkpoint": {
    "v": 4,
    "ts": "2026-12-06T04:57:54.733440+00:00",
    "id": "1f1f1319-8f8d-6f6e-bfff-1094fa8faa34",
    "channel_values": {},
    "channel_versions": {
      "__start__": 1
    },
    "versions_seen": {
      "__input__": {}
    },
    "updated_channels": [
      "__start__"
    ]
  },
  "pending_writes": [],
  "processes": {
    "__start__": {
      "$ref": "R33"
    },
    "node1": {
      "$ref": "R41"
    },
    "node2": {
      "$ref": "R47"
    }
  },
  "channels": {
    "answer": {
      "$ref": "R79"
    },
    "logs": {
      "$ref": "R80"
    },
    "__start__": {
      "$ref": "R81"
    },
    "__pregel_tasks": {
      "$ref": "R82"
    },
    "branch:to:node1": {
      "$ref": "R83"
    },
    "branch:to:node2": {
      "$ref": "R84"
    }
  },
  "managed": {},
  "config": {
    "tags": [],
    "metadata": {},
    "callbacks": null,
    "recursion_limit": 10007,
    "configurable": {
      "__pregel_runtime": {
        "$ref": "R65"
      },
      "__pregel_resuming": false,
      "__pregel_replay_state": null
    }
  },
  "step": 0,
  "stop": 10007,
  "for_execution": true,
  "store": null,
  "checkpointer": null,
  "manager": {
    "$ref": "R69"
  },
  "trigger_to_nodes": {
    "__start__": [
      "__start__"
    ],
    "branch:to:node1": [
      "node1"
    ],
    "branch:to:node2": [
      "node2"
    ]
  },
  "updated_channels": {
    "$set": [
      "__start__"
    ]
  },
  "retry_policy": {
    "$tuple": []
  },
  "cache_policy": null
}
```

return，位置：[_algo.py:L514](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_algo.py#L514)。

```json
{
  "dbe94584-382e-32a3-a2ec-714598ecadc2": {
    "$ref": "R103"
  }
}
```

[查看调用 182 的入口对象字段](langgraph_call_arguments.md#call-182)。

<a id="call-185"></a>

### 调用 185：prepare_single_task

定义：[_algo.py:L525](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_algo.py#L525)；调用位置：[_algo.py:L492](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_algo.py#L492)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "task_path": {
    "$tuple": [
      "__pregel_pull",
      "__start__"
    ]
  },
  "task_id_checksum": null,
  "checkpoint": {
    "v": 4,
    "ts": "2026-12-06T04:57:54.733440+00:00",
    "id": "1f1f1319-8f8d-6f6e-bfff-1094fa8faa34",
    "channel_values": {},
    "channel_versions": {
      "__start__": 1
    },
    "versions_seen": {
      "__input__": {}
    },
    "updated_channels": [
      "__start__"
    ]
  },
  "checkpoint_id_bytes": {
    "$bytes_hex": "1f1f13198f8d6f6ebfff1094fa8faa34"
  },
  "checkpoint_null_version": 0,
  "pending_writes": [],
  "processes": {
    "__start__": {
      "$ref": "R33"
    },
    "node1": {
      "$ref": "R41"
    },
    "node2": {
      "$ref": "R47"
    }
  },
  "channels": {
    "answer": {
      "$ref": "R79"
    },
    "logs": {
      "$ref": "R80"
    },
    "__start__": {
      "$ref": "R81"
    },
    "__pregel_tasks": {
      "$ref": "R82"
    },
    "branch:to:node1": {
      "$ref": "R83"
    },
    "branch:to:node2": {
      "$ref": "R84"
    }
  },
  "managed": {},
  "config": {
    "tags": [],
    "metadata": {},
    "callbacks": null,
    "recursion_limit": 10007,
    "configurable": {
      "__pregel_runtime": {
        "$ref": "R65"
      },
      "__pregel_resuming": false,
      "__pregel_replay_state": null
    }
  },
  "step": 0,
  "stop": 10007,
  "for_execution": true,
  "store": null,
  "checkpointer": null,
  "manager": {
    "$ref": "R69"
  },
  "input_cache": {},
  "cache_policy": null,
  "retry_policy": {
    "$tuple": []
  }
}
```

return，位置：[_algo.py:L707](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_algo.py#L707)。

```json
{
  "$ref": "R103"
}
```

[查看调用 185 的入口对象字段](langgraph_call_arguments.md#call-185)。

<a id="call-186"></a>

### 调用 186：_triggers

定义：[_algo.py:L1273](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_algo.py#L1273)；调用位置：[_algo.py:L607](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_algo.py#L607)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "channels": {
    "answer": {
      "$ref": "R79"
    },
    "logs": {
      "$ref": "R80"
    },
    "__start__": {
      "$ref": "R81"
    },
    "__pregel_tasks": {
      "$ref": "R82"
    },
    "branch:to:node1": {
      "$ref": "R83"
    },
    "branch:to:node2": {
      "$ref": "R84"
    }
  },
  "versions": {
    "__start__": 1
  },
  "seen": null,
  "null_version": 0,
  "proc": {
    "$ref": "R33"
  }
}
```

return，位置：[_algo.py:L1283](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_algo.py#L1283)。

```json
true
```

[查看调用 186 的入口对象字段](langgraph_call_arguments.md#call-186)。

<a id="call-193"></a>

### 调用 193：_proc_input

定义：[_algo.py:L1366](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_algo.py#L1366)；调用位置：[_algo.py:L638](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_algo.py#L638)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "proc": {
    "$ref": "R33"
  },
  "managed": {},
  "channels": {
    "answer": {
      "$ref": "R79"
    },
    "logs": {
      "$ref": "R80"
    },
    "__start__": {
      "$ref": "R81"
    },
    "__pregel_tasks": {
      "$ref": "R82"
    },
    "branch:to:node1": {
      "$ref": "R83"
    },
    "branch:to:node2": {
      "$ref": "R84"
    }
  },
  "for_execution": true,
  "scratchpad": {
    "$ref": "R93"
  },
  "input_cache": {}
}
```

return，位置：[_algo.py:L1410](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_algo.py#L1410)。

```json
{
  "answer": ""
}
```

[查看调用 193 的入口对象字段](langgraph_call_arguments.md#call-193)。

<a id="call-197"></a>

### 调用 197：PregelNode.node

定义：[_read.py:L226](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_read.py#L226)；调用位置：[functools.py:L1025](file:///Users/bytedance/.pyenv/versions/3.13.16/lib/python3.13/functools.py#L1025)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "self": {
    "$ref": "R33"
  }
}
```

return，位置：[_read.py:L233](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_read.py#L233)。

```json
{
  "$ref": "R95"
}
```

[查看调用 197 的入口对象字段](langgraph_call_arguments.md#call-197)。

<a id="call-198"></a>

### 调用 198：PregelNode.flat_writers

定义：[_read.py:L209](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_read.py#L209)；调用位置：[functools.py:L1025](file:///Users/bytedance/.pyenv/versions/3.13.16/lib/python3.13/functools.py#L1025)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "self": {
    "$ref": "R33"
  }
}
```

return，位置：[_read.py:L224](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_read.py#L224)。

```json
[
  {
    "$ref": "R95"
  }
]
```

[查看调用 198 的入口对象字段](langgraph_call_arguments.md#call-198)。

<a id="step-10"></a>

## 第 10 步：第 0 步：runner 执行 START writer

runner.tick 接收 START 任务集合，再经 run_with_retry 执行 task.proc.invoke(task.input, config)。
本次 proc 是 ChannelWrite，复用 RunnableCallable.invoke 进入 ChannelWrite._write。
`_write` 将输入 dict 放入每个 tuple entry 的 value，`do_write` 经 `_assemble_writes` 调 `_get_updates`，拆出 ("answer","")。
动态控制 mapper 不产生路由；静态边产生 ("branch:to:node1",None)。
最终 task.writes 为 deque([("answer",""),("branch:to:node1",None)])。
此时更新只在 task.writes，尚未合并进 loop.channels。runner.commit/put_writes 记录任务完成与写入。

本阶段完整逐次范围：调用 214–237；下面展开与状态、调度直接相关的调用，其余辅助调用在附录。

<a id="call-214"></a>

### 调用 214：PregelRunner.tick

定义：[_runner.py:L179](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_runner.py#L179)；调用位置：[main.py:L3084](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/main.py#L3084)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "self": {
    "$ref": "R86"
  },
  "tasks": [
    {
      "$ref": "R103"
    }
  ],
  "reraise": true,
  "timeout": null,
  "retry_policy": null,
  "get_waiter": null,
  "schedule_task": {
    "$ref": "R105"
  }
}
```

yield，位置：[_runner.py:L202](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_runner.py#L202)。

```json
null
```

return，位置：[_runner.py:L257](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_runner.py#L257)。

```json
null
```

[查看调用 214 的入口对象字段](langgraph_call_arguments.md#call-214)。

<a id="call-218"></a>

### 调用 218：run_with_retry

定义：[_retry.py:L593](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_retry.py#L593)；调用位置：[_runner.py:L210](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_runner.py#L210)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "task": {
    "$ref": "R103"
  },
  "retry_policy": null,
  "configurable": {
    "__pregel_call": {
      "$ref": "R113"
    }
  }
}
```

return，位置：[_retry.py:L637](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_retry.py#L637)。

```json
{
  "answer": ""
}
```

[查看调用 218 的入口对象字段](langgraph_call_arguments.md#call-218)。

<a id="call-227"></a>

### 调用 227：RunnableCallable.invoke

定义：[_runnable.py:L406](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/_internal/_runnable.py#L406)；调用位置：[_retry.py:L637](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_retry.py#L637)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "self": {
    "$ref": "R95"
  },
  "input": {
    "answer": ""
  },
  "config": {
    "configurable": {
      "__pregel_runtime": {
        "$ref": "R117"
      },
      "__pregel_resuming": false,
      "__pregel_replay_state": null,
      "__pregel_task_id": "dbe94584-382e-32a3-a2ec-714598ecadc2",
      "__pregel_send": {
        "$ref": "R101"
      },
      "__pregel_read": {
        "$ref": "R102"
      },
      "__pregel_read_state": null,
      "__pregel_checkpointer": null,
      "checkpoint_map": {
        "": "1f1f1319-8f8d-6f6e-bfff-1094fa8faa34"
      },
      "checkpoint_id": null,
      "checkpoint_ns": "__start__:dbe94584-382e-32a3-a2ec-714598ecadc2",
      "__pregel_scratchpad": {
        "$ref": "R93"
      },
      "__pregel_call": {
        "$ref": "R113"
      }
    },
    "metadata": {
      "langgraph_step": 0,
      "langgraph_node": "__start__",
      "langgraph_triggers": {
        "$tuple": [
          "__start__"
        ]
      },
      "langgraph_path": {
        "$tuple": [
          "__pregel_pull",
          "__start__"
        ]
      },
      "langgraph_checkpoint_ns": "__start__:dbe94584-382e-32a3-a2ec-714598ecadc2"
    },
    "tags": [
      "langsmith:hidden"
    ],
    "callbacks": {
      "$ref": "R100"
    },
    "run_name": "__start__"
  },
  "kwargs": {}
}
```

return，位置：[_runnable.py:L482](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/_internal/_runnable.py#L482)。

```json
{
  "answer": ""
}
```

[查看调用 227 的入口对象字段](langgraph_call_arguments.md#call-227)。

<a id="call-228"></a>

### 调用 228：ChannelWrite._write

定义：[_write.py:L75](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_write.py#L75)；调用位置：[_runnable.py:L479](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/_internal/_runnable.py#L479)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "self": {
    "$ref": "R95"
  },
  "input": {
    "answer": ""
  },
  "config": {
    "configurable": {
      "__pregel_runtime": {
        "$ref": "R117"
      },
      "__pregel_resuming": false,
      "__pregel_replay_state": null,
      "__pregel_task_id": "dbe94584-382e-32a3-a2ec-714598ecadc2",
      "__pregel_send": {
        "$ref": "R101"
      },
      "__pregel_read": {
        "$ref": "R102"
      },
      "__pregel_read_state": null,
      "__pregel_checkpointer": null,
      "checkpoint_map": {
        "": "1f1f1319-8f8d-6f6e-bfff-1094fa8faa34"
      },
      "checkpoint_id": null,
      "checkpoint_ns": "__start__:dbe94584-382e-32a3-a2ec-714598ecadc2",
      "__pregel_scratchpad": {
        "$ref": "R93"
      },
      "__pregel_call": {
        "$ref": "R113"
      }
    },
    "metadata": {
      "langgraph_step": 0,
      "langgraph_node": "__start__",
      "langgraph_triggers": {
        "$tuple": [
          "__start__"
        ]
      },
      "langgraph_path": {
        "$tuple": [
          "__pregel_pull",
          "__start__"
        ]
      },
      "langgraph_checkpoint_ns": "__start__:dbe94584-382e-32a3-a2ec-714598ecadc2"
    },
    "tags": [
      "langsmith:hidden"
    ],
    "callbacks": {
      "$ref": "R100"
    },
    "run_name": "__start__"
  }
}
```

return，位置：[_write.py:L88](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_write.py#L88)。

```json
{
  "answer": ""
}
```

[查看调用 228 的入口对象字段](langgraph_call_arguments.md#call-228)。

<a id="call-229"></a>

### 调用 229：ChannelWrite.do_write

定义：[_write.py:L105](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_write.py#L105)；调用位置：[_write.py:L84](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_write.py#L84)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "config": {
    "configurable": {
      "__pregel_runtime": {
        "$ref": "R117"
      },
      "__pregel_resuming": false,
      "__pregel_replay_state": null,
      "__pregel_task_id": "dbe94584-382e-32a3-a2ec-714598ecadc2",
      "__pregel_send": {
        "$ref": "R101"
      },
      "__pregel_read": {
        "$ref": "R102"
      },
      "__pregel_read_state": null,
      "__pregel_checkpointer": null,
      "checkpoint_map": {
        "": "1f1f1319-8f8d-6f6e-bfff-1094fa8faa34"
      },
      "checkpoint_id": null,
      "checkpoint_ns": "__start__:dbe94584-382e-32a3-a2ec-714598ecadc2",
      "__pregel_scratchpad": {
        "$ref": "R93"
      },
      "__pregel_call": {
        "$ref": "R113"
      }
    },
    "metadata": {
      "langgraph_step": 0,
      "langgraph_node": "__start__",
      "langgraph_triggers": {
        "$tuple": [
          "__start__"
        ]
      },
      "langgraph_path": {
        "$tuple": [
          "__pregel_pull",
          "__start__"
        ]
      },
      "langgraph_checkpoint_ns": "__start__:dbe94584-382e-32a3-a2ec-714598ecadc2"
    },
    "tags": [
      "langsmith:hidden"
    ],
    "callbacks": {
      "$ref": "R100"
    },
    "run_name": "__start__"
  },
  "writes": [
    {
      "$namedtuple": "ChannelWriteTupleEntry",
      "fields": {
        "mapper": {
          "$ref": "R27"
        },
        "value": {
          "answer": ""
        },
        "static": null
      }
    },
    {
      "$namedtuple": "ChannelWriteTupleEntry",
      "fields": {
        "mapper": {
          "$ref": "R29"
        },
        "value": {
          "answer": ""
        },
        "static": null
      }
    },
    {
      "$namedtuple": "ChannelWriteEntry",
      "fields": {
        "channel": "branch:to:node1",
        "value": null,
        "skip_none": false,
        "mapper": null
      }
    }
  ],
  "allow_passthrough": true
}
```

return，位置：[_write.py:L126](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_write.py#L126)。

```json
null
```

[查看调用 229 的入口对象字段](langgraph_call_arguments.md#call-229)。

<a id="call-230"></a>

### 调用 230：_assemble_writes

定义：[_write.py:L172](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_write.py#L172)；调用位置：[_write.py:L126](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_write.py#L126)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "writes": [
    {
      "$namedtuple": "ChannelWriteTupleEntry",
      "fields": {
        "mapper": {
          "$ref": "R27"
        },
        "value": {
          "answer": ""
        },
        "static": null
      }
    },
    {
      "$namedtuple": "ChannelWriteTupleEntry",
      "fields": {
        "mapper": {
          "$ref": "R29"
        },
        "value": {
          "answer": ""
        },
        "static": null
      }
    },
    {
      "$namedtuple": "ChannelWriteEntry",
      "fields": {
        "channel": "branch:to:node1",
        "value": null,
        "skip_none": false,
        "mapper": null
      }
    }
  ]
}
```

return，位置：[_write.py:L192](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_write.py#L192)。

```json
[
  {
    "$tuple": [
      "answer",
      ""
    ]
  },
  {
    "$tuple": [
      "branch:to:node1",
      null
    ]
  }
]
```

[查看调用 230 的入口对象字段](langgraph_call_arguments.md#call-230)。

<a id="call-231"></a>

### 调用 231：CompiledStateGraph.attach_node.<locals>._get_updates

定义：[state.py:L1458](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/graph/state.py#L1458)；调用位置：[_write.py:L181](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_write.py#L181)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "input": {
    "answer": ""
  }
}
```

return，位置：[state.py:L1464](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/graph/state.py#L1464)。

```json
[
  {
    "$tuple": [
      "answer",
      ""
    ]
  }
]
```

[查看调用 231 的入口对象字段](langgraph_call_arguments.md#call-231)。

<a id="call-232"></a>

### 调用 232：_control_branch

定义：[state.py:L1753](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/graph/state.py#L1753)；调用位置：[_write.py:L181](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_write.py#L181)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "value": {
    "answer": ""
  }
}
```

return，位置：[state.py:L1779](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/graph/state.py#L1779)。

```json
[]
```

[查看调用 232 的入口对象字段](langgraph_call_arguments.md#call-232)。

<a id="call-233"></a>

### 调用 233：PregelRunner.commit

定义：[_runner.py:L583](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_runner.py#L583)；调用位置：[_runner.py:L224](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_runner.py#L224)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "self": {
    "$ref": "R86"
  },
  "task": {
    "$ref": "R103"
  },
  "exception": null
}
```

return，位置：[_runner.py:L623](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_runner.py#L623)。

```json
null
```

[查看调用 233 的入口对象字段](langgraph_call_arguments.md#call-233)。

<a id="step-11"></a>

## 第 11 步：第 0 步结束：after_tick 合并 START 写入

`after_tick` 将 loop.tasks.values() 传给 apply_writes。
apply_writes 按任务路径排序、按通道聚合写入，然后更新通道：answer=""，branch:to:node1=None。
None 是合法的触发值；是否触发取决于通道可用性和版本，而不是值的布尔真假。
START 通道是 EphemeralValue，消费后在没有新写入时清空；logs 仍是初始化的 []。
合并后完整状态 S0={"answer":"","logs":[]}，updated_channels={"answer","branch:to:node1"}。
`_emit("values", map_output_values, ...)` 读取输出通道，把 S0 放入流队列；after_tick 返回 None。

本阶段完整逐次范围：调用 238–274；下面展开与状态、调度直接相关的调用，其余辅助调用在附录。

<a id="call-238"></a>

### 调用 238：PregelLoop.after_tick

定义：[_loop.py:L708](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_loop.py#L708)；调用位置：[main.py:L3101](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/main.py#L3101)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "self": {
    "$ref": "R68"
  }
}
```

return，位置：[_loop.py:L784](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_loop.py#L784)。

```json
null
```

[查看调用 238 的入口对象字段](langgraph_call_arguments.md#call-238)。

<a id="call-239"></a>

### 调用 239：apply_writes

定义：[_algo.py:L235](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_algo.py#L235)；调用位置：[_loop.py:L732](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_loop.py#L732)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "checkpoint": {
    "v": 4,
    "ts": "2026-12-06T04:57:54.733440+00:00",
    "id": "1f1f1319-8f8d-6f6e-bfff-1094fa8faa34",
    "channel_values": {},
    "channel_versions": {
      "__start__": 1
    },
    "versions_seen": {
      "__input__": {}
    },
    "updated_channels": [
      "__start__"
    ]
  },
  "channels": {
    "answer": {
      "$ref": "R79"
    },
    "logs": {
      "$ref": "R80"
    },
    "__start__": {
      "$ref": "R81"
    },
    "__pregel_tasks": {
      "$ref": "R82"
    },
    "branch:to:node1": {
      "$ref": "R83"
    },
    "branch:to:node2": {
      "$ref": "R84"
    }
  },
  "tasks": {
    "$dict_values": [
      {
        "$ref": "R103"
      }
    ]
  },
  "get_next_version": {
    "$ref": "R72"
  },
  "trigger_to_nodes": {
    "__start__": [
      "__start__"
    ],
    "branch:to:node1": [
      "node1"
    ],
    "branch:to:node2": [
      "node2"
    ]
  }
}
```

return，位置：[_algo.py:L346](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_algo.py#L346)。

```json
{
  "$set": [
    "answer",
    "branch:to:node1"
  ]
}
```

[查看调用 239 的入口对象字段](langgraph_call_arguments.md#call-239)。

<a id="call-247"></a>

### 调用 247：LastValue.update

定义：[last_value.py:L56](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/channels/last_value.py#L56)；调用位置：[_algo.py:L320](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_algo.py#L320)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "self": {
    "$ref": "R79"
  },
  "values": [
    ""
  ]
}
```

return，位置：[last_value.py:L67](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/channels/last_value.py#L67)。

```json
true
```

[查看调用 247 的入口对象字段](langgraph_call_arguments.md#call-247)。

<a id="call-249"></a>

### 调用 249：EphemeralValue.update

定义：[ephemeral_value.py:L55](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/channels/ephemeral_value.py#L55)；调用位置：[_algo.py:L320](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_algo.py#L320)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "self": {
    "$ref": "R83"
  },
  "values": [
    null
  ]
}
```

return，位置：[ephemeral_value.py:L68](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/channels/ephemeral_value.py#L68)。

```json
true
```

[查看调用 249 的入口对象字段](langgraph_call_arguments.md#call-249)。

<a id="call-253"></a>

### 调用 253：BinaryOperatorAggregate.update

定义：[binop.py:L127](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/channels/binop.py#L127)；调用位置：[_algo.py:L330](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_algo.py#L330)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "self": {
    "$ref": "R80"
  },
  "values": {
    "$tuple": []
  }
}
```

return，位置：[binop.py:L129](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/channels/binop.py#L129)。

```json
false
```

[查看调用 253 的入口对象字段](langgraph_call_arguments.md#call-253)。

<a id="call-255"></a>

### 调用 255：EphemeralValue.update

定义：[ephemeral_value.py:L55](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/channels/ephemeral_value.py#L55)；调用位置：[_algo.py:L330](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_algo.py#L330)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "self": {
    "$ref": "R81"
  },
  "values": {
    "$tuple": []
  }
}
```

return，位置：[ephemeral_value.py:L59](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/channels/ephemeral_value.py#L59)。

```json
true
```

[查看调用 255 的入口对象字段](langgraph_call_arguments.md#call-255)。

<a id="call-260"></a>

### 调用 260：PregelLoop._emit

定义：[_loop.py:L1599](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_loop.py#L1599)；调用位置：[_loop.py:L745](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_loop.py#L745)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "self": {
    "$ref": "R68"
  },
  "mode": "values",
  "values": {
    "$ref": "R118"
  },
  "args": {
    "$tuple": [
      [
        "answer",
        "logs"
      ],
      [
        {
          "$tuple": [
            "answer",
            ""
          ]
        },
        {
          "$tuple": [
            "branch:to:node1",
            null
          ]
        }
      ],
      {
        "answer": {
          "$ref": "R79"
        },
        "logs": {
          "$ref": "R80"
        },
        "__start__": {
          "$ref": "R81"
        },
        "__pregel_tasks": {
          "$ref": "R82"
        },
        "branch:to:node1": {
          "$ref": "R83"
        },
        "branch:to:node2": {
          "$ref": "R84"
        }
      }
    ]
  },
  "kwargs": {}
}
```

return，位置：[_loop.py:L1611](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_loop.py#L1611)。

```json
null
```

[查看调用 260 的入口对象字段](langgraph_call_arguments.md#call-260)。

<a id="call-261"></a>

### 调用 261：map_output_values

定义：[_io.py:L100](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_io.py#L100)；调用位置：[_loop.py:L1611](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_loop.py#L1611)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "output_channels": [
    "answer",
    "logs"
  ],
  "pending_writes": [
    {
      "$tuple": [
        "answer",
        ""
      ]
    },
    {
      "$tuple": [
        "branch:to:node1",
        null
      ]
    }
  ],
  "channels": {
    "answer": {
      "$ref": "R79"
    },
    "logs": {
      "$ref": "R80"
    },
    "__start__": {
      "$ref": "R81"
    },
    "__pregel_tasks": {
      "$ref": "R82"
    },
    "branch:to:node1": {
      "$ref": "R83"
    },
    "branch:to:node2": {
      "$ref": "R84"
    }
  }
}
```

yield，位置：[_io.py:L115](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_io.py#L115)。

```json
{
  "answer": "",
  "logs": []
}
```

return，位置：[_io.py:L115](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_io.py#L115)。

```json
null
```

[查看调用 261 的入口对象字段](langgraph_call_arguments.md#call-261)。

<a id="call-267"></a>

### 调用 267：SyncQueue.put

定义：[_queue.py:L79](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/_internal/_queue.py#L79)；调用位置：[_loop.py:L1613](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_loop.py#L1613)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "self": {
    "$ref": "R54"
  },
  "item": {
    "$tuple": [
      {
        "$tuple": []
      },
      "values",
      {
        "answer": "",
        "logs": []
      }
    ]
  },
  "block": true,
  "timeout": null
}
```

return，位置：[_queue.py:L86](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/_internal/_queue.py#L86)。

```json
null
```

[查看调用 267 的入口对象字段](langgraph_call_arguments.md#call-267)。

<a id="step-12"></a>

## 第 12 步：第 1 步：构造 node1 的任务与 RunnableSeq

下一次 loop.tick 时 step=1，候选节点是 node1；answer 的更新本身不触发节点。
`_triggers` 检查 branch:to:node1，`_proc_input` 按 channels=["answer","logs"] 分别 get，组出 S0。
node1 的 `PregelNode.node` 将 bound 与 flat_writers 拼成 RunnableSeq。
bound 是 node1 对应的 RunnableCallable；连续 ChannelWrite 合并后成为一个 writer。
task.proc=RunnableSeq(bound,writer)，task.input=S0，task.writes 起初为空 deque。
runner.tick 的生成器先让出控制，外层 _output 有机会把上一步的初始 values=S0 yield 给 invoke。
这解释了源码里“准备下一步任务”和“向外 yield 前一步状态”的交错顺序。

本阶段完整逐次范围：调用 275–318；下面展开与状态、调度直接相关的调用，其余辅助调用在附录。

<a id="call-275"></a>

### 调用 275：PregelLoop.tick

定义：[_loop.py:L658](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_loop.py#L658)；调用位置：[main.py:L3081](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/main.py#L3081)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "self": {
    "$ref": "R68"
  }
}
```

return，位置：[_loop.py:L706](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_loop.py#L706)。

```json
true
```

[查看调用 275 的入口对象字段](langgraph_call_arguments.md#call-275)。

<a id="call-277"></a>

### 调用 277：prepare_next_tasks

定义：[_algo.py:L393](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_algo.py#L393)；调用位置：[_loop.py:L787](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_loop.py#L787)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "checkpoint": {
    "v": 4,
    "ts": "2026-12-06T04:57:54.741346+00:00",
    "id": "1f1f1319-8fa1-646a-8000-fb4551ce649e",
    "channel_values": {},
    "channel_versions": {
      "__start__": 2,
      "answer": 2,
      "branch:to:node1": 2
    },
    "versions_seen": {
      "__input__": {},
      "__start__": {
        "__start__": 1
      }
    },
    "updated_channels": [
      "answer",
      "branch:to:node1"
    ]
  },
  "pending_writes": [],
  "processes": {
    "__start__": {
      "$ref": "R33"
    },
    "node1": {
      "$ref": "R41"
    },
    "node2": {
      "$ref": "R47"
    }
  },
  "channels": {
    "answer": {
      "$ref": "R79"
    },
    "logs": {
      "$ref": "R80"
    },
    "__start__": {
      "$ref": "R81"
    },
    "__pregel_tasks": {
      "$ref": "R82"
    },
    "branch:to:node1": {
      "$ref": "R83"
    },
    "branch:to:node2": {
      "$ref": "R84"
    }
  },
  "managed": {},
  "config": {
    "tags": [],
    "metadata": {},
    "callbacks": null,
    "recursion_limit": 10007,
    "configurable": {
      "__pregel_runtime": {
        "$ref": "R65"
      },
      "__pregel_replay_state": null
    }
  },
  "step": 1,
  "stop": 10007,
  "for_execution": true,
  "store": null,
  "checkpointer": null,
  "manager": {
    "$ref": "R69"
  },
  "trigger_to_nodes": {
    "__start__": [
      "__start__"
    ],
    "branch:to:node1": [
      "node1"
    ],
    "branch:to:node2": [
      "node2"
    ]
  },
  "updated_channels": {
    "$set": [
      "answer",
      "branch:to:node1"
    ]
  },
  "retry_policy": {
    "$tuple": []
  },
  "cache_policy": null
}
```

return，位置：[_algo.py:L514](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_algo.py#L514)。

```json
{
  "43a2d524-466d-c291-a1e6-cda7ca1e1981": {
    "$ref": "R135"
  }
}
```

[查看调用 277 的入口对象字段](langgraph_call_arguments.md#call-277)。

<a id="call-280"></a>

### 调用 280：prepare_single_task

定义：[_algo.py:L525](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_algo.py#L525)；调用位置：[_algo.py:L492](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_algo.py#L492)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "task_path": {
    "$tuple": [
      "__pregel_pull",
      "node1"
    ]
  },
  "task_id_checksum": null,
  "checkpoint": {
    "v": 4,
    "ts": "2026-12-06T04:57:54.741346+00:00",
    "id": "1f1f1319-8fa1-646a-8000-fb4551ce649e",
    "channel_values": {},
    "channel_versions": {
      "__start__": 2,
      "answer": 2,
      "branch:to:node1": 2
    },
    "versions_seen": {
      "__input__": {},
      "__start__": {
        "__start__": 1
      }
    },
    "updated_channels": [
      "answer",
      "branch:to:node1"
    ]
  },
  "checkpoint_id_bytes": {
    "$bytes_hex": "1f1f13198fa1646a8000fb4551ce649e"
  },
  "checkpoint_null_version": 0,
  "pending_writes": [],
  "processes": {
    "__start__": {
      "$ref": "R33"
    },
    "node1": {
      "$ref": "R41"
    },
    "node2": {
      "$ref": "R47"
    }
  },
  "channels": {
    "answer": {
      "$ref": "R79"
    },
    "logs": {
      "$ref": "R80"
    },
    "__start__": {
      "$ref": "R81"
    },
    "__pregel_tasks": {
      "$ref": "R82"
    },
    "branch:to:node1": {
      "$ref": "R83"
    },
    "branch:to:node2": {
      "$ref": "R84"
    }
  },
  "managed": {},
  "config": {
    "tags": [],
    "metadata": {},
    "callbacks": null,
    "recursion_limit": 10007,
    "configurable": {
      "__pregel_runtime": {
        "$ref": "R65"
      },
      "__pregel_replay_state": null
    }
  },
  "step": 1,
  "stop": 10007,
  "for_execution": true,
  "store": null,
  "checkpointer": null,
  "manager": {
    "$ref": "R69"
  },
  "input_cache": {},
  "cache_policy": null,
  "retry_policy": {
    "$tuple": []
  }
}
```

return，位置：[_algo.py:L707](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_algo.py#L707)。

```json
{
  "$ref": "R135"
}
```

[查看调用 280 的入口对象字段](langgraph_call_arguments.md#call-280)。

<a id="call-281"></a>

### 调用 281：_triggers

定义：[_algo.py:L1273](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_algo.py#L1273)；调用位置：[_algo.py:L607](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_algo.py#L607)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "channels": {
    "answer": {
      "$ref": "R79"
    },
    "logs": {
      "$ref": "R80"
    },
    "__start__": {
      "$ref": "R81"
    },
    "__pregel_tasks": {
      "$ref": "R82"
    },
    "branch:to:node1": {
      "$ref": "R83"
    },
    "branch:to:node2": {
      "$ref": "R84"
    }
  },
  "versions": {
    "__start__": 2,
    "answer": 2,
    "branch:to:node1": 2
  },
  "seen": null,
  "null_version": 0,
  "proc": {
    "$ref": "R41"
  }
}
```

return，位置：[_algo.py:L1283](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_algo.py#L1283)。

```json
true
```

[查看调用 281 的入口对象字段](langgraph_call_arguments.md#call-281)。

<a id="call-288"></a>

### 调用 288：_proc_input

定义：[_algo.py:L1366](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_algo.py#L1366)；调用位置：[_algo.py:L638](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_algo.py#L638)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "proc": {
    "$ref": "R41"
  },
  "managed": {},
  "channels": {
    "answer": {
      "$ref": "R79"
    },
    "logs": {
      "$ref": "R80"
    },
    "__start__": {
      "$ref": "R81"
    },
    "__pregel_tasks": {
      "$ref": "R82"
    },
    "branch:to:node1": {
      "$ref": "R83"
    },
    "branch:to:node2": {
      "$ref": "R84"
    }
  },
  "for_execution": true,
  "scratchpad": {
    "$ref": "R123"
  },
  "input_cache": {}
}
```

return，位置：[_algo.py:L1410](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_algo.py#L1410)。

```json
{
  "answer": "",
  "logs": []
}
```

[查看调用 288 的入口对象字段](langgraph_call_arguments.md#call-288)。

<a id="call-294"></a>

### 调用 294：PregelNode.node

定义：[_read.py:L226](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_read.py#L226)；调用位置：[functools.py:L1025](file:///Users/bytedance/.pyenv/versions/3.13.16/lib/python3.13/functools.py#L1025)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "self": {
    "$ref": "R41"
  }
}
```

return，位置：[_read.py:L237](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_read.py#L237)。

```json
{
  "$ref": "R128"
}
```

[查看调用 294 的入口对象字段](langgraph_call_arguments.md#call-294)。

<a id="call-295"></a>

### 调用 295：PregelNode.flat_writers

定义：[_read.py:L209](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_read.py#L209)；调用位置：[functools.py:L1025](file:///Users/bytedance/.pyenv/versions/3.13.16/lib/python3.13/functools.py#L1025)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "self": {
    "$ref": "R41"
  }
}
```

return，位置：[_read.py:L224](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_read.py#L224)。

```json
[
  {
    "$ref": "R125"
  }
]
```

[查看调用 295 的入口对象字段](langgraph_call_arguments.md#call-295)。

<a id="call-298"></a>

### 调用 298：RunnableSeq.__init__

定义：[_runnable.py:L623](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/_internal/_runnable.py#L623)；调用位置：[_read.py:L237](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_read.py#L237)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "self": {
    "$ref": "R128"
  },
  "name": null,
  "trace_inputs": null,
  "trace_policy": null,
  "steps": {
    "$tuple": [
      {
        "$ref": "R14"
      },
      {
        "$ref": "R125"
      }
    ]
  }
}
```

return，位置：[_runnable.py:L656](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/_internal/_runnable.py#L656)。

```json
null
```

[查看调用 298 的入口对象字段](langgraph_call_arguments.md#call-298)。

<a id="call-314"></a>

### 调用 314：PregelRunner.tick

定义：[_runner.py:L179](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_runner.py#L179)；调用位置：[main.py:L3084](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/main.py#L3084)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "self": {
    "$ref": "R86"
  },
  "tasks": [
    {
      "$ref": "R135"
    }
  ],
  "reraise": true,
  "timeout": null,
  "retry_policy": null,
  "get_waiter": null,
  "schedule_task": {
    "$ref": "R136"
  }
}
```

yield，位置：[_runner.py:L202](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_runner.py#L202)。

```json
null
```

return，位置：[_runner.py:L257](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_runner.py#L257)。

```json
null
```

[查看调用 314 的入口对象字段](langgraph_call_arguments.md#call-314)。

<a id="call-316"></a>

### 调用 316：_output

定义：[main.py:L4398](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/main.py#L4398)；调用位置：[main.py:L3091](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/main.py#L3091)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "stream_mode": [
    "updates",
    "values"
  ],
  "print_mode": {
    "$tuple": []
  },
  "stream_subgraphs": false,
  "getter": {
    "$ref": "R141"
  },
  "empty_exc": {
    "$ref": "R112"
  },
  "version": "v1",
  "output_mapper": null,
  "state_mapper": null
}
```

yield，位置：[main.py:L4453](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/main.py#L4453)。

```json
{
  "$tuple": [
    "values",
    {
      "answer": "",
      "logs": []
    }
  ]
}
```

运行事件：`Empty: `。此类事件也可能是框架捕获的通道未初始化异常。

return，位置：[main.py:L4412](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/main.py#L4412)。

```json
null
```

[查看调用 316 的入口对象字段](langgraph_call_arguments.md#call-316)。

<a id="step-13"></a>

## 第 13 步：执行 node1：返回更新 dict，经 writer 转成 task.writes

run_with_retry → RunnableSeq.invoke → 第一个 RunnableCallable.invoke → 用户 node1(state=S0)。
node1 打印 "node1 start"，返回 {"answer":"node1","logs":["node1 entered"]}。
RunnableSeq 接着将这个返回值作为 writer 的输入；writer 读到的不是合并后的完整状态。
`ChannelWrite._write → do_write → _assemble_writes → _get_updates` 生成两项状态更新。
静态边追加 ("branch:to:node2",None)；完整 task.writes：
deque([("answer","node1"),("logs",["node1 entered"]),("branch:to:node2",None)])。
send 回调调用 task.writes.extend；用户函数不需要自己调用通道。
RunnableSeq 返回 node1 的更新 dict；随后 output_writes 产生 updates 事件 `{"node1":更新dict}`。
此时 answer/logs 的运行通道仍等待 after_tick 合并。

本阶段完整逐次范围：调用 319–356；下面展开与状态、调度直接相关的调用，其余辅助调用在附录。

<a id="call-319"></a>

### 调用 319：run_with_retry

定义：[_retry.py:L593](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_retry.py#L593)；调用位置：[_runner.py:L210](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_runner.py#L210)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "task": {
    "$ref": "R135"
  },
  "retry_policy": null,
  "configurable": {
    "__pregel_call": {
      "$ref": "R142"
    }
  }
}
```

return，位置：[_retry.py:L637](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_retry.py#L637)。

```json
{
  "answer": "node1",
  "logs": [
    "node1 entered"
  ]
}
```

[查看调用 319 的入口对象字段](langgraph_call_arguments.md#call-319)。

<a id="call-328"></a>

### 调用 328：RunnableSeq.invoke

定义：[_runnable.py:L768](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/_internal/_runnable.py#L768)；调用位置：[_retry.py:L637](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_retry.py#L637)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "self": {
    "$ref": "R128"
  },
  "input": {
    "answer": "",
    "logs": []
  },
  "config": {
    "configurable": {
      "__pregel_runtime": {
        "$ref": "R146"
      },
      "__pregel_replay_state": null,
      "__pregel_task_id": "43a2d524-466d-c291-a1e6-cda7ca1e1981",
      "__pregel_send": {
        "$ref": "R133"
      },
      "__pregel_read": {
        "$ref": "R134"
      },
      "__pregel_read_state": null,
      "__pregel_checkpointer": null,
      "checkpoint_map": {
        "": "1f1f1319-8fa1-646a-8000-fb4551ce649e"
      },
      "checkpoint_id": null,
      "checkpoint_ns": "node1:43a2d524-466d-c291-a1e6-cda7ca1e1981",
      "__pregel_scratchpad": {
        "$ref": "R123"
      },
      "__pregel_call": {
        "$ref": "R142"
      }
    },
    "metadata": {
      "langgraph_step": 1,
      "langgraph_node": "node1",
      "langgraph_triggers": {
        "$tuple": [
          "branch:to:node1"
        ]
      },
      "langgraph_path": {
        "$tuple": [
          "__pregel_pull",
          "node1"
        ]
      },
      "langgraph_checkpoint_ns": "node1:43a2d524-466d-c291-a1e6-cda7ca1e1981"
    },
    "callbacks": {
      "$ref": "R132"
    },
    "run_name": "node1"
  },
  "kwargs": {}
}
```

return，位置：[_runnable.py:L803](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/_internal/_runnable.py#L803)。

```json
{
  "answer": "node1",
  "logs": [
    "node1 entered"
  ]
}
```

[查看调用 328 的入口对象字段](langgraph_call_arguments.md#call-328)。

<a id="call-336"></a>

### 调用 336：RunnableCallable.invoke

定义：[_runnable.py:L406](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/_internal/_runnable.py#L406)；调用位置：[_runnable.py:L794](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/_internal/_runnable.py#L794)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "self": {
    "$ref": "R14"
  },
  "input": {
    "answer": "",
    "logs": []
  },
  "config": {
    "configurable": {
      "__pregel_runtime": {
        "$ref": "R146"
      },
      "__pregel_replay_state": null,
      "__pregel_task_id": "43a2d524-466d-c291-a1e6-cda7ca1e1981",
      "__pregel_send": {
        "$ref": "R133"
      },
      "__pregel_read": {
        "$ref": "R134"
      },
      "__pregel_read_state": null,
      "__pregel_checkpointer": null,
      "checkpoint_map": {
        "": "1f1f1319-8fa1-646a-8000-fb4551ce649e"
      },
      "checkpoint_id": null,
      "checkpoint_ns": "node1:43a2d524-466d-c291-a1e6-cda7ca1e1981",
      "__pregel_scratchpad": {
        "$ref": "R123"
      },
      "__pregel_call": {
        "$ref": "R142"
      }
    },
    "metadata": {
      "langgraph_step": 1,
      "langgraph_node": "node1",
      "langgraph_triggers": {
        "$tuple": [
          "branch:to:node1"
        ]
      },
      "langgraph_path": {
        "$tuple": [
          "__pregel_pull",
          "node1"
        ]
      },
      "langgraph_checkpoint_ns": "node1:43a2d524-466d-c291-a1e6-cda7ca1e1981"
    },
    "callbacks": {
      "$ref": "R148"
    }
  },
  "kwargs": {}
}
```

return，位置：[_runnable.py:L482](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/_internal/_runnable.py#L482)。

```json
{
  "answer": "node1",
  "logs": [
    "node1 entered"
  ]
}
```

[查看调用 336 的入口对象字段](langgraph_call_arguments.md#call-336)。

<a id="call-337"></a>

### 调用 337：node1

定义：[start.ipynb:L9](file:///Users/bytedance/Study/learn-langgraph/start.ipynb#L9)；调用位置：[_runnable.py:L479](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/_internal/_runnable.py#L479)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "state": {
    "answer": "",
    "logs": []
  }
}
```

return，位置：[start.ipynb:L11](file:///Users/bytedance/Study/learn-langgraph/start.ipynb#L11)。

```json
{
  "answer": "node1",
  "logs": [
    "node1 entered"
  ]
}
```

[查看调用 337 的入口对象字段](langgraph_call_arguments.md#call-337)。

<a id="call-340"></a>

### 调用 340：RunnableCallable.invoke

定义：[_runnable.py:L406](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/_internal/_runnable.py#L406)；调用位置：[_runnable.py:L796](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/_internal/_runnable.py#L796)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "self": {
    "$ref": "R125"
  },
  "input": {
    "answer": "node1",
    "logs": [
      "node1 entered"
    ]
  },
  "config": {
    "configurable": {
      "__pregel_runtime": {
        "$ref": "R146"
      },
      "__pregel_replay_state": null,
      "__pregel_task_id": "43a2d524-466d-c291-a1e6-cda7ca1e1981",
      "__pregel_send": {
        "$ref": "R133"
      },
      "__pregel_read": {
        "$ref": "R134"
      },
      "__pregel_read_state": null,
      "__pregel_checkpointer": null,
      "checkpoint_map": {
        "": "1f1f1319-8fa1-646a-8000-fb4551ce649e"
      },
      "checkpoint_id": null,
      "checkpoint_ns": "node1:43a2d524-466d-c291-a1e6-cda7ca1e1981",
      "__pregel_scratchpad": {
        "$ref": "R123"
      },
      "__pregel_call": {
        "$ref": "R142"
      }
    },
    "metadata": {
      "langgraph_step": 1,
      "langgraph_node": "node1",
      "langgraph_triggers": {
        "$tuple": [
          "branch:to:node1"
        ]
      },
      "langgraph_path": {
        "$tuple": [
          "__pregel_pull",
          "node1"
        ]
      },
      "langgraph_checkpoint_ns": "node1:43a2d524-466d-c291-a1e6-cda7ca1e1981"
    },
    "callbacks": {
      "$ref": "R151"
    }
  },
  "kwargs": {}
}
```

return，位置：[_runnable.py:L482](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/_internal/_runnable.py#L482)。

```json
{
  "answer": "node1",
  "logs": [
    "node1 entered"
  ]
}
```

[查看调用 340 的入口对象字段](langgraph_call_arguments.md#call-340)。

<a id="call-341"></a>

### 调用 341：ChannelWrite._write

定义：[_write.py:L75](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_write.py#L75)；调用位置：[_runnable.py:L479](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/_internal/_runnable.py#L479)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "self": {
    "$ref": "R125"
  },
  "input": {
    "answer": "node1",
    "logs": [
      "node1 entered"
    ]
  },
  "config": {
    "configurable": {
      "__pregel_runtime": {
        "$ref": "R146"
      },
      "__pregel_replay_state": null,
      "__pregel_task_id": "43a2d524-466d-c291-a1e6-cda7ca1e1981",
      "__pregel_send": {
        "$ref": "R133"
      },
      "__pregel_read": {
        "$ref": "R134"
      },
      "__pregel_read_state": null,
      "__pregel_checkpointer": null,
      "checkpoint_map": {
        "": "1f1f1319-8fa1-646a-8000-fb4551ce649e"
      },
      "checkpoint_id": null,
      "checkpoint_ns": "node1:43a2d524-466d-c291-a1e6-cda7ca1e1981",
      "__pregel_scratchpad": {
        "$ref": "R123"
      },
      "__pregel_call": {
        "$ref": "R142"
      }
    },
    "metadata": {
      "langgraph_step": 1,
      "langgraph_node": "node1",
      "langgraph_triggers": {
        "$tuple": [
          "branch:to:node1"
        ]
      },
      "langgraph_path": {
        "$tuple": [
          "__pregel_pull",
          "node1"
        ]
      },
      "langgraph_checkpoint_ns": "node1:43a2d524-466d-c291-a1e6-cda7ca1e1981"
    },
    "callbacks": {
      "$ref": "R151"
    }
  }
}
```

return，位置：[_write.py:L88](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_write.py#L88)。

```json
{
  "answer": "node1",
  "logs": [
    "node1 entered"
  ]
}
```

[查看调用 341 的入口对象字段](langgraph_call_arguments.md#call-341)。

<a id="call-342"></a>

### 调用 342：ChannelWrite.do_write

定义：[_write.py:L105](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_write.py#L105)；调用位置：[_write.py:L84](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_write.py#L84)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "config": {
    "configurable": {
      "__pregel_runtime": {
        "$ref": "R146"
      },
      "__pregel_replay_state": null,
      "__pregel_task_id": "43a2d524-466d-c291-a1e6-cda7ca1e1981",
      "__pregel_send": {
        "$ref": "R133"
      },
      "__pregel_read": {
        "$ref": "R134"
      },
      "__pregel_read_state": null,
      "__pregel_checkpointer": null,
      "checkpoint_map": {
        "": "1f1f1319-8fa1-646a-8000-fb4551ce649e"
      },
      "checkpoint_id": null,
      "checkpoint_ns": "node1:43a2d524-466d-c291-a1e6-cda7ca1e1981",
      "__pregel_scratchpad": {
        "$ref": "R123"
      },
      "__pregel_call": {
        "$ref": "R142"
      }
    },
    "metadata": {
      "langgraph_step": 1,
      "langgraph_node": "node1",
      "langgraph_triggers": {
        "$tuple": [
          "branch:to:node1"
        ]
      },
      "langgraph_path": {
        "$tuple": [
          "__pregel_pull",
          "node1"
        ]
      },
      "langgraph_checkpoint_ns": "node1:43a2d524-466d-c291-a1e6-cda7ca1e1981"
    },
    "callbacks": {
      "$ref": "R151"
    }
  },
  "writes": [
    {
      "$namedtuple": "ChannelWriteTupleEntry",
      "fields": {
        "mapper": {
          "$ref": "R38"
        },
        "value": {
          "answer": "node1",
          "logs": [
            "node1 entered"
          ]
        },
        "static": null
      }
    },
    {
      "$namedtuple": "ChannelWriteTupleEntry",
      "fields": {
        "mapper": {
          "$ref": "R29"
        },
        "value": {
          "answer": "node1",
          "logs": [
            "node1 entered"
          ]
        },
        "static": null
      }
    },
    {
      "$namedtuple": "ChannelWriteEntry",
      "fields": {
        "channel": "branch:to:node2",
        "value": null,
        "skip_none": false,
        "mapper": null
      }
    }
  ],
  "allow_passthrough": true
}
```

return，位置：[_write.py:L126](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_write.py#L126)。

```json
null
```

[查看调用 342 的入口对象字段](langgraph_call_arguments.md#call-342)。

<a id="call-343"></a>

### 调用 343：_assemble_writes

定义：[_write.py:L172](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_write.py#L172)；调用位置：[_write.py:L126](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_write.py#L126)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "writes": [
    {
      "$namedtuple": "ChannelWriteTupleEntry",
      "fields": {
        "mapper": {
          "$ref": "R38"
        },
        "value": {
          "answer": "node1",
          "logs": [
            "node1 entered"
          ]
        },
        "static": null
      }
    },
    {
      "$namedtuple": "ChannelWriteTupleEntry",
      "fields": {
        "mapper": {
          "$ref": "R29"
        },
        "value": {
          "answer": "node1",
          "logs": [
            "node1 entered"
          ]
        },
        "static": null
      }
    },
    {
      "$namedtuple": "ChannelWriteEntry",
      "fields": {
        "channel": "branch:to:node2",
        "value": null,
        "skip_none": false,
        "mapper": null
      }
    }
  ]
}
```

return，位置：[_write.py:L192](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_write.py#L192)。

```json
[
  {
    "$tuple": [
      "answer",
      "node1"
    ]
  },
  {
    "$tuple": [
      "logs",
      [
        "node1 entered"
      ]
    ]
  },
  {
    "$tuple": [
      "branch:to:node2",
      null
    ]
  }
]
```

[查看调用 343 的入口对象字段](langgraph_call_arguments.md#call-343)。

<a id="call-344"></a>

### 调用 344：CompiledStateGraph.attach_node.<locals>._get_updates

定义：[state.py:L1458](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/graph/state.py#L1458)；调用位置：[_write.py:L181](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_write.py#L181)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "input": {
    "answer": "node1",
    "logs": [
      "node1 entered"
    ]
  }
}
```

return，位置：[state.py:L1464](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/graph/state.py#L1464)。

```json
[
  {
    "$tuple": [
      "answer",
      "node1"
    ]
  },
  {
    "$tuple": [
      "logs",
      [
        "node1 entered"
      ]
    ]
  }
]
```

[查看调用 344 的入口对象字段](langgraph_call_arguments.md#call-344)。

<a id="call-345"></a>

### 调用 345：_control_branch

定义：[state.py:L1753](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/graph/state.py#L1753)；调用位置：[_write.py:L181](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_write.py#L181)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "value": {
    "answer": "node1",
    "logs": [
      "node1 entered"
    ]
  }
}
```

return，位置：[state.py:L1779](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/graph/state.py#L1779)。

```json
[]
```

[查看调用 345 的入口对象字段](langgraph_call_arguments.md#call-345)。

<a id="call-354"></a>

### 调用 354：map_output_updates

定义：[_io.py:L118](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_io.py#L118)；调用位置：[_loop.py:L1611](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_loop.py#L1611)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "output_channels": [
    "answer",
    "logs"
  ],
  "tasks": [
    {
      "$tuple": [
        {
          "$ref": "R135"
        },
        {
          "$deque": [
            {
              "$tuple": [
                "answer",
                "node1"
              ]
            },
            {
              "$tuple": [
                "logs",
                [
                  "node1 entered"
                ]
              ]
            },
            {
              "$tuple": [
                "branch:to:node2",
                null
              ]
            }
          ],
          "maxlen": null
        }
      ]
    }
  ],
  "cached": false
}
```

yield，位置：[_io.py:L174](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_io.py#L174)。

```json
{
  "node1": {
    "answer": "node1",
    "logs": [
      "node1 entered"
    ]
  }
}
```

return，位置：[_io.py:L174](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_io.py#L174)。

```json
null
```

[查看调用 354 的入口对象字段](langgraph_call_arguments.md#call-354)。

<a id="step-14"></a>

## 第 14 步：第 1 步结束：合并 node1 的更新

after_tick → apply_writes。LastValue.update(values=["node1"]) 用新值覆盖 answer。
BinaryOperatorAggregate.update(values=[["node1 entered"]]) 调 add([],["node1 entered"]) 得到 logs。
branch:to:node2 被写入，branch:to:node1 在无新更新时清空。
状态 S1={"answer":"node1","logs":["node1 entered"]}；
updated_channels={"answer","logs","branch:to:node2"}，values 输出 S1。
同一步普通 LastValue 收到多个值会报 InvalidUpdateError；本例串行，每一步只收到一项 answer 更新。

本阶段完整逐次范围：调用 357–395；下面展开与状态、调度直接相关的调用，其余辅助调用在附录。

<a id="call-357"></a>

### 调用 357：PregelLoop.after_tick

定义：[_loop.py:L708](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_loop.py#L708)；调用位置：[main.py:L3101](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/main.py#L3101)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "self": {
    "$ref": "R68"
  }
}
```

return，位置：[_loop.py:L784](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_loop.py#L784)。

```json
null
```

[查看调用 357 的入口对象字段](langgraph_call_arguments.md#call-357)。

<a id="call-358"></a>

### 调用 358：apply_writes

定义：[_algo.py:L235](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_algo.py#L235)；调用位置：[_loop.py:L732](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_loop.py#L732)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "checkpoint": {
    "v": 4,
    "ts": "2026-12-06T04:57:54.741346+00:00",
    "id": "1f1f1319-8fa1-646a-8000-fb4551ce649e",
    "channel_values": {},
    "channel_versions": {
      "__start__": 2,
      "answer": 2,
      "branch:to:node1": 2
    },
    "versions_seen": {
      "__input__": {},
      "__start__": {
        "__start__": 1
      }
    },
    "updated_channels": [
      "answer",
      "branch:to:node1"
    ]
  },
  "channels": {
    "answer": {
      "$ref": "R79"
    },
    "logs": {
      "$ref": "R80"
    },
    "__start__": {
      "$ref": "R81"
    },
    "__pregel_tasks": {
      "$ref": "R82"
    },
    "branch:to:node1": {
      "$ref": "R83"
    },
    "branch:to:node2": {
      "$ref": "R84"
    }
  },
  "tasks": {
    "$dict_values": [
      {
        "$ref": "R135"
      }
    ]
  },
  "get_next_version": {
    "$ref": "R72"
  },
  "trigger_to_nodes": {
    "__start__": [
      "__start__"
    ],
    "branch:to:node1": [
      "node1"
    ],
    "branch:to:node2": [
      "node2"
    ]
  }
}
```

return，位置：[_algo.py:L346](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_algo.py#L346)。

```json
{
  "$set": [
    "answer",
    "logs",
    "branch:to:node2"
  ]
}
```

[查看调用 358 的入口对象字段](langgraph_call_arguments.md#call-358)。

<a id="call-366"></a>

### 调用 366：LastValue.update

定义：[last_value.py:L56](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/channels/last_value.py#L56)；调用位置：[_algo.py:L320](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_algo.py#L320)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "self": {
    "$ref": "R79"
  },
  "values": [
    "node1"
  ]
}
```

return，位置：[last_value.py:L67](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/channels/last_value.py#L67)。

```json
true
```

[查看调用 366 的入口对象字段](langgraph_call_arguments.md#call-366)。

<a id="call-368"></a>

### 调用 368：BinaryOperatorAggregate.update

定义：[binop.py:L127](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/channels/binop.py#L127)；调用位置：[_algo.py:L320](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_algo.py#L320)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "self": {
    "$ref": "R80"
  },
  "values": [
    [
      "node1 entered"
    ]
  ]
}
```

return，位置：[binop.py:L148](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/channels/binop.py#L148)。

```json
true
```

[查看调用 368 的入口对象字段](langgraph_call_arguments.md#call-368)。

<a id="call-371"></a>

### 调用 371：EphemeralValue.update

定义：[ephemeral_value.py:L55](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/channels/ephemeral_value.py#L55)；调用位置：[_algo.py:L320](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_algo.py#L320)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "self": {
    "$ref": "R84"
  },
  "values": [
    null
  ]
}
```

return，位置：[ephemeral_value.py:L68](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/channels/ephemeral_value.py#L68)。

```json
true
```

[查看调用 371 的入口对象字段](langgraph_call_arguments.md#call-371)。

<a id="call-378"></a>

### 调用 378：EphemeralValue.update

定义：[ephemeral_value.py:L55](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/channels/ephemeral_value.py#L55)；调用位置：[_algo.py:L330](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_algo.py#L330)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "self": {
    "$ref": "R83"
  },
  "values": {
    "$tuple": []
  }
}
```

return，位置：[ephemeral_value.py:L59](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/channels/ephemeral_value.py#L59)。

```json
true
```

[查看调用 378 的入口对象字段](langgraph_call_arguments.md#call-378)。

<a id="call-382"></a>

### 调用 382：map_output_values

定义：[_io.py:L100](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_io.py#L100)；调用位置：[_loop.py:L1611](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_loop.py#L1611)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "output_channels": [
    "answer",
    "logs"
  ],
  "pending_writes": [
    {
      "$tuple": [
        "answer",
        "node1"
      ]
    },
    {
      "$tuple": [
        "logs",
        [
          "node1 entered"
        ]
      ]
    },
    {
      "$tuple": [
        "branch:to:node2",
        null
      ]
    }
  ],
  "channels": {
    "answer": {
      "$ref": "R79"
    },
    "logs": {
      "$ref": "R80"
    },
    "__start__": {
      "$ref": "R81"
    },
    "__pregel_tasks": {
      "$ref": "R82"
    },
    "branch:to:node1": {
      "$ref": "R83"
    },
    "branch:to:node2": {
      "$ref": "R84"
    }
  }
}
```

yield，位置：[_io.py:L115](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_io.py#L115)。

```json
{
  "answer": "node1",
  "logs": [
    "node1 entered"
  ]
}
```

return，位置：[_io.py:L115](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_io.py#L115)。

```json
null
```

[查看调用 382 的入口对象字段](langgraph_call_arguments.md#call-382)。

<a id="step-15"></a>

## 第 15 步：第 2 步：调度并执行 node2

step=2，branch:to:node2 的新版本使 node2 进入候选集。
prepare_single_task 的所有参数结构与 node1 对应调用相同，但 checkpoint、版本、task_path、step、input 均已变化；以下逐次记录，不省略重复参数。
`_proc_input` 读取 S1；task.proc=RunnableSeq(node2对应bound,writer)。
node2(state=S1) 打印 "node2 start"，返回 {"answer":"node2","logs":["node2 entered"]}。
writer 收集 deque([("answer","node2"),("logs",["node2 entered"])])。
node2→END 编译时没有添加分支写入，因此此处没有 branch:to:__end__。
updates 事件是 `{"node2":{"answer":"node2","logs":["node2 entered"]}}`，其中 logs 只含本次新增项。

本阶段完整逐次范围：调用 396–476；下面展开与状态、调度直接相关的调用，其余辅助调用在附录。

<a id="call-396"></a>

### 调用 396：PregelLoop.tick

定义：[_loop.py:L658](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_loop.py#L658)；调用位置：[main.py:L3081](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/main.py#L3081)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "self": {
    "$ref": "R68"
  }
}
```

return，位置：[_loop.py:L706](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_loop.py#L706)。

```json
true
```

[查看调用 396 的入口对象字段](langgraph_call_arguments.md#call-396)。

<a id="call-398"></a>

### 调用 398：prepare_next_tasks

定义：[_algo.py:L393](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_algo.py#L393)；调用位置：[_loop.py:L787](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_loop.py#L787)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "checkpoint": {
    "v": 4,
    "ts": "2026-12-06T04:57:54.751416+00:00",
    "id": "1f1f1319-8fb9-6de4-8001-ce0e5ac96ccb",
    "channel_values": {},
    "channel_versions": {
      "__start__": 2,
      "answer": 3,
      "branch:to:node1": 3,
      "logs": 3,
      "branch:to:node2": 3
    },
    "versions_seen": {
      "__input__": {},
      "__start__": {
        "__start__": 1
      },
      "node1": {
        "branch:to:node1": 2
      }
    },
    "updated_channels": [
      "answer",
      "branch:to:node2",
      "logs"
    ]
  },
  "pending_writes": [],
  "processes": {
    "__start__": {
      "$ref": "R33"
    },
    "node1": {
      "$ref": "R41"
    },
    "node2": {
      "$ref": "R47"
    }
  },
  "channels": {
    "answer": {
      "$ref": "R79"
    },
    "logs": {
      "$ref": "R80"
    },
    "__start__": {
      "$ref": "R81"
    },
    "__pregel_tasks": {
      "$ref": "R82"
    },
    "branch:to:node1": {
      "$ref": "R83"
    },
    "branch:to:node2": {
      "$ref": "R84"
    }
  },
  "managed": {},
  "config": {
    "tags": [],
    "metadata": {},
    "callbacks": null,
    "recursion_limit": 10007,
    "configurable": {
      "__pregel_runtime": {
        "$ref": "R65"
      },
      "__pregel_replay_state": null
    }
  },
  "step": 2,
  "stop": 10007,
  "for_execution": true,
  "store": null,
  "checkpointer": null,
  "manager": {
    "$ref": "R69"
  },
  "trigger_to_nodes": {
    "__start__": [
      "__start__"
    ],
    "branch:to:node1": [
      "node1"
    ],
    "branch:to:node2": [
      "node2"
    ]
  },
  "updated_channels": {
    "$set": [
      "answer",
      "logs",
      "branch:to:node2"
    ]
  },
  "retry_policy": {
    "$tuple": []
  },
  "cache_policy": null
}
```

return，位置：[_algo.py:L514](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_algo.py#L514)。

```json
{
  "e81dab9e-ed00-6f3d-5edb-5d2d70828e42": {
    "$ref": "R167"
  }
}
```

[查看调用 398 的入口对象字段](langgraph_call_arguments.md#call-398)。

<a id="call-401"></a>

### 调用 401：prepare_single_task

定义：[_algo.py:L525](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_algo.py#L525)；调用位置：[_algo.py:L492](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_algo.py#L492)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "task_path": {
    "$tuple": [
      "__pregel_pull",
      "node2"
    ]
  },
  "task_id_checksum": null,
  "checkpoint": {
    "v": 4,
    "ts": "2026-12-06T04:57:54.751416+00:00",
    "id": "1f1f1319-8fb9-6de4-8001-ce0e5ac96ccb",
    "channel_values": {},
    "channel_versions": {
      "__start__": 2,
      "answer": 3,
      "branch:to:node1": 3,
      "logs": 3,
      "branch:to:node2": 3
    },
    "versions_seen": {
      "__input__": {},
      "__start__": {
        "__start__": 1
      },
      "node1": {
        "branch:to:node1": 2
      }
    },
    "updated_channels": [
      "answer",
      "branch:to:node2",
      "logs"
    ]
  },
  "checkpoint_id_bytes": {
    "$bytes_hex": "1f1f13198fb96de48001ce0e5ac96ccb"
  },
  "checkpoint_null_version": 0,
  "pending_writes": [],
  "processes": {
    "__start__": {
      "$ref": "R33"
    },
    "node1": {
      "$ref": "R41"
    },
    "node2": {
      "$ref": "R47"
    }
  },
  "channels": {
    "answer": {
      "$ref": "R79"
    },
    "logs": {
      "$ref": "R80"
    },
    "__start__": {
      "$ref": "R81"
    },
    "__pregel_tasks": {
      "$ref": "R82"
    },
    "branch:to:node1": {
      "$ref": "R83"
    },
    "branch:to:node2": {
      "$ref": "R84"
    }
  },
  "managed": {},
  "config": {
    "tags": [],
    "metadata": {},
    "callbacks": null,
    "recursion_limit": 10007,
    "configurable": {
      "__pregel_runtime": {
        "$ref": "R65"
      },
      "__pregel_replay_state": null
    }
  },
  "step": 2,
  "stop": 10007,
  "for_execution": true,
  "store": null,
  "checkpointer": null,
  "manager": {
    "$ref": "R69"
  },
  "input_cache": {},
  "cache_policy": null,
  "retry_policy": {
    "$tuple": []
  }
}
```

return，位置：[_algo.py:L707](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_algo.py#L707)。

```json
{
  "$ref": "R167"
}
```

[查看调用 401 的入口对象字段](langgraph_call_arguments.md#call-401)。

<a id="call-402"></a>

### 调用 402：_triggers

定义：[_algo.py:L1273](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_algo.py#L1273)；调用位置：[_algo.py:L607](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_algo.py#L607)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "channels": {
    "answer": {
      "$ref": "R79"
    },
    "logs": {
      "$ref": "R80"
    },
    "__start__": {
      "$ref": "R81"
    },
    "__pregel_tasks": {
      "$ref": "R82"
    },
    "branch:to:node1": {
      "$ref": "R83"
    },
    "branch:to:node2": {
      "$ref": "R84"
    }
  },
  "versions": {
    "__start__": 2,
    "answer": 3,
    "branch:to:node1": 3,
    "logs": 3,
    "branch:to:node2": 3
  },
  "seen": null,
  "null_version": 0,
  "proc": {
    "$ref": "R47"
  }
}
```

return，位置：[_algo.py:L1283](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_algo.py#L1283)。

```json
true
```

[查看调用 402 的入口对象字段](langgraph_call_arguments.md#call-402)。

<a id="call-409"></a>

### 调用 409：_proc_input

定义：[_algo.py:L1366](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_algo.py#L1366)；调用位置：[_algo.py:L638](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_algo.py#L638)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "proc": {
    "$ref": "R47"
  },
  "managed": {},
  "channels": {
    "answer": {
      "$ref": "R79"
    },
    "logs": {
      "$ref": "R80"
    },
    "__start__": {
      "$ref": "R81"
    },
    "__pregel_tasks": {
      "$ref": "R82"
    },
    "branch:to:node1": {
      "$ref": "R83"
    },
    "branch:to:node2": {
      "$ref": "R84"
    }
  },
  "for_execution": true,
  "scratchpad": {
    "$ref": "R158"
  },
  "input_cache": {}
}
```

return，位置：[_algo.py:L1410](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_algo.py#L1410)。

```json
{
  "answer": "node1",
  "logs": [
    "node1 entered"
  ]
}
```

[查看调用 409 的入口对象字段](langgraph_call_arguments.md#call-409)。

<a id="call-415"></a>

### 调用 415：PregelNode.node

定义：[_read.py:L226](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_read.py#L226)；调用位置：[functools.py:L1025](file:///Users/bytedance/.pyenv/versions/3.13.16/lib/python3.13/functools.py#L1025)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "self": {
    "$ref": "R47"
  }
}
```

return，位置：[_read.py:L237](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_read.py#L237)。

```json
{
  "$ref": "R160"
}
```

[查看调用 415 的入口对象字段](langgraph_call_arguments.md#call-415)。

<a id="call-448"></a>

### 调用 448：RunnableSeq.invoke

定义：[_runnable.py:L768](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/_internal/_runnable.py#L768)；调用位置：[_retry.py:L637](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_retry.py#L637)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "self": {
    "$ref": "R160"
  },
  "input": {
    "answer": "node1",
    "logs": [
      "node1 entered"
    ]
  },
  "config": {
    "configurable": {
      "__pregel_runtime": {
        "$ref": "R178"
      },
      "__pregel_replay_state": null,
      "__pregel_task_id": "e81dab9e-ed00-6f3d-5edb-5d2d70828e42",
      "__pregel_send": {
        "$ref": "R165"
      },
      "__pregel_read": {
        "$ref": "R166"
      },
      "__pregel_read_state": null,
      "__pregel_checkpointer": null,
      "checkpoint_map": {
        "": "1f1f1319-8fb9-6de4-8001-ce0e5ac96ccb"
      },
      "checkpoint_id": null,
      "checkpoint_ns": "node2:e81dab9e-ed00-6f3d-5edb-5d2d70828e42",
      "__pregel_scratchpad": {
        "$ref": "R158"
      },
      "__pregel_call": {
        "$ref": "R174"
      }
    },
    "metadata": {
      "langgraph_step": 2,
      "langgraph_node": "node2",
      "langgraph_triggers": {
        "$tuple": [
          "branch:to:node2"
        ]
      },
      "langgraph_path": {
        "$tuple": [
          "__pregel_pull",
          "node2"
        ]
      },
      "langgraph_checkpoint_ns": "node2:e81dab9e-ed00-6f3d-5edb-5d2d70828e42"
    },
    "callbacks": {
      "$ref": "R164"
    },
    "run_name": "node2"
  },
  "kwargs": {}
}
```

return，位置：[_runnable.py:L803](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/_internal/_runnable.py#L803)。

```json
{
  "answer": "node2",
  "logs": [
    "node2 entered"
  ]
}
```

[查看调用 448 的入口对象字段](langgraph_call_arguments.md#call-448)。

<a id="call-456"></a>

### 调用 456：RunnableCallable.invoke

定义：[_runnable.py:L406](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/_internal/_runnable.py#L406)；调用位置：[_runnable.py:L794](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/_internal/_runnable.py#L794)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "self": {
    "$ref": "R18"
  },
  "input": {
    "answer": "node1",
    "logs": [
      "node1 entered"
    ]
  },
  "config": {
    "configurable": {
      "__pregel_runtime": {
        "$ref": "R178"
      },
      "__pregel_replay_state": null,
      "__pregel_task_id": "e81dab9e-ed00-6f3d-5edb-5d2d70828e42",
      "__pregel_send": {
        "$ref": "R165"
      },
      "__pregel_read": {
        "$ref": "R166"
      },
      "__pregel_read_state": null,
      "__pregel_checkpointer": null,
      "checkpoint_map": {
        "": "1f1f1319-8fb9-6de4-8001-ce0e5ac96ccb"
      },
      "checkpoint_id": null,
      "checkpoint_ns": "node2:e81dab9e-ed00-6f3d-5edb-5d2d70828e42",
      "__pregel_scratchpad": {
        "$ref": "R158"
      },
      "__pregel_call": {
        "$ref": "R174"
      }
    },
    "metadata": {
      "langgraph_step": 2,
      "langgraph_node": "node2",
      "langgraph_triggers": {
        "$tuple": [
          "branch:to:node2"
        ]
      },
      "langgraph_path": {
        "$tuple": [
          "__pregel_pull",
          "node2"
        ]
      },
      "langgraph_checkpoint_ns": "node2:e81dab9e-ed00-6f3d-5edb-5d2d70828e42"
    },
    "callbacks": {
      "$ref": "R180"
    }
  },
  "kwargs": {}
}
```

return，位置：[_runnable.py:L482](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/_internal/_runnable.py#L482)。

```json
{
  "answer": "node2",
  "logs": [
    "node2 entered"
  ]
}
```

[查看调用 456 的入口对象字段](langgraph_call_arguments.md#call-456)。

<a id="call-457"></a>

### 调用 457：node2

定义：[start.ipynb:L13](file:///Users/bytedance/Study/learn-langgraph/start.ipynb#L13)；调用位置：[_runnable.py:L479](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/_internal/_runnable.py#L479)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "state": {
    "answer": "node1",
    "logs": [
      "node1 entered"
    ]
  }
}
```

return，位置：[start.ipynb:L15](file:///Users/bytedance/Study/learn-langgraph/start.ipynb#L15)。

```json
{
  "answer": "node2",
  "logs": [
    "node2 entered"
  ]
}
```

[查看调用 457 的入口对象字段](langgraph_call_arguments.md#call-457)。

<a id="call-460"></a>

### 调用 460：RunnableCallable.invoke

定义：[_runnable.py:L406](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/_internal/_runnable.py#L406)；调用位置：[_runnable.py:L796](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/_internal/_runnable.py#L796)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "self": {
    "$ref": "R43"
  },
  "input": {
    "answer": "node2",
    "logs": [
      "node2 entered"
    ]
  },
  "config": {
    "configurable": {
      "__pregel_runtime": {
        "$ref": "R178"
      },
      "__pregel_replay_state": null,
      "__pregel_task_id": "e81dab9e-ed00-6f3d-5edb-5d2d70828e42",
      "__pregel_send": {
        "$ref": "R165"
      },
      "__pregel_read": {
        "$ref": "R166"
      },
      "__pregel_read_state": null,
      "__pregel_checkpointer": null,
      "checkpoint_map": {
        "": "1f1f1319-8fb9-6de4-8001-ce0e5ac96ccb"
      },
      "checkpoint_id": null,
      "checkpoint_ns": "node2:e81dab9e-ed00-6f3d-5edb-5d2d70828e42",
      "__pregel_scratchpad": {
        "$ref": "R158"
      },
      "__pregel_call": {
        "$ref": "R174"
      }
    },
    "metadata": {
      "langgraph_step": 2,
      "langgraph_node": "node2",
      "langgraph_triggers": {
        "$tuple": [
          "branch:to:node2"
        ]
      },
      "langgraph_path": {
        "$tuple": [
          "__pregel_pull",
          "node2"
        ]
      },
      "langgraph_checkpoint_ns": "node2:e81dab9e-ed00-6f3d-5edb-5d2d70828e42"
    },
    "callbacks": {
      "$ref": "R183"
    }
  },
  "kwargs": {}
}
```

return，位置：[_runnable.py:L482](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/_internal/_runnable.py#L482)。

```json
{
  "answer": "node2",
  "logs": [
    "node2 entered"
  ]
}
```

[查看调用 460 的入口对象字段](langgraph_call_arguments.md#call-460)。

<a id="call-461"></a>

### 调用 461：ChannelWrite._write

定义：[_write.py:L75](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_write.py#L75)；调用位置：[_runnable.py:L479](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/_internal/_runnable.py#L479)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "self": {
    "$ref": "R43"
  },
  "input": {
    "answer": "node2",
    "logs": [
      "node2 entered"
    ]
  },
  "config": {
    "configurable": {
      "__pregel_runtime": {
        "$ref": "R178"
      },
      "__pregel_replay_state": null,
      "__pregel_task_id": "e81dab9e-ed00-6f3d-5edb-5d2d70828e42",
      "__pregel_send": {
        "$ref": "R165"
      },
      "__pregel_read": {
        "$ref": "R166"
      },
      "__pregel_read_state": null,
      "__pregel_checkpointer": null,
      "checkpoint_map": {
        "": "1f1f1319-8fb9-6de4-8001-ce0e5ac96ccb"
      },
      "checkpoint_id": null,
      "checkpoint_ns": "node2:e81dab9e-ed00-6f3d-5edb-5d2d70828e42",
      "__pregel_scratchpad": {
        "$ref": "R158"
      },
      "__pregel_call": {
        "$ref": "R174"
      }
    },
    "metadata": {
      "langgraph_step": 2,
      "langgraph_node": "node2",
      "langgraph_triggers": {
        "$tuple": [
          "branch:to:node2"
        ]
      },
      "langgraph_path": {
        "$tuple": [
          "__pregel_pull",
          "node2"
        ]
      },
      "langgraph_checkpoint_ns": "node2:e81dab9e-ed00-6f3d-5edb-5d2d70828e42"
    },
    "callbacks": {
      "$ref": "R183"
    }
  }
}
```

return，位置：[_write.py:L88](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_write.py#L88)。

```json
{
  "answer": "node2",
  "logs": [
    "node2 entered"
  ]
}
```

[查看调用 461 的入口对象字段](langgraph_call_arguments.md#call-461)。

<a id="call-462"></a>

### 调用 462：ChannelWrite.do_write

定义：[_write.py:L105](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_write.py#L105)；调用位置：[_write.py:L84](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_write.py#L84)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "config": {
    "configurable": {
      "__pregel_runtime": {
        "$ref": "R178"
      },
      "__pregel_replay_state": null,
      "__pregel_task_id": "e81dab9e-ed00-6f3d-5edb-5d2d70828e42",
      "__pregel_send": {
        "$ref": "R165"
      },
      "__pregel_read": {
        "$ref": "R166"
      },
      "__pregel_read_state": null,
      "__pregel_checkpointer": null,
      "checkpoint_map": {
        "": "1f1f1319-8fb9-6de4-8001-ce0e5ac96ccb"
      },
      "checkpoint_id": null,
      "checkpoint_ns": "node2:e81dab9e-ed00-6f3d-5edb-5d2d70828e42",
      "__pregel_scratchpad": {
        "$ref": "R158"
      },
      "__pregel_call": {
        "$ref": "R174"
      }
    },
    "metadata": {
      "langgraph_step": 2,
      "langgraph_node": "node2",
      "langgraph_triggers": {
        "$tuple": [
          "branch:to:node2"
        ]
      },
      "langgraph_path": {
        "$tuple": [
          "__pregel_pull",
          "node2"
        ]
      },
      "langgraph_checkpoint_ns": "node2:e81dab9e-ed00-6f3d-5edb-5d2d70828e42"
    },
    "callbacks": {
      "$ref": "R183"
    }
  },
  "writes": [
    {
      "$namedtuple": "ChannelWriteTupleEntry",
      "fields": {
        "mapper": {
          "$ref": "R44"
        },
        "value": {
          "answer": "node2",
          "logs": [
            "node2 entered"
          ]
        },
        "static": null
      }
    },
    {
      "$namedtuple": "ChannelWriteTupleEntry",
      "fields": {
        "mapper": {
          "$ref": "R29"
        },
        "value": {
          "answer": "node2",
          "logs": [
            "node2 entered"
          ]
        },
        "static": null
      }
    }
  ],
  "allow_passthrough": true
}
```

return，位置：[_write.py:L126](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_write.py#L126)。

```json
null
```

[查看调用 462 的入口对象字段](langgraph_call_arguments.md#call-462)。

<a id="call-463"></a>

### 调用 463：_assemble_writes

定义：[_write.py:L172](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_write.py#L172)；调用位置：[_write.py:L126](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_write.py#L126)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "writes": [
    {
      "$namedtuple": "ChannelWriteTupleEntry",
      "fields": {
        "mapper": {
          "$ref": "R44"
        },
        "value": {
          "answer": "node2",
          "logs": [
            "node2 entered"
          ]
        },
        "static": null
      }
    },
    {
      "$namedtuple": "ChannelWriteTupleEntry",
      "fields": {
        "mapper": {
          "$ref": "R29"
        },
        "value": {
          "answer": "node2",
          "logs": [
            "node2 entered"
          ]
        },
        "static": null
      }
    }
  ]
}
```

return，位置：[_write.py:L192](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_write.py#L192)。

```json
[
  {
    "$tuple": [
      "answer",
      "node2"
    ]
  },
  {
    "$tuple": [
      "logs",
      [
        "node2 entered"
      ]
    ]
  }
]
```

[查看调用 463 的入口对象字段](langgraph_call_arguments.md#call-463)。

<a id="call-464"></a>

### 调用 464：CompiledStateGraph.attach_node.<locals>._get_updates

定义：[state.py:L1458](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/graph/state.py#L1458)；调用位置：[_write.py:L181](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_write.py#L181)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "input": {
    "answer": "node2",
    "logs": [
      "node2 entered"
    ]
  }
}
```

return，位置：[state.py:L1464](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/graph/state.py#L1464)。

```json
[
  {
    "$tuple": [
      "answer",
      "node2"
    ]
  },
  {
    "$tuple": [
      "logs",
      [
        "node2 entered"
      ]
    ]
  }
]
```

[查看调用 464 的入口对象字段](langgraph_call_arguments.md#call-464)。

<a id="call-474"></a>

### 调用 474：map_output_updates

定义：[_io.py:L118](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_io.py#L118)；调用位置：[_loop.py:L1611](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_loop.py#L1611)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "output_channels": [
    "answer",
    "logs"
  ],
  "tasks": [
    {
      "$tuple": [
        {
          "$ref": "R167"
        },
        {
          "$deque": [
            {
              "$tuple": [
                "answer",
                "node2"
              ]
            },
            {
              "$tuple": [
                "logs",
                [
                  "node2 entered"
                ]
              ]
            }
          ],
          "maxlen": null
        }
      ]
    }
  ],
  "cached": false
}
```

yield，位置：[_io.py:L174](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_io.py#L174)。

```json
{
  "node2": {
    "answer": "node2",
    "logs": [
      "node2 entered"
    ]
  }
}
```

return，位置：[_io.py:L174](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_io.py#L174)。

```json
null
```

[查看调用 474 的入口对象字段](langgraph_call_arguments.md#call-474)。

<a id="step-16"></a>

## 第 16 步：第 2 步结束：合并成最终状态

after_tick 再调 apply_writes：answer 被覆盖成 "node2"；
logs 经 add(["node1 entered"],["node2 entered"]) 得到 ["node1 entered","node2 entered"]。
branch:to:node2 清空，没有新的 branch 更新。
完整状态 S2={"answer":"node2","logs":["node1 entered","node2 entered"]}。
updated_channels={"answer","logs"}；_emit values 将 S2 放入队列。
本次未配置持久化 saver，checkpoint.channel_values 在 trace 中保持 {}；真正的值在 loop.channels 的对象字段里，不能据此误判状态为空。

本阶段完整逐次范围：调用 477–519；下面展开与状态、调度直接相关的调用，其余辅助调用在附录。

<a id="call-477"></a>

### 调用 477：PregelLoop.after_tick

定义：[_loop.py:L708](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_loop.py#L708)；调用位置：[main.py:L3101](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/main.py#L3101)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "self": {
    "$ref": "R68"
  }
}
```

return，位置：[_loop.py:L784](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_loop.py#L784)。

```json
null
```

[查看调用 477 的入口对象字段](langgraph_call_arguments.md#call-477)。

<a id="call-478"></a>

### 调用 478：apply_writes

定义：[_algo.py:L235](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_algo.py#L235)；调用位置：[_loop.py:L732](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_loop.py#L732)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "checkpoint": {
    "v": 4,
    "ts": "2026-12-06T04:57:54.751416+00:00",
    "id": "1f1f1319-8fb9-6de4-8001-ce0e5ac96ccb",
    "channel_values": {},
    "channel_versions": {
      "__start__": 2,
      "answer": 3,
      "branch:to:node1": 3,
      "logs": 3,
      "branch:to:node2": 3
    },
    "versions_seen": {
      "__input__": {},
      "__start__": {
        "__start__": 1
      },
      "node1": {
        "branch:to:node1": 2
      }
    },
    "updated_channels": [
      "answer",
      "branch:to:node2",
      "logs"
    ]
  },
  "channels": {
    "answer": {
      "$ref": "R79"
    },
    "logs": {
      "$ref": "R80"
    },
    "__start__": {
      "$ref": "R81"
    },
    "__pregel_tasks": {
      "$ref": "R82"
    },
    "branch:to:node1": {
      "$ref": "R83"
    },
    "branch:to:node2": {
      "$ref": "R84"
    }
  },
  "tasks": {
    "$dict_values": [
      {
        "$ref": "R167"
      }
    ]
  },
  "get_next_version": {
    "$ref": "R72"
  },
  "trigger_to_nodes": {
    "__start__": [
      "__start__"
    ],
    "branch:to:node1": [
      "node1"
    ],
    "branch:to:node2": [
      "node2"
    ]
  }
}
```

return，位置：[_algo.py:L346](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_algo.py#L346)。

```json
{
  "$set": [
    "answer",
    "logs"
  ]
}
```

[查看调用 478 的入口对象字段](langgraph_call_arguments.md#call-478)。

<a id="call-486"></a>

### 调用 486：LastValue.update

定义：[last_value.py:L56](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/channels/last_value.py#L56)；调用位置：[_algo.py:L320](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_algo.py#L320)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "self": {
    "$ref": "R79"
  },
  "values": [
    "node2"
  ]
}
```

return，位置：[last_value.py:L67](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/channels/last_value.py#L67)。

```json
true
```

[查看调用 486 的入口对象字段](langgraph_call_arguments.md#call-486)。

<a id="call-488"></a>

### 调用 488：BinaryOperatorAggregate.update

定义：[binop.py:L127](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/channels/binop.py#L127)；调用位置：[_algo.py:L320](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_algo.py#L320)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "self": {
    "$ref": "R80"
  },
  "values": [
    [
      "node2 entered"
    ]
  ]
}
```

return，位置：[binop.py:L148](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/channels/binop.py#L148)。

```json
true
```

[查看调用 488 的入口对象字段](langgraph_call_arguments.md#call-488)。

<a id="call-497"></a>

### 调用 497：EphemeralValue.update

定义：[ephemeral_value.py:L55](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/channels/ephemeral_value.py#L55)；调用位置：[_algo.py:L330](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_algo.py#L330)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "self": {
    "$ref": "R84"
  },
  "values": {
    "$tuple": []
  }
}
```

return，位置：[ephemeral_value.py:L59](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/channels/ephemeral_value.py#L59)。

```json
true
```

[查看调用 497 的入口对象字段](langgraph_call_arguments.md#call-497)。

<a id="call-499"></a>

### 调用 499：BaseChannel.finish

定义：[base.py:L112](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/channels/base.py#L112)；调用位置：[_algo.py:L339](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_algo.py#L339)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "self": {
    "$ref": "R79"
  }
}
```

return，位置：[base.py:L121](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/channels/base.py#L121)。

```json
false
```

[查看调用 499 的入口对象字段](langgraph_call_arguments.md#call-499)。

<a id="call-500"></a>

### 调用 500：BaseChannel.finish

定义：[base.py:L112](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/channels/base.py#L112)；调用位置：[_algo.py:L339](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_algo.py#L339)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "self": {
    "$ref": "R80"
  }
}
```

return，位置：[base.py:L121](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/channels/base.py#L121)。

```json
false
```

[查看调用 500 的入口对象字段](langgraph_call_arguments.md#call-500)。

<a id="call-501"></a>

### 调用 501：BaseChannel.finish

定义：[base.py:L112](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/channels/base.py#L112)；调用位置：[_algo.py:L339](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_algo.py#L339)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "self": {
    "$ref": "R81"
  }
}
```

return，位置：[base.py:L121](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/channels/base.py#L121)。

```json
false
```

[查看调用 501 的入口对象字段](langgraph_call_arguments.md#call-501)。

<a id="call-502"></a>

### 调用 502：BaseChannel.finish

定义：[base.py:L112](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/channels/base.py#L112)；调用位置：[_algo.py:L339](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_algo.py#L339)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "self": {
    "$ref": "R82"
  }
}
```

return，位置：[base.py:L121](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/channels/base.py#L121)。

```json
false
```

[查看调用 502 的入口对象字段](langgraph_call_arguments.md#call-502)。

<a id="call-503"></a>

### 调用 503：BaseChannel.finish

定义：[base.py:L112](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/channels/base.py#L112)；调用位置：[_algo.py:L339](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_algo.py#L339)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "self": {
    "$ref": "R83"
  }
}
```

return，位置：[base.py:L121](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/channels/base.py#L121)。

```json
false
```

[查看调用 503 的入口对象字段](langgraph_call_arguments.md#call-503)。

<a id="call-504"></a>

### 调用 504：BaseChannel.finish

定义：[base.py:L112](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/channels/base.py#L112)；调用位置：[_algo.py:L339](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_algo.py#L339)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "self": {
    "$ref": "R84"
  }
}
```

return，位置：[base.py:L121](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/channels/base.py#L121)。

```json
false
```

[查看调用 504 的入口对象字段](langgraph_call_arguments.md#call-504)。

<a id="call-506"></a>

### 调用 506：map_output_values

定义：[_io.py:L100](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_io.py#L100)；调用位置：[_loop.py:L1611](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_loop.py#L1611)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "output_channels": [
    "answer",
    "logs"
  ],
  "pending_writes": [
    {
      "$tuple": [
        "answer",
        "node2"
      ]
    },
    {
      "$tuple": [
        "logs",
        [
          "node2 entered"
        ]
      ]
    }
  ],
  "channels": {
    "answer": {
      "$ref": "R79"
    },
    "logs": {
      "$ref": "R80"
    },
    "__start__": {
      "$ref": "R81"
    },
    "__pregel_tasks": {
      "$ref": "R82"
    },
    "branch:to:node1": {
      "$ref": "R83"
    },
    "branch:to:node2": {
      "$ref": "R84"
    }
  }
}
```

yield，位置：[_io.py:L115](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_io.py#L115)。

```json
{
  "answer": "node2",
  "logs": [
    "node1 entered",
    "node2 entered"
  ]
}
```

return，位置：[_io.py:L115](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_io.py#L115)。

```json
null
```

[查看调用 506 的入口对象字段](langgraph_call_arguments.md#call-506)。

<a id="step-17"></a>

## 第 17 步：第 3 次后续检查：无任务，退出并返回 result

最后一次 loop.tick 时 step=3。updated_channels 只有 answer、logs，而反向触发索引没有它们。
prepare_next_tasks 返回 {}；tick 返回 False，主循环结束。
with 退出时调用 SyncPregelLoop.__exit__(self,exc_type=None,exc_value=None,traceback=None)，框架读取最终输出、退出 executor。
stream 冲刷剩余队列，yield 最后一批输出并结束生成器。
invoke 保留最后一条 values=S2，返回它；notebook 的 print(result) 输出同一 dict。
所有默认值、回调、task config、checkpoint ID 和 bytes 在完整记录中对应这一次实际运行；另一次运行的 ID、时间会不同。

本阶段完整逐次范围：调用 520–538；下面展开与状态、调度直接相关的调用，其余辅助调用在附录。

<a id="call-520"></a>

### 调用 520：PregelLoop.tick

定义：[_loop.py:L658](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_loop.py#L658)；调用位置：[main.py:L3081](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/main.py#L3081)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "self": {
    "$ref": "R68"
  }
}
```

return，位置：[_loop.py:L677](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_loop.py#L677)。

```json
false
```

[查看调用 520 的入口对象字段](langgraph_call_arguments.md#call-520)。

<a id="call-522"></a>

### 调用 522：prepare_next_tasks

定义：[_algo.py:L393](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_algo.py#L393)；调用位置：[_loop.py:L787](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_loop.py#L787)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "checkpoint": {
    "v": 4,
    "ts": "2026-12-06T04:57:54.760784+00:00",
    "id": "1f1f1319-8fd0-6bb6-8002-f2dd36b22f61",
    "channel_values": {},
    "channel_versions": {
      "__start__": 2,
      "answer": 4,
      "branch:to:node1": 3,
      "logs": 4,
      "branch:to:node2": 4
    },
    "versions_seen": {
      "__input__": {},
      "__start__": {
        "__start__": 1
      },
      "node1": {
        "branch:to:node1": 2
      },
      "node2": {
        "branch:to:node2": 3
      }
    },
    "updated_channels": [
      "answer",
      "logs"
    ]
  },
  "pending_writes": [],
  "processes": {
    "__start__": {
      "$ref": "R33"
    },
    "node1": {
      "$ref": "R41"
    },
    "node2": {
      "$ref": "R47"
    }
  },
  "channels": {
    "answer": {
      "$ref": "R79"
    },
    "logs": {
      "$ref": "R80"
    },
    "__start__": {
      "$ref": "R81"
    },
    "__pregel_tasks": {
      "$ref": "R82"
    },
    "branch:to:node1": {
      "$ref": "R83"
    },
    "branch:to:node2": {
      "$ref": "R84"
    }
  },
  "managed": {},
  "config": {
    "tags": [],
    "metadata": {},
    "callbacks": null,
    "recursion_limit": 10007,
    "configurable": {
      "__pregel_runtime": {
        "$ref": "R65"
      },
      "__pregel_replay_state": null
    }
  },
  "step": 3,
  "stop": 10007,
  "for_execution": true,
  "store": null,
  "checkpointer": null,
  "manager": {
    "$ref": "R69"
  },
  "trigger_to_nodes": {
    "__start__": [
      "__start__"
    ],
    "branch:to:node1": [
      "node1"
    ],
    "branch:to:node2": [
      "node2"
    ]
  },
  "updated_channels": {
    "$set": [
      "answer",
      "logs"
    ]
  },
  "retry_policy": {
    "$tuple": []
  },
  "cache_policy": null
}
```

return，位置：[_algo.py:L514](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_algo.py#L514)。

```json
{}
```

[查看调用 522 的入口对象字段](langgraph_call_arguments.md#call-522)。

<a id="call-525"></a>

### 调用 525：SyncPregelLoop.__exit__

定义：[_loop.py:L1934](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_loop.py#L1934)；调用位置：[main.py:L3012](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/main.py#L3012)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "self": {
    "$ref": "R68"
  },
  "exc_type": null,
  "exc_value": null,
  "traceback": null
}
```

return，位置：[_loop.py:L1941](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_loop.py#L1941)。

```json
false
```

[查看调用 525 的入口对象字段](langgraph_call_arguments.md#call-525)。

<a id="call-526"></a>

### 调用 526：PregelLoop._suppress_interrupt

定义：[_loop.py:L1536](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_loop.py#L1536)；调用位置：[contextlib.py:L604](file:///Users/bytedance/.pyenv/versions/3.13.16/lib/python3.13/contextlib.py#L604)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "self": {
    "$ref": "R68"
  },
  "exc_type": null,
  "exc_value": null,
  "traceback": null
}
```

return，位置：[_loop.py:L1597](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_loop.py#L1597)。

```json
null
```

[查看调用 526 的入口对象字段](langgraph_call_arguments.md#call-526)。

<a id="call-532"></a>

### 调用 532：BackgroundExecutor.__exit__

定义：[_executor.py:L101](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_executor.py#L101)；调用位置：[contextlib.py:L604](file:///Users/bytedance/.pyenv/versions/3.13.16/lib/python3.13/contextlib.py#L604)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "self": {
    "$ref": "R75"
  },
  "exc_type": null,
  "exc_value": null,
  "traceback": null
}
```

return，位置：[_executor.py:L121](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/_executor.py#L121)。

```json
null
```

[查看调用 532 的入口对象字段](langgraph_call_arguments.md#call-532)。

<a id="call-535"></a>

### 调用 535：_output

定义：[main.py:L4398](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/main.py#L4398)；调用位置：[main.py:L3108](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/main.py#L3108)；线程：`MainThread`。

进入方法时的完整参数（包含默认值、self、*args、**kwargs）：

```json
{
  "stream_mode": [
    "updates",
    "values"
  ],
  "print_mode": {
    "$tuple": []
  },
  "stream_subgraphs": false,
  "getter": {
    "$ref": "R185"
  },
  "empty_exc": {
    "$ref": "R112"
  },
  "version": "v1",
  "output_mapper": null,
  "state_mapper": null
}
```

yield，位置：[main.py:L4453](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/main.py#L4453)。

```json
{
  "$tuple": [
    "updates",
    {
      "node2": {
        "answer": "node2",
        "logs": [
          "node2 entered"
        ]
      }
    }
  ]
}
```

yield，位置：[main.py:L4453](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/main.py#L4453)。

```json
{
  "$tuple": [
    "values",
    {
      "answer": "node2",
      "logs": [
        "node1 entered",
        "node2 entered"
      ]
    }
  ]
}
```

运行事件：`Empty: `。此类事件也可能是框架捕获的通道未初始化异常。

return，位置：[main.py:L4412](file:///Users/bytedance/Study/learn-langgraph/.venv/lib/python3.13/site-packages/langgraph/pregel/main.py#L4412)。

```json
null
```

[查看调用 535 的入口对象字段](langgraph_call_arguments.md#call-535)。

## 每步状态对照

| 时刻 | answer | logs | 下一步触发 |
|---|---|---|---|
| 输入写入 START 后 | 未初始化 | [] | __start__ |
| START 合并后 | "" | [] | branch:to:node1 |
| node1 合并后 | "node1" | ["node1 entered"] | branch:to:node2 |
| node2 合并后 | "node2" | ["node1 entered","node2 entered"] | 无 |

状态通道负责存数据，branch 通道负责调度；函数返回更新字典，writer 收集写入，after_tick 才统一合并。
