# hooks和context的区别

## 1. 核心定位差异

| 维度 | Context | Hooks |
|------|---------|-------|
| 本质 | 跨层级“值传递管道” | 在函数组件中使用状态/副作用/上下文/性能能力的机制集合 |
| 提供者 | `<MyCtx.Provider value={...}>` | React 内置 API（`useState`/`useEffect`/…）+ 自定义 Hook |
| 作用域 | Provider 包围的后代整棵子树 | 单个函数组件（或被调用链中的自定义 Hook） |
| 触发渲染 | Provider 的 `value` 引用变化 | Hook 内部触发的状态队列（`setState` / reducer / 外部 store 订阅） |
| 解决问题 | 消除 props drilling（层层传递） | 组织逻辑、封装复用、接入 React 渲染/调度能力 |
| 可复用维度 | 只共享“值”本身 | 共享“值 + 行为 + 副作用 + 内部状态” |
| 性能风险 | value 不稳定导致所有 Consumer 重渲染 | 依赖数组漏写 / 频繁创建新引用导致子组件重渲染 |

一句话：Context 负责“把一个值送到很远的后代”；Hooks 负责“在渲染函数里获得和组合各种能力”。它们是正交的，经常组合使用。

---

## 2. Context 的使用与常见陷阱

```tsx
interface AuthValue { user: User | null; login: (u: User) => void }
const AuthContext = React.createContext<AuthValue | null>(null);

export function AuthProvider({ children }: { children: React.ReactNode }) {
  const [user, setUser] = React.useState<User | null>(null);
  const login = React.useCallback((u: User) => setUser(u), []);
  // 关键：用 useMemo 稳定 value 引用，避免所有 consumer 每次刷新
  const value = React.useMemo(() => ({ user, login }), [user, login]);
  return <AuthContext.Provider value={value}>{children}</AuthContext.Provider>;
}

export function useAuth() {
  const ctx = React.useContext(AuthContext);
  if (!ctx) throw new Error('useAuth 必须在 <AuthProvider/> 内使用');
  return ctx;
}
```

典型误用：
1. `value={{ user, login: () => setUser(...) }}` —— 每次 render 新函数引用，Consumer 全部重渲染。
2. 一个巨大 Context 塞很多无关字段，任意一处变化 -> 所有使用者刷新。
3. 试图用 Context 替代“精准选片”的状态库（需要 selector 的场景）。

适合放 Context 的：主题（theme）、语言（locale）、当前用户、权限策略、设计系统 token、Router 对象、特性开关。

不适合直接放 Context 的：高频快速变化的小粒度局部状态、巨大且经常整体变动的大对象（可以拆分或外部 store）。

---

## 3. Hooks 的分类速览

- 状态：`useState` / `useReducer`
- 副作用：`useEffect` / `useLayoutEffect` / `useInsertionEffect`
- 上下文：`useContext`
- 引用与命令式：`useRef` / `useImperativeHandle`
- 性能与缓存：`useMemo` / `useCallback` / `useTransition` / `useDeferredValue` / `useId`
- 外部数据源：`useSyncExternalStore`
- 其他：`useDebugValue`、`useOptimistic` 等

自定义 Hook：抽取“逻辑 + 状态 + 副作用”，对外暴露简洁 API（内部仍然用内置 hooks）。

---

## 4. 二者如何协作

常见模式：
1. 用 Context 搭“数据边界” (`AuthProvider`)。
2. 用自定义 Hook (`useAuth`) 封装 `useContext` 调用 + 错误处理 + 衍生逻辑。
3. 外部组件仅消费 Hook，避免到处显式引入 Context 对象。

收益：隔离实现、减少重复空指针判断、保持 value 引用优化集中化。

---

## 5. 性能优化要点对比

Context：
- value 引用稳定：`useMemo` 包装对象与函数。
- 拆分多个专题 Context：比一个“大杂烩 Context” 更容易避免级联刷新。
- 需要“按字段订阅” → 考虑 use-context-selector、Zustand、Redux 等。

Hooks：
- 只在必要处使用 `useMemo` / `useCallback`（热路径 + 引用稳定对下游确有价值）。
- 避免闭包陈旧：依赖数组完整；若成本高，可用 ref 记录最新值。
- `React.memo` + 稳定 props 引用，减少子组件重复 render。

---

## 6. 决策速查表

| 需求 | 首选方案 | 备注 |
|------|----------|------|
| 主题 / 语言全局切换 | Context | value 用 useMemo 包装 |
| 跨多层复用登录信息 | Context + 自定义 Hook | 避免 props drilling |
| 复杂业务逻辑复用（带副作用） | 自定义 Hook | 必要时内部再用 Context |
| 精细订阅大型状态树某个切片 | 外部 store + selector（useSyncExternalStore / Zustand / Redux） | Context 不提供选择器粒度 |
| 只在两个层级间传数据 | 直接 props | 不要过度使用 Context |

---

## 7. 典型误区与澄清

| 误区 | 纠正 |
|------|------|
| “Hooks 可以替代 Context” | Hooks 没有跨层传值通道；`useContext` 仍依赖 Provider | 
| “用 Context 就是全局状态管理” | 它只负责传值，不提供 action/reducer/历史等模式 |
| “一个 Context 放全部状态最省事” | 任意字段变化会触发所有 Consumer 重渲染 |
| “所有函数都用 useCallback 才专业” | 过度 memo 增加成本；只针对会触发下游无谓更新的引用 |
| “把 state 提升成 Context 更易控” | 失去局部化，渲染扩散；优先局部，后再提升 |

---

## 8. 进阶组合：Context + Reducer + 自定义 Hook

