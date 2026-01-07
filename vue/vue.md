# 大致介绍
Vue 是一款用于构建用户界面的渐进式 JavaScript 框架，vue3一般搭配ts使用，由尤雨溪于 2014 年创建。它设计的核心是易于集成和灵活性，可以逐步采用其功能来开发复杂的单页应用（SPA）。以下是 Vue 的核心特点：

### 1. **组件化开发**
   - Vue 使用组件化的方式构建应用，每个组件包含自己的逻辑、样式和模板，便于复用和维护。
   - 组件之间可以通过 props 和 events 进行通信。

### 2. **响应式数据绑定**
   - Vue 实现了响应式的数据绑定机制，当数据发生变化时，视图会自动更新。
   - 这通过 `Object.defineProperty` 或 `Proxy` 来实现对数据的监听。

### 3. **指令系统**
   - Vue 提供了一系列内置指令（如 `v-if`, `v-for`, `v-model`），也可以自定义指令来操作 DOM。

### 4. **虚拟 DOM**
   - Vue 2.x 及以上版本使用虚拟 DOM 来提升性能，减少直接操作真实 DOM 的开销。
   - 在 Vue 3 中，引入了更高效的编译优化策略，进一步提升了运行效率。

### 5. **模板语法**
   - Vue 使用基于 HTML 的模板语法，开发者可以声明式地将数据渲染到 DOM 中。
   - 支持条件渲染、列表渲染、事件处理等。

### 6. **生态系统**
   - Vue 官方提供了配套的路由库 `vue-router` 和状态管理库 `vuex`，还有构建工具 `vue-cli`。
   - 社区活跃，拥有丰富的第三方插件和组件库（如 Element UI、Vuetify 等）。

### 7. **Vue 3 的新特性**
   - **Composition API**：提供类似 React Hook 的方式组织逻辑代码。
   - **更好的 TypeScript 支持**：Vue 3 原生支持 TypeScript。
   - **性能优化**：更快的渲染速度和更小的打包体积。
   - **模块化的架构**：更容易按需加载和扩展。

### 8. **适用场景**
   - Vue 非常适合中小型项目快速开发。
   - 同样适用于大型项目，结合 Vuex、Vue Router 等工具可以构建复杂的企业级应用。
   - 支持服务端渲染（SSR）、静态站点生成（SSG）等高级应用场景。

### 示例代码
```html
<div id="app">
  {{ message }}
</div>

<script>
new Vue({
  el: '#app',
  data: {
    message: 'Hello Vue!'
  }
})
</script>
```

### 总结
Vue 是一个轻量且强大的前端框架，学习曲线相对平缓，非常适合初学者入门。同时，它的灵活性和强大的生态系统也能够支撑起大型项目的开发需求。



# 对于vue3脚手架的创建
## 1. 基于vue-cil创建
1. 安装vue-cli：`npm install -g @vue/cli`
2. 创建项目：`vue create my-project`
3. 启动项目：`cd my-project`，`npm run serve`

## 2. 基于vite（等价于webpack）创建
1. 安装vite：`npm create vite@latest`，选择项目类型为Vue。
2. 进入项目目录：`cd my-project`
3. 安装依赖：`npm install`
4. 启动项目：`npm run dev`

#  使用vite创建脚手架后对于vue3的介绍
## 1. main.ts
[main.ts] 是 Vue 项目的入口文件，其主要作用是初始化 Vue 应用并挂载根组件。具体说明如下：

1. **导入 `createApp` 函数**：
   ```ts
   import { createApp } from 'vue'
   ```
   - 这行代码从 Vue 框架中导入了 `createApp` 函数，用于创建 Vue 应用实例。

2. **导入全局样式文件**：
   ```ts
   import './style.css'
   ```
   - 导入项目全局的样式文件 [style.css]，该文件通常包含应用的通用 CSS 样式。

3. **导入根组件 [App.vue]**：
   ```ts
   import App from './App.vue'
   ```
   - 从当前目录下导入名为 [App.vue]的根组件，它是整个 Vue 应用的最外层组件。

4. **创建 Vue 应用并挂载到 DOM 元素**：
   ```ts
   createApp(App).mount('#app')
   ```
   - 使用 `createApp` 创建 Vue 应用实例，并将根组件 `App` 挂载到 HTML 中 ID 为 `#app` 的 DOM 元素上(以id为app的元素为父元素)。
   - 这一步是 Vue 应用启动的关键操作，使得 Vue 控制该 DOM 区域并渲染组件内容。

### 结合其他文件的作用
- **[App.vue]**：作为整个应用的根组件，所有其他子组件都会嵌套在其中。
- **[style.css]**：提供全局样式定义，影响整个应用的外观。
- **[index.html]（若存在）**：HTML 文件中应包含一个 ID 为 [app] 的容器元素，例如 `<div id="app"></div>`，Vue 应用会将内容渲染到这里。

总结：[main.ts] 是 Vue 项目的主入口文件，负责初始化 Vue 应用、加载全局样式和根组件，并将应用挂载到指定的 DOM 容器中。

## 2. App.vue
[App.vue] 是 Vue 项目的根组件文件，作为整个应用的最外层结构，负责组织和引入其他子组件、模板结构及样式。它采用 `<script setup>` 语法，适用于 Vue 3 的组合式 API 模式。

### 文件结构解析

#### 1. **`<script setup>` 部分**
```ts
import HelloWorld from './components/HelloWorld.vue'
```
- 引入了一个名为 [HelloWorld.vue] 的子组件。
- `script setup` 是 Vue 3 提供的一种更简洁的写法，用于直接在模板中使用导入的组件，无需额外导出 `setup()` 或 `export default`，因为里面的setup已经默认导出组件。

#### 2. **`<template>` 部分**
```vue
<template>
  <div>
    <a href="https://vite.dev" target="_blank">
      <img src="/vite.svg" class="logo" alt="Vite logo" />
    </a>
    <a href="https://vuejs.org/" target="_blank">
      <img src="./assets/vue.svg" class="logo vue" alt="Vue logo" />
    </a>
  </div>
  <HelloWorld msg="Vite + Vue" />
</template>
```
- 构建了页面的基本 UI 结构(里面直接写html)：
  - 包含两个超链接，分别指向 Vite 和 Vue 官方网站，并显示对应的 SVG 图标。
  - 使用了导入的 `HelloWorld` 组件，并通过 `msg` 属性传递了一个字符串 `"Vite + Vue"` 给该组件。
- <template> 是用于定义组件的 HTML 模板结构，它是 Vue 组件的核心组成部分之一，负责描述组件在页面上如何渲染和展示，同时可以支持。

#### 3. **`<style scoped>` 部分**
```css
.logo {
  height: 6em;
  padding: 1.5em;
  will-change: filter;
  transition: filter 300ms;
}
.logo:hover {
  filter: drop-shadow(0 0 2em #646cffaa);
}
.logo.vue:hover {
  filter: drop-shadow(0 0 2em #42b883aa);
}
```
- **`scoped`** 表示这些样式仅作用于当前组件，不会影响其他组件，实现了样式模块化。
- `.logo` 类定义了图片的基本样式与悬停效果。
- `.logo.vue` 是针对 Vue 标志图标的悬停效果，颜色不同。

### 总结
[App.vue] 是整个 Vue 应用的主界面组件，承担以下职责：
- 引入并使用子组件（如 `HelloWorld`）。
- 提供基础的 HTML 页面结构和交互元素。
- 定义局部样式以确保组件外观独立且可维护。

它是项目的核心视图入口，结合 [main.ts] 中挂载操作后，最终呈现在浏览器中。



# vue3绑定事件
在 Vue 3 中，**绑定事件**是实现组件与用户交互的重要方式。Vue 提供了简洁的语法来监听 DOM 事件，并触发相应的 JavaScript 方法。

---

## ✅ Vue 3 绑定事件的方式

### 1. **使用 `v-on` 指令绑定事件**

这是最常用的方式，用于监听 DOM 事件并执行对应的方法。

#### 示例：

```vue
<template>
  <button v-on:click="handleClick">点击我</button>
</template>

<script setup>
function handleClick() {
  alert('按钮被点击了！');
}
</script>
```

- `v-on:click="handleClick"` 表示监听 `click` 事件，当事件触发时调用 `handleClick` 函数。
- 可以简写为：`@click="handleClick"`，**v-on 可以简写为 @**。

#### 支持其他常见事件：
```html
<input type="text" @input="onInput" />
<form @submit.prevent="onSubmit"></form>
<div @mouseover="onHover"></div>
```

- `.prevent` 是修饰符，阻止默认行为（相当于 `event.preventDefault()`）。
- 其他常用修饰符：`.stop`（阻止冒泡）、`.once`（只触发一次）等。

---

### 2. **在组件间传递事件（子组件向父组件通信）**

Vue 3 使用自定义事件实现子组件向父组件传值或通知。

#### 子组件中定义并触发事件：

```vue
<!-- ChildComponent.vue -->
<template>
  <button @click="notifyParent">通知父组件</button>
</template>

<script setup>
import { defineEmits } from 'vue'

const emit = defineEmits(['notify'])

function notifyParent() {
  emit('notify', '来自子组件的消息')
}
</script>
```

#### 父组件中监听子组件事件：

```vue
<!-- ParentComponent.vue -->
<template>
  <ChildComponent @notify="handleNotify" />
</template>

<script setup>
function handleNotify(message) {
  console.log(message) // 输出：来自子组件的消息
}
</script>
```

---

### 3. **动态绑定多个事件**

可以使用对象形式一次性绑定多个事件：

```vue
<template>
  <div v-on="{ mouseover: onMouseOver, mouseout: onMouseOut }">
    鼠标移入/移出区域
  </div>
</template>
```

