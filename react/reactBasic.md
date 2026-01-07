# ✅ 第一点：React 简介与核心特点

#### 📌 什么是 React？

React 是一个由 Facebook 开发并维护的 **用于构建用户界面的 JavaScript 库**。它专注于视图层（View Layer），即如何将数据渲染成 HTML 页面，并高效地更新这些页面。

React 并不是一个完整的框架，而是一个轻量级的 UI 构建工具，适用于开发单页应用（SPA）和复杂的交互式界面。

**在react中，html的所有标签都可以写成单标签，但是要求自闭和，jsx允许自闭和标签来替代双标签**

---

#### 🔑 React 的核心特性

1. **组件化开发**
   - React 鼓励开发者以组件的方式组织代码。
   - 每个组件都包含自己的结构（JSX）、行为（逻辑）和样式（CSS），具有高度复用性。
   - 组件之间通过 props 和 state 实现通信与数据传递。

2. **声明式编程（Declarative）**
   - 开发者只需描述“UI 应该是什么样子”，React 会自动处理 DOM 更新。
   - 相比于命令式编程，这种方式让代码更简洁、易于维护。

3. **虚拟 DOM + Diffing 算法**
   - React 使用虚拟 DOM 来提高性能。
   - 虚拟 DOM 是真实 DOM 的轻量级副本，React 会在状态变化后生成新的虚拟 DOM。
   - 通过高效的 **Diffing 算法** 对比新旧虚拟 DOM，仅更新有差异的部分，减少对真实 DOM 的操作次数。

4. **支持服务端渲染（SSR）**
   - React 可配合 Next.js 等工具实现服务端渲染，提升首屏加载速度和 SEO 表现。

5. **跨平台能力**
   - React 可用于 Web（React DOM）、移动端（React Native）、VR（React 360）等多个平台。

6. **丰富的生态系统**
   - 社区活跃，拥有大量成熟的第三方库（如 Redux、React Router、React Query 等）。
   - 支持 TypeScript、Hooks、Context API 等现代前端技术。

---

#### 🧩 类比其他框架

| 特性 | React | Vue | Angular |
|------|-------|-----|---------|
| 编程风格 | 函数式 + 类式 | 模板 + Composition API | 类式 + 模块化 |
| 数据绑定 | 单向数据流 | 双向绑定（v-model） | 双向绑定（双向绑定） |
| 学习曲线 | 中等（需掌握 JSX、Hooks） | 较低（模板友好） | 较高（模块系统复杂） |
| 生态丰富度 | 极其丰富 | 丰富 | 丰富 |

---

#### 📌 官方资源推荐

- React 官网（英文）：[https://reactjs.org](https://reactjs.org)
- React 官方中文文档（社区维护）：[https://react.docschina.org](https://react.docschina.org)

---

# ✅ 第二点：组件定义方式详解

在 React 中，**组件是构建用户界面的基本单元**。React 支持两种主要的组件定义方式：

- **函数式组件（Function Component）**
- **类式组件（Class Component）**

两者各有特点，适用于不同的开发场景和需求。

---
## 组件
### 🧩 一、函数式组件（Function Component）开发常用

#### 🔹 基本定义

函数式组件是一个返回 JSX 的 JavaScript 函数。它更简洁、易读，并且与 React Hooks 配合良好，是现代 React 开发中推荐的方式。

```tsx
function Welcome(props) {
  return <h1>Hello, {props.name}</h1>;
}
```

或使用箭头函数：

```tsx
const Welcome = (props) => {
  return <h1>Hello, {props.name}</h1>;
};
```

#### 🔹 渲染方式

函数式组件必须以大写字母开头，才能被 React 识别为组件并正确渲染：

```tsx
ReactDOM.createRoot(document.getElementById('root')).render(<Welcome name="Alice" />);
```

如果写成小写形式如 `<welcome />`，React 会将其视为 HTML 标签处理（如找不到同名标签则报错）。

#### 🔹 特点

| 特性 | 描述 |
|------|------|
| 简洁性 | 没有类组件繁琐的 `constructor` 和 `render()` 方法 |
| 可读性 | 更接近自然语言逻辑，适合小型组件和展示型组件 |
| Hooks 支持 | 可使用 `useState`, `useEffect` 等 Hook 实现状态管理 |
| 性能优化 | 默认不会产生额外的类实例开销，性能略优于类组件 |

---

## 🧩 二、类式组件（Class Component）

#### 🔹 基本定义

类式组件继承自 `React.Component`，通过 [render()] 方法返回 JSX 内容。

```tsx
class Welcome extends React.Component {
  render() {
    return <h1>Hello, {this.props.name}</h1>;
  }
}
```

### 🔹 渲染方式

与函数式组件相同，类式组件也必须以大写字母开头：

```tsx
ReactDOM.createRoot(document.getElementById('root')).render(<Welcome name="Alice" />);
```

#### 🔹 特点

| 特性 | 描述 |
|------|------|
| 生命周期支持 | 可使用 `componentDidMount`, `componentDidUpdate`, `componentWillUnmount` 等生命周期方法 |
| 状态管理 | 使用 [state] 进行状态更新 |
| 复杂逻辑封装 | 更适合需要复杂状态逻辑或生命周期控制的组件 |
| 不支持 Hooks | 类组件无法直接使用 React Hooks，需用高阶组件（HOC）或 Context API 替代 |

---

### 🔄 三、函数式组件 vs 类式组件 对比表

| 对比项 | 函数式组件 | 类式组件 |
|--------|------------|----------|
| 定义方式 | 普通函数或箭头函数 | 继承 `React.Component` 的类 |
| 状态管理 | 依赖 `useState` Hook | 使用 `this.state` + `this.setState()` |
| 生命周期 | 使用 `useEffect` Hook | 使用 `componentDidMount`, `componentDidUpdate`, `componentWillUnmount` |
| this 的绑定 | 无需绑定 `this` | 必须手动绑定事件中的 `this` |
| 可读性 | 更简洁，易于测试和复用 | 结构清晰，适合大型项目 |
| 推荐程度 | ✅ 推荐使用（现代开发主流） | ❌ 逐渐淘汰（仍可用于旧项目） |

---

### 💡 四、组件命名规范

- 组件名称应使用 **大驼峰命名法（PascalCase）**，例如 `UserProfile`
- 文件名应与组件名一致，例如 `UserProfile.js` 或 `UserProfile.jsx`
- 小写开头的标签如 `<div>`、`<span>` 被视为原生 HTML 元素，不能用于自定义组件

---

### 📦 五、根组件与嵌套结构

一个 React 应用通常由一个 **根组件（Root Component）** 开始，比如常见的 `App` 组件，它包含多个子组件构成整个页面结构。

```tsx
function App() {
  return (
    <div>
      <Header />
      <MainContent />
      <Footer />
    </div>
  );
}
```

这种嵌套结构有助于模块化开发和维护。

---

## 🎯 六、如何选择组件类型？

| 场景 | 推荐组件类型 |
|------|----------------|
| 展示型组件（无状态 UI） | ✅ 函数式组件 |
| 需要管理内部状态 | ✅ 函数式组件 + `useState` |
| 需要生命周期控制 | ✅ 函数式组件 + `useEffect` |
| 大型项目、历史代码 | ⚠️ 类式组件 |
| 高阶组件（HOC）、封装逻辑 | ✅ 函数式组件 |

---


## 函数组件为什么能“捕获”，类组件为什么“不捕获”？如何在类组件里实现同样效果
函数组件可以捕获render()内部的状态(也就是陈旧闭包)，这是其与类组件最大的不同点。
且函数组件更契合react的设计理念，即一个函数(吃进数据，吐出UI的函数)。

下面把概念、人话类比、底层原因与可操作示例一次讲清：

1) 名词人话
- 捕获（closure capture）：函数在定义时把当次渲染中的变量值“记下来”。之后即使变量变了，这个函数里读到的还是当时那份快照。
- 实例读取（instance read）：类组件的方法通过 `this.state/this.props` 读取“当前值”，不依赖定义时的快照。

2) 底层原因（Fiber + 渲染模型）
- 函数组件：每次渲染就是一次“纯函数执行”，当次渲染里创建的回调（事件/异步）会闭包住当次的 props/state 值。下一次渲染会重新创建一套新的回调，旧回调依然指向旧快照，这就产生“陈旧闭包”。
- 类组件：组件实例贯穿整个生命周期，方法一般是实例方法（或在构造器里绑定）。调用这些方法时，读取的是 `this` 上“当前的 state/props”（React 在每次 render 前把新 props 赋给实例）。因此它不读取“定义当时的快照”，而是读“此刻的实例值”。

3) 为什么“改 this”不会触发渲染、也不会改 props
- 触发渲染只有两条路：父组件传入了新 props，或本组件调用 `setState/forceUpdate`（函数组件对应 setState）。
- `this` 是普通 JS 对象；你给 `this.xxx = ...` 并不会告诉 React 要重渲染。
- `this.props` 由 React 赋值且视为只读输入；即便你硬改也只是破坏一致性，React 不会据此重渲染。

4) 陈旧闭包示例（函数组件）
```tsx
function Demo() {
  const [count, setCount] = React.useState(0)
  const alertLater = () => {
    setTimeout(() => {
      alert('count 快照=' + count) // 读到“定义 alertLater 那次渲染”的 count
    }, 1000)
  }
  return <button onClick={() => { setCount(c=>c+1); alertLater() }}>+1 & 提示</button>
}
```

避免办法：
```tsx
function DemoSafe() {
  const [count, setCount] = React.useState(0)
  const latest = React.useRef(count)
  React.useEffect(() => { latest.current = count }, [count])
  const alertLater = () => setTimeout(() => alert('最新=' + latest.current), 1000)
  return <button onClick={() => { setCount(c=>c+1); alertLater() }}>+1 & 提示</button>
}
```

5) 类组件“不捕获”的对照
```tsx
class DemoClass extends React.Component<{}, {count:number}> {
  state = { count: 0 }
  alertLater = () => {
    setTimeout(() => {
      alert('当前=' + this.state.count) // 总是读到“此刻实例上的最新值”
    }, 1000)
  }
  render() {
    return <button onClick={() => { this.setState(s=>({count:s.count+1})); this.alertLater() }}>+1 & 提示</button>
  }
}
```

6) 如何让“类组件也能捕获定义时的值”
- 思路 A：在 render 中临时创建一个闭包函数，它会捕获当次渲染的局部变量。
```tsx
class CaptureInClass extends React.Component<{}, {count:number}> {
  state = { count: 0 }
  render() {
    const snapshot = this.state.count // 当次渲染的快照
    const alertSnapshot = () => alert('快照=' + snapshot) // 捕获快照
    return (
      <div>
        <button onClick={() => this.setState(s=>({count:s.count+1}))}>+1</button>
        <button onClick={alertSnapshot}>提示快照</button>
      </div>
    )
  }
}
```
- 思路 B：在实例上存一份“当时的副本”，手动控制何时更新。
```tsx
class ManualSnapshot extends React.Component<{}, {count:number}> {
  state = { count: 0 }
  private captured: number | null = null
  captureNow = () => { this.captured = this.state.count }
  alertCaptured = () => alert('captured=' + this.captured)
  render() {
    return (
      <div>
        <button onClick={() => this.setState(s=>({count:s.count+1}))}>+1</button>
        <button onClick={this.captureNow}>捕获当前</button>
        <button onClick={this.alertCaptured}>提示捕获值</button>
      </div>
    )
  }
}
```