```tsx
interface CounterState { count: number }
type Action = { type: 'inc' } | { type: 'add'; payload: number };

function reducer(state: CounterState, action: Action): CounterState {
  switch (action.type) {
    case 'inc': return { count: state.count + 1 };
    case 'add': return { count: state.count + action.payload };
  }
}

const CounterCtx = React.createContext<{
  state: CounterState;
  dispatch: React.Dispatch<Action>;
} | null>(null);

export function CounterProvider({ children }: { children: React.ReactNode }) {
  const [state, dispatch] = React.useReducer(reducer, { count: 0 });
  const value = React.useMemo(() => ({ state, dispatch }), [state]);
  return <CounterCtx.Provider value={value}>{children}</CounterCtx.Provider>;
}

export function useCounter() {
  const ctx = React.useContext(CounterCtx);
  if (!ctx) throw new Error('useCounter 必须在 <CounterProvider/> 内使用');
  return ctx;
}
```

这种模式把“传值、状态、行为”分层：Context 传容器，Reducer 管逻辑，Hook 提供访问语义。

---

## 9. 最简记忆

- Context：跨层传值的管道，value 变 = 所有订阅者可能重渲染。
- Hooks：让函数组件具备状态/副作用等能力的协议；自定义 Hook 是逻辑复用单元。
- 协作方式：用 Context 承载共享值，用自定义 Hook 封装消费与附加逻辑。
- 性能关键：稳定引用 + 拆分边界 + 精准订阅。



# react底层

## 🧩 state 与 ref：底层差异总结

| 维度 | state | ref |
|------|------|-----|
| 定义 | 参与渲染的数据源 | 渲染外的可变容器（{ current }） |
| 身份 | 每次渲染取快照，值变更会触发调度 | 对象身份稳定，current 变更不触发渲染 |
| 更新 | setState 入队更新（带优先级/批处理/去抖动策略），下一轮渲染读取新值 | ref.current 直接赋值，绕过调度，事件/effect 可见 |
| 存储 | 函数组件：挂在 Fiber 的 hooks 链（memoizedState）；类组件：实例字段 | 函数组件：同样在 hooks 链的一段对象；也可通过 createRef/forwardRef 暴露到宿主 |
| 并发 | 受 lanes/优先级影响，可被打断、合并、丢弃（重新渲染） | 不参与调度，不可被 React 回滚（自己管理一致性） |
| 用途 | 驱动 UI、可序列化、可时间切片 | 逃逸舱：保存临时/命令式状态、DOM/第三方实例、避免闭包陈旧 |

### 关键结论

- “是否触发重新渲染”是 state 与 ref 的本质差异：state 改变会调度一次渲染；ref 改变不会。
- state 适合做“UI 的单一可信源”；ref 适合做“渲染之外的可变缓存/句柄”（如计时器、上一次值、DOM 节点、外部实例）。
- 高频交互下的“锁 + 防抖 + ref”模式：交互期用 ref 累积变更并节流 onChange，锁住外部写入防止抖动；由防抖回调再用 setState 提交持久化，从而既丝滑又一致。

### 边界与陷阱

- 闭包陈旧：事件处理读取到旧 state，可用 ref 作为“最新值快照”兜底。
- 不要用 ref 作为 UI 的长期来源：它不触发渲染，UI 容易与数据背离；提交到 UI 前应同步回 state。
- setState 同值短路：React 可能跳过渲染；若对象/数组需不可变更新（创建新引用）。


## ⏱ useEffect / useLayoutEffect / useInsertionEffect：执行时序与选择

### 渲染-提交时间线（精简版）

- render 阶段：执行函数组件，读取 hooks；对于 effect，仅“对比依赖并打标记”，不执行副作用。
- commit 阶段：
  - before-mutation：提交前快照（类组件 getSnapshotBeforeUpdate）。
  - mutation：根据 Fiber flags 进行 DOM 插入/更新/删除。
  - layout：执行 useLayoutEffect 的 cleanup → create（阻塞绘制，适合读写布局/同步 DOM）。
  - 浏览器绘制（paint）。
  - passive：执行 useEffect 的 cleanup → create（绘制后，非阻塞，适合订阅/网络/日志等）。
- 样式插入：useInsertionEffect 在更早的时机（样式计算前）执行，常用于 CSS-in-JS 插入规则。

### 该用哪个钩子

- useEffect（被动、副线程感觉）：
  - 不影响布局/首帧的副作用：请求、订阅、日志、缓存预热、非紧急同步。
  - 特点：绘制后执行，不阻塞 UI；依赖变化时先 cleanup 再 create。

- useLayoutEffect（同步、绘制前）：
  - 必须读写布局或避免可见闪烁：测量尺寸后同步设置样式、滚动定位、立即聚焦。
  - 注意：阻塞绘制；SSR 环境会有警告（需只在客户端运行）。

- useInsertionEffect（样式插入期）：
  - CSS-in-JS 提前插入规则，保证正确的样式优先级与顺序。
  - 仅限样式相关，避免放置普通副作用。

### 常见问题与规避

- “useEffect 会不会有延迟导致闪烁？”
  - 只在你需要“绘制前就同步变更 UI”时才会。此类场景用 useLayoutEffect；其他非布局副作用用 useEffect 更合理，不阻塞首帧。

- “初始化时需要根据计算结果再设 state，会二次渲染吗？”
  - 尽量把可计算的初始值放进 useState 的初始化函数，避免首帧后再 setState。
  - 若必须依赖 DOM 测量，使用 useLayoutEffect 同步设置，避免闪烁。

- 并发下的多版本渲染
  - 未提交（未成为 current）的渲染版本，其 effect 永不执行；只有被提交的那一版会运行 cleanup/create，保证 UI 与副作用一致。

- 开发模式 StrictMode 双执行
  - 开发环境会对被动 effect 执行“清理→重建”的额外调用，帮助发现不安全副作用；生产环境不受影响。

### 实用模式与建议