---

### 4. **使用 `defineEmits` 显式声明组件可触发的事件（推荐方式）**

在 `<script setup>` 中，通过 `defineEmits` 声明组件对外暴露的事件：

```ts
const emit = defineEmits(['update', 'delete'])

function onDelete() {
  emit('delete', { id: 123 })
}
```

---

### 5. **使用 Composition API 手动绑定事件（适用于复杂逻辑）**

可以通过 `addEventListener` 手动绑定原生事件（如窗口大小变化）：

```ts
import { onMounted, onUnmounted } from 'vue'

onMounted(() => {
  window.addEventListener('resize', handleResize)
})

onUnmounted(() => {
  window.removeEventListener('resize', handleResize)
})

function handleResize() {
  console.log('窗口大小改变了')
}
```

---

## 🧩 总结

| 方式 | 用途 | 示例 |
|------|------|------|
| `v-on:event="handler"` | 监听 DOM 或组件事件 | `@click="onClick"` |
| `defineEmits` | 子组件向父组件通信 | `emit('custom-event')` |
| 动态绑定多个事件 | 同时绑定多个事件 | `v-on="{ click: fn, hover: fn }"` |
| 手动添加事件监听器 | 处理全局或非 DOM 元素事件 | `window.addEventListener(...)` |

---

## 💡 小贴士

- 推荐使用 [@] 作为 `v-on:` 的缩写，提高代码可读性。
- 在组件开发中，显式使用 `defineEmits` 可增强类型提示和代码可维护性。
- Vue 3 对 TypeScript 支持良好，可结合类型定义提升开发体验。

如需更高级的事件管理，可结合 `EventBus` 或状态管理库 `Pinia` / `Vuex` 来实现跨组件通信。





# vue3使用ts中的变量

在 Vue 3 中结合 TypeScript 使用时，通常会使用 `<script setup>` 语法来组织组件逻辑。你可以很方便地在模板中调用 TypeScript 定义的变量，Vue 会自动将这些变量暴露给模板使用。

---

## ✅ 在 Vue 模板中调用 TypeScript 变量的步骤

### 1. **定义变量（使用 `ref` 或 `reactive`）**

- `ref`：用于定义基本类型（如字符串、数字）的响应式变量。
- `reactive`：用于定义对象或数组类型的响应式数据。
**这里的ref和reactive其实相似于react中的useState和useReducer**
**修改ref里面的值时只能通过 变量名.value = 新值 来进行修改,类似于react中的setState**
**但修改reactive里面的值时，可以通过对应的名称直接赋值修改**

### 也可以使用shallowRef和shallowReactive
**shallowRef 和 shallowReactive 只会将对象自身变为响应式，而不会递归地将内部属性变为响应式**

1. shallowRef
只对于.value为响应式，不会对其内部的属性进行响应式处理

2. shallowReactive
只对于对象自身的属性会触发响应，而嵌套对象的属性修改并不会触发

#### 示例：

```vue
<script setup lang="ts">
import { ref, reactive } from 'vue'

// 使用 ref 定义响应式基本类型
const message = ref<string>('Hello Vue + TS!')

// 使用 reactive 定义响应式对象
const user = reactive({
  name: 'Alice',
  age: 25
})
</script>
```

---

### 2. **在 `<template>` 中直接使用变量**

你可以在模板中通过双花括号 `{{ }}` 或绑定属性的方式直接使用这些变量。

#### 示例：

```vue
<template>
  <div>
    <!-- 使用 ref 的值 -->
    <p>{{ message }}</p>

    <!-- 使用 reactive 对象的属性 -->
    <p>用户名：{{ user.name }}</p>
    <p>年龄：{{ user.age }}</p>
  </div>
</template>
```

---

### 3. **响应式更新示例**

你可以绑定事件来修改变量，模板会自动更新。

```vue
<script setup lang="ts">
import { ref } from 'vue'

const count = ref<number>(0)

function increment() {
  count.value++
}
</script>

<template>
  <div>
    <p>当前计数：{{ count }}</p>
    <button @click="increment">增加</button>
  </div>
</template>
```

点击按钮后，[count] 值变化，页面内容会自动更新。


### 在html的属性中使用ts中的变量
```vue
<script setup lang="ts">
 const s = ref('0px');
</script>

<template>
  <div :style="{left: s}"></div>
</template>
```
在使用时，对应的属性前面要加 **:** ,表示属性绑定;同时要使用 `{}` 包起来，表示绑定属性。

---

## 🧩 其他常见情况

### ✅ 使用 `computed` 计算属性

- 在 Vue 中，computed 是一个非常重要的响应式系统特性，用于声明依赖其他响应式数据的计算属性。它的核心特点是：基于其响应式依赖进行缓存，只有当依赖的数据发生变化时，才会重新求值。

- computed 是 Vue 中用来声明“根据已有响应式数据自动推导出新值”的属性，它会缓存结果，避免重复计算(只要依赖值不变化就不会重新计算,**类似于react中的useMemo**)。

```ts
import { computed } from 'vue'

const firstName = ref('John')
const lastName = ref('Doe')

const fullName = computed(() => `${firstName.value} ${lastName.value}`)
```

```vue
<template>
  <p>全名：{{ fullName }}</p>
</template>
```

---

### ✅ 使用接口定义类型（TypeScript 接口）

```ts
interface User {
  id: number
  name: string
}

const user = ref<User | null>(null)
```

```vue
<template>
  <div v-if="user">
    用户ID：{{ user.id }}，姓名：{{ user.name }}
  </div>
</template>
```

---

## 📌 注意事项

| 类型        | 如何访问值         |
|-------------|--------------------|
| `ref<T>`    | 使用 `.value` 获取值，在模板中直接写变量名即可 |
| `reactive<T>` | 直接访问属性       |

---

## 💡 小贴士

- 在 `<script setup>` 中，所有顶层声明的变量都可以在 `<template>` 中直接使用。
- 推荐使用 `ref` 来处理基本类型，`reactive` 处理对象/数组。
- Vue 3 原生支持 TypeScript，可以提供良好的类型推断和错误提示。

---

## ✅ 总结

| 步骤 | 内容 |
|------|------|
| 1 | 在 `<script setup>` 中导入 `ref` / `reactive` |
| 2 | 定义响应式变量并赋值 |
| 3 | 在 `<template>` 中通过 `{{变量名}}` 或绑定属性方式使用 |
| 4 | 绑定事件或方法修改变量值，视图自动更新 |

通过这种方式，你可以轻松地在 Vue 模板中调用和展示 TypeScript 中定义的变量，并实现响应式更新。




# defineEmits

在 Vue 3 的 `<script setup>` 语法中，`defineEmits` 是一个**编译器宏（compiler macro）**，用于**声明组件可以触发的事件**。它是 Vue 组合式 API 中实现子组件向父组件通信的关键机制。

---

## 🧩 类比 React

在 React 中，父子通信通常是通过 props 中的回调函数来完成的：

```tsx
// 父组件
function Parent() {
  const handleNotify = (msg) => console.log(msg)
  return <Child onNotify={handleNotify} />
}

// 子组件
function Child({ onNotify }) {
  return <button onClick={() => onNotify('Hello')}>点击</button>
}
```

而在 Vue 中，子组件不能直接调用父组件传来的函数，而是通过 `emit` 来“发射”事件，由父组件监听并处理。这种设计更像 React 中的自定义事件模型。

---

## ✅ 使用方式

### 1. **在子组件中使用 `defineEmits` 声明事件**

```vue
<script setup>
import { defineEmits } from 'vue'

// 定义可触发的事件
const emit = defineEmits(['notify', 'update'])

// 触发事件
function handleClick() {
  emit('notify', '来自子组件的消息')
}
</script>

<template>
  <button @click="handleClick">通知父组件</button>
</template>
```
- `defineEmits(["notify", "update"])`：声明该组件可以触发的事件名。
- `emit('notify', payload)`：触发事件并传递数据。

---

### 2. **在父组件中监听子组件事件**

```vue
<script setup>
import ChildComponent from './ChildComponent.vue'

function handleNotify(message) {
  console.log(message) // 输出：来自子组件的消息
}
</script>

<template>
  <ChildComponent @notify="handleNotify" />
</template>
```

- `@notify="handleNotify"`：监听子组件发出的 `notify` 事件。

---

## 📌 注意事项

| 要点 | 说明 |
|------|------|
| 不是响应式 API | `defineEmits` 只能在 `<script setup>` 中使用，且不能放在 `<script>` 或逻辑函数内部 |
| 支持类型推导（TS） | 在 TypeScript 中可以配合接口或类型进行类型校验 |
| 支持多个事件 | 可以定义多个事件名，如 `['change', 'submit']` |

---

## 💡 小贴士

- 推荐使用 `defineEmits` 显式声明所有可能触发的事件，有助于代码维护和类型提示。
- 配合 TypeScript 使用时，可以明确每个事件的参数类型：

```ts
const emit = defineEmits<{
  (e: 'notify', message: string): void
  (e: 'update', value: number): void
}>()
```

这样在调用 `emit('notify', 123)` 时就会报错，增强类型安全性。

---

## ✅ 总结

| 对比项 | React | Vue 3 (`<script setup>`) |
|--------|-------|---------------------------|
| 子组件触发行为 | 回调 props | `emit()` |
| 父组件监听 | `onEvent={handler}` | `@event="handler"` |
| 事件声明 | 无需声明 | `defineEmits(['event'])` |
| 类型支持 | 类型注解 | 支持函数重载、泛型等高级类型 