7) 何时选哪种模式
- 需要“读当时的值”：选择“闭包捕获”（函数组件天然如此；类组件用在 render 内定义回调的方式）。
- 需要“读此刻的最新值”：类组件默认方式；函数组件用 `ref` 或函数式更新规避陈旧闭包。

8) 一句话总结（底层一致性）
- 函数组件回调 = 渲染产物，因此天然捕获“那次渲染的 props/state”。
- 类组件回调 = 实例方法，读取的是实例上“当前的 props/state”。
- React 只因“状态队列变更或父传参变更”而渲染；改 `this` 并不会触发渲染，也不会改变 props 的来源。


### 🔎 补充一：函数组件的“陈旧闭包（stale closure）”完整指南

陈旧闭包 = 回调里读到的还是“定义回调那一次渲染的快照”，与“此刻最新状态/参数”不一致。

- 根因：函数组件每次渲染都会生成新的回调与新的状态快照；旧回调继续存活在异步/监听器/定时器里。
- 常见触发点：
  - setTimeout/setInterval/requestAnimationFrame 内访问旧 state/props。
  - Promise.then/async-await 完成后继续使用旧快照。
  - DOM/Window/WS 监听器（addEventListener、WebSocket.onmessage）用到了定义时的旧变量。
  - useEffect 的依赖数组写错（少写依赖）导致 effect 内使用的值与预期不一致。
  - React 18 开发阶段 StrictMode 的“装载→卸载→再装载”放大了重复订阅/旧闭包问题。

典型误用示例（每秒 +1 却永远只加到 1 次）：

```tsx
function Ticker() {
  const [count, setCount] = React.useState(0);
  React.useEffect(() => {
    const id = setInterval(() => {
      // 错：闭包住了第一次渲染的 count
      setCount(count + 1);
    }, 1000);
    return () => clearInterval(id);
  }, []); // 空依赖导致闭包永远指向初始 count
  return <div>{count}</div>;
}
```

推荐修复手段（按优先级）：

- 函数式更新：当新状态只依赖“上一次状态”时，使用 `setState(prev => next)`，不再依赖闭包中的旧值。

```tsx
setCount(prev => prev + 1);
```

- useRef 镜像“最新值”：当回调需要“此刻的最新值”（而非上一次）时，用 ref 同步。

```tsx
function SafeTicker() {
  const [count, setCount] = React.useState(0);
  const latest = React.useRef(count);
  React.useEffect(() => { latest.current = count; }, [count]);
  React.useEffect(() => {
    const id = setInterval(() => {
      setCount(latest.current + 1); // 或者 setCount(p => p + 1)
    }, 1000);
    return () => clearInterval(id);
  }, []);
  return <div>{count}</div>;
}
```

- 依赖驱动的订阅：监听器若确实要“跟着依赖变化而重建”，请把依赖写进 `useEffect`，或改为“稳定回调 + ref 读取最新值”。

```tsx
// A. 重建监听（依赖变化则卸载/重建）
useEffect(() => {
  function onScroll() {
    // 使用最新的 threshold
  }
  window.addEventListener('scroll', onScroll);
  return () => window.removeEventListener('scroll', onScroll);
}, [threshold]);

// B. 稳定监听 + 读取最新值（不重建监听，避免抖动）
const latestThreshold = useRef(threshold);
useEffect(() => { latestThreshold.current = threshold; }, [threshold]);
useEffect(() => {
  function onScroll() {
    if (scrollY > latestThreshold.current) { /* ... */ }
  }
  window.addEventListener('scroll', onScroll);
  return () => window.removeEventListener('scroll', onScroll);
}, []);
```

快速决策：
- 只依赖“上一次状态”→ 用函数式更新。
- 需要“此刻最新值”→ 用 ref 镜像再读取。
- 需要“当时的历史快照”→ 刻意利用闭包（或在类组件里在 render 内定义回调）。

与事件总线配合提示：
- 订阅回调若需读最新筛选条件/用户态等，使用 `ref` 获取最新数据；否则会广播后却应用旧条件。
- 如需取消订阅，务必保证 handler 引用稳定（函数组件用 `useRef` 保存，或见下文类组件做法）。


### 🔧 补充二：类组件的 this 丢失与绑定指南

本质：把实例方法“当作裸函数”传递时，调用方并不会自动把 `this` 绑定到组件实例，导致 `this === undefined` 或指向错误对象。

常见踩坑：
- 直接作为回调传递：`onClick={this.handleClick}`（若 `handleClick` 非箭头函数且未绑定）。
- 解构再传：`const { handleClick } = this; <Btn onClick={handleClick} />`。
- 传给原生/第三方 API：`setTimeout(this.handleClick, 0)`、`emitter.on('x', this.handleClick)`。
- 频繁 `.bind(this)`：`onClick={this.handleClick.bind(this)}` 导致每次渲染新函数，难以 `off`，也影响性能。

可靠修复方案：
1) 构造器绑定（传统、性能稳定）

```tsx
class Demo extends React.Component {
  constructor(props) {
    super(props);
    this.handleClick = this.handleClick.bind(this);
  }
  handleClick() {
    this.setState(s => ({ n: (s.n ?? 0) + 1 }));
  }
  render() { return <button onClick={this.handleClick}>+1</button>; }
}
```

2) 类字段箭头函数（更简洁，this 词法绑定）

```tsx
class Demo extends React.Component {
  state = { n: 0 };
  handleClick = () => { this.setState(s => ({ n: s.n + 1 })); };
  render() { return <button onClick={this.handleClick}>+1</button>; }
}
```

3) 内联包装调用（简单但每次渲染创造新函数，不宜大量使用）

```tsx
render() { return <button onClick={() => this.handleClick()}>+1</button>; }
```

与事件总线/订阅配合的关键点：
- 取消订阅需要“同一个函数引用”。若你使用 `this.handle = this.handle.bind(this)`，请把绑定后的引用保存为实例字段，并用它订阅和取消：

```tsx
class Notifier extends React.Component {
  constructor(props) {
    super(props);
    this.onLogin = this.onLogin.bind(this); // 保存稳定引用
  }
  onLogin(p) { console.log('login', p.userId); }
  componentDidMount() { bus.on('user:login', this.onLogin); }
  componentWillUnmount() { bus.off('user:login', this.onLogin); }
  render() { return null; }
}
```

TypeScript 额外提示：
- 类字段箭头函数最少样板、类型推断更好；构造器绑定也完全可行。
- 避免在 render 中 `.bind(this)`，否则 `off` 失败且易导致子树重复渲染。

一句话小结：
- 函数组件要么用“函数式更新”，要么用“ref 读最新”；
- 类组件要么“构造器绑定”，要么“类字段箭头”，并保持处理器引用稳定以便取消订阅。



# ✅ 第三点：组件通信方式详解（props / state）

在 React 中，**组件之间的数据流动是单向的**。父组件通过 `props` 向子组件传递数据，而子组件可以通过回调函数将数据“反馈”给父组件。同时，组件内部使用 [state] 来管理自身的状态变化。

---

## 🧩 一、props：父子组件通信的基础

### 🔹 基本概念

`props` 是 React 组件中用于接收外部传入数据的机制。它是一个只读对象，不能直接修改。

- 父组件通过属性传递数据给子组件。
- 子组件通过函数参数或类组件中的 `this.props` 接收这些数据。

### 🔸 函数式组件中使用 props

```tsx
function Welcome(props) {
  return <h1>Hello, {props.name}</h1>;
}
```

或者使用解构：

```tsx
function Welcome({ name }) {
  return <h1>Hello, {name}</h1>;
}
```

### 🔸 类式组件中使用 props

```tsx
class Welcome extends React.Component {
  render() {
    return <h1>Hello, {this.props.name}</h1>;
  }
}
```

### 🔹 使用方式

```tsx
<Welcome name="Alice" />
```

你也可以传递任意类型的数据：

```tsx
<UserProfile name="Bob" age={25} isActive={true} tags={['react', 'js']} />
```

---

## 🔄 二、props 的深入理解（与 Vue/React Native 对比）

| 特性 | React 函数式组件 | React 类组件 | Vue 组件 |
|------|------------------|--------------|----------|
| 接收 props 方式 | 函数参数或解构 | `this.props` | `props` 选项 |
| 默认值设置 | `Component.defaultProps = {}` 或 `defaultProps`（不推荐） | `static defaultProps = {}` | `props: { name: { type: String, default: 'Guest' } }` |
| 类型校验 | PropTypes 库或 TypeScript 接口 | PropTypes 或 TypeScript | `props` 中使用 [type], `required`, `default` |
| 传递方式 | `<ChildComponent prop={value} />` | 同上 | `<ChildComponent :prop="value" />` |

---

## 🧠 三、state：组件内部的状态管理

[state] 变化时，React 会自动重新渲染组件。
注意: 在 React 里触发渲染的原因远不止“本组件的 useState/setState”。

**即navigate本身更新也是一次状态变化，在 React Router 中，navigate 会更新路由的 location 状态（这是 Router 的内部状态/Context），一旦 location 变了，路由树会整体重渲染，**

### 🔸 函数式组件中使用 state —— `useState` Hook

```tsx
import React, { useState } from 'react';

function Counter() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <p>当前计数: {count}</p>
      <button onClick={() => setCount(count + 1)}>增加</button>
    </div>
  );
}
```

- `useState` 返回一个数组：当前状态值 + 更新函数。
- `setCount` 是唯一能更新 `count` 的方式，不能直接赋值。

**通过set方法更改状态**
1. 函数式更改
```jsx
setSceneMap(prevSceneMap => {
  // 基于 prevSceneMap（当前最新值）计算新状态
  const updatedSceneMap = { /* ... */ };
  return updatedSceneMap;
});
```
这样更改可以使非本方法调用状态时总是能调用最新状态，一般用于useEffect能够获取到最新状态时

2. 直接更改
```jsx
setSceneMap(updatedMap);
```
这样更改**不会**使非本方法调用状态时总是能调用最新状态，一般用于useState第一次获取，或者没有useEffect调用时

### 🔸 类式组件中使用 state —— 构造函数初始化

```tsx
class Counter extends React.Component {
  constructor(props) {
    super(props);
    this.state = {
      count: 0
    };
  }

  increment = () => {
    this.setState({
      count: this.state.count + 1
    });
  };

  render() {
    return (
      <div>
        <p>当前计数: {this.state.count}</p>
        <button onClick={this.increment}>增加</button>
      </div>
    );
  }
}
```

- `setState()` 是更新状态的唯一推荐方式。
- `setState()` 是异步操作，不能立即获取更新后的值。