- 锁 + 防抖 + ref 模式（高频交互）
  - 交互中用 ref 暂存最新值并防抖提交；编辑锁在短时间内屏蔽外部回写，防止抖动；最终再由 onChange 持久化到上层 state（或后端）。
  - 好处：首帧不阻塞、拖动丝滑、避免受控回写与本地编辑拉扯。

- requestAnimationFrame（rAF）节流
  - 对连续动画/滚动联动，把逐帧更新放进 rAF，减少强制同步布局与抖动。

- 同值短路
  - 在 setState 前做浅比较（shallowEqual），相同则跳过，避免无意义s的二次渲染。

# JSX对于DOM的映射以及Babel的转换
虚拟DOM本质上是js和DOM之间的一个映射缓存，在形式上的表现信息为一个描述DOM结构及其属性信息的js对象

## 1) JSX 的本质与两种转译模式

- JSX 不是模板，它在构建期被 Babel 转成函数调用。
- 两种主流转换：
  - classic（React 16 及之前常见）：JSX → `React.createElement(...)`，文件需要 `import React from 'react'`。
  - automatic（React 17+ 新转换）：JSX → `jsx/jsxs`（来自 `react/jsx-runtime`），无需显式 import React。

示例对照：

- 源码（JSX）
  - `<div className="box">Hello {name}</div>`
- classic 转译
  - `React.createElement("div", { className: "box" }, "Hello ", name)`
- automatic 转译（React 17+）
  - `import { jsx as _jsx } from "react/jsx-runtime"`
  - `_jsx("div", { className: "box", children: ["Hello ", name] })`

结论：JSX 无论采用哪种转换，本质都是“创建 React 元素对象”的函数调用。

## 2) React.createElement 的签名与核心路径

简化签名：`createElement(type, config, ...children)`

- `type`：`"div"` 等字符串（原生 DOM）或函数/类（组件），也可能是 `Fragment` 等内置符号。
- `config`：props 的来源；其中 `key`/`ref` 是“保留字段”，不会进到 `props`。
- `children`：其余参数汇总到 `props.children`（单个为值，多个为数组）。

“贴近源码”的简化实现（讲解用）：

```js
function createElement(type, config, ...children) {
  const props = {}
  let key = null
  let ref = null
  if (config != null) {
    if (config.key != null) key = '' + config.key
    if (config.ref != null) ref = config.ref
    for (const k in config) {
      if (k === 'key' || k === 'ref') continue
      props[k] = config[k]
    }
  }
  if (children.length === 1) props.children = children[0]
  else if (children.length > 1) props.children = children
  return ReactElement(type, key, ref, props)
}

function ReactElement(type, key, ref, props) {
  return {
    $$typeof: Symbol.for('react.element'),
    type,
    key,
    ref,
    props,
  }
}
```

要点：
- `key`/`ref` 从 `config` 剥离，不会出现在 `props`，`props.key === undefined`。
- `children` 合并到 `props.children`，多个子节点是数组。
- 返回的“元素对象”不是 DOM；真实 DOM 由 React DOM 渲染器在提交阶段创建/更新。

## 3) 元素对象结构与渲染起点

React 元素是不可变普通对象，核心字段：

- `$$typeof`：`Symbol.for('react.element')` 标记。
- `type`：字符串/函数/类/内置符号（如 Fragment）。
- `key`：同级列表 diff 的稳定标识，或 `null`。
- `ref`：指向 DOM 或组件实例的引用。
- `props`：渲染所需属性，包括 `children`。

这就是渲染流程的输入，之后进入 Fiber 协调（对比 `type`/`key`），最终在提交阶段由 React DOM 执行真实 DOM 操作。

## 4) children 规则与列表 key

- 单子节点：`props.children = child`
- 多子节点：`props.children = [child1, child2, ...]`
- 列表必须显式 `key`，Babel 不会自动补；key 只在同级比较中生效。

示例：

```jsx
{[1,2].map(i => <li key={i}>{i}</li>)}
```

classic 转译形态：`React.createElement("li", { key: i }, i)`

## 5) classic vs automatic 的差异

- classic：JSX → `React.createElement`；文件需 `import React`。
- automatic：JSX → `jsx/jsxs`；单子节点用 `jsx`，多子节点用 `jsxs`，无需 import React，产物更小。

示例（automatic）：

```js
import { jsx as _jsx } from 'react/jsx-runtime'
_jsx('div', { className: 'box', children: 'hi' })
```

## 6) Fragment / Portal / 特殊类型

- Fragment：`<>...</>` → classic 为 `React.createElement(React.Fragment, ...)`；automatic 使用 `jsx-runtime` 内的 `Fragment` 常量。
- Portal：通常用 `ReactDOM.createPortal(children, container)` 生成特殊元素，由渲染器把子树挂到另一个 DOM 容器。

## 7) DOM 属性与事件简述

- DOM 属性采用 React 命名（如 `className`，`htmlFor`）。
- 事件是合成事件（如 `onClick`），在提交阶段批量注册。
- 原样传入 `props` 不代表就“立即”成为 DOM 属性，仍由渲染器在提交时进行映射与写入。

## 8) 对照示例（JSX → createElement）

源码：

```jsx
<Button type="primary" onClick={onClick}>OK</Button>
```

classic 转译：

```js
React.createElement(Button, { type: 'primary', onClick }, 'OK')
```

元素对象（调试打印近似）：

```js
{
  $$typeof: Symbol(react.element),
  type: Button,
  key: null,
  ref: null,
  props: { type: 'primary', onClick, children: 'OK' }
}
```

# 组件的生命周期及其设计思想

## 历史脉络与设计动机（15 → 16/Fiber → 18 并发）