**vue中可以使用jsx或者tsx，但是在暴露函数组件时，需要加上setup()，还有export default**


# 组件间的通信

## 插槽(slot)
在 Vue 中，**插槽（Slot）** 是组件通信的一种方式，允许你在使用组件时向组件内部插入内容。它是 Vue 组件化开发中非常重要的一个概念，类似于 React 的 [children] 机制。

---

### ✅ 一句话总结

> **插槽允许你将 HTML、组件或逻辑从父组件传递到子组件的特定位置，从而实现组件的灵活复用和定制。**

---

### 📦 插槽的基本使用

#### 1. **默认插槽（Default Slot）**

这是最简单的插槽形式，父组件可以向子组件插入任意内容。

##### 子组件 `Card.vue`

```vue
<template>
  <div class="card">
    <h2>卡片标题</h2>
    <slot>
      <!-- 默认内容 -->
      这是默认插槽内容
    </slot>
  </div>
</template>
```

##### 父组件使用：

```vue
<Card>
  <p>这是自定义的内容</p>
</Card>
```

- 如果没有传入内容，则显示默认内容。
- 如果传入了内容，则替换默认内容。

---

#### 2. **具名插槽（Named Slots）**

当你希望在子组件的不同位置插入不同的内容时，就可以使用具名插槽。

##### 子组件 `Layout.vue`

```vue
<template>
  <div class="layout">
    <header>
      <slot name="header"></slot>
    </header>

    <main>
      <slot></slot> <!-- 默认插槽 -->
    </main>

    <footer>
      <slot name="footer"></slot>
    </footer>
  </div>
</template>
```

##### 父组件使用：

```vue
<Layout>
  <template #header>
    <h1>这是头部</h1>
  </template>

  <p>这是主要内容区域</p>

  <template #footer>
    <p>这是底部版权信息</p>
  </template>
</Layout>
```

- 使用 `#header` 和 `#footer` 分别指定插入哪个插槽。
- 没有 `name` 的 `<slot>` 是默认插槽。

---

#### 3. **作用域插槽（Scoped Slots）**

有时候你想让子组件把数据暴露给父组件，由父组件决定如何渲染这部分内容。这时就要使用**作用域插槽**。

##### 子组件 `UserList.vue`

```vue
<template>
  <ul>
    <li v-for="user in users" :key="user.id">
      <slot :user="user">{{ user.name }}</slot>
    </li>
  </ul>
</template>

<script setup>
const users = [
  { id: 1, name: 'Alice' },
  { id: 2, name: 'Bob' }
]
</script>
```

##### 父组件使用：

```vue
<UserList>
  <template #default="{ user }">
    <strong>{{ user.name }} - ID: {{ user.id }}</strong>
  </template>
</UserList>
```

- 子组件通过 `:user="user"` 把数据传递出去。
- 父组件通过 `{ user }` 接收并自定义渲染。

---

### 🔄 插槽的语法对比表

| 类型 | 描述 | 示例 |
|------|------|------|
| **默认插槽** | 不带名字的插槽，用于插入任意内容 | `<slot>默认内容</slot>` |
| **具名插槽** | 带 `name` 属性的插槽，用于多个插入点 | `<slot name="header">默认头</slot>` |
| **作用域插槽** | 子组件通过插槽传递数据给父组件 | `<slot :user="user">{{ user.name }}</slot>` |

---

### 🧠 类比 React 的 `children`

| Vue 插槽 | React `children` |
|----------|------------------|
| 默认插槽 | `props.children` |
| 具名插槽 | 需要多个 props，如 `header`, `footer` |
| 作用域插槽 | 函数式 children 或 render props |

---

### 💡 小贴士

| 技巧 | 说明 |
|------|------|
| `v-slot` 可以简写为 `#` | 如 `#header` 表示 `v-slot:header` |
| 插槽内容可包含任何内容 | 包括 HTML、组件、JSX、Vue 模板等 |
| 插槽默认内容可以是任意模板 | 提供优雅的回退机制 |
| 插槽支持响应式 | 插槽内的内容会随着数据变化自动更新 |
| 插槽可用于封装 UI 结构 | 实现高度可配置的组件库 |

---

### 🎯 实际应用场景

| 场景 | 插槽用途 |
|------|----------|
| 卡片组件 | 自定义卡片内容 |
| 表格组件 | 自定义列渲染方式 |
| 布局组件 | 插入 header、sidebar、content、footer 等 |
| 列表组件 | 自定义列表项渲染逻辑 |
| 弹窗组件 | 自定义弹窗内容 |

---

### 🚀 最佳实践示例

#### ✅ 示例：可复用的按钮组件

##### 子组件 `CustomButton.vue`

```vue
<template>
  <button class="custom-button">
    <slot>默认按钮文本</slot>
  </button>
</template>
```

##### 父组件使用：

```vue
<CustomButton>提交</CustomButton>
<CustomButton>取消</CustomButton>
```

---

#### ✅ 示例：带图标按钮

```vue
<CustomButton>
  <span role="img">✅</span> 提交
</CustomButton>
```

---

#### ✅ 示例：表格组件（作用域插槽）

##### 子组件 `DataTable.vue`

```vue
<template>
  <table>
    <tr v-for="row in data" :key="row.id">
      <td v-for="(value, key) in row" :key="key">
        <slot :row="row" :key="key">{{ value }}</slot>
      </td>
    </tr>
  </table>
</template>

<script setup>
const data = [
  { id: 1, name: 'Alice', age: 25 },
  { id: 2, name: 'Bob', age: 30 }
]
</script>
```

##### 父组件使用：

```vue
<DataTable :data="users">
  <template #default="{ row }">
    <span v-if="row.age > 28" style="color: red">{{ row.name }}</span>
    <span v-else>{{ row.name }}</span>
  </template>
</DataTable>
```

---

### 🧩 插槽与 `provide/inject` / Pinia 的区别

| 技术 | 插槽 | `provide/inject` | Pinia |
|------|------|------------------|--------|
| **用途** | 插入 DOM/组件结构 | 跨层级共享状态 | 全局状态管理 |
| **适用范围** | 组件结构 | 组件树 | 整个应用 |
| **响应性** | ✅ 支持 | ✅ 支持 | ✅ 支持 |
| **是否能传递数据** | ✅ 可以通过作用域插槽 | ✅ 可传递响应式数据 | ✅ 可共享状态 |

---

### ✅ 总结一句话：

> **插槽是 Vue 组件间传递“内容”的一种机制，它让组件更加灵活、可复用，支持默认内容、具名插槽和作用域插槽三种形式，适合构建高度可定制的组件。**

如果你熟悉 React，可以把默认插槽理解为 `props.children`，具名插槽理解为 `props.header`，而作用域插槽则类似 `render prop` 或 `children as a function` 的模式。


## vue中的props(父子间的通信)
在 Vue 3 中，**props 的传递机制与 React 的 props 类似，但语法和使用方式略有不同**。我们来详细讲解：

---

### ✅ 简短类比：React vs Vue

| 操作 | React | Vue 3 |
|------|--------|--------|
| 定义 props | 函数参数 `function Child({ name })` | 使用 `defineProps()` |
| 传递 props | `<Child name="Alice" />` | `<Child :name="Alice" />` |
| 接收 props | 直接解构或用对象访问 | 必须显式声明（推荐使用类型） |

---

### 📦 在 Vue 3 中如何定义和使用 Props？

#### 1. **在子组件中使用 `defineProps()` 声明 props**

```vue
<!-- ChildComponent.vue -->
<script setup>
// 定义 props
const props = defineProps({
  name: String,
  age: Number
})
</script>

<template>
  <p>姓名：{{ name }}</p>
  <p>年龄：{{ age }}</p>
</template>
```

你也可以使用 TypeScript 类型增强：

```ts
interface User {
  name: string
  age?: number // 可选属性
}

const props = defineProps<User>()
```

这和你在 React 中使用 TypeScript 接口定义 props 类型非常相似。

---

#### 2. **在父组件中传递 props**

```vue
<!-- ParentComponent.vue -->
<script setup>
import ChildComponent from './ChildComponent.vue'

const user = {
  name: 'Alice',
  age: 25
}
</script>

<template>
  <!-- 传递普通值 -->
  <ChildComponent name="Bob" :age="30" />

  <!-- 或者使用对象展开 -->
  <ChildComponent v-bind="user" />
</template>
```

- `:` 表示绑定一个变量，等价于 React 的 `{...props}`，其实也就相当于要传入一个js表达式。
- `v-bind="user"` 是对象展开写法，类似于 React 中的 `{...user}`

---

### 🧠 类比 React 的写法

#### React 写法：

```tsx
// 子组件
function Child({ name, age }) {
  return (
    <>
      <p>姓名：{name}</p>
      <p>年龄：{age}</p>
    </>
  )
}

// 父组件
function Parent() {
  const user = { name: 'Alice', age: 25 }
  return (
    <>
      <Child name="Bob" age={30} />
      <Child {...user} />
    </>
  )
}
```

#### Vue 写法（对应）：

```vue
<!-- 子组件 -->
<script setup>
const props = defineProps(['name', 'age'])
</script>

<template>
  <p>姓名：{{ name }}</p>
  <p>年龄：{{ age }}</p>
</template>

<!-- 父组件 -->
<script setup>
import Child from './Child.vue'
const user = { name: 'Alice', age: 25 }
</script>

<template>
  <Child name="Bob" :age="30" />
  <Child v-bind="user" />
</template>
```

---

### 🔁 Props 类型校验与默认值

#### 1. **类型校验 + 默认值**

```ts
const props = defineProps({
  title: {
    type: String,
    required: true
  },
  count: {
    type: Number,
    default: 0
  }
})
```

