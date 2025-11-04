# 精细化渲染与 useSyncExternalStore：为什么 Zustand 让我难受

## 前言

在上一篇文章中，我主要阐述了 React 的 rerender 原理。  
接下来，我们来看看它的解药之一——`useSyncExternalStore`。

## useSyncExternalStore：精细化渲染的起点

`useSyncExternalStore` 允许你在 React 组件中订阅外部数据源，并在数据变化时触发局部更新。

但这并不意味着它能逃离 Fiber——更新仍然从 root fiber 开始，bailout 掉大部分子树,能让**更新更精细化**，避免无意义的整棵树 rerender。

看一个常见例子

```tsx
interface ILoadingProvider {
  startLoading: () => void
  finishLoading: () => void
}
const loadingContext = createContext<ILoadingProvider>({} as ILoadingProvider)
const LoadingProvider = ({ children }: { children: React.ReactNode }) => {
  const [loading, setLoading] = useState(false)
  const startLoading = () => {
    setLoading(true)
  }
  const finishLoading = () => {
    setLoading(false)
  }
  return (
    <loadingContext.Provider value={{ startLoading, finishLoading }}>
      {children}
      {loading && <Loading></Loading>}
    </loadingContext.Provider>
  )
}

function App() {
  return (
    <LoadingProvider>
      <Outlet></Outlet>
    </LoadingProvider>
  )
}
```

现在假设在子组件中调用 startLoading()。
整个 LoadingProvider 组件都会 rerender —— 实际上相当于整个 App 都动了一下。
虽然 reconciler 有 diff，但当页面复杂时，这仍然是一种浪费。

## 改造：useSyncExternalStore 登场

我们用外部 store 来管理 loading 状态：

```tsx
interface ILoadingProvider {
  startLoading: () => void
  finishLoading: () => void
}

class LoadingStore implements ILoadingProvider {
  private _loading = false

  private _listener: (() => void)[] = []
  startLoading() {
    this._loading = true
    this.publish()
  }
  finishLoading() {
    this._loading = false
    this.publish()
  }
  get loading() {
    return this._loading
  }
  publish() {
    this._listener.forEach((listener) => {
      listener()
    })
  }
  subscribe(listener: () => void) {
    this._listener.push(listener)
    return () => {
      this._listener.splice(this._listener.indexOf(listener), 1)
    }
  }
}

const loadingStoreIns = new LoadingStore()
const loadingContext = createContext<ILoadingProvider>(loadingStoreIns)
const LoadingProvider = ({ children }: { children: React.ReactNode }) => {
  return (
    <loadingContext.Provider value={loadingStoreIns}>
      {children}
      <LoadingContent></LoadingContent>
    </loadingContext.Provider>
  )
}

const LoadingContent = () => {
  const stableGetSnapshot = useCallback(() => loadingStoreIns.loading, [])
  const loading = useSyncExternalStore(loadingStoreIns.subscribe.bind(loadingStoreIns), stableGetSnapshot)
  return <>{loading && <Loading></Loading>}</>
}
```

当你调用 startLoading 和 finishLoading 的时候，只有 LoadingContent 组件会 rerender， Outlet 直接就被 bailout 了。这就是精细化渲染。
而且，store 在外部定义，天然闭包稳定，强依赖 interface 比较符合直觉，而且不用再用 hook 去不稳状态了。

但是你可能同样的发现，这个写法可能很复杂，OOP,还融合了观察者模式。虽然说可以自己拆一个 class 来管理 pulish 和 subscribe,但就感觉有点小题大作了。那么可不可以直接使用既有的库来帮我们省略这些操作呢。

## Zustand：更优雅但更「不自由」

用 Zustand 可以把上面的逻辑写得更简洁：

