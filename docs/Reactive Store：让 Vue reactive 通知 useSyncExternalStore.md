# Reactive Store：让 Vue reactive 通知 useSyncExternalStore

## 前言

在前几篇里，我们已经聊过了 React 的 rerender、本质上的发布订阅、以及 Vue 的 reactive 内核。
到这里其实一切都很自然了：
既然我们知道只要在「合适的时机」去通知 useSyncExternalStore 就能触发更新，
那我们完全可以——直接用 Vue 的 reactive 系统来做这件事。

既然 Vue 已经帮我们实现了完整的 get/set 劫持机制，
那何必自己重新造一个响应式系统呢？
我们只要在 effect 里监听 selector，变化时通知 React 就行了。
简单、高效、优雅。

## 实现

其实只有两步：

1. 把 store 转换成 reactive 数据；

2. 用 effect + selector 去精细化触发回调。

```ts
const subscribe = ({ callback, selector }: ISubscriberParams<T>) => {
  const runner = effect(() => {
    selector(state.value)
    callback()
  })
  return runner.effect.stop.bind(runner)
}
```

是的，这就完事了。
真的没那么复杂。

而且如果将来出现了更高效的响应式方案（比如 signals），
只需要改掉内部实现，外部逻辑完全不用动。

## 完整代码

```ts
import { effect, ref } from "@vue/reactivity"

export function createStore<T extends object>(initializer: (setData: ISetData<T>) => T) {
  const state = ref<T>(initializer(setData))

  function setData(callback: (state: T) => void) {
    callback(state.value)
  }

  const getState = () => state.value as T
  const setState = (partial: Partial<T> | ((s: T) => void)) => {
    if (typeof partial === "function") {
      partial(state.value)
    } else {
      Object.assign(state.value, partial)
    }
  }

  const subscribe = ({ callback, selector }: ISubscriberParams<T>) => {
    const runner = effect(() => {
      selector(state.value)
      callback()
    })
    return runner.effect.stop.bind(runner)
  }

  return {
    getState,
    setState,
    subscribe,
  }
}

export function createUseStore<T extends Object>(initializer: (setData: ISetData<T>) => T) {
  const store = createStore(initializer)

  function useStoreFactory(): T
  function useStoreFactory<S>(selector: (s: T) => S): S
  function useStoreFactory<S>(selector?: (s: T) => S) {
    return useStore(store, selector)
  }

  return Object.assign(useStoreFactory, {
    setState: store.setState.bind(store),
    getState: store.getState.bind(store),
  })
}

export function useStore<T extends object, S>(store: ReturnType<typeof createStore<T>>, selector?: (s: T) => S): S {
  const defaultSelector = useCallback((s: T) => s, [])
  const unNullableSelector = selector ?? defaultSelector

  const stableSubscriber = useCallback((callback: () => void) => store.subscribe({ callback, selector: unNullableSelector }), [])

  const [stableSelector] = useState(() => () => unNullableSelector(store.getState()))

  return useSyncExternalStore(stableSubscriber, stableSelector)
}
```

## 使用

你依然可以保留传统的 setData 写法。
如果你对响应式系统不熟悉，这一层封装会让你几乎感觉不到区别：

```ts
const loadingStore = createUseStore<ILoadingProvider & { loading: boolean }>((set) => {
  let loading = false

  const startLoading = () => {
    set((store) => {
      store.loading = true
    })
  }

  const finishLoading = () => {
    loading = false
    set({ loading })
  }

  return { startLoading, finishLoading, loading }
})
```

但如果你熟悉 Vue 的 reactive，那就更自由了：
你甚至可以彻底抛弃 setData,完全脱离 React 的 hook 的掌控,直接用 reactive 写自己的 store。

```ts
const loading = reactive({
  current: false,
})

const startLoading = () => {
  loading.current = true
}
const finishLoading = () => {
  loading.current = false
}

const loadingStore = createUseStore<ILoadingProvider & { loading: boolean }>(() => ({
  startLoading,
  finishLoading,
  loading,
}))
```

想多骚有多骚。
`ref`、`computed`、`watch`、`toRefs` 全都可以混着用。
底层只有一层 effect，性能可控，行为稳定。

这里就只使用最底层和最基础的方法了。其他都是延伸，这里就不做说明了。

## 思考

到这里其实有一个很有意思的点：

> 这个 store 和框架本身已经没有什么关系了。

它只是一个中立的响应式数据源。
无论你挂在 React、Vue、甚至 SSR 环境上，只要实现了 subscribe，
React 的 useSyncExternalStore 都能立刻对接上去。

你甚至可以理解为：

> React 负责渲染，Vue reactive 负责通知。
> 两边通过 useSyncExternalStore 建了一条桥

## 后记

这可能是我写过最让我满意的 Store。
没有奇怪的 API，没有重复的闭包，没有多余的中间层。
只保留三个函数：getState, setState, subscribe。
剩下的全部交给 Vue 的 reactive。

一句话总结：

> 我不关心你是谁，只要你能触发 effect，我就能通知 React。