#### 2. **TypeScript 类型 + 默认值（Vue 3.3+ 支持）**

```ts
interface Props {
  title: string
  count?: number
}

const props = defineProps<Props>()
const defaults = {
  count: 0
}
```

---

### 💡 小贴士

| Vue 特性 | 类似 React 的什么？ |
|----------|---------------------|
| `defineProps()` | `props` 参数 |
| `:prop="value"` | `{ prop: value }` |
| `v-bind="obj"` | `{ ...obj }` |
| 类型校验 + 默认值 | `PropTypes.shape({})` + `defaultProps` |

---

### ✅ 总结

| 步骤 | Vue 3 写法 | 类比 React |
|------|-------------|--------------|
| 1. 定义 props | `const props = defineProps(['name', 'age'])` | `function Child({ name, age })` |
| 2. 使用 props | `{{ props.name }}` 或 `{{ name }}` | `{name}` |
| 3. 传递 props | `<Child name="Alice" :age="25" />` | `<Child name="Alice" age={25} />` |
| 4. 对象展开 | `<Child v-bind="user" />` | `<Child {...user} />` |
| 5. 类型校验 | `defineProps({ name: String, age: Number })` | `PropTypes.shape({})` |
| 6. 默认值 | `default: 0` | `defaultProps` |

---

### 🎯 示例：完整父子组件通信

#### 子组件 `UserCard.vue`

```vue
<script setup>
const props = defineProps({
  name: {
    type: String,
    required: true
  },
  age: {
    type: Number,
    default: 18
  }
})
// 类似于mongoose的schema
</script>

<template>
  <div class="user-card">
    <h3>{{ name }}</h3>
    <p>年龄：{{ age }}</p>
  </div>
</template>
```

#### 父组件 `Parent.vue`

```vue
<script setup>
import UserCard from './UserCard.vue'
const user = { name: 'Alice' }
</script>

<template>
  <UserCard name="Bob" :age="22" />
  <UserCard v-bind="user" />
</template>
```

---

### 🚀 如果你熟悉 React，可以这样理解：

- Vue 的 `defineProps()` ≈ React 的函数参数 `props`
- Vue 的 `:prop="value"` ≈ React 的 `prop={value}`
- Vue 的 `v-bind="obj"` ≈ React 的 `{...obj}`
- Vue 的 `setup()` 组件 ≈ React 的 Function Component

---

## v-model和mitt

在 Vue 3 中，`v-model` 和 `mitt` 是两个非常重要的工具，分别用于 **响应式数据绑定** 和 **跨组件通信（事件总线）**。下面我将详细介绍它们的作用、使用方式，并结合示例进行说明。

---

### ✅ 一、`v-model`：双向数据绑定指令

#### 🎯 作用：

`v-model` 是 Vue 提供的一个语法糖，用于实现 **表单元素与组件状态之间的双向绑定**。它可以让表单输入和 Vue 的响应式数据保持同步。

#### 📦 常见使用场景：

- `<input>` 输入框
- `<textarea>` 文本区域
- `<select>` 下拉选择
- 自定义组件中实现双向绑定

**v-model绑定了value属性且监听input事件来更新数据**

---

#### 🔧 使用方式：

##### 示例 1：基本用法（输入框）

```vue
<template>
  <input v-model="message" />
  <p>你输入的内容是：{{ message }}</p>
</template>

<script setup>
import { ref } from 'vue'

const message = ref('')
</script>
```

等价于：

```vue
<input :value="message" @input="message = $event.target.value" />
```

---

##### 示例 2：复选框绑定布尔值

```vue
<template>
  <label>
    <input type="checkbox" v-model="isChecked" />
    是否同意条款
  </label>
  <p>当前是否勾选：{{ isChecked }}</p>
</template>

<script setup>
import { ref } from 'vue'

const isChecked = ref(false)
</script>
```

---

##### 示例 3：多选框绑定数组

```vue
<template>
  <div>
    <label><input type="checkbox" value="Vue" v-model="selected"> Vue</label>
    <label><input type="checkbox" value="React" v-model="selected"> React</label>
    <label><input type="checkbox" value="Angular" v-model="selected"> Angular</label>
  </div>
  <p>你选择了：{{ selected }}</p>
</template>

<script setup>
import { ref } from 'vue'

const selected = ref([])
</script>
```

---

##### 示例 4：自定义组件中的 `v-model`

```vue
<!-- ChildComponent.vue -->
<template>
  <input :value="modelValue" @input="$emit('update:modelValue', $event.target.value)" />
</template>

<script setup>
const props = defineProps(['modelValue'])
const emit = defineEmits(['update:modelValue'])
</script>
```

父组件使用：

```vue
<ChildComponent v-model="inputValue" />
```

---

#### 💡 小贴士：

| 技巧 | 说明 |
|------|------|
| 支持修饰符 | 如 `.lazy`（失去焦点才更新）、`.number`（自动转数字） |
| 可用于组件 | 需要配合 `modelValue` + `update:modelValue` 实现双向绑定 |
| 类型安全 | 推荐使用 TypeScript 定义类型增强安全性 |

---

### ✅ 二、`mitt`：轻量级的事件总线（Event Bus）

#### 🎯 作用：

`mitt` 是一个轻量级的 JavaScript 事件发布/订阅库，常用于 Vue 中实现 **非父子组件之间通信**，特别是在不使用 Vuex / Pinia 状态管理时。

#### 📦 常见使用场景：

- 跨层级组件通信（如全局通知、弹窗控制）
- 模块间解耦（如插件、工具类发送消息）
- 替代全局事件总线（替代 Vue 2 的 `$emit` 全局事件）

---

#### 🔧 安装与使用：

```bash
npm install mitt
# 或 yarn add mitt
```

---

#### 🛠 使用步骤：

##### Step 1：创建事件总线（推荐作为插件或单独模块引入）

```ts
// eventBus.ts
import mitt from 'mitt'

type Events = {
  'show-notification': string;
  'user-login': { id: number; name: string };
}

export const emitter = mitt<Events>()
```

##### Step 2：发送事件（发布）

```vue
<script setup>
import { emitter } from '@/utils/eventBus'

function login() {
  emitter.emit('user-login', { id: 1, name: 'Alice' })
}
</script>

<template>
  <button @click="login">登录</button>
</template>
```

##### Step 3：监听事件（订阅）

```vue
<script setup>
import { onMounted } from 'vue'
import { emitter } from '@/utils/eventBus'

onMounted(() => {
  emitter.on('user-login', (data) => {
    console.log('用户登录了:', data)
  })

  // 清理监听器（可选）
  // emitter.off('user-login', handler)
})
</script>
```

---

#### 💡 小贴士：

| 技巧 | 说明 |
|------|------|
| 支持类型推导 | 结合 TypeScript 接口定义事件类型，提升代码可维护性 |
| 不依赖 Vue 实例 | 可用于任何 JavaScript 项目 |
| 适合轻量通信 | 不建议用于大规模状态管理，应使用 Pinia/Vuex |

---

### ✅ 总结对比表

| 特性 | `v-model` | `mitt` |
|------|-----------|--------|
| 用途 | 表单/组件双向绑定 | 跨组件通信（事件总线） |
| 绑定方式 | 指令 `v-model` | 发布/订阅模式 |
| 适用范围 | 表单控件、父子组件 | 所有组件（包括兄弟、跨层级） |
| 数据流向 | 单向（视图 → 数据） | 多向（任意组件） |
| 类型支持 | 支持 TS 类型注解 | 支持 TS 泛型接口定义事件类型 |
| 是否响应式 | 是 | 否（需手动触发逻辑） |

---

### 🔄 类比 React Hook

| Vue 功能 | React 功能 | 说明 |
|----------|------------|------|
| `v-model` | `useState()` + `onChange` | 控制受控组件的值 |
| `mitt` | `useContext` + `EventEmitter` | 实现全局事件通信 |

---

### ✅ 实际开发建议

| 场景 | 推荐方式 |
|------|-----------|
| 表单输入绑定 | `v-model` |
| 子组件修改父组件数据 | `defineEmits()` |
| 跨组件通信 | `mitt` |
| 全局状态共享 | `Pinia` / `Vuex` |
| 插件通信 | `mitt` |
| 类型安全通信 | `mitt<T>` + TypeScript 接口 |

---

### 🚀 最佳实践示例

#### ✅ 使用 `mitt` 实现全局通知系统

```ts
// eventBus.ts
import mitt from 'mitt'

type Events = {
  'notify': string
}

export const emitter = mitt<Events>()
```

```vue
<!-- Notification.vue -->
<script setup>
import { onMounted } from 'vue'
import { emitter } from '@/utils/eventBus'

onMounted(() => {
  emitter.on('notify', (msg) => {
    alert(msg)
  })
})
</script>
```

```vue
<!-- AnyOtherComponent.vue -->
<script setup>
import { emitter } from '@/utils/eventBus'

function sendNotification() {
  emitter.emit('notify', '这是一条全局通知！')
}
</script>

<template>
  <button @click="sendNotification">发送通知</button>
</template>
```

---

### ✅ 总结一句话：

> **`v-model` 是 Vue 中用于实现表单控件与响应式数据双向绑定的核心机制；`mitt` 是一个轻量级事件总线，适用于跨组件通信和事件驱动逻辑。两者结合可以构建灵活、响应式的 Vue 应用结构。**

如果需要更复杂的通信机制，建议结合 `Pinia` 或 `provide/inject` 进行状态管理




# toRef和toRefs

`toRef` 和 `toRefs` 是 Vue 3 Composition API 中非常重要的两个函数，主要用于**将响应式对象中的属性转换为响应式引用（ref）**，以便在不破坏响应性的前提下进行解构和传递。