---

## 🔄 四、props vs state

| 对比项 | props | state |
|--------|-------|--------|
| 来源 | 父组件传递 | 组件自身维护 |
| 是否可变 | 不可变（只读） | 可变 |
| 初始化 | 父组件决定初始值 | 组件内定义默认值 |
| 更新方式 | 父组件重新传参 | 调用 `setState()` 或 `useState` 的更新函数 |
| 使用场景 | 配置、数据传递 | 内部状态、UI 交互响应 |

---

## 📦 五、父子组件通信（props + 回调函数）

### 🔹 子组件 → 父组件通信

子组件无法直接修改 props，但可以调用从父组件传来的回调函数，实现反向通信。

#### 示例：点击按钮通知父组件

```tsx
// 父组件
function ParentComponent() {
  const handleNotify = (message) => {
    console.log('来自子组件的消息:', message);
  };

  return <ChildComponent onAction={handleNotify} />;
}

// 子组件
function ChildComponent({ onAction }) {
  return (
    <button onClick={() => onAction('Hello from child')}>
      发送消息给父组件
    </button>
  );
}
```

---

## 🧱 六、跨层级组件通信方案

在 React 中，如果组件嵌套较深，逐层传递 `props` 会变得繁琐。为此，React 提供了多种解决方案：

### 🔸 1. Context API（官方原生支持）

适用于全局共享数据（如主题、用户信息等）。

```tsx
const ThemeContext = React.createContext('light');

// Provider 提供值
function App() {
  return (
    <ThemeContext.Provider value="dark">
      <Toolbar />
    </ThemeContext.Provider>
  );
}

// Consumer 消费值
function Toolbar() {
  const theme = useContext(ThemeContext);
  return <Button theme={theme}>切换主题</Button>;
}
```

- `useContext` 是函数组件中消费上下文的推荐方式。
- 类组件可通过 `static contextType` 或 `<MyContext.Consumer>` 获取上下文。

### 🔸 2. Redux / Zustand（状态管理库）

适用于大型项目或多个组件需要共享状态的情况。

```bash
npm install @reduxjs/toolkit react-redux
```

```tsx
// store.js
import { configureStore } from '@reduxjs/toolkit';
const store = configureStore({ reducer: rootReducer });

// App.js
import { Provider } from 'react-redux';
<Provider store={store}>
  <App />
</Provider>;

// 组件中使用
import { useSelector, useDispatch } from 'react-redux';
```

- `useSelector` 获取状态
- `useDispatch` 派发 action 更新状态

### 🔸 3. 自定义 Hook（封装逻辑复用）

```tsx
function useCounter(initialValue = 0) {
  const [count, setCount] = useState(initialValue);
  const increment = () => setCount(prev => prev + 1);
  return { count, increment };
}
```

然后在任意组件中使用：

```tsx
function Counter() {
  const { count, increment } = useCounter();
  return (
    <div>
      <p>计数器: {count}</p>
      <button onClick={increment}>+1</button>
    </div>
  );
}
```

### 🔸 4. 事件总线（EventBus）

EventBus 是一种“发布-订阅（Pub/Sub）”模式：组件之间通过事件名称进行解耦通信。优点是无需父子关系即可通信，缺点是容易形成“全局隐形依赖”，调试与可维护性较差。建议用于“瞬时事件”（toast、modal、日志、埋点）而非“长期可见状态”。

#### 适用场景
- 广播型一次性事件：如全局提示、打开对话框、快捷键触发等。
- 解耦跨层组件：不在同一树/同一路由下的组件短暂通信。

不适合：全局持久状态（用户信息、权限、主题等）——更推荐 Context/状态库（Zustand/Redux）。

---

## A) 极简 TypeScript 实现（类型安全）

```ts
// event-bus.ts（示例）
export type Handler<T> = (payload: T) => void;

export function createEventBus<Events extends Record<string, any>>() {
  const map = new Map<keyof Events, Set<Function>>();

  return {
    on<K extends keyof Events>(type: K, handler: Handler<Events[K]>) {
      let set = map.get(type);
      if (!set) { set = new Set(); map.set(type, set); }
      set.add(handler);
      return () => this.off(type, handler); // 便于一键取消
    },
    once<K extends keyof Events>(type: K, handler: Handler<Events[K]>) {
      const off = this.on(type, (p: Events[K]) => { off(); handler(p); });
      return off;
    },
    off<K extends keyof Events>(type: K, handler: Handler<Events[K]>) {
      const set = map.get(type);
      if (set) set.delete(handler);
    },
    emit<K extends keyof Events>(type: K, payload: Events[K]) {
      const set = map.get(type);
      if (set) for (const h of Array.from(set)) (h as Handler<Events[K]>)(payload);
    },
    clear(type?: keyof Events) {
      if (type) map.delete(type); else map.clear();
    },
  };
}

// 定义全局事件字典（建议集中维护并命名空间化）
export type AppEvents = {
  'toast:show': { text: string; kind?: 'info' | 'success' | 'error' };
  'modal:open': { id: string; data?: unknown };
  'user:login': { userId: string };
};

// 单例总线（浏览器端注意避免 SSR 污染，SSR 请做到“每请求一份”）
export const bus = createEventBus<AppEvents>();
```

可替代实现：使用社区轻量库 mitt（2kb 左右）。原则相同，但上面写法更易做“强类型约束”。

---

## B) 在函数式组件中使用

订阅需在副作用中完成，并在清理时取消订阅；避免 StrictMode 双挂载导致重复订阅。

```tsx
import React from 'react';
import { bus } from './event-bus';

export function SaveButton() {
  const handleClick = () => {
    // 业务完成后发一个“显示提示”的事件
    bus.emit('toast:show', { text: '已保存', kind: 'success' });
  };
  return <button onClick={handleClick}>保存</button>;
}

export function GlobalToast() {
  const [msg, setMsg] = React.useState<string | null>(null);

  React.useEffect(() => {
    const off = bus.on('toast:show', (p) => {
      setMsg(p.text);
      // 实际项目中可触发 UI 动画/自动消失等
      setTimeout(() => setMsg(null), 2000);
    });
    return () => off(); // 确保清理，避免内存泄漏/多重订阅
  }, []);

  return msg ? <div className="toast">{msg}</div> : null;
}
```

封装成 Hook，复用更方便：

```ts
// useEventBus.ts
import { useEffect } from 'react';
import { bus, AppEvents } from './event-bus';

export function useEventBus<K extends keyof AppEvents>(type: K, handler: (p: AppEvents[K]) => void) {
  useEffect(() => {
    const off = bus.on(type, handler);
    return () => off();
  }, [type, handler]);
}
```

---

## C) 在类式组件中使用

在挂载时订阅，在卸载时取消；处理函数保存为实例字段以保持引用一致。

```tsx
import React from 'react';
import { bus } from './event-bus';

export class Notifier extends React.Component {
  private onLogin = (p: { userId: string }) => {
    console.log('用户已登录：', p.userId);
  };

  componentDidMount(): void {
    bus.on('user:login', this.onLogin);
  }
  componentWillUnmount(): void {
    bus.off('user:login', this.onLogin);
  }
  render() { return null; }
}
```

---

## D) 与其他方案的对比（类比）

| 方案 | 适用场景 | 优点 | 风险/不足 |
|------|----------|------|-----------|
| props/回调 | 父子/邻近组件 | 明确可追踪，类型直观 | 多层传递繁琐 |
| Context | 跨层共享“值” | 官方内置，心智负担低 | value 变动引发大范围重渲染；不含选择器 |
| 状态库（Zustand/Redux） | 全局可见且可回放/选择的状态 | 可选片订阅、可调试 | 学习/接入成本略高 |
| EventBus | 瞬时广播事件（toast、modal、快捷键） | 解耦、简单、零样板 | 全局耦合、难追踪、无状态回放，易滥用 |

经验法则：
- “数据要可见且可推导”用状态库/Context；“瞬时动作/通知”用 EventBus。
- 复杂产品尽量把“状态”留给状态库，把“事件”交给事件总线（Two-track）。

---

## E) 实战注意事项（最佳实践）

- 命名空间化事件名：如 `toast:show`、`modal:open`，便于分类管理。
- 总线单例与 SSR：浏览器端可以全局单例；SSR 请为每个请求创建独立实例避免跨请求串扰。
- 清理订阅：函数式组件用 `useEffect` 返回清理；类组件在 `componentWillUnmount` 清理。
- 避免持久状态：总线不保存历史，不要用它承载“可见状态”。
- 类型约束：集中维护 `AppEvents`，让 `emit/on` 都有静态类型检查。
- 严格模式兼容：React 18 开发模式会“装载→卸载→再装载”，确保订阅逻辑幂等并有对称清理。

---

小结：EventBus 适合“跨层的瞬时行为广播”。当你需要的是“可观察、可回放、可部分订阅”的数据，优先使用 Context/状态库；当你需要的是“告诉谁都行，现在立刻做某件事”，EventBus 是更轻的工具。

### F) 最小演示：emit 之后如何“看到变化”？

下面用“计数器自增”的例子直观展示 emit 触发后的可见变化（一个组件发事件，另一个组件订阅后 setState，从而引发重新渲染）。

补充一个事件类型：

```ts
// event-bus.ts（在 AppEvents 上补充一个事件）
export type AppEvents = {
  'toast:show': { text: string; kind?: 'info' | 'success' | 'error' };
  'modal:open': { id: string; data?: unknown };
  'user:login': { userId: string };
  'counter:inc': { step?: number }; // 新增：计数器自增
};
```

函数式组件版本：

```tsx
import React from 'react';
import { bus } from './event-bus';
import { useEventBus } from './useEventBus';

export function CounterPanel() {
  const [count, setCount] = React.useState(0);

  // 订阅“自增”事件：收到后更新本地 state，引发重新渲染
  useEventBus('counter:inc', ({ step = 1 }) => setCount(c => c + step));

  return (
    <div>
      <p>计数：{count}</p>
      <button onClick={() => bus.emit('counter:inc', { step: 1 })}>+1（通过事件）</button>
      <button onClick={() => bus.emit('counter:inc', { step: 5 })}>+5（通过事件）</button>
    </div>
  );
}
```

类式组件版本：

```tsx
import React from 'react';
import { bus } from './event-bus';

export class CounterPanelClass extends React.Component<{}, { count: number }> {
  state = { count: 0 };

  private onInc = ({ step = 1 }: { step?: number }) => {
    this.setState(s => ({ count: s.count + step }));
  };

  componentDidMount(): void {
    bus.on('counter:inc', this.onInc);
  }
  componentWillUnmount(): void {
    bus.off('counter:inc', this.onInc);
  }

  render() {
    return (
      <div>
        <p>计数：{this.state.count}</p>
        <button onClick={() => bus.emit('counter:inc', { step: 2 })}>+2（通过事件）</button>
      </div>
    );
  }
}
```