```tsx
import create from "zustand"

const loadingStore = create<ILoadingProvider & { loading: boolean }>((set) => {
  let loading = false
  const startLoading = () => {
    loading = true
    set({ loading })
  }
  const finishLoading = () => {
    loading = false
    set({ loading })
  }
  return { startLoading, finishLoading, loading }
})
const LoadingProvider = ({ children }: { children: React.ReactNode }) => {
  const { startLoading, finishLoading } = loadingStore()
  return (
    <loadingContext.Provider value={{ startLoading, finishLoading }}>
      {children}
      <LoadingContent></LoadingContent>
    </loadingContext.Provider>
  )
}

const LoadingContent = () => {
  const loading = loadingStore((s) => s.loading)
  return <>{loading && <Loading></Loading>}</>
}
```

看起来确实很优雅。

但是吧，我有两点不爽。

> 1. create 回调的返回值作为 store 的。这会和你定义的数据分离，如果想要保持一致性，需要维护两份数据。
> 2. set 需要精细化控制，对象需要自己判断是否使用新对象触发 React 更新。

## Zustand 的核心

```ts
import { useSyncExternalStore } from "react"

export function create<T extends object>(initializer: (set: (partial: Partial<T> | ((prev: T) => Partial<T>)) => void, get: () => T) => T) {
  let state: T
  const listeners = new Set<() => void>()

  const setState = (partial: Partial<T> | ((prev: T) => Partial<T>)) => {
    const next = typeof partial === "function" ? partial(state) : partial
    state = { ...state, ...next }
    listeners.forEach((listener) => listener())
  }

  const getState = () => state

  const subscribe = (listener: () => void) => {
    listeners.add(listener)
    return () => listeners.delete(listener)
  }

  state = initializer(setState, getState)

  const useStore = <S>(selector: (state: T) => S = (s) => s as unknown as S, equalityFn: (a: S, b: S) => boolean = Object.is) => {
    const getSnapshot = () => selector(state)
    const subscribeWithSelector = (callback: () => void) => {
      let prev = selector(state)
      return subscribe(() => {
        const next = selector(state)
        if (!equalityFn(prev, next)) {
          prev = next
          callback()
        }
      })
    }
    return useSyncExternalStore(subscribeWithSelector, getSnapshot)
  }

  Object.assign(useStore, { getState, setState, subscribe })
  return useStore
}
```

这其实就是一个**发布-订阅系统（pub/sub）**。
Zustand 内部会用 selector 的返回值决定是否通知 React 更新。

> selector 是一个函数。
> 返回值变化时执行 callback。

是不是很熟悉。

对，这和 Vue 的 computed 与 watch 如出一辙：

```ts
const computedValue = computed(() => selector(store))
watch(computedValue.value, callback)
```

甚至可以更底层地写成：

```ts
effect(() => {
  selector(store)
  callback()
})
```

那么唯一不足的就是 store 他不是**响应式数据**。
换句话说，把**发布-订阅系统（pub/sub）**换成**观察者模式**也是可以啊，只要我可以通知到触发 callback 就行。

但如果我用 Proxy 给它加上 reactive 呢？
我是不是就能拥有一个真正的、跨框架的 reactive store？

## 感想

那一刻，我真的有点兴奋。
我意识到，我不想再被框架的调度束缚。
我想要一个可以在任何地方生效的 store —— 无论 React、Vue、Svelte、甚至纯 JS。

这不只是状态管理的问题，而是响应式范式的统一。

## 后记

这是`templify-form`系列的第二篇篇文章，主要阐述了 `useSyncExternalStore` 和 `store` 的桥接。
下一篇我将具体阐述`Pub-Sub` 与 `Observer Pattern`。
目录：
【2】[精细化渲染与 useSyncExternalStore：为什么 Zustand 让我难受](https://tearlighting.com/rerender/)
【3】[Pub-Sub 与 Observer Pattern](https://tearlighting.com/useSyncExternalStore/)
【4】[Vue 的 reactive 本质：effect → track → trigger → cleanup → retrack](https://tearlighting.com/store/)
【5】[Reactive Store：让 Vue reactive 通知 React 组件]
【6】Templify Form：从 React Hook Form 到 Form Runtime
【7】Store 的问题：闭包、生命周期与写法哲学
【8】Provider Factory Pattern：让复用更优雅
【9】感想与展望：框架是用来驾驭，不是被驾驭