---

## 🎯 一句话总结

> **`toRef` 把一个响应式对象的某个属性变成 ref；`toRefs` 把整个响应式对象的所有属性都变成 ref。**

---

## ✅ 基本概念类比 React Hook

| Vue 3 Composition API | 类似 React 的什么？ |
|------------------------|---------------------|
| `reactive()`           | `useState()` 返回的对象（保持响应性） |
| `ref()`                | `useState()` 返回的 `[value, setValue]` |
| `toRef(obj, key)`      | 从 [obj] 中提取一个属性并保持响应性（类似解构但保留响应性） |
| `toRefs(obj)`          | 对整个对象做 `toRef` 所做的事（相当于批量处理） |

---

## 📦 使用场景

### 想象你有这样一个数据：

```ts
const user = reactive({
  name: 'Alice',
  age: 25,
  job: 'Developer'
})
```

你想在模板中使用这些属性，比如：

```vue
<template>
  <p>{{ name }}</p>
  <p>{{ age }}</p>
</template>
```

如果你直接写：

```ts
const { name, age } = user
```

你会发现 `name` 和 `age` 失去了响应性 ❌

这时候你就需要 `toRef` 或 `toRefs` 来保持响应性 ✅

---

## 🔧 `toRef`

### 💡 用法：`toRef(obj, key)`

用于将响应式对象中的某个属性转化为 `ref`。

```ts
import { toRef } from 'vue'

const name = toRef(user, 'name')
```

- `name.value` 就是 `user.name`
- 修改 `name.value = 'Bob'`，也会同步到 `user.name`

---

## 🔧 `toRefs`

### 💡 用法：`toRefs(obj)`

用于将响应式对象的所有属性都转为 `ref`，适合用来解构。

```ts
import { toRefs } from 'vue'

const { name, age, job } = toRefs(user)
```

- `name.value`, `age.value`, `job.value` 都是响应式的
- 修改 `name.value = 'Bob'`，也会影响原始对象 `user.name`

---

## 🔄 完整示例对比

### 1. 使用 `toRefs`

```ts
<script setup>
import { reactive, toRefs } from 'vue'

const user = reactive({
  name: 'Alice',
  age: 25
})

// 使用 toRefs 解构，保持响应性
const { name, age } = toRefs(user)

function changeName() {
  name.value = 'Bob'
}
</script>

<template>
  <p>姓名：{{ name }}</p>
  <p>年龄：{{ age }}</p>
  <button @click="changeName">修改名字</button>
</template>
```

✅ 这样可以安全地在模板中使用 `name` 和 `age`，并且点击按钮时能更新视图。

---

### 2. 如果不用 `toRefs`？

```ts
const { name, age } = user
```

❌ 此时 `name` 和 `age` 变成了普通字符串/数字，失去响应性。

---

## 🧠 类比 React

在 React 中你可以这样写：

```tsx
const [user, setUser] = useState({ name: 'Alice', age: 25 })

// 解构并保持状态可变
const { name, age } = user

function changeName() {
  setUser(prev => ({ ...prev, name: 'Bob' }))
}
```

而在 Vue 中：

```ts
const user = reactive({ name: 'Alice', age: 25 })
const { name, age } = toRefs(user)

function changeName() {
  name.value = 'Bob'
}
```

两者逻辑上是一样的：**你希望从对象中提取变量，并保持它们的响应性 / 可变性**。

---

## 📌 总结表格

| 函数     | 用途                              | 是否保持响应性 | 示例                     |
|----------|-----------------------------------|----------------|--------------------------|
| `toRef`  | 将对象的一个属性变为 `ref`        | ✅             | `toRef(user, 'name')`   |
| `toRefs` | 将整个对象的属性都变为 `ref[]`    | ✅             | `toRefs(user)`          |
| 普通解构 | 直接解构对象属性                 | ❌             | `const { name } = user` |

---

## 💡 小贴士

- `toRefs` 特别适合在 `<script setup>` 中配合 `reactive` 使用，避免频繁使用 `.value`
- 在模板中可以直接写 `{{ name }}` 而不是 `{{ name.value }}`，Vue 自动解包了 `.value`
- 如果你使用的是 `ref` 包裹的对象，就不需要 `toRefs` 了，因为 `ref` 本身就是一个响应式引用

---

## ✅ 实际开发建议

| 场景                             | 推荐方式                   |
|----------------------------------|----------------------------|
| 提取单个属性并保持响应性         | `toRef(user, 'name')`     |
| 解构多个属性并保持响应性         | `toRefs(user)`            |
| 不需要响应性，仅读取值           | 普通解构即可              |
| 使用 `ref` 包裹对象              | 不需要 `toRefs`           |

---

## 🚀 最佳实践（推荐写法）

```ts
const user = reactive({ name: 'Alice', age: 25 })
const { name, age } = toRefs(user)

watchEffect(() => {
  console.log('名字变了:', name.value)
})
```

或者结合 TypeScript：

```ts
interface User {
  name: string
  age: number
}

const user = reactive<User>({
  name: 'Alice',
  age: 25
})

const { name, age } = toRefs(user)
```

---

## 🧪 衍生知识点（进阶）

- `shallowReactive` / `shallowRef`：浅响应式
- `isRef()` / `unref()`：判断是否是 ref
- `proxyRefs()`：自动解包 ref（内部机制）
- `watch` / `watchEffect`：与 `toRefs` 配合非常好用

---

## ✅ 总结一句话：

> **当你想从一个 `reactive` 对象中提取属性并保持响应性时，就用 `toRef` 或 `toRefs`。这是 Vue 3 中实现“结构化 + 响应式”的关键工具。**

## 去响应式: toRaw和markRaw
**toRaw 用于获取一个响应式后的原始对象。它返回未经 Vue 响应式包装的对象。**
**而markRaw 用于标记一个对象，使其不会成为响应式对象。**

也就是直接获取原始值，且不会让页面随着值的变化而变化

### 用途
1. 某些对象你希望完全跳过响应式处理
2. 避免对大型对象进行不必要的响应式转换
3. 数据结构中存在循环引用，防止无限递归转换
4. 在调试时查看未被 Proxy/Reactive 包裹的真实数据



# watch和watchEffect

在 Vue 3 的 Composition API 中，`watch` 和 `watchEffect` 是用于**监听响应式数据变化并执行副作用的工具函数**。它们是 Vue 响应性系统的重要组成部分。

---

## 🎯 一句话总结

> **`watchEffect` 自动追踪依赖并执行副作用；`watch` 手动指定依赖，并在依赖变化时执行回调。**

---

## ✅ 类比 React Hook

| Vue Composition API | React Hook |
|---------------------|------------|
| `watchEffect()`     | `useEffect(() => { ... }, [])`（自动追踪依赖） |
| `watch()`           | `useEffect(() => { ... }, [deps])`（手动指定依赖） |

---

## 🔍 `watchEffect`

### 💡 使用场景：

- 当你希望某个副作用函数**自动追踪它所依赖的响应式变量**，并在这些变量变化时自动重新运行。
- 适合“观察一切我用到的数据”。

### ✨ 示例：

```ts
import { ref, watchEffect } from 'vue'

const count = ref(0)

watchEffect(() => {
  console.log('当前计数:', count.value)
})

count.value++ // 控制台输出：当前计数: 1
```

- `watchEffect` 会立即执行一次
- 它会自动记录哪些响应式变量被使用了（如 `count.value`）
- 当 [count] 变化时，它会重新执行

---

## 🔍 `watch`

### 💡 使用场景：

- 当你希望**手动控制监听的依赖项**，只在某些特定数据变化时才触发副作用。
- 更适合性能优化或逻辑隔离。

### ✨ 示例：

```ts
import { ref, watch } from 'vue'

const count = ref(0)

watch(
  () => count.value,
  (newVal, oldVal) => {
    console.log(`从 ${oldVal} 改为 ${newVal}`)
  }
)

count.value++ // 输出：从 0 改为 1
```

- 第一个参数是一个 getter 函数，返回你要监听的数据
- 第二个参数是回调函数，接收新值和旧值
- 只有当 `count.value` 发生变化时才会触发

---

## 🔄 `watchEffect` vs `watch`

| 特性 | `watchEffect` | `watch` |
|------|---------------|---------|
| 是否自动追踪依赖 | ✅ 是，自动追踪所有在回调中使用的响应式变量 | ❌ 否，需要手动指定依赖项 |
| 是否可以获取新/旧值 | ❌ 不支持 | ✅ 支持 |
| 是否适用于复杂依赖关系 | ⚠️ 可能过于宽泛 | ✅ 推荐用于精确监听 |
| 初始化是否执行一次 | ✅ 是 | ✅ 是（取决于配置） |
| 语法简洁度 | ✅ 高 | ⚠️ 略复杂 |

---

## 🧠 类比 React 的 `useEffect`

### Vue:

```ts
watchEffect(() => {
  console.log(count.value)
})
```

### React:

```tsx
useEffect(() => {
  console.log(count)
}, [count])
```

两者都是“副作用”，但 Vue 的 `watchEffect` 更加智能，自动识别依赖，不需要你手动写 `[count]`。

---

## 🛠 进阶用法

### 1. **监听多个依赖（使用数组）**

```ts
const count = ref(0)
const name = ref('Alice')

watch(
  [() => count.value, () => name.value],
  ([newCount, newName], [oldCount, oldName]) => {
    console.log(`count 从 ${oldCount} → ${newCount}`)
    console.log(`name 从 ${oldName} → ${newName}`)
  }
)
```

---

### 2. **深度监听对象或数组**