事件流时序（通俗版）：
- 点击按钮 → 调用 `bus.emit('counter:inc', { step })`（发送广播，带上数据）。
- 已经通过 `on` 或 `useEventBus` 订阅该事件的组件会收到 payload，并在 handler 中调用 `setState`/`setCount`。
- 状态更新触发 React 重新渲染，于是你“看到了数字变化”。



---

## 📊 七、组件通信方式对比表

| 通信方式 | 适用场景 | 是否推荐 |
|----------|-----------|------------|
| props | 简单父子通信 | ✅ 推荐 |
| 回调函数 | 子组件 → 父组件 | ✅ 推荐 |
| Context API | 跨层级共享数据（如主题、语言） | ✅ 推荐用于中等复杂度 |
| Redux / Zustand | 多组件共享状态、全局状态管理 | ✅ 推荐用于大型项目 |
| 自定义 Hook | 封装可复用逻辑 | ✅ 推荐用于逻辑复用 |
| 事件总线（EventBus） | 非父子组件间通信 | ⚠️ 不推荐（易造成混乱） |

---

# ✅ 第四点：React 生命周期与 useEffect 详解

在 React 中，**组件的生命周期指的是组件从创建、更新到销毁的整个过程**。React 提供了生命周期方法（类组件）和 Hook（函数式组件）来监听这些阶段，并执行副作用操作。

**注意**
由于js存在异步问题，如果在异步操作没有完成之前更新依赖状态，会导致浏览器直接卡死!!!
在使用useEffect时也是如此，副作用不能更改依赖项！！！
如果需要更改，则需要额外定义一个用于表识初始化状态的变量。

---

## 🧩 一、类式组件的生命周期方法

类式组件有三个主要的生命周期阶段：

| 阶段 | 方法 | 触发时机 |
|------|------|----------|
| 挂载阶段 | [constructor()] | 组件初始化时调用 |
|          | [render()]    | 渲染 UI |
|          | `componentDidMount()` | 组件挂载完成后调用（适合发起网络请求） |
| 更新阶段 | `shouldComponentUpdate()` | 控制是否重新渲染 |
|          | [render()]              | 重新渲染 UI |
|          | `componentDidUpdate()`  | 组件更新后调用 |
| 卸载阶段 | `componentWillUnmount()` | 组件即将卸载时调用（适合清理副作用） |

### 🔹 示例：使用生命周期获取数据

```tsx
class UserProfile extends React.Component {
  constructor(props) {
    super(props);
    this.state = {
      user: null,
      loading: true
    };
  }

  componentDidMount() {
    fetch(`https://api.example.com/users/${this.props.userId}`)
      .then(res => res.json())
      .then(data => {
        this.setState({ user: data, loading: false });
      });
  }

  componentDidUpdate(prevProps) {
    if (prevProps.userId !== this.props.userId) {
      this.setState({ loading: true });
      fetch(`https://api.example.com/users/${this.props.userId}`)
        .then(res => res.json())
        .then(data => {
          this.setState({ user: data, loading: false });
        });
    }
  }

  componentWillUnmount() {
    // 清理异步任务或事件监听器
    console.log('组件即将卸载');
  }

  render() {
    const { loading, user } = this.state;
    return (
      <div>
        {loading ? '加载中...' : <p>用户名：{user.name}</p>}
      </div>
    );
  }
}
```

---

## 🔄 二、函数式组件与 `useEffect` Hook

在函数式组件中，没有类组件那样的生命周期方法，取而代之的是 **`useEffect` Hook**，它可以模拟所有生命周期行为。

### 🔹 基本语法

```tsx
import React, { useEffect } from 'react';

function ExampleComponent({ userId }) {
  useEffect(() => {
    // 这里可以执行副作用（如 API 请求）
    console.log('组件首次渲染');

    return () => {
      // 可选的清理逻辑（相当于 componentWillUnmount）
      console.log('组件将要卸载');
    };
  }, []); // 空数组表示只在挂载和卸载时触发
}
```

### 🔹 模拟不同生命周期阶段

| 类组件生命周期 | 函数组件 Hook 实现 |
|----------------|--------------------|
| `componentDidMount` | `useEffect(() => {}, [])` |
| `componentDidUpdate` | `useEffect(() => {}, [依赖项])` |
| `componentWillUnmount` | `useEffect(() => () => {}, [])` |

### 🔸 示例：使用 `useEffect` 获取用户信息

```tsx
import React, { useState, useEffect } from 'react';

function UserProfile({ userId }) {
  const [user, setUser] = useState(null);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    let isMounted = true;

    setLoading(true);
    fetch(`https://api.example.com/users/${userId}`)
      .then(res => res.json())
      .then(data => {
        if (isMounted) {
          setUser(data);
          setLoading(false);
        }
      });

    return () => {
      isMounted = false; // 清理副作用，防止内存泄漏
    };
  }, [userId]); // 当 userId 改变时重新执行

  return (
    <div>
      {loading ? '加载中...' : <p>用户名：{user.name}</p>}
    </div>
  );
}
```

---

## 🔄 三、useEffect 的执行时机

| 执行时机 | 描述 |
|-----------|--------|
| 首次渲染 | 在组件挂载后执行一次（如果依赖项为空数组） |
| 依赖变化 | 当指定的依赖项发生变化时重新执行 |
| 每次渲染 | 如果不提供依赖项数组，则每次组件重新渲染都会执行 |
| 清理副作用 | 返回的函数会在下一次 effect 执行前或组件卸载时调用 |

---

## 🧠 四、useEffect vs 类组件生命周期对比表

| 类组件生命周期方法 | 函数组件 Hook 实现 | 说明 |
|--------------------|---------------------|------|
| `componentDidMount` | `useEffect(() => {}, [])` | 只在组件首次挂载后执行 |
| `componentDidUpdate` | `useEffect(() => {}, [依赖项])` | 当依赖项变化时执行 |
| `componentWillUnmount` | `useEffect(() => () => {}, [])` | 返回函数在卸载时执行 |
| 多个副作用 | 多个 `useEffect` 调用 | 可以拆分多个副作用逻辑，互不影响 |

---

## 💡 五、useEffect 的注意事项

| 注意事项 | 说明 |
|----------|--------|
| 不要忘记清理副作用 | 如定时器、事件监听器、未完成的网络请求等 |
| 使用依赖项控制执行频率 | 依赖项为 `[]` 表示只在挂载/卸载时执行；不传依赖项则每次渲染都执行 |
| 异步操作需注意内存泄漏 | 在组件卸载时取消未完成的请求（例如设置标志位 `isMounted = false`） |
| 不要直接依赖 state 更新 | 可使用函数式更新或 `useRef` 来保持最新值 |

---

## 📦 六、进阶技巧：使用 `useRef` 保存状态

有时候你希望在 `useEffect` 中访问最新的 props 或 state，但又不想让它成为依赖项，可以使用 `useRef`：
`useRef` 可以保持值的稳定性，且不会引起重新渲染，避免死循环。

```tsx
import React, { useEffect, useRef } from 'react';

function Timer({ count }) {
  const countRef = useRef(count);

  useEffect(() => {
    countRef.current = count; // 同步 ref 值
    const timer = setInterval(() => {
      console.log('当前计数:', countRef.current); // 总是拿到最新值
    }, 1000);

    return () => clearInterval(timer);
  }, []);

  return <p>计时器运行中...</p>;
}
```

---

## 🧱 七、useEffect 的替代方案（性能优化）

除了 `useEffect`，还可以结合以下 Hook 实现更精细的控制：

| Hook | 用途 |
|------|------|
| `useMemo` | 记忆化计算结果，避免重复计算,用于计算一些需要响应式作为基底的变量 |
| `useCallback` | 记忆化回调函数，避免不必要的子组件重渲染 |
| `useLayoutEffect` | 在 DOM 更新后同步执行副作用（适用于需要立即读取 DOM 的场景） |

---

## 📊 八、useEffect vs 类组件生命周期 对比表

| 类组件生命周期 | 函数组件 Hook 实现 | 场景 |
|----------------|---------------------|------|
| 初始化 | `useEffect(() => {}, [])` | 组件首次渲染后执行 |
| 更新 | `useEffect(() => {}, [依赖项])` | 依赖项变化时执行 |
| 销毁 | `useEffect(() => () => {}, [])` | 组件卸载时执行清理 |
| 多个副作用 | 多个 `useEffect` 调用 | 拆分逻辑，提升可维护性 |

---

## ✅ 九、最佳实践总结

| 场景 | 推荐方式 |
|------|-------------|
| 初次加载数据 | `useEffect(() => {}, [])` |
| 监听 props 变化并更新状态 | `useEffect(() => {}, [props])` |
| 清理副作用（如定时器、订阅） | 返回一个清理函数 |
| 避免频繁执行副作用 | 设置合理的依赖项数组 |
| 依赖外部变量但不希望触发副作用 | 使用 `useRef` 存储变量 |
| 复杂副作用管理 | 结合 `useReducer` + `useEffect` |

---

# ✅ 第五点：React Query 状态管理详解（异步数据管理利器）

在现代 React 开发中，**状态管理不仅是组件内部的数据流动问题，更涉及网络请求、缓存策略、错误处理等复杂场景**。`React Query` 是一个专为异步数据管理设计的库，它能帮助我们高效地获取、缓存、同步和更新服务器端数据。

---

## 🧩 一、什么是 React Query？

React Query 是一个 **轻量级的异步状态管理库**，专注于处理与远程数据交互相关的操作。它不取代 Redux 或 Zustand 这类全局状态管理工具，而是专门用于：

- 数据获取（GET）
- 数据变更（POST/PUT/PATCH）
- 缓存管理
- 自动刷新
- 错误重试
- 分页加载
- 查询去重

它适用于任何前端框架（React、Vue、Angular 等），但在 React 中集成最为流畅。

---

## 🔍 二、核心概念与 API

### 1. `useQuery` —— 获取数据（GET 请求）

```tsx
import { useQuery } from 'react-query';

function UserProfile({ userId }) {
  const { isLoading, error, data } = useQuery(['user', userId], () =>
    fetch(`/api/users/${userId}`).then(res => res.json())
  );

  if (isLoading) return '加载中...';
  if (error) return '发生错误: ' + error.message;

  return <div>用户名：{data.name}</div>;
}
```

#### ✅ 特性：

| 特性 | 描述 |
|------|------|
| 唯一标识符 | 使用数组形式的 `queryKey` 标识查询（如 `['user', userId]`） |
| 自动缓存 | 默认缓存结果，避免重复请求 |
| 后台刷新 | 页面重新获得焦点时自动刷新数据 |
| 错误重试 | 默认失败后重试 3 次 |

---

### 2. `useMutation` —— 修改数据（POST / PUT / DELETE）

```tsx
import { useMutation } from 'react-query';