- React 15：基于 Stack Reconciler，生命周期以“挂载/更新/卸载”三个阶段划分；渲染是同步阻塞的，生命周期里有不少“渲染阶段可执行”的钩子。
- React 16：引入 Fiber 架构，把渲染拆成“渲染阶段（可中断）”与“提交阶段（一次性、同步应用副作用）”。为支持可中断/可重做的渲染，早期会在渲染阶段调用的旧生命周期被标记为不安全（UNSAFE_）。新增了“更安全”的替代方案（如 getDerivedStateFromProps、getSnapshotBeforeUpdate），并引入 Error Boundary（componentDidCatch）。
- React 18：正式提供并发渲染（Concurrent Rendering）能力和自动批处理（Automatic Batching），开发模式下的 StrictMode 会触发额外的安装/卸载/再安装流程以帮助发现副作用（仅开发环境）。

---

## React 15：类式组件的“经典生命周期”

挂载（Mount）：
- constructor(props)（ES6 class 才有；createClass 时代用 getDefaultProps 等）
- componentWillMount()（渲染前，已废弃/UNSAFE）
- render()
- componentDidMount()

更新（Update）：
- componentWillReceiveProps(nextProps)（已废弃/UNSAFE）
- shouldComponentUpdate(nextProps, nextState, nextContext)
- componentWillUpdate(nextProps, nextState, nextContext)（已废弃/UNSAFE）
- render()
- componentDidUpdate(prevProps, prevState, prevContext)

卸载（Unmount）：
- componentWillUnmount()

要点：
- setState 在事件中是批量的；React 15 无错误边界（发生渲染错误会导致整棵树卸载）。
- 旧 context API 与 createClass 遗留特性并存；defaultProps 对于 class 组件以静态属性的形式定义：`static defaultProps = { ... }`。
- react15的render()方法必须返回单个元素

---

## React 16（Fiber）：生命周期的“安全化”与新钩子

动机：渲染阶段可能被中断/重做，因此“渲染前”的副作用会被执行多次，容易出错。React 将生命周期分为两类：
- 渲染阶段（render phase）：可能发生多次/回溯，不应做副作用。
- 提交阶段（commit phase）：一次性、同步应用，对 DOM/订阅/副作用是安全位置。

变化：
- 标记以下为不安全（会添加 UNSAFE_ 前缀，或在 StrictMode 下发警告）：
  - componentWillMount → UNSAFE_componentWillMount
  - componentWillReceiveProps → UNSAFE_componentWillReceiveProps
  - componentWillUpdate → UNSAFE_componentWillUpdate
- 新增/推荐：
  - static getDerivedStateFromProps(props, state)：渲染前纯函数地派生 state；不可访问实例（无 this），不做副作用，并非componentDidMount的替代品。
  - getSnapshotBeforeUpdate(prevProps, prevState)：在 DOM 更新前读取“快照”（如滚动位置），返回值作为第三个参数传给 componentDidUpdate。
  - componentDidCatch(error, info) 与 static getDerivedStateFromError：错误边界，隔离子树错误并渲染兜底 UI。
  - render()方法可以返回元素数组以及字符串

时间线（更新时）：
1) render（可能多次）
2) getSnapshotBeforeUpdate（只在最终一次渲染后、提交前触发）
3) commit 阶段：DOM 更新 → componentDidUpdate(prevProps, prevState, snapshot)

---

## React 18：并发、自动批处理与 StrictMode 的开发期特性

- 并发渲染：render 阶段可打断/重做，要求组件“纯渲染，无副作用”。
- 自动批处理：setState 在 Promise/原生事件/定时器内也会被自动批处理，减少重渲染次数。
- StrictMode（仅开发环境）：React 18 会执行“装载→卸载→再次装载”的流程，以帮助发现副作用；因此 class 组件的 componentDidMount/componentWillUnmount 在开发环境下可能被调用两次（生产环境不受影响）。

---

## 类式组件生命周期一览（16+推荐）

挂载：
- constructor → render → componentDidMount

更新：
- 派生：`static getDerivedStateFromProps`
- render
- 提交前读取：`getSnapshotBeforeUpdate`
- 提交后副作用：`componentDidUpdate`

卸载：
- componentWillUnmount

错误边界：
- static getDerivedStateFromError → componentDidCatch

避免使用的旧钩子：
- UNSAFE_componentWillMount / UNSAFE_componentWillReceiveProps / UNSAFE_componentWillUpdate

---

## 类式组件 vs 函数组件（Hooks）对照

常见映射：

- componentDidMount → `useEffect(() => { /* 副作用 */ }, [])`
- componentWillUnmount → `useEffect` 的清理函数：`useEffect(() => { return () => cleanup() }, [])`
- componentDidUpdate → 依赖驱动的 `useEffect`：`useEffect(() => { /* 依赖变化后 */ }, [deps])`
- getSnapshotBeforeUpdate → `useLayoutEffect`（在浏览器绘制前同步执行，适合读取布局/滚动并同步写回）
- shouldComponentUpdate → 函数组件用 `React.memo(Component, areEqual)`；局部子树用 `useMemo/useCallback` 稳定引用，减少下游重渲染，可以避免父组件发生rerender时子组件发生没必要的渲染
- getDerivedStateFromProps → 优先“在 render 中派生计算”；如需缓存，考虑 `useMemo`；确需局部状态联动可搭配 `useEffect` 同步，但要避免“派生 state 反模式”引起的循环更新

注意：
- hooks 的 `useEffect` 在 commit 后执行（被动副作用），与 `componentDidMount/DidUpdate` 对齐；`useLayoutEffect` 是布局前（同步），更接近 `getSnapshotBeforeUpdate` 的时机。
- 函数组件中**不要**在 render（函数体）里做副作用（请求/订阅/改 DOM），要放到 effect 里。

示例：`componentDidMount + WillUnmount` → hooks

```jsx
// class
class A extends React.Component {
  componentDidMount() {
    this.unsubscribe = subscribe()
  }
  componentWillUnmount() {
    this.unsubscribe()
  }
  render() { return <div/> }
}

// function
function A() {
  React.useEffect(() => {
    const unsub = subscribe()
    return () => unsub()
  }, [])
  return <div/>
}
```