默认情况下，`watch` 监听的是引用地址，如果要监听对象内部属性的变化，需要设置 `{ deep: true }`。

```ts
const user = ref({ name: 'Alice', age: 25 })

watch(
  () => user.value,
  (newUser, oldUser) => {
    console.log('用户信息变了:', newUser)
  },
  { deep: true }
)

user.value.name = 'Bob' // 会触发回调
```

---

### 3. **立即执行回调**

你可以通过 `{ immediate: true }` 让回调立即执行一次：

```ts
watch(
  () => count.value,
  (newVal) => {
    console.log('初始值:', newVal)
  },
  { immediate: true }
)
```

---

## 📌 注意事项

| 要点 | 说明 |
|------|------|
| `watchEffect` 不推荐做异步操作 | 因为它不知道何时完成，容易造成内存泄漏 |
| `watch` 更适合监听单个值 | 比如 `ref` 或 `reactive` 对象的某个属性 |
| `watchEffect` 更适合简单副作用 | 如更新视图、日志等 |
| 清除副作用机制 | 二者都支持返回一个清理函数（类似 React 的 `useEffect` 返回函数） |

---

## 🧱 生命周期配合使用建议

```ts
onMounted(() => {
  const stop = watchEffect(() => {
    console.log(count.value)
  })

  onUnmounted(() => {
    stop() // 组件卸载时手动停止监听
  })
})
```

---

## 🔄 总结对比表

| 功能 | `watchEffect` | `watch` |
|------|---------------|----------|
| 是否自动追踪依赖 | ✅ 是 | ❌ 否 |
| 是否可获取新/旧值 | ❌ 否 | ✅ 是 |
| 是否可深度监听 | ❌ 否（需结合 `toRefs`) | ✅ 是（`{ deep: true }`） |
| 是否可立即执行 | ❌ 否（默认执行一次） | ✅ 是（`{ immediate: true }`） |
| 适用场景 | 快速监听多个依赖 | 精确监听某一个值或多个值 |

---

## 🧪 实际开发建议

| 场景 | 推荐方式 |
|------|-----------|
| 数据变化后立即更新 UI | `watchEffect` |
| 异步请求，比如输入框搜索 | `watch` + `debounce` |
| 监听路由变化 | `watch` |
| 表单验证（字段改变就验证） | `watch` |
| 多个变量联动变化 | `watchEffect` 或 `watch([dep1, dep2], ...)` |

---

## 🚀 最佳实践示例

### ✅ 使用 `watch` 做防抖搜索：

```ts
import { ref, watch } from 'vue'
import { debounce } from 'lodash-es'

const searchQuery = ref('')

watch(
  () => searchQuery.value,
  debounce((newVal) => {
    console.log('发送搜索请求:', newVal)
  }, 300)
)
```

### ✅ 使用 `watchEffect` 更新组件状态：

```ts
const user = reactive({ name: 'Alice', role: 'admin' })

watchEffect(() => {
  if (user.role === 'guest') {
    console.log('欢迎游客')
  } else {
    console.log('欢迎管理员')
  }
})
```

---

## 🧪 衍生知识点（进阶）

- `stop()`：手动停止 `watchEffect` 或 `watch`
- `flush`：控制副作用执行时机（如 `post` / `sync`）
- `onInvalidate`：提供清理副作用的能力
- `computed` + `watch`：监听计算属性变化
- `toRefs()` + `watchEffect()`：监听对象属性变化

---

## ✅ 总结一句话：

> **`watchEffect` 是自动监听依赖的副作用函数；`watch` 是手动监听特定依赖的副作用函数。它们共同构成了 Vue 3 Composition API 的响应式副作用系统，帮助你实现数据变化 → 视图更新 / 副作用行为的自动化处理。**



# vue中的上下文机制

在 Vue 中，**确实存在“上下文”（Context）的概念**，虽然它不像 React 那样显式地提供 `React.createContext()` 和 `useContext`，但 Vue 通过其他机制实现了类似的功能，尤其是在 Vue 3 的 Composition API 模式下。

---

## ✅ 简短总结一句话：

> **Vue 中的“上下文”是指组件树中共享的数据、方法或配置信息，可以通过依赖注入（provide/inject）、全局状态管理（Pinia/Vuex）或 Composition API 的 setup 上下文来实现。**

---

## 📦 Vue 中常见的“上下文”类型

| 类型 | 说明 | 场景 |
|------|------|------|
| `setup()` 上下文 | `<script setup>` 或 `setup()` 函数中的 `context` 对象 | 获取 props、emit、slots、attrs 等信息 |
| `provide/inject` | 祖先组件向后代组件传递数据（不通过 props） | 跨层级传值（如主题、语言等） |
| 全局状态管理 | 使用 Pinia / Vuex 在整个应用中共享状态 | 登录用户信息、全局配置等 |
| 组件实例上下文 | `this` 在 Vue 2 中代表当前组件实例 | 访问 data、methods、computed 等 |
| 自定义组合函数的上下文 | 使用 `ref`、`reactive`、`provide` 等共享逻辑 | 封装可复用的状态和行为 |

---

## 🔍 1. `setup()` 函数中的上下文

在 Vue 3 Composition API 中，`setup()` 函数可以接收两个参数：

```ts
export default {
  setup(props, context) {
    // props: 接收父组件传来的属性
    // context: 包含 attrs、slots、emit 等信息
  }
}
```

### context 的结构如下：

| 属性 | 含义 |
|------|------|
| `attrs` | 非 prop 的 HTML 特性（如 [id], [class]） |
| `slots` | 插槽内容（如 `<slot />`） |
| `emit` | 触发事件的方法（等价于 `defineEmits()`） |

### 示例代码：

```vue
<script setup>
import { defineProps, defineEmits } from 'vue'

const props = defineProps(['title'])
const emit = defineEmits(['update'])

function handleClick() {
  emit('update', '新数据')
}
</script>
```

在 `<script setup>` 中，这些上下文信息是自动注入的，无需手动处理 `context` 参数。

---

## 🔍 2. `provide/inject` 实现跨层级上下文

这是 Vue 提供的原生依赖注入机制，类似于 React 的 `createContext + useContext`。
**只是祖先组件修改时才会触发子组件重新渲染，而子组件修改的时候并不会触发父组件重新渲染。**

### ✅ 父组件提供上下文：

```ts
import { provide, ref } from 'vue'

const theme = ref('dark')

provide('theme', theme)
```

### ✅ 子组件使用上下文：

```ts
import { inject } from 'vue'

const theme = inject('theme')
```

### ⚠️ 注意事项：

- `provide/inject` 是响应式的：如果祖先组件修改了值，所有子组件都能响应更新。
- 不推荐用于大量数据或频繁变化的数据，容易造成维护困难。

---

## 🔍 3. 全局上下文：Pinia / Vuex 状态管理库

如果你需要在整个应用中共享状态（如用户登录信息、主题设置等），可以使用 Pinia（官方推荐）或 Vuex。

### ✅ Pinia ：

#### store
Pinia 中的 store 是一个封装了业务逻辑、响应式状态、操作方法和副作用的独立单元，用于在组件之间共享状态和行为。

**在 Pinia 中，store 是一个使用 defineStore() 创建的对象:**
1. state(响应式数据)
2. getters(计算属性)
3. actions(方法)

**核心概念**
1. state：用于存储组件的状态数据，支持响应式。
```ts
state: () => ({
  count: 0,
})
```

2. getters：用于计算状态数据的，类似于 computed，但可以访问 state 中的数据。
```ts
getters: {
  doubleCount: (state) => state.count * 2,
}
```

3. actions：用于处理异步操作，也可以支持同步操作，如网络请求、定时器等。
```ts
actions: {
  increment() {
    this.count++
  },
}
```

##### 创建 store：

```ts
// stores/themeStore.ts
import { defineStore } from 'pinia'

export const useThemeStore = defineStore('theme', {
  state: () => ({
    mode: 'dark'
  })
  // 这里使用函数的原因是可以避免多个组件同享一个store实例，从而避免状态冲突，从而避免子组件修改时其他组件不会修改
  // 这里Pinia提供了一个集中式的store，只要有组件进行了修改，其他所有的副本都会更新
})
```

#### 在组件中使用：

```vue
<script setup>
import { useThemeStore } from '@/stores/themeStore'

const theme = useThemeStore()
</script>

<template>
  <p>当前主题模式：{{ theme.mode }}</p>
</template>
```

#### $subscribe
在 Pinia 中，$subscribe 是用于监听 store 中状态变化的 API，它允许你在状态变更时执行副作用（如更新 UI、日志记录等）

##### 作用:
1. 监听整个 Store 的状态变化
2. 获取新旧状态值
3. 执行副作用逻辑（如持久化、日志、UI 更新）

```ts
import { useCounterStore } from '@/stores/counterStore'

export default {
  setup() {
    const counter = useCounterStore()

    // 订阅 store 的状态变化
    counter.$subscribe((mutation, state) => {
      console.log('状态发生变化:', mutation)
      console.log('当前状态:', state)
    })

    return { counter }
  }
}
```


## 🔍 4. 自定义组合函数的上下文

你可以封装自己的“上下文”，通过自定义 Hook 来共享状态和逻辑。

### 示例：创建一个可重用的计数器逻辑

```ts
// useCounter.ts
import { ref } from 'vue'

export function useCounter() {
  const count = ref(0)
  function increment() {
    count.value++
  }

  return { count, increment }
}
```

### 在组件中使用：

```vue
<script setup>
import { useCounter } from './useCounter'

const { count, increment } = useCounter()
</script>

<template>
  <p>当前计数：{{ count }}</p>
  <button @click="increment">增加</button>
</template>
```