function UpdateButton() {
  const mutation = useMutation(data =>
    fetch('/api/update-profile', {
      method: 'POST',
      body: JSON.stringify(data),
    }).then(res => res.json())
  );

  const handleUpdate = () => {
    mutation.mutate({ name: 'Alice' });
  };

  return (
    <div>
      <button onClick={handleUpdate}>更新资料</button>
      {mutation.isLoading ? '提交中...' : null}
      {mutation.error ? '出错了！' : null}
      {mutation.isSuccess ? '更新成功！' : null}
    </div>
  );
}
```

#### ✅ 特性：

| 特性 | 描述 |
|------|------|
| 支持乐观更新 | 可先更新 UI 再执行网络请求 |
| 错误恢复 | 可配置重试逻辑或回滚机制 |
| 返回对象属性 | `mutate`, `isLoading`, `isError`, `isSuccess`, `error`, `data` |

##### **当通过PUT方法更新数据时，注意，如果没有更新react中定义的state，则不会更新UI，所以在更新数据时，请确保更新了state。**

---

### 3. `QueryClient` —— 全局查询控制器

```tsx
import { QueryClient, QueryClientProvider } from 'react-query';

const queryClient = new QueryClient();

function App() {
  return (
    <QueryClientProvider client={queryClient}>
      <UserProfile userId="1" />
    </QueryClientProvider>
  );
}
```

#### ✅ 功能：

| 功能 | 描述 |
|------|------|
| 缓存统一管理 | 所有查询共享同一个缓存实例 |
| 提供上下文 | `<QueryClientProvider>` 注入到根组件中 |
| 手动操作缓存 | 如 `queryClient.invalidateQueries()`、`queryClient.setQueryData()` |

---

### 4. `useQueryClient` —— 在组件中访问 `QueryClient`

```tsx
import { useQueryClient } from 'react-query';

function RefreshButton() {
  const queryClient = useQueryClient();

  const refresh = () => {
    queryClient.invalidateQueries(['user', 1]);//强制重新查询
  };

  return <button onClick={refresh}>刷新用户信息</button>;
}
```

---

## 🔄 三、React Query vs 类似方案对比表

| 功能 | React Query | Redux | Axios + Local State | SWR |
|------|-------------|--------|----------------------|-----|
| 数据缓存 | ✅ 强大缓存机制 | ❌ 需手动实现 | ❌ 需手动实现 | ✅ 简单缓存 |
| 自动刷新 | ✅ 聚焦页面时刷新 | ❌ 无自动刷新机制 | ❌ 需手动触发 | ✅ 支持窗口聚焦刷新 |
| 错误重试 | ✅ 支持 | ❌ 需封装 | ❌ 需封装 | ✅ 支持 |
| 多组件共享请求 | ✅ 自动合并请求 | ✅ 需配合 store | ❌ 需额外处理 | ✅ 自动合并请求 |
| 分页支持 | ✅ 内置分页能力 | ❌ 需手动实现 | ❌ 需手动实现 | ⚠️ 支持有限 |
| 可观察性 | ✅ 响应式监听变化 | ✅ 可用 | ❌ 需要额外封装 | ✅ 支持 |
| 学习成本 | ⚠️ 中等（需理解 Hook） | ⚠️ 较高（Redux 流程复杂） | ✅ 简单 | ✅ 简单 |

---

## 📦 四、React Query 的三大核心优势

### ✅ 1. **缓存机制**

- React Query 会自动将请求结果缓存在内存中。
- 下次使用相同 `queryKey` 调用 `useQuery` 时，React Query 会立即返回缓存结果。
- 注意: queryKey不只是作为一个唯一标识符，而且也像useEffect一样，里面的参数会作为依赖项，一旦变化就会重新请求。
- 可设置缓存过期时间。

```ts
useQuery(['user', id], fetchUser, {
  staleTime: 1000 * 60 * 5, // 5分钟内视为新鲜数据
});
```

### ✅ 2. **后台刷新（Background Refetching）**

- 当组件卸载后再次挂载时，如果缓存数据已“过期”，React Query 会自动发起新请求。
- 用户感知不到延迟，体验更好。

### ✅ 3. **请求合并（Request Deduplication）**

- 多个组件同时调用 `useQuery(['user', 1])`，React Query 会只发送一次请求。
- 避免重复请求浪费资源。

---

## 🧱 五、React Query 的典型应用场景

| 场景 | 推荐方式 |
|------|-----------|
| 获取用户信息 | `useQuery(['user', id], fetchUser)` |
| 提交表单 | `useMutation(updateProfile)` |
| 刷新数据 | `queryClient.invalidateQueries(['user', id])` |
| 分页加载 | `useInfiniteQuery` |
| 多组件共享数据 | 全局 `QueryClient` 缓存 |
| 乐观更新 | `onMutate` + `onError` + `onSettled` |
| 错误重试 | `retry` 配置项 |
| 预加载下一页 | `fetchNextPage` + `hasMore` |

---

## 🧠 六、如何使用 React Query？

### 1. 安装

```bash
npm install react-query
# 或 yarn add react-query
```

### 2. 创建并注入 `QueryClient`

```tsx
import { QueryClient, QueryClientProvider } from 'react-query';

const queryClient = new QueryClient();

function App() {
  return (
    <QueryClientProvider client={queryClient}>
      <YourApp />
    </QueryClientProvider>
  );
}
```

### 3. 在组件中使用 `useQuery` 和 `useMutation`

```tsx
function UserList() {
  const { data } = useQuery('users', fetchUsers);

  return (
    <ul>
      {data?.map(user => (
        <li key={user.id}>{user.name}</li>
      ))}
    </ul>
  );
}
```

---

## 💡 七、React Query 的高级特性

### 1. **自动重试机制**

```ts
useQuery(['posts'], fetchPosts, {
  retry: 3, // 失败后重试最多 3 次
  retryDelay: attemptIndex => Math.min(1000 * 2 ** attemptIndex, 30000), // 指数退避
});
```

### 2. **乐观更新（Optimistic Updates）**

```ts
const updatePost = useMutation(
  (newPost) => axios.put(`/posts/${newPost.id}`, newPost),
  {
    onMutate: async (newPost) => {
      await queryClient.cancelQueries(['post', newPost.id]);

      const previousPost = queryClient.getQueryData(['post', newPost.id]);
      queryClient.setQueryData(['post', newPost.id], newPost);

      return { previousPost };
    },
    onError: (err, variables, context) => {
      queryClient.setQueryData(['post', variables.id], context.previousPost);
    }
  }
);
```

### 3. **无限滚动 & 分页支持**

```ts
const { data, fetchNextPage, hasNextPage } = useInfiniteQuery(
  ['projects'],
  ({ pageParam = 1 }) => fetch(`/api/projects?page=${pageParam}`),
  {
    getNextPageParam: (lastPage, allPages) => lastPage.nextPage,
  }
);
```

---

## 📊 八、React Query 的最佳实践建议

| 场景 | 推荐方式 |
|------|------------|
| 获取数据 | `useQuery` |
| 修改数据 | `useMutation` |
| 分页加载 | `useInfiniteQuery` |
| 主动刷新 | `queryClient.invalidateQueries(queryKey)` |
| 设置初始值 | `queryClient.setQueryData(queryKey, data)` |
| 乐观更新 | `onMutate` + `setQueryData` |
| 全局配置 | `QueryClient` 初始化配置 |

---

## 🎯 九、React Query 的常见配置选项

| 配置项 | 说明 |
|---------|--------|
| `staleTime` | 数据多久后被认为是“过期”的，默认是 0ms |
| `cacheTime` | 数据在缓存中保留的时间，默认是 5 分钟 |
| `refetchOnWindowFocus` | 页面重新聚焦是否刷新数据，默认 true |
| `enabled` | 是否启用该查询，默认 true，设为 false 可延迟加载 |
| `initialData` | 设置初始数据，避免首次渲染空白 |
| `select` | 对查询结果进行预处理后再返回给组件 |
| `keepPreviousData` | 分页切换时保持上一页数据 |

---

## ✅ 十、总结：为什么选择 React Query？

| 优势 | 描述 |
|------|------|
| 减少网络请求 | 自动合并多个相同请求 |
| 提升用户体验 | 后台刷新、本地缓存、快速响应 |
| 易于维护 | 不需要手动管理 loading/error/data 状态 |
| 支持 SSR | 与 Next.js 完美兼容 |
| 支持 TypeScript | 完整类型定义 |
| 开箱即用 | 无需编写大量样板代码 |

---

# ✅ 第六点：React 上下文 API（Context API）详解

在 React 开发中，**组件之间传递数据通常通过 props 逐层传递**。但当组件嵌套较深或需要全局共享状态时，这种做法会变得繁琐且难以维护。

为此，React 提供了 **Context API**，它允许我们在不显式传递 `props` 的情况下，在组件树中共享数据（如主题、语言、用户信息等），实现跨层级通信。

---

## 🧩 一、什么是 Context？

Context 提供了一种方式，能够让数据在整个组件树中“流动”，而不需要手动地一层层传递 `props`。

你可以把它理解为一个“全局变量”系统，但它专为 React 组件设计，并与 React 的渲染机制紧密结合。

---

## 🔍 二、Context 的核心 API

### 1. 创建上下文对象

```tsx
const ThemeContext = React.createContext('light');
```

- `'light'` 是默认值，仅在没有 `<ThemeContext.Provider>` 包裹的情况下生效。
- 可传入任意类型的数据，如字符串、对象、函数等。

### 2. 使用 `Provider` 提供值

```tsx
<ThemeContext.Provider value="dark">
  <App />
</ThemeContext.Provider>
```

- 所有子组件都可以访问 `value` 值。
- 支持动态更新，所有消费该上下文的组件都会重新渲染。

### 3. 使用 `Consumer` 消费值（适用于类组件和函数组件）

```tsx
<ThemeContext.Consumer>
  {theme => (
    <button style={{ background: theme === 'dark' ? '#333' : '#fff' }}>
      切换主题
    </button>
  )}
</ThemeContext.Consumer>
```

### 4. 使用 `useContext` Hook（推荐用于函数组件）

```tsx
import React, { useContext } from 'react';

function Toolbar() {
  const theme = useContext(ThemeContext);
  return <Button theme={theme}>切换主题</Button>;
}
```

- `useContext` 是函数组件中使用 Context 的首选方式。
- 更简洁，避免嵌套的 `Consumer` 写法。

### 5. 类组件中使用 Context（两种方式）

#### 方式一：静态 `contextType`

```tsx
class Toolbar extends React.Component {
  static contextType = ThemeContext;

  render() {
    const theme = this.context;
    return <button style={{ background: theme === 'dark' ? '#333' : '#fff' }}>切换主题</button>;
  }
}
```

#### 方式二：使用 `<MyContext.Consumer>`

```tsx
<MyContext.Consumer>
  {value => <ComponentThatNeedsValue value={value} />}