示例：`getSnapshotBeforeUpdate`（读取滚动快照）

```jsx
// class
class List extends React.Component {
  listRef = React.createRef()
  getSnapshotBeforeUpdate() {
    const n = this.listRef.current
    return n ? n.scrollHeight - n.scrollTop : 0
  }
  componentDidUpdate(prevProps, prevState, snapshot) {
    const n = this.listRef.current
    if (n) n.scrollTop = n.scrollHeight - snapshot
  }
  render() { return <ul ref={this.listRef}>{this.props.items}</ul> }
}

// function（用 layout effect 达到相近时机）
function List({ items }) {
  const ref = React.useRef(null)
  const snapshot = React.useRef(0)
  // render 后，绘制前读取旧值
  React.useLayoutEffect(() => {
    const n = ref.current
    snapshot.current = n ? n.scrollHeight - n.scrollTop : 0
  })
  // DOM 变更提交后再写回
  React.useLayoutEffect(() => {
    const n = ref.current
    if (n) n.scrollTop = n.scrollHeight - snapshot.current
  })
  return <ul ref={ref}>{items}</ul>
}
```

---

## 实践建议

1) 把副作用放到“提交阶段”钩子：类组件用 `componentDidMount/DidUpdate/WillUnmount`，函数组件用 `useEffect/useLayoutEffect`（根据是否需要布局前同步）。
2) 避免使用 UNSAFE_ 系列；若必须派生状态，先考虑“渲染时计算/记忆化”，再考虑受控 state 同步。
3) 在 React 18 开发环境下，StrictMode 可能触发重复装载/卸载；确保副作用（订阅/计时器/事件）有对称的清理逻辑，保证幂等。
4) 需要性能优化时，优先定位重渲染来源；通过 `React.memo`、`useMemo`、`useCallback` 稳定引用，或调整数据归一化与拆分组件边界。

## FAQ：为什么“初始化”也可以放进 useEffect？它不是在 paint 之后吗？

结论先行：可以放在 useEffect 的“初始化”，指的是不会影响首帧可见 UI 的初始化（如发起请求、订阅、日志、懒加载非首要资源、缓存预热等）。useEffect 在浏览器完成首帧绘制（paint）后执行，恰恰是为了避免阻塞首帧。如果初始化的副作用不需要在首帧前生效，就应放在 useEffect。

关键区分：
- 会影响首帧布局/样式/可见内容的初始化（例如必须同步测量布局并设置样式）→ 放 `useLayoutEffect` 或在渲染前就准备好数据（SSR/初始 state）。
- 不影响首帧的初始化（如请求、订阅、埋点、懒加载）→ 放 `useEffect`，让首帧尽快完成，提升感知性能。

渲染与副作用的时序（简化）：
1) render（纯计算）→ commit（把变更应用到 DOM）→ 浏览器 paint → useEffect（被动副作用）
2) `useLayoutEffect` 特例：在 commit 后、paint 前执行，适合需要“读写布局”的同步工作（可能阻塞首帧）。

实践范式：
- 初始化数据：
  - 若首帧必须依赖数据，尽量用 SSR/SSG 或者为 `useState` 提供可计算初始值，避免“空白再闪现”。
  - 非关键数据：在 `useEffect` 里请求，首帧先显示 skeleton/placeholder。
- 初始化订阅/计时器：放 `useEffect`，并在清理函数中对称取消。
- 初始化布局读写：放 `useLayoutEffect`，但谨慎使用，防止阻塞绘制。

一句话记忆：影响首帧的初始化不要放进 useEffect；其他初始化放 useEffect 是最佳实践，因为它“晚一点执行”换来了“首帧更快”。


## FAQ:getDerivedStateFromProps的作用以及为什么可以影响fiber架构

### 1. 核心定义
`static getDerivedStateFromProps(nextProps, prevState) => partialState | null`

特点：
- 静态（`static`）：无实例上下文，不可访问 `this` / refs / 实例字段。
- 纯函数：只能同步计算基于传入 props + 旧 state 的“增量状态”；返回对象会浅合并进新的 state；返回 `null` 表示不更新。
- 幂等 & 可重放：React 可能在一次最终提交前多次调用（并发、StrictMode 预渲染、优先级切换）。
- 不做副作用：不得发请求、订阅、读写 DOM、调度动画。

### 2. 解决的问题（为什么它取代旧的 *Will* 生命周期）
旧的 `componentWillReceiveProps` 常被用于：
1. 看到 props 变化 → `setState` 派生内部镜像。
2. 执行副作用（请求、日志）。

这些做法在 Fiber 的“可中断渲染”场景下会出现：
- 多次调用副作用重复执行。
- 中断后回放导致无法保证一致性。
- 需要额外标记已执行，复杂度高。

`getDerivedStateFromProps` 强制把派生逻辑收敛为“纯计算”，易于重放和回滚，消除副作用与时序竞态。

### 3. 与 Fiber / 并发调度的关系
Fiber 目标：render 阶段可切片/可中断/可回溯。前提是 render 阶段所有调用皆可安全重放。通过：
- 移除 / 标记不安全的 will* 生命周期。
- 引入纯函数式派生点（gDSFP）。
- 削减调度器需要追踪的副作用种类。

价值表：
| 设计属性 | 对调度的贡献 |
|----------|---------------|
| 无 this | 避免实例可变字段被意外多次改写 |
| 纯输入输出 | 任意中断+回放不产生额外外部影响 |
| 不允许副作用 | 消除重复订阅/请求风险 |
| 返回增量对象 | 易与其它 setState 队列合并（批处理） |

### 4. 典型正当用法
| 场景 | 用法 |
|------|------|
| 受控 prop 需要覆盖内部草稿 | prop 改变时重置 draft（例如表单外部重置） |
| 基于 prop 派生约束 / clamping | 例如把超出范围的值裁剪进 state |
| 清理缓存依据 | 检测某关键 prop 变化时清空内部缓存（计算由其它钩子或 render 内重建） |