---

## 🔄 类比 React 的 Context

| Vue 功能 | React 功能 | 说明 |
|----------|------------|------|
| `provide/inject` | `createContext + useContext` | 跨层级传值 |
| `Pinia` | `Redux / Zustand` | 全局状态管理 |
| `setup()` 上下文 | `props + hooks` | 组件内访问数据/事件 |
| `this` 实例 | `useState/useEffect` | 组件内访问自身属性 |
| 自定义组合函数 | 自定义 Hook | 复用逻辑和状态 |

---

## ✅ 总结对比表

| 场景 | Vue 中的上下文方式 | React 中的对应方式 |
|------|-------------------|------------------|
| 组件间通信（父子） | `props` / `emit` | `props` / `callback` |
| 跨层级传值 | `provide/inject` | `createContext + useContext` |
| 全局状态管理 | `Pinia / Vuex` | `Redux / Zustand` |
| 组件内部状态 | `setup()` 上下文、`this` | `useState`, `useEffect` |
| 逻辑复用 | 自定义组合函数（Composition API） | 自定义 Hook |
| 插槽、属性传递 | `context.attrs`, `context.slots` | [children], `props` |

---

## 🧠 实际开发建议

| 场景 | 推荐方式 |
|------|-----------|
| 简单父子通信 | `props` / `emit` |
| 多层嵌套组件通信 | `provide/inject` |
| 全局状态管理 | `Pinia` |
| 可复用逻辑 | 自定义组合函数 |
| 插槽和非 prop 属性 | 使用 `context.attrs` / `context.slots` |

---

## 💡 小贴士

- `provide/inject` 不要滥用，容易导致数据流混乱。
- 推荐优先使用 `Pinia` 做全局状态管理，清晰易维护。
- 在 `<script setup>` 中，很多上下文变量是自动注入的，不需要手动处理。
- 自定义组合函数是 Vue 3 Composition API 最强大的地方之一，类似 React Hook。

---

## ✅ 总结一句话：

> **Vue 中的“上下文”是一个广义概念，包括组件内的 props、emit、插槽，也包括跨层级的 `provide/inject` 和全局状态管理工具 Pinia。它们共同构成了 Vue 应用中数据流动和逻辑共享的基础机制。**



# ✅ Vue 中的路由详解（Vue Router）

在 Vue 应用中，**路由（Routing）是实现单页应用（SPA）页面切换的核心机制**。Vue 官方推荐使用 **Vue Router** 来管理前端路由。

---

## 🧩 一、什么是 Vue Router？

Vue Router 是 Vue 的官方路由库，它与 Vue 深度集成，支持：

- 声明式路由配置
- 动态路由匹配
- 嵌套路由
- 路由守卫（导航控制）
- 懒加载组件
- 支持 HTML5 History 模式和 Hash 模式

它非常适合用于构建 **多页面结构的单页应用（SPA）**，例如管理系统、博客、仪表盘等。

---

## 🔍 二、安装 Vue Router

```bash
npm install vue-router@4   # Vue 3 推荐使用 v4 版本
# 或 yarn add vue-router@4
```

---

## 📦 三、基本使用流程（Vue 3 + Composition API）

### Step 1：创建路由配置文件 `router.js` 或 `router/index.js`

```js
// src/router/index.js
import { createRouter, createWebHistory } from 'vue-router'
import Home from '../views/Home.vue'
import About from '../views/About.vue'

const routes = [
  {
    path: '/',
    name: 'Home',
    component: Home
  },
  {
    path: '/about',
    name: 'About',
    component: About
  }
]

const router = createRouter({
  history: createWebHistory(),
  routes
})

export default router
```

### Step 2：挂载到 Vue 应用中 `main.js`

```js
// src/main.js
import { createApp } from 'vue'
import App from './App.vue'
import router from './router'

createApp(App).use(router).mount('#app')
```

### Step 3：在模板中使用 `<router-link>` 和 `<router-view>`

```vue
<!-- App.vue -->
<template>
  <nav>
    <router-link to="/">首页</router-link> |
    <router-link to="/about">关于</router-link>
  </nav>

  <router-view /> <!-- 匹配的组件在这里渲染 -->
</template>
```

---

## 🔄 四、Vue Router 的核心概念

| 概念 | 描述 |
|------|------|
| `createRouter()` | 创建路由器实例 |
| `createWebHistory()` | 使用 HTML5 的 `history.pushState` API 实现路由 |
| `createWebHashHistory()` | 使用 URL 的 hash 部分（如 `/#/about`）实现路由 |
| `<router-link>` | 类似 `<a>` 标签，用于跳转路由 |
| `<router-view>` | 显示匹配路径的组件 |
| `useRoute()` | 获取当前路由信息（如参数、查询等） |
| `useRouter()` | 编程式导航（如 `push`, `replace`） |

---

## 🧠 五、常见路由类型

### 1. **静态路由**

```js
{
  path: '/about',
  name: 'About',
  component: About
}
```

适用于固定路径，如 `/about`, `/contact` 等。

---

### 2. **动态路由（带参数）**

```js
{
  path: '/user/:id',
  name: 'UserDetail',
  component: () => import('../views/UserDetail.vue')
}
```

在组件中获取参数：

```vue
<script setup>
import { useRoute } from 'vue-router'

const route = useRoute()
console.log(route.params.id)
</script>
```

---

### 3. **嵌套路由（Nested Routes）**

```js
{
  path: '/dashboard',
  component: DashboardLayout,
  children: [
    {
      path: '',
      name: 'DashboardHome',
      component: DashboardHome
    },
    {
      path: 'settings',
      name: 'Settings',
      component: Settings
    }
  ]
}
```

在 `DashboardLayout.vue` 中使用 `<router-view>` 渲染子路由内容：

```vue
<template>
  <div>
    <h2>仪表盘布局</h2>
    <router-view /> <!-- 子路由组件在此处显示 -->
  </div>
</template>
```

---

### 4. **通配符路由（NotFound / 404 页面）**

```js
{
  path: '/:pathMatch(.*)*',
  name: 'NotFound',
  component: () => import('../views/NotFound.vue')
}
```

通常放在最后，用于捕获未匹配的路径。

---

### 5. **重定向（Redirect）**

```js
{
  path: '/old-path',
  redirect: '/new-path'
}
```

也可以重定向到命名路由：

```js
redirect: { name: 'Home' }
```

---

### 6. **懒加载组件（Code Splitting）**

```js
component: () => import('../views/About.vue')
```

这会按需加载组件，提升首屏性能。

---

## 🎯 六、编程式导航（JS 控制路由）

```vue
<script setup>
import { useRouter } from 'vue-router'

const router = useRouter()

function goToAbout() {
  router.push('/about') // 跳转到 /about
}
</script>

<template>
  <button @click="goToAbout">跳转到关于页</button>
</template>
```

常用方法：

| 方法 | 说明 |
|------|------|
| `push(path)` | 添加新历史记录（可后退） |
| `replace(path)` | 替换当前历史记录（不可后退） |
| `back()` | 返回上一页 |
| `go(n)` | 前进或后退 n 步 |

---

## 🧱 七、路由守卫（Navigation Guards）

路由守卫用于在路由跳转前后执行逻辑，如权限验证、登录检查等。

### 1. **全局前置守卫**

```js
router.beforeEach((to, from, next) => {
  if (to.name !== 'Login' && !isAuthenticated) {
    next({ name: 'Login' }) // 未登录则跳转登录页
  } else {
    next()
  }
})
```

### 2. **组件内守卫**

```js
export default {
  beforeRouteEnter(to, from, next) {
    // 进入组件前
    next()
  },
  beforeRouteLeave(to, from, next) {
    // 离开组件前
    const answer = window.confirm('确定要离开吗？')
    if (answer) next()
  }
}
```

---

## 🧰 八、路由传参方式

### 1. **params 参数（动态路由）**

```js
{
  path: '/user/:id',
  name: 'UserDetail',
  component: UserDetail
}
```

获取方式：

```js
const route = useRoute()
console.log(route.params.id)
```

---

### 2. **query 参数（URL 查询字符串）**

```js
router.push({ path: '/search', query: { q: 'vue' } })
// 最终路径为 /search?q=vue
```

获取方式：

```js
const route = useRoute()
console.log(route.query.q)
```

---

### 3. **state 参数（浏览器历史栈中的状态）**

```js
router.push({ path: '/profile', state: { user: 'Alice' } })
```

获取方式：

```js
const route = useRoute()
console.log(history.state.user)
```

---

## 📊 九、Vue Router 与 React Router 对比表

| 特性 | Vue Router 4 | React Router v6 |
|------|--------------|----------------|
| 安装方式 | `vue-router@4` | `react-router-dom` |
| 路由定义方式 | JS 配置对象 | JSX `<Route>` |
| 嵌套路由 | `children` 属性 | `<Route>` 嵌套 |
| 动态路由参数 | `:id` | `:id` |
| 导航方式 | `<router-link>` + `useRouter.push()` | `<Link>` + `useNavigate()` |
| 路由守卫 | `beforeEach` + 组件钩子 | 自定义 Hook + `useNavigate()` |
| 懒加载 | `() => import(...)` | `React.lazy(() => import(...))` |
| SSR 支持 | 支持 | 支持 |

---

## 📦 十、路由元信息（Meta Fields）

可用于设置页面标题、权限、是否需要登录等信息。

```js
{
  path: '/dashboard',
  name: 'Dashboard',
  component: Dashboard,
  meta: { requiresAuth: true, title: '仪表盘' }
}
```

在路由守卫中使用：