</MyContext.Consumer>
```

---

## 🔄 三、Context vs Props 对比

| 特性 | Props | Context |
|------|-------|---------|
| 数据流向 | 父 → 子（逐层传递） | 全局共享，无需逐层传递 |
| 使用场景 | 局部通信 | 全局共享数据（如主题、登录状态、语言） |
| 性能影响 | 小 | 中等（频繁更新可能引起大量重渲染） |
| 易用性 | 高 | 中等（需创建 Provider + Consumer） |
| 可测试性 | 强 | 弱一些（依赖外部注入） |

---

## 🧠 四、Context 的适用场景

| 场景 | 是否适合使用 Context |
|------|---------------------|
| 主题（Theme） | ✅ 非常适合 |
| 用户认证状态（Auth） | ✅ 适合 |
| 多语言支持（i18n） | ✅ 适合 |
| 路由信息 | ❌ 不建议（使用 `react-router`） |
| UI 状态（如菜单展开/收起） | ⚠️ 视情况而定 |
| 全局数据缓存 | ⚠️ 推荐结合 Redux / Zustand / React Query |

---

## 📦 五、Context 的基本使用流程（完整示例）

### Step 1：创建 Context

```tsx
// ThemeContext.js
import React from 'react';

const ThemeContext = React.createContext('light');

export default ThemeContext;
```

### Step 2：提供值（Provider）

```tsx
// App.jsx
import React from 'react';
import ThemeContext from './ThemeContext';
import Toolbar from './Toolbar';

function App() {
  return (
    <ThemeContext.Provider value="dark">
      <Toolbar />
    </ThemeContext.Provider>
  );
}
```

### Step 3：消费值（useContext）

```tsx
// Toolbar.jsx
import React, { useContext } from 'react';
import ThemeContext from './ThemeContext';

function Toolbar() {
  const theme = useContext(ThemeContext);

  return (
    <button style={{ background: theme === 'dark' ? '#333' : '#fff', color: theme === 'dark' ? '#fff' : '#000' }}>
      当前主题：{theme}
    </button>
  );
}
```

---

## 🧱 六、多个 Context 同时使用

你可以在组件树中使用多个 Context：

```tsx
// UserContext.js
import React from 'react';
const UserContext = React.createContext(null);
export default UserContext;

// App.jsx
import ThemeContext from './ThemeContext';
import UserContext from './UserContext';

function App() {
  const theme = 'dark';
  const user = { name: 'Alice' };

  return (
    <ThemeContext.Provider value={theme}>
      <UserContext.Provider value={user}>
        <ProfilePage />
      </UserContext.Provider>
    </ThemeContext.Provider>
  );
}

// ProfilePage.jsx
import React, { useContext } from 'react';
import ThemeContext from './ThemeContext';
import UserContext from './UserContext';

function ProfilePage() {
  const theme = useContext(ThemeContext);
  const user = useContext(UserContext);

  return (
    <div style={{ background: theme === 'dark' ? '#333' : '#fff', color: theme === 'dark' ? '#fff' : '#000' }}>
      欢迎回来，{user.name}
    </div>
  );
}
```

---

## 💡 七、注意事项与最佳实践

| 注意事项 | 描述 |
|----------|--------|
| 避免滥用 | Context 适合共享全局数据，不适合局部状态管理 |
| 更新触发重渲染 | Context 的值变化会导致所有消费它的组件重新渲染 |
| 动态值 | 可将 `useState` 结合 `value` 使用，实现可变主题等功能 |
| 性能优化 | 如果频繁更新，建议配合 `useMemo` 或 `React.memo` 减少不必要的渲染 |
| 可组合性 | 可封装成自定义 Hook，提高复用性和可维护性 |

---

## 🧰 八、进阶技巧：封装成自定义 Hook

```tsx
// useTheme.js
import React, { useContext } from 'react';
import ThemeContext from './ThemeContext';

function useTheme() {
  const theme = useContext(ThemeContext);
  if (!theme) {
    throw new Error('useTheme 必须在 ThemeContext.Provider 中使用');
  }
  return theme;
}

export default useTheme;
```

然后在组件中使用：

```tsx
import useTheme from './useTheme';

function ThemedButton() {
  const theme = useTheme();
  return <button style={{ background: theme === 'dark' ? '#333' : '#fff' }}>点击我</button>;
}
```

---

## 🔄 九、Context 与状态管理库对比表

| 特性 | Context + useReducer | Redux | Zustand | MobX |
|------|----------------------|--------|----------|--------|
| 学习成本 | ✅ 低（React 内置） | ⚠️ 中等 | ✅ 简单 | ⚠️ 较高 |
| 状态更新 | `useReducer` 控制 | Store + Action | Store 直接修改 | observable + action |
| 可调试性 | ❌ 差 | ✅ 强大 | ✅ 支持 DevTools | ✅ 支持 DevTools |
| 性能控制 | ⚠️ 需要 `useMemo` 优化 | ✅ 可控性强 | ✅ 自动优化 | ✅ 高性能响应式 |
| 社区生态 | ⚠️ 有限 | ✅ 极其丰富 | ✅ 逐渐流行 | ✅ 成熟稳定 |
| 适合项目规模 | ✅ 小型到中型 | ✅ 中大型 | ✅ 中小型 | ✅ 中大型 |

---

## 🎯 十、何时应该使用 Context？

✅ 推荐使用 Context 的场景：

- 主题配置（如暗黑模式）
- 登录状态（用户信息）
- 多语言（i18n）
- 全局错误提示
- 导航栏、面包屑等共享状态

❌ 不推荐使用 Context 的场景：

- 本地 UI 状态（如按钮点击状态）
- 频繁变化的小数据（容易造成全树重渲染）
- 大型项目中的复杂状态逻辑（建议用 Redux / Zustand）

---

## ✅ 十一、总结：Context 的核心优势

| 优势 | 描述 |
|------|--------|
| 简化组件间通信 | 不再需要层层传递 props |
| 支持全局状态共享 | 如主题、语言、用户信息等 |
| React 官方支持 | 无第三方依赖，集成简单 |
| 可组合性强 | 可配合 `useReducer` 实现状态管理 |
| 支持 Hooks | 与 `useContext` 配合使用非常便捷 |

---



### ✅ 第七点：React Router 路由管理详解（客户端路由解决方案）

在单页应用（SPA）中，**页面切换不刷新整个页面，而是通过 JavaScript 动态加载内容**。为了实现这种“伪多页面”结构，React 社区提供了 **React Router** 这一官方推荐的路由库。

React Router 是一个基于组件的声明式路由库，它支持：

- 声明式路由配置
- 嵌套路由
- 动态路由匹配
- 重定向与懒加载
- 支持浏览器历史栈操作
- 支持服务端渲染（SSR）

---

## 🧩 一、React Router 的核心概念

| 概念 | 描述 |
|------|------|
| `BrowserRouter` | 使用 HTML5 的 `history.pushState` API 实现路由导航 |
| `Routes` + `Route` | 声明式的路由映射方式（v6+ 推荐） |
| `Link` | 类似 `<a>` 标签，用于跳转路由，不会导致页面刷新 |
| `useNavigate` | Hook 形式编程式导航（如按钮点击跳转） |
| `Outlet` | 用于嵌套路由中的子路由占位符 |
| `useParams` | 获取动态路由参数（如 `/user/:id`） |
| `useLocation` | 获取当前路径信息 |
| `useSearchParams` | 获取和操作 URL 查询参数 |

---

## 🔍 二、安装 React Router

```bash
npm install react-router-dom
# 或 yarn add react-router-dom
```

---

## 🔄 三、基本使用方式（React Router v6+）

### Step 1：创建路由配置

```tsx
// App.jsx
import { BrowserRouter, Routes, Route } from 'react-router-dom';
import Home from './pages/Home';
import About from './pages/About';
import Contact from './pages/Contact';
import Layout from './components/Layout';

function App() {
  return (
    <BrowserRouter>
      <Routes>
        <Route path="/" element={<Layout />}>
          <Route index element={<Home />} />
          <Route path="about" element={<About />} />
          <Route path="contact" element={<Contact />} />
        </Route>
      </Routes>
    </BrowserRouter>
  );
}
```

### Step 2：创建布局组件并使用 `<Outlet />`

```tsx
// components/Layout.jsx
import { Outlet, Link } from 'react-router-dom';

function Layout() {
  return (
    <div>
      <nav>
        <Link to="/">首页</Link> |
        <Link to="/about">关于</Link> |
        <Link to="/contact">联系</Link>
      </nav>

      <main>
        <Outlet /> {/* 子路由内容显示在这里 */}
      </main>
    </div>
  );
}
```

---

## 📦 四、路由类型详解

### 1. 静态路由（Static Route）

```tsx
<Route path="/about" element={<About />} />
```

适用于固定路径，如 `/about`, `/contact` 等。

---

### 2. 动态路由（Dynamic Route）

```tsx
<Route path="/users/:id" element={<UserProfile />} />
```

在组件中获取参数：

```tsx
import { useParams } from 'react-router-dom';

function UserProfile() {
  const { id } = useParams();
  return <h1>用户 ID: {id}</h1>;
}
```

---

### 3. 嵌套路由（Nested Routes）

```tsx
<Route path="/dashboard" element={<DashboardLayout />}>
  <Route index element={<Overview />} />
  <Route path="settings" element={<Settings />} />
  <Route path="profile" element={<Profile />} />
</Route>
```

在 `DashboardLayout` 中使用 `<Outlet />` 显示子路由内容：

```tsx
function DashboardLayout() {
  return (
    <div>
      <h2>仪表盘布局</h2>
      <Outlet /> {/* 子路由组件在此处渲染 */}
    </div>
  );
}
```

---

### 4. 通配符路由（Wildcard / Not Found）

```tsx
<Route path="*" element={<NotFound />} />
```

通常放在最后，用于捕获未匹配的路径。

---

### 5. 重定向（Redirect）

```tsx
<Route path="/old-path" element={<Navigate to="/new-path" replace />} />
```

- `replace`: 替换当前历史记录（不会保留旧路径）

---

### 6. 懒加载组件（Code Splitting）

配合 Webpack 动态导入实现按需加载：

```tsx
const LazyAbout = React.lazy(() => import('./pages/About'));

<Route path="/about" element={
  <React.Suspense fallback="加载中...">
    <LazyAbout />
  </React.Suspense>
} />
```

---

## 🧠 五、常用 Hook 与功能

| Hook | 描述 |
|------|------|
| `useNavigate()` | 编程式导航，可替代 `history.push()` |
| `useParams()` | 获取动态路由参数（如 `:id`） |
| `useLocation()` | 获取当前 URL 和状态信息 |
| `useSearchParams()` | 获取和修改查询参数（URL 中的 `?key=value`） |
| `useNavigation()` | 获取导航状态（如是否正在加载） |

---

## 🔄 六、编程式导航示例

```tsx
import { useNavigate } from 'react-router-dom';

function LoginButton() {
  const navigate = useNavigate();

  const handleLogin = () => {
    // 模拟登录成功后跳转
    navigate('/dashboard');
  };

  return <button onClick={handleLogin}>登录</button>;
}
```

---

## 🧱 七、路由守卫（Private Route / Protected Route）

```tsx
function PrivateRoute({ children }) {
  const isAuthenticated = checkAuth(); // 自定义逻辑判断是否已登录

  return isAuthenticated ? children : <Navigate to="/login" />;
}