### 5. 反模式 & 替代
| 反模式 | 原因 | 替代 |
|--------|------|------|
| 盲目拷贝所有 props 到 state | 冗余、失去单一来源 | 直接用 props，或只在需要“可编辑临时值”时复制 |
| 发起请求 / 订阅 | 多次调用导致重复副作用 | `componentDidMount/DidUpdate` / `useEffect` |
| 做防抖节流 | 需要副作用与定时 | effect 或外部工具函数 |
| 用它决定是否渲染 | 职责错位 | `shouldComponentUpdate` / `React.memo` |

### 6. 与其它生命周期对照
| 需求 | 用哪个 |
|------|--------|
| DOM 更新前读取布局 | `getSnapshotBeforeUpdate` / `useLayoutEffect` |
| 错误兜底 | `getDerivedStateFromError` + `componentDidCatch` |
| 副作用（请求/订阅） | `componentDidMount/DidUpdate` / `useEffect` |
| 低优先级视觉更新 | `startTransition`（函数组件） |

### 7. 函数组件中的替代方式
| 类组件 gDSFP 目的 | 函数组件实现 |
|------------------|----------------|
| 同步派生纯值 | 在函数体直接计算或 `useMemo` |
| 受控 prop 重置内部 state | `useEffect(() => setState(prop), [prop])`（注意防止回写循环） |
| 组合判断后派生多个字段 | 单个 `useReducer` 派生 / 在 render 中集中计算 |

### 8. 简例
```ts
class Editable extends React.Component<{ value: string }> {
  state = { draft: this.props.value, prevValue: this.props.value };
  static getDerivedStateFromProps(nextProps, prevState) {
    if (nextProps.value !== prevState.prevValue) {
      return { draft: nextProps.value, prevValue: nextProps.value };
    }
    return null;
  }
  render() { return <input value={this.state.draft} readOnly />; }
}
```

### 9. 自检清单（要不要用 gDSFP）
1. 是否只是把 props 原样复制？ → 不用。
2. 是否必须在 render 之前同步派生？ 如果可延迟 / 直接计算 → 不用。
3. 是否包含副作用需求？ → 换 effect。
4. 是否易引发循环（prop 改 → setState → prop 改）？ → 重新设计数据流。
5. 派生逻辑是否幂等纯函数？ 否 → 重构后再考虑。

### 10. 速记
> gDSFP = “受控派生 state 的纯函数保险丝”，服务于可中断渲染；谨慎使用，优先直接计算，其价值在于“安全”而非“强大”。

---



# diff算法的优化
1. 相同类型的元素，才会进行更深层次的diff
2. 根据key来判断是否重用该结点
3. 根据层级来进行diff(也就是广度搜索)

# reactDOM.render()和ReactDOM.createRoot()的区别

以下从“概念差异 → 初始化链路 → render 阶段 → commit 阶段 → 事件与批处理 → SSR 水合 → 迁移建议”逐层对比旧根（legacy root，ReactDOM.render）与新根（concurrent root，ReactDOM.createRoot / hydrateRoot）。

## 1) 概念总览

- 旧根（Legacy Root）
  - 公有 API：`ReactDOM.render(element, container)`、`ReactDOM.hydrate`
  - 渲染模型：同步为主（多数更新走同步渲染路径），并发能力受限；自动批处理仅覆盖 React 管理的事件。
  - 适用场景：兼容历史项目，行为接近 React 17。

- 新根（Concurrent Root）
  - 公有 API：`createRoot(container).render(element)`、`hydrateRoot(container, element)`
  - 渲染模型：启用并发特性（可中断/可恢复/优先级 lanes/时间分片），自动批处理范围扩大（含 setTimeout/Promise/原生事件）。
  - 额外能力：过渡（startTransition）、选择性水合、Suspense SSR 流式/增量水合，严格模式下更强的开发时检查。

一句话：新根解锁并发与更智能的调度/水合路径；旧根保持历史同步语义。

---

## 2) 初始化链路（源码与调用栈对照）

下述函数名以 React 18 为参考，省略内部构建差异与少量包装层，突出关键节点。

### 旧根（ReactDOM.render）

1) `ReactDOM.render(element, container)`
   - 内部旧路径会创建“LegacyRoot”类型的 FiberRoot，并把 container 绑定为宿主根。
   - 关键内部：`createFiberRoot(tag=LegacyRoot)`（由公开 API 的旧实现间接触达）。

2) 首次挂载/后续更新 → `updateContainer(element, root)`
   - 将 ReactElement 入队为一次更新，目标是 HostRoot Fiber。

3) 调度 → `scheduleUpdateOnFiber(root, fiber, lane)`
   - LegacyRoot 下多数更新被视作“同步”优先级。
   - `ensureRootIsScheduled(root, ImmediateSchedulerPriority)` 往往直接安排同步工作。

4) 渲染入口（同步）
   - `performSyncWorkOnRoot(root)` → `renderRootSync(root)` → `workLoopSync()`
   - 特征：不切片不让步，整轮 render 一口气算完。

5) 提交（共享）
   - `commitRoot(root)`：`beforeMutation` → `mutation` → `layout`
   - 运行类/函数组件布局副作用，随后异步调度被动副作用（passive effects）。

### 新根（createRoot / hydrateRoot）

1) `const root = createRoot(container, options?)`
   - `createContainer(container, tag=ConcurrentRoot)` → `createFiberRoot(tag=ConcurrentRoot)`
   - 标记并发根，准备启用 lanes/时间分片/选择性水合等能力。

2) `root.render(element)` / `hydrateRoot(container, element)`
   - 同样通过 `updateContainer(element, root)` 入队。