```js
router.beforeEach((to, from, next) => {
  if (to.meta.requiresAuth && !isAuthenticated) {
    next({ name: 'Login' })
  } else {
    document.title = to.meta.title || '默认标题'
    next()
  }
})
```

---

## 🧱 十一、常见路由场景示例

### 示例 1：带参数的详情页

```js
{
  path: '/product/:id',
  name: 'ProductDetail',
  component: ProductDetail
}
```

组件中获取：

```js
const route = useRoute()
const productId = route.params.id
```

---

### 示例 2：带搜索参数的列表页

```js
const route = useRoute()
const keyword = route.query.keyword
```

---

### 示例 3：带过渡动画的路由切换

```vue
<template>
  <router-view v-slot="{ Component }">
    <transition name="fade" mode="out-in">
      <component :is="Component" />
    </transition>
  </router-view>
</template>
```

---

## 📌 十二、Vue Router 与 Vue 3 的配合使用建议

| 场景 | 推荐做法 |
|------|-----------|
| 多级菜单 | 使用嵌套路由 + `<router-view>` |
| 权限控制 | 封装路由守卫（`beforeEach`） |
| 懒加载 | 使用动态导入 `() => import(...)` |
| SEO 友好 | 结合 `vue-meta` 设置页面标题等元信息 |
| 路由命名 | 统一路径常量文件维护路径 |
| 页面加载体验 | 使用 `<Suspense>` 提供加载状态 |
| 路由传参 | 优先使用 `query`，避免 [state] 传递敏感数据 |

---

## 💡 十三、小贴士

| 技巧 | 说明 |
|------|------|
| 使用 [name] 属性 | 方便调试和路由跳转 |
| 使用 `meta` 字段 | 设置页面权限、标题等附加信息 |
| 使用 `props: true` | 自动将 `params` 作为 props 传入组件 |
| 使用 `alias` | 设置别名，多个路径映射同一个组件 |
| 使用 `redirect` | 路由重定向，提高用户体验 |
| 使用 `active-class` | 自定义激活链接样式 |

---

## ✅ 十四、总结：Vue Router 的核心优势

| 优势 | 描述 |
|------|--------|
| 声明式路由 | 与 Vue 组件模型完美融合 |
| 支持嵌套 | 构建复杂布局非常方便 |
| 支持 SSR | 与 Nuxt 3 等框架深度集成 |
| 支持 TypeScript | 官方提供类型定义 |
| 懒加载友好 | 支持代码分割优化首屏性能 |
| 社区活跃 | 文档丰富，社区插件众多 |

---


# vue中的 $ 符号

在 Vue 中，`$` 符号是一个约定俗成的命名前缀，用于表示 **Vue 实例上的属性或方法**。这些属性和方法不是用户定义的数据或方法，而是 Vue 框架自身提供的一些工具、状态、生命周期钩子等。

---

## ✅ 一、`$` 的含义

在 Vue 中，以 `$` 开头的属性/方法表示它们是 **实例属性（instance properties）**，而不是组件中通过 `data()` 或 `setup()` 定义的响应式数据或方法。

| 类型 | 示例 | 含义 |
|------|------|------|
| 属性 | `$data`, `$props`, `$el` | 表示 Vue 实例上的内部状态或 DOM 元素 |
| 方法 | `$emit`, `$on`, `$off`, `$forceUpdate` | 表示 Vue 提供的内置方法 |

---

## 🧩 二、常见的 `$` 前缀属性和方法

### 1. **属性**

| 属性名 | 描述 | 使用场景 |
|--------|------|----------|
| `$data` | 当前组件的 [data] 数据对象 | 访问组件内部状态 |
| `$props` | 当前组件接收到的 props | 查看父组件传入的数据 |
| `$el` | 组件挂载的真实 DOM 元素 | 获取组件根 DOM 节点 |
| `$slots` | 当前组件的插槽内容 | 动态渲染插槽内容 |
| `$attrs` | 非 prop 的 HTML 属性（如 [id], [class] 等） | 传递未声明为 prop 的属性 |
| `$listeners`（Vue 2） | 当前组件监听的事件（Vue 3 已移除） | 查看监听的事件 |
| `$root` | 根组件实例 | 访问整个应用的根组件 |
| `$parent` / `$children` | 父/子组件实例 | 组件间通信（不推荐频繁使用） |

#### 示例：访问 `$el`

```vue
<template>
  <div id="my-component">Hello Vue</div>
</template>

<script>
export default {
  mounted() {
    console.log(this.$el) // 输出: <div id="my-component">Hello Vue</div>
  }
}
</script>
```

---

### 2. **方法**

| 方法名 | 描述 | 使用场景 |
|--------|------|----------|
| `$emit(eventName, ...args)` | 触发自定义事件 | 子组件向父组件通信 |
| `$on(eventName, handler)` | 监听事件 | 接收组件内或其他地方发出的事件 |
| `$off(eventName, handler)` | 移除事件监听器 | 清理事件监听 |
| `$once(eventName, handler)` | 只监听一次事件 | 执行一次后自动取消监听 |
| `$forceUpdate()` | 强制更新组件 | 在某些非响应式数据变化时手动刷新视图（不推荐滥用） |
| `$set(key, value)`（Vue 2） | 设置响应式属性（Vue 3 不再需要） | 添加新属性并使其响应式 |
| `$delete(key)`（Vue 2） | 删除响应式属性 | 删除属性并保持响应性 |
| `$watch(...)` | 手动创建一个 watch 监听器 | 监听某个值的变化并执行副作用 |
| `$nextTick(callback)` | 在下次 DOM 更新完成后执行回调 | 确保操作的是更新后的 DOM |

#### 示例：使用 `$emit`

```vue
<template>
  <button @click="notifyParent">点击通知父组件</button>
</template>

<script>
export default {
  methods: {
    notifyParent() {
      this.$emit('notify', '来自子组件的消息')
    }
  }
}
</script>
```

#### 示例：使用 `$watch`

```js
export default {
  data() {
    return {
      count: 0
    }
  },
  watch: {
    count(newVal, oldVal) {
      console.log(`count changed from ${oldVal} to ${newVal}`)
    }
  }
}
```

或者使用 `$watch` API：

```js
this.$watch('count', (newVal, oldVal) => {
  console.log(`count changed from ${oldVal} to ${newVal}`)
})
```

---

## 🔄 三、Vue 3 Composition API 中的 `$` 替代方式

在 Vue 3 的 `<script setup>` 模式下，不再直接使用 `this.$xxx`，而是通过 Composition API 导出的方法来实现类似功能。

| Vue 2 原写法 | Vue 3 Composition API 写法 | 说明 |
|--------------|------------------------------|------|
| `this.$emit` | `defineEmits(['event'])` | 声明并触发事件 |
| `this.$on` / `this.$off` | `emitter.on()` / `emitter.off()`（如 mitt） | 自定义事件总线 |
| `this.$watch` | `watch()` / `watchEffect()` | 使用 Composition API 的 watch |
| `this.$nextTick` | `nextTick()` | 从 `vue` 导入即可 |
| `this.$slots` | `useSlots()` | 获取插槽内容 |
| `this.$attrs` | `useAttrs()` | 获取非 prop 属性 |

#### 示例：Vue 3 Composition API 中的 `$emit`

```vue
<script setup>
import { defineEmits } from 'vue'

const emit = defineEmits(['notify'])

function notifyParent() {
  emit('notify', '来自子组件的消息')
}
</script>
```

---

## 💡 四、为什么用 `$` 做前缀？

- **避免命名冲突**：`$` 是一个特殊的符号，不会与用户定义的变量/方法重名。
- **语义清晰**：看到 `$xxx` 就知道这是 Vue 提供的功能，而不是用户自己写的。
- **框架一致性**：React 中也有类似的命名风格（如 `useState`, `useEffect`），Vue 也沿用了这种“元编程”风格。

---

## ✅ 五、总结：常见 `$` 属性/方法一览表

| 分类 | 名称 | 描述 |
|------|------|------|
| 属性 | `$data` | 组件的响应式数据对象 |
| 属性 | `$props` | 接收到的 props 数据 |
| 属性 | `$el` | 组件挂载的 DOM 元素 |
| 属性 | `$slots` | 插槽内容 |
| 属性 | `$attrs` | 非 prop 的 HTML 属性 |
| 方法 | `$emit` | 触发自定义事件 |
| 方法 | `$on` / `$off` | 监听/移除事件 |
| 方法 | `$once` | 只监听一次事件 |
| 方法 | `$watch` | 手动监听某个值的变化 |
| 方法 | `$nextTick` | 在 DOM 更新后执行回调 |
| 方法 | `$forceUpdate` | 强制重新渲染组件（不推荐） |

---

## 🧠 六、最佳实践建议

| 场景 | 推荐做法 |
|------|-----------|
| 事件通信 | 使用 `$emit` 或 `mitt` 事件总线 |
| 插槽操作 | 使用 `$slots` 或 `useSlots()` |
| DOM 操作 | 使用 `$el` 或 `ref` |
| 数据监听 | 使用 `$watch` 或 Composition API 的 `watch` |
| 强制更新 | 尽量避免使用 `$forceUpdate`，优先使用响应式数据 |
| 性能优化 | 避免频繁调用 `$watch`，合理使用 `deep` 和 `immediate` |

---

## ✅ 七、一句话总结

> **在 Vue 中，以 `$` 开头的属性和方法代表的是 Vue 实例提供的功能，而不是用户自己定义的响应式数据或方法。它们用于访问组件状态、控制生命周期、进行事件通信等核心操作。**

如果你正在使用 Vue 3 的 Composition API，可以使用 `defineEmits`, `watch`, `nextTick` 等 Composition API 来替代传统的 `$` 方法。