// 使用方式：
<Route path="/dashboard" element={
  <PrivateRoute>
    <Dashboard />
  </PrivateRoute>
} />
```

---

## 📊 八、React Router v5 vs v6 对比表

| 特性 | v5 | v6 |
|------|----|----|
| 路由包裹方式 | `<Switch><Route /></Switch>` | `<Routes><Route /></Routes>` |
| 嵌套路由 | 手动包裹 | 使用嵌套 `<Route>` |
| 通配符 | `<Route path="*">` | `<Route path="*">` |
| 重定向组件 | `<Redirect />` | `<Navigate />` |
| 嵌套路由出口 | 无 | `<Outlet />` |
| 动态导入 | 需手动封装 | 支持懒加载更友好 |
| 参数获取方式 | `match.params` | `useParams()` |

---

## 🧰 九、常见路由场景示例

### 示例 1：带参数的详情页

```tsx
<Route path="/products/:id" element={<ProductDetail />} />

// ProductDetail.jsx
import { useParams } from 'react-router-dom';

function ProductDetail() {
  const { id } = useParams();
  return <h1>商品编号：{id}</h1>;
}
```

---

### 示例 2：带搜索参数的列表页

```tsx
import { useSearchParams } from 'react-router-dom';

function SearchPage() {
  const [searchParams] = useSearchParams();
  const query = searchParams.get('q');

  return <p>搜索关键词：{query}</p>;
}
```

---

### 示例 3：带过渡动画的路由切换

```tsx
import { Routes, Route, useNavigation } from 'react-router-dom';

function AnimatedRoutes() {
  const { state } = useNavigation();

  return (
    <div className={state === 'loading' ? 'fade-out' : 'fade-in'}>
      <Routes>
        <Route path="/" element={<Home />} />
        <Route path="/about" element={<About />} />
      </Routes>
    </div>
  );
}
```

---

## 🎯 十、React Router 与 Vue Router 对比

| 特性 | React Router v6 | Vue Router |
|------|----------------|------------|
| 安装方式 | `react-router-dom` | `vue-router` |
| 路由定义方式 | JSX 声明式 | JS 配置对象 |
| 嵌套路由 | `<Route>` 嵌套 + `<Outlet />` | `children` / `redirect` |
| 动态路由参数 | `:id` | `:id` |
| 导航方式 | `<Link>` + `useNavigate()` | `<router-link>` + `this.$router.push()` |
| 路由守卫 | 自定义组件 + `useNavigate` | beforeEach / beforeEnter |
| 懒加载 | `React.lazy` + `Suspense` | `() => import(...)` |
| SSR 支持 | 支持 | 支持 |

---

## 💡 十一、最佳实践建议

| 场景 | 推荐做法 |
|------|-----------|
| 多级菜单 | 使用嵌套路由 + `<Outlet />` |
| 权限控制 | 封装 `PrivateRoute` 组件 |
| 懒加载 | 使用 `React.lazy` + `Suspense` |
| SEO 友好 | 结合 `react-helmet` 设置页面标题等元信息 |
| 路由命名 | 统一路径常量文件维护路径 |
| 页面加载体验 | 使用 `<Suspense fallback="..." />` 提供加载状态 |
| 路由传参 | 优先使用 `useSearchParams()` 代替 `state` 传递 |

---

## ✅ 十二、总结：React Router 的核心优势

| 优势 | 描述 |
|------|--------|
| 声明式路由 | 与 React 组件模型完美融合 |
| 支持嵌套 | 构建复杂布局非常方便 |
| 支持 SSR | Next.js、Remix 等框架深度集成 |
| 支持 TypeScript | 官方提供类型定义 |
| 懒加载友好 | 支持代码分割优化首屏性能 |
| 社区活跃 | 文档丰富，社区插件众多 |

---

# ✅ 第七点：React中的全局状态管理Redux

### 🌟 什么是 Redux？

**Redux** 是一个用于 JavaScript 应用的状态管理库，主要用于管理应用的**全局状态（state）**。它提供了一个可预测的状态容器，使得状态的更新变得可控、透明和易于调试。

在**Redux**中，数据流是严格单向的(极其重要)，即从 *store*->*view*->*action*->*reducer*->*store*。

---

### 🧠 核心概念

#### 1. **Store**
- Store 是整个应用的状态树（state tree），所有组件都可以访问这个状态。
- 它通过 `createStore()` 或 `configureStore()` 创建。
- 提供以下方法：
  - `getState()`：获取当前状态。
  - `dispatch(action)`：派发一个 action 来修改状态。
  - `subscribe(listener)`：监听状态变化。

```ts
const store = configureStore({
  reducer: rootReducer,
});
```

#### 2. **Reducer**
- Reducer 是一个纯函数，接收当前状态和一个 action，将新的state返回给store。
- 它决定了状态如何响应 action 而变化。

```ts
function counterReducer(state = { count: 0 }, action) {
  switch (action.type) {
    case 'increment':
      return { count: state.count + 1 };
    default:
      return state;
  }
}
```

#### 3. **Action**
- Action 是一个对象，描述发生了什么事件。
- 它必须包含一个 `type` 字段，也可以携带 `payload` 数据。
- 需要通过dispacth()来派发action从而使其能够进入到reducer。

```ts
{ type: 'increment', payload: 1 }
```

#### 4. **Dispatch**
- `dispatch(action)` 是触发状态更新的方式。
- 你可以在组件中使用 `useDispatch()` 来调用它。

```tsx
const dispatch = useDispatch();
dispatch({ type: 'increment' });
```

#### 5. **Selector**
- `useSelector()` 是从 store 中提取状态的 Hook。
- 它会订阅 store，并在状态变化时重新渲染组件。

```tsx
const count = useSelector((state) => state.counter.count);
```

---

### 🛠️ Redux Toolkit 简化方案

Redux Toolkit 是 Redux 的官方简化封装，提供了更简洁的 API 和最佳实践。

#### ✅ 使用 `createSlice` 创建 Slice
```ts
import { createSlice } from '@reduxjs/toolkit';

const counterSlice = createSlice({
  name: 'counter',
  initialState: { count: 0 },
  reducers: {
    increment: (state) => {
      state.count += 1;
    },
    decrement: (state) => {
      state.count -= 1;
    },
  },
});

export const { increment, decrement } = counterSlice.actions;
export default counterSlice.reducer;
```

#### ✅ 使用 `configureStore` 创建 Store
```ts
import { configureStore } from '@reduxjs/toolkit';
import counterReducer from './features/counter/counterSlice';

const store = configureStore({
  reducer: {
    counter: counterReducer,
  },
});
```

---

### 🔁 工作流程（数据流向）

1. 用户操作（如点击按钮） →
2. 派发一个 `action`（`dispatch(action)`）→
3. `reducer` 接收 action 并计算新状态 →
4. 更新 `store` →
5. 所有订阅了该状态的组件更新 UI

---

### 🧩 在 React 中如何使用 Redux？

#### 1. 安装依赖
```bash
npm install @reduxjs/toolkit react-redux
```

#### 2. 创建 Store 并包裹 `<Provider>`
```tsx
import { Provider } from 'react-redux';
import { store } from './store';

ReactDOM.render(
  <Provider store={store}>
    <App />
  </Provider>,
  document.getElementById('root')
);
```

#### 3. 在组件中使用状态和动作
```tsx
import { useSelector, useDispatch } from 'react-redux';
import { increment, decrement } from './features/counter/counterSlice';

const Counter = () => {
  const count = useSelector((state) => state.counter.count);
  const dispatch = useDispatch();

  return (
    <div>
      <p>当前计数: {count}</p>
      <button onClick={() => dispatch(increment())}>+1</button>
      <button onClick={() => dispatch(decrement())}>-1</button>
    </div>
  );
};
```

---

### 🎯 适用场景

- 多个组件需要共享状态。
- 状态逻辑较复杂，涉及多个子值或下一个 state 依赖之前的状态。
- 需要跨组件通信（非父子组件间传参）。
- 需要缓存、撤销/重做、日志记录等功能。

---

### 📦 优势

- **单一状态树**：所有状态集中管理。
- **可预测性**：状态更新方式统一，便于调试。
- **可维护性**：模块化结构清晰。
- **可测试性**：reducer 是纯函数，易于单元测试。
- **开发者工具支持**：如 Redux DevTools 可查看状态变更历史、时间旅行调试等。

---

### ⚠️ 注意事项

- 不建议频繁更新大型对象，应保持状态尽可能扁平。
- 不要在 reducer 中执行副作用（如异步请求），应使用 `thunk` 或 `saga`。
- 不要直接修改原始状态，应返回新对象。

---

### 🧱 示例项目结构（推荐）

```
src/
├── store/
│   ├── index.ts        // configureStore
│   └── features/
│       └── counter/
│           ├── counterSlice.ts
│           └── counterSelectors.ts
├── components/
│   └── Counter.tsx
└── App.tsx
```

---

### 📚 相关资源

- [Redux 官方文档](https://redux.js.org/)
- [Redux Toolkit 文档](https://redux-toolkit.js.org/)
- [Redux DevTools 浏览器插件](https://github.com/zalmoxisus/redux-devtools-extension)

---

### createSlice()
[createSlice] 是 **Redux Toolkit** 提供的一个核心 API，用于简化 Redux 的 reducer 和 action 创建函数的定义。它通过一个简洁的接口自动生成 reducer、action 类型和 action 创建函数，极大减少了手动编写重复代码的工作量。

---

#### ✅ 基本功能

- 自动生成与 reducer 中定义的方法对应的 **action 类型（type）**。
- 自动生成对应的 **action 创建函数（action creators）**。
- 支持在 reducer 函数中直接“修改”状态（内部使用 Immer 实现不可变更新）。
- 可以导出 reducer 供 `configureStore` 使用。

---

#### 🧱 使用结构示例

```ts
import { createSlice } from '@reduxjs/toolkit';

const counterSlice = createSlice({
  name: 'counter',
  initialState: {
    value: 0,
  },
  reducers: {
    increment(state) {
      state.value += 1;
    },
    decrement(state) {
      state.value -= 1;
    },
    incrementByAmount(state, action) {
      state.value += action.payload;
    },
  },
});

export const { increment, decrement, incrementByAmount } = counterSlice.actions;
export default counterSlice.reducer;
```

---

#### 🔍 参数详解

| 属性 | 说明 |
|------|------|
| `name` | 模块名称，会作为 action type 的前缀（如 `'counter/increment'`） |
| `initialState` | 初始状态对象 |
| `reducers` | 一个对象，每个方法对应一个 action 类型，用于更新状态 |

---

#### 💡 自动生成的内容

1. **Action Types**
   - `'counter/increment'`
   - `'counter/decrement'`
   - `'counter/incrementByAmount'`

2. **Action Creators**
   ```ts
   increment();                // { type: 'counter/increment' }
   decrement();                // { type: 'counter/decrement' }
   incrementByAmount(5);       // { type: 'counter/incrementByAmount', payload: 5 }
   ```

3. **Reducer 函数**
   - 已经整合到整个 Redux store 中，可被 `configureStore` 使用。

---

#### ⚠️ 注意事项

- Reducer 函数必须是**纯函数**。
- 不需要返回新对象，可以直接“修改”当前状态（得益于 Immer）。
- 所有 action 都应该通过派发（[dispatch]）来调用：

```tsx
dispatch(increment());
dispatch(incrementByAmount(5));
```

---

#### 🛠️ 在组件中使用

##### 获取状态：
```tsx
import { useSelector } from 'react-redux';