3) 调度 → `scheduleUpdateOnFiber(root, fiber, lane)`
   - 根据 lanes 选择优先级与是否并发：`ensureRootIsScheduled(root)` → `scheduleCallback(...)`
   - 为并发任务注册回调：`performConcurrentWorkOnRoot`。

4) 渲染入口（并发）
   - `performConcurrentWorkOnRoot(root)` → `renderRootConcurrent(root)` → `workLoopConcurrent()`
   - 特征：可中断/可恢复，接近帧预算时让步（yield），高优先级插队。

5) 提交（共享）
   - 同旧根：`commitRoot(root)` 三子阶段；但在并发根下，严格模式与 effect 刷新时机有更严格的开发期校验与调度策略。

对照要点：两类根都走 `updateContainer → scheduleUpdateOnFiber → renderRoot(Concurrent/Sync) → commitRoot`，差异在“根类型 + 调度分支 + 渲染工作循环（并发 vs 同步）”。

---

## 3) render 阶段行为差异（Fiber 与调度）

- 旧根（同步）：
  - `renderRootSync` 不切片，`workLoopSync` 直至完成；大型渲染可能长时间占用主线程。
  - 虽然在 React 18 里仍有 lanes，但在 LegacyRoot 下大部分更新会被合流到同步路径，无法享受并发插队收益。

- 新根（并发）：
  - `renderRootConcurrent` 使用 `workLoopConcurrent`，在每个 `performUnitOfWork` 间检查时间片/优先级；
  - 高优先级（例如离散输入）可打断低优先级（如过渡）工作；
  - 与 Scheduler 协同（`scheduleCallback`），结合 `lanesToSchedulerPriority` 选择回调优先级；
  - 与 Suspense/选择性水合配合，允许“先可交互，后渐进完善”。

开发者影响：
- 在并发根下，render 阶段更可能被打断和回放，因此 render 必须是纯计算（无副作用），副作用放到 commit 阶段钩子（类：DidMount/DidUpdate；函数：useLayoutEffect/useEffect）。

---

## 4) commit 阶段（共同点与细微差异）

共同：
- `commitRoot` 固定 3 个子阶段：
  1) beforeMutation：类组件 `getSnapshotBeforeUpdate`、绑定快照等；
  2) mutation：应用 DOM 变更（Placement/Update/Deletion 等）、更新 refs；
  3) layout：运行同步布局副作用（`useLayoutEffect` cleanup→create、类组件 DidMount/DidUpdate），然后异步调度被动副作用（`useEffect`）。

差异：
- 并发根在开发模式下可能配合 StrictEffects 对 effect 做“安装→卸载→再安装”的额外校验；
- 被动 effect 的刷新批次与时机在新根下结合自动批处理/调度策略更一致（避免多次闪烁）。

---

## 5) 事件系统与自动批处理（与 setState 观感相关）

- 旧根（legacy root）：
  - 自动批处理主要覆盖 React 合成事件回调；在 `setTimeout/Promise.then/原生事件` 等上下文，更新通常不会被自动批处理，可能“同步提交”，因此“setState 后立即读到新值”的情况更常见（尤其类组件）。

- 新根（concurrent root）：
  - 自动批处理范围扩大到大多数常见异步上下文（含 `setTimeout/Promise/原生事件`）；
  - 同一回调中的多次 setState 会合并到一次渲染/提交，回调内继续读取 state 往往仍是“旧快照”。

关联源码锚点：
- 触发更新：`dispatchSetState/enqueueSetState → scheduleUpdateOnFiber`
- 调度：`ensureRootIsScheduled → scheduleCallback`
- 渲染：`renderRootSync/renderRootConcurrent`
- 提交：`commitRoot`

---

## 6) SSR 与水合（hydrate vs hydrateRoot）

- 旧根：`ReactDOM.hydrate`
  - 以同步思路为主，选择性水合/并发插队能力有限；
  - 与 Suspense 搭配时可用但可控性与性能优化空间较小。

- 新根：`hydrateRoot(container, element)`
  - 与并发调度耦合，支持“选择性水合”（选择优先水合可交互区域）、“流式/增量水合”（与 Suspense SSR 流结合），提升首交互速度；
  - 更精细地根据优先级/用户输入驱动水合次序。

---

## 7) 迁移与实践建议

- 新项目优先使用 `createRoot/hydrateRoot`，以获得并发、自动批处理、选择性水合等能力。
- 渲染纯度：render 阶段保持纯函数；副作用放到 commit 钩子；依赖布局读写用 `useLayoutEffect`，其余用 `useEffect`。
- 依赖旧值一律函数式更新；避免在回调内“立即读取新 state”的假设。
- SSR：配合 Suspense/流式渲染与 `hydrateRoot` 获取最佳交互与带宽利用。
- 调试差异：开发环境下 StrictMode 在并发根会更积极地发现副作用问题（双执行等），确保副作用幂等且清理对称。

---

## 8) 两条链路串联（速记版）

- 旧根：
  - render 调用栈：`ReactDOM.render → createFiberRoot(Legacy) → updateContainer → scheduleUpdateOnFiber → ensureRootIsScheduled(Immediate) → performSyncWorkOnRoot → renderRootSync → commitRoot`
  - 关键特征：同步渲染、有限批处理、不可插队。

- 新根：
  - render 调用栈：`createRoot → createContainer(Concurrent) → root.render → updateContainer → scheduleUpdateOnFiber → ensureRootIsScheduled(+scheduleCallback) → performConcurrentWorkOnRoot → renderRootConcurrent(可中断) → commitRoot`
  - 关键特征：并发渲染、自动批处理更广、优先级插队、选择性水合。

# portal节点和普通节点的区别以及其作用

## 1. 从 React 视角：组件树关系完全相同

- 普通节点：
  - JSX：`<Parent><Child /></Parent>`
  - React 组件树：`Parent → Child`（Fiber 父子）。
  - DOM 结构：`<div id="parent"><div id="child" /></div>` —— DOM 父子关系与 React 组件树一致。

- Portal 节点：
  - JSX：
    ```tsx
    function Modal() {
      return createPortal(<Content />, document.body)
    }
    function App() {
      return <Modal />
    }
    ```
  - React 组件树：仍然是 `App → Modal → Content`，**组件父子关系完全不变**。
  - DOM 结构：`<div id="root">...</div>` 一边，`<body>...<div id="portal-content">...</div></body>` 另一边，`Content` 对应的 DOM 被挂到 `document.body` 或你指定的容器下，而不是挂在 `App` 对应的 DOM 下面。

结论：Portal 改变的是“**这部分 UI 对应的 DOM 被挂在哪个容器上**”，而不是改变 React 组件树本身。

## 2. 从 DOM 视角：像“渲染到任意容器”的节点

可以把 Portal 类比为：

> 把某个 React 子树对应的 DOM，渲染到你指定的任意 DOM 容器里（常配合绝对/固定定位做浮层）。

常见用法：

- 全局 Modal / Dialog / Drawer。
- Tooltip / Popover / Context Menu 等浮层组件。
- 需要盖在页面最顶层（z-index 很高），但逻辑上仍属于某个局部组件的 UI。

注意：

- “绝对定位”是 CSS 概念，不是 Portal 的本质；Portal 只是“渲染到别的容器上”，你可以配合 `position: fixed`、`absolute` 或普通流式布局使用。
- 容器节点必须是一个真实存在的 DOM 节点，且由你负责创建与销毁：
  - 直接在 HTML 写 `<div id="modal-root" />`，传给 `createPortal`。
  - 或在 `useEffect` 中 `document.createElement('div')` 后 append 到 `body`。

## 3. 事件冒泡：React 冒泡到组件父级，原生冒泡走 DOM 父链

这是 Portal 与普通节点最有“反直觉”的区别之一：

- 普通节点：
  - DOM 冒泡链 = React 合成事件的冒泡链（父 DOM 与父组件通常重合）。
  - 点击子元素时，`onClick` 会按 DOM 结构一级级往上冒泡。

- Portal 节点：
  - DOM 冒泡链：只沿真实 DOM 父链向上（例如 `button → #portal-host → body → html → document`），**不会**自然冒泡回 React 根容器所在的 DOM 节点。
  - React 合成事件冒泡链：沿 **Fiber return 链** 向上，也就是按“组件父子关系”来走；因此 Portal 内部的 `onClick` 仍然可以冒泡到其 React 父组件的 `onClick` 上。

典型现象：

```tsx
function PortalButton() {
  return createPortal(
  <button onClick={() => console.log('[React] portal button')}>Portal Btn</button>,
  document.getElementById('outside-wrapper')!,
  )
}

function App() {
  return (
  <div onClick={() => console.log('[React] parent synthetic onClick')}>
    <PortalButton />
  </div>
  )
}
```

点击 `Portal Btn` 时：

- React 层：
  - 会先打印 `[React] portal button`，随后打印 `parent synthetic onClick` —— 即使按钮的 DOM 不在 `App` 对应的 DOM 内部。
- 原生层：
  - 若在 `#root` 上用 `addEventListener('click', ...)`，可能观察到 **不会**触发该监听；但在 `outside-wrapper` 上注册的原生 click 会触发。

总结：

- React 合成事件“按照组件树”冒泡。
- 原生 DOM 事件“按照 DOM 树”冒泡。
- Portal 让两者不再重合：组件树仍然是父子，但 DOM 树分离。

## 4. 状态与上下文：Portal 仍属于原来的 Provider 树

- Portal 子组件可以正常使用：
  - 上层的 Context（`useContext` / `Context.Consumer`）。
  - 上层的状态与回调（ props 传递 ）。
  - 上层的 Error Boundary。
- 即使 DOM 挂在别处，**逻辑上仍属于原来的 Provider 树下**。这点和“完全另一个根应用”截然不同。

这也是为什么常见的模式是：

- 在最外层放一个 `<ModalProvider>` 提供统一管理的上下文。
- Portal 内部的 Modal/Drawer 组件仍然可以读写这些 context/state。

## 5. portal 节点 vs 普通节点：对比表

| 维度 | 普通节点 | Portal 节点 |
|------|----------|-------------|
| React 组件树 | 与父组件同一棵树下，父子关系一致 | 与父组件同一棵树下，父子关系也一致 |
| DOM 挂载位置 | 挂在父组件对应 DOM 的子节点下 | 挂在 `createPortal` 指定的容器 DOM 下 |
| 事件冒泡（React） | 按组件树向上（通常与 DOM 树一致） | 按组件树向上（会冒泡到 React 父组件） |
| 事件冒泡（原生） | 按 DOM 父链向上 | 按 DOM 父链向上，不会自动回到 React 根 DOM |
| Context 继承 | 继承父组件 Provider | 一样继承父组件 Provider |
| 常见用途 | 普通布局、局部 UI | 全局 Modal/浮层/Portal 挂载点 |

一句话：

> 普通节点 = “组件树父子 + DOM 树父子”都在一起；
> Portal 节点 = “组件树仍是父子，但 DOM 树被挂到别处”，事件和上下文仍按组件树规则运作。

## 6. 心智模型小结

- 你可以把 Portal **类比**成一个“可以被渲染到任意 DOM 容器上的子树”，UI 上通常配合绝对/固定定位做浮层。
- 但要时刻记住：
  - React 看它：仍然是原来的子组件（父子 Fiber 关系不变）。
  - DOM 看它：挂在另一个容器里。
  - 事件：React 冒泡按组件树；原生冒泡按 DOM 树。
  - 上下文：Portal 子组件仍在同一个 Provider 树里。

理解这一点之后，设计 Modal/Popover 之类的组件会更顺手，也更容易解释“为什么 Portal 里点按钮会触发外层组件的 onClick，但 document 上的原生监听却没触发”。