const count = useSelector((state) => state.counter.value);
```

##### 派发动作：
```tsx
import { useDispatch } from 'react-redux';
import { increment, decrement, incrementByAmount } from './counterSlice';

const dispatch = useDispatch();

<button onClick={() => dispatch(increment())}>+1</button>
<button onClick={() => dispatch(decrement())}>-1</button>
<button onClick={() => dispatch(incrementByAmount(5))}>+5</button>
```

---

#### 📦 整合进 Store

```ts
import { configureStore } from '@reduxjs/toolkit';
import counterReducer from './features/counter/counterSlice';

const store = configureStore({
  reducer: {
    counter: counterReducer,
  },
});
```

---

### 🎁 优势总结

| 特性 | 描述 |
|------|------|
| ✅ 简洁 | 无需手动编写 action types 和 action creators |
| ✅ 易读 | 状态变更逻辑清晰直观 |
| ✅ 可维护 | 每个 slice 独立管理自己的状态 |
| ✅ 写法自然 | 可以像“直接修改状态”一样写 reducer |
| ✅ 支持 TypeScript | 可配合类型定义提供更好的类型推断 |

---

#### 🧩 结合你的项目（WebGAL）

在 WebGAL 这类视觉小说引擎中，[createSlice]模块化状态管理器，例如：

- [stageSlice]：管理场景切换、角色展示、背景图等
- [guiSlice]：控制 UI 显示/隐藏（如菜单、对话框）
- [saveDataSlice]：处理存档数据
- [userDataSlice]：保存用户偏好设置

---

#### 📌 示例：GUI Slice（控制界面显示）

```ts
import { createSlice } from '@reduxjs/toolkit';

const guiSlice = createSlice({
  name: 'gui',
  initialState: {
    menuVisible: false,
    optionsVisible: false,
  },
  reducers: {
    showMenu(state) {
      state.menuVisible = true;
    },
    hideMenu(state) {
      state.menuVisible = false;
    },
    toggleOptions(state) {
      state.optionsVisible = !state.optionsVisible;
    },
  },
});

export const { showMenu, hideMenu, toggleOptions } = guiSlice.actions;
export default guiSlice.reducer;
```

---

#### 📚 相关文档

- [Redux Toolkit 官方文档](https://redux-toolkit.js.org/)
- [`createSlice` API 文档](https://redux-toolkit.js.org/api/createSlice)

---
## redux中的dispatch

在React中，[dispatch]通常与状态管理相关，特别是在使用`useReducer` Hook或Redux时。以下是关于[dispatch]的核心概念和用法：

### 1. 在`useReducer`中的dispatch
`useReducer`是React提供的状态管理Hook，其返回的[dispatch]函数用于触发状态更新：
```typescript
const [state, dispatch] = useReducer(reducer, initialState);

// 使用示例
dispatch({ type: 'INCREMENT', payload: 1 });
```

特点：
- 接收一个`action`对象作为参数
- `action`必须包含[type]字段来标识操作类型
- 通过[reducer]函数处理状态变更

### 2. 在Redux中的dispatch
在Redux中，[dispatch]是store的方法，用于派发action：
```typescript
// 传统Redux
store.dispatch({ type: 'ADD_TODO', text: 'Learn Redux' });

// React-Redux hooks
const dispatch = useDispatch();
dispatch({ type: 'ADD_TODO', text: 'Learn Redux' });
```

### 3. 核心概念
- **Action**：描述发生了什么的对象，必须包含[type]字段
- **Reducer**：纯函数，接收当前state和action，返回新state
- **Middleware**：可以拦截dispatch，实现异步操作（如redux-thunk）

### 4. 异步dispatch
使用中间件（如redux-thunk）时，可以dispatch函数：
```typescript
const fetchUser = () => async dispatch => {
  dispatch({ type: 'REQUEST_START' });
  try {
    const user = await api.getUser();
    dispatch({ type: 'REQUEST_SUCCESS', payload: user });
  } catch (error) {
    dispatch({ type: 'REQUEST_FAILURE', error });
  }
};

// 使用
dispatch(fetchUser());
```

根据项目规范（见`Redux Toolkit 类型与状态重置规范`内存），建议：
1. 使用`PayloadAction<T>`明确action payload类型
2. 遵循Redux不可变更新原则
3. 在React组件中优先使用hooks方式（如`useDispatch`）


# ✅ 第八点：React中的useNavigate()

`useNavigate` 是 React Router v6 中的一个重要 Hook，用于在函数组件中进行编程式导航。它是 `useHistory`（v5 版本）的替代品，提供了更强大和灵活的导航功能。

## useNavigate 基础概念

`useNavigate` 是一个 React Hook，它返回一个函数，可以用来导航到应用中的不同路由。

### 基本用法

```typescript
import { useNavigate } from "react-router-dom";

function MyComponent() {
  const navigate = useNavigate();
  
  const handleClick = () => {
    // 导航到指定路径
    navigate("/home");
  };
  
  return <button onClick={handleClick}>Go to Home</button>;
}
```

## navigate 函数详解

[navigate] 函数有两种主要使用方式：

### 1. 字符串路径导航

```typescript
// 基本导航
navigate("/users");

// 带参数导航
navigate("/users/123");

// 相对路径导航
navigate("../profile");
navigate("./settings");
```

### 2. 数字路径导航（历史记录跳转）

```typescript
// 后退一页
navigate(-1);

// 前进一页
navigate(1);

// 后退两页
navigate(-2);
```

## navigate 函数选项参数

`navigate` 函数可以接受第二个参数，是一个配置对象：

```typescript
navigate("/users", {
  replace: true,     // 替换当前历史记录而不是添加新记录
  state: { from: "dashboard" }, // 传递状态数据
});
```

### 选项参数详解

| 选项 | 类型 | 说明 |
|------|------|------|
| [replace] | boolean | 如果为 true，会替换当前历史记录而不是添加新记录 |
| [state] | any | 要传递给目标位置的状态数据 |
| `preventScrollReset` | boolean | 防止滚动位置重置 |
| `relative` | "route" \| "path" | 指定相对路径解析方式 |

## 实际应用示例

### 1. 表单提交后导航

```typescript
import { useNavigate } from "react-router-dom";
import { useState } from "react";

function LoginForm() {
  const navigate = useNavigate();
  const [username, setUsername] = useState("");
  
  const handleSubmit = async (e) => {
    e.preventDefault();
    // 假设登录成功
    const success = await login(username);
    if (success) {
      // 登录成功后导航到仪表板
      navigate("/dashboard", { replace: true });
    }
  };
  
  return (
    <form onSubmit={handleSubmit}>
      <input 
        value={username}
        onChange={(e) => setUsername(e.target.value)}
        placeholder="Username"
      />
      <button type="submit">Login</button>
    </form>
  );
}
```

### 2. 条件导航（路由守卫）

```typescript
import { useNavigate, useLocation } from "react-router-dom";
import { useEffect } from "react";

function ProtectedRoute({ children }) {
  const navigate = useNavigate();
  const location = useLocation();
  const isAuthenticated = checkAuth(); // 自定义认证检查函数
  
  useEffect(() => {
    if (!isAuthenticated) {
      // 未认证用户重定向到登录页
      navigate("/login", { 
        state: { from: location.pathname },
        replace: true 
      });
    }
  }, [isAuthenticated, navigate, location]);
  
  return isAuthenticated ? children : null;
}
```

### 3. 带数据导航

```typescript
function UserProfile({ userId }) {
  const navigate = useNavigate();
  
  const handleEdit = () => {
    // 导航到编辑页面并传递用户数据
    navigate(`/edit-user/${userId}`, {
      state: { 
        from: "profile",
        timestamp: Date.now()
      }
    });
  };
  
  return <button onClick={handleEdit}>Edit Profile</button>;
}

// 在目标页面获取传递的数据
function EditUser() {
  const location = useLocation();
  const { from, timestamp } = location.state || {};
  
  return (
    <div>
      <p>Came from: {from}</p>
      <p>Timestamp: {timestamp}</p>
    </div>
  );
}
```

## 与其他 React Router Hooks 的配合使用

### 1. 与 useLocation 配合

```typescript
import { useNavigate, useLocation } from "react-router-dom";

function BackButton() {
  const navigate = useNavigate();
  const location = useLocation();
  
  const goBack = () => {
    // 如果有历史记录则后退，否则导航到首页
    if (location.key) {
      navigate(-1);
    } else {
      navigate("/", { replace: true });
    }
  };
  
  return <button onClick={goBack}>Back</button>;
}
```

### 2. 与 useParams 配合

```typescript
import { useNavigate, useParams } from "react-router-dom";

function DeleteButton() {
  const navigate = useNavigate();
  const { id } = useParams();
  
  const handleDelete = async () => {
    await deleteItem(id);
    // 删除后导航到列表页面
    navigate("/items", { replace: true });
  };
  
  return <button onClick={handleDelete}>Delete</button>;
}
```

## 最佳实践

### 1. 错误处理

```typescript
function MyComponent() {
  const navigate = useNavigate();
  
  const handleNavigation = () => {
    try {
      navigate("/some-path");
    } catch (error) {
      console.error("Navigation failed:", error);
      // 可以显示错误消息或采取其他措施
    }
  };
  
  return <button onClick={handleNavigation}>Navigate</button>;
}
```

### 2. 在 useEffect 中使用

```typescript
import { useNavigate, useSearchParams } from "react-router-dom";
import { useEffect } from "react";

function RedirectComponent() {
  const navigate = useNavigate();
  const [searchParams] = useSearchParams();
  
  useEffect(() => {
    const redirect = searchParams.get("redirect");
    if (redirect) {
      navigate(redirect, { replace: true });
    } else {
      navigate("/", { replace: true });
    }
  }, [navigate, searchParams]);
  
  return <div>Redirecting...</div>;
}
```

## 与 React Router v5 的对比

| React Router v5 | React Router v6 |
|----------------|-----------------|
| `useHistory()` | `useNavigate()` |
| `history.push("/path")` | `navigate("/path")` |
| `history.replace("/path")` | `navigate("/path", { replace: true })` |
| `history.goBack()` | `navigate(-1)` |

`useNavigate` 相比 `useHistory` 提供了更简洁的 API，将 [push] 和 [replace] 方法合并为一个函数，通过选项参数控制行为。

总的来说，`useNavigate` 是 React Router v6 中进行编程式导航的主要方式，它提供了强大而灵活的导航功能，可以满足各种复杂的路由导航需求。