# Store 的问题：闭包、生命周期与写法哲学

## 前言

前面几篇文章里，我们一路从 React 的 Fiber 到 useSyncExternalStore，再到自己实现的 ReactiveStore，
似乎一切都走向了完美。
我能自由地掌控更新，能在外部独立运行，不依赖任何框架的生命周期。
甚至在构建 Templify Form 时，它也表现得足够优雅。

但使用久了我开始意识到：
**“自由”的另一面，是“孤独”**。
一个脱离框架生命周期的 store，意味着我必须亲手负责它的生与死。
这，就是我遇到的第一个问题。

## 问题：闭包与生命周期

其实页面级 store 的本质，就是一个全局闭包。
无论你在哪里引入，它的内存都不会因为组件卸载而释放。

这在短生命周期的组件里问题不大，但在大型页面或多路复用场景下，就变成了隐患。
你必须手动管理初始化与销毁，否则数据和监听器会在后台悄悄堆积。

例如现在我的写法：

```ts
interface IDisposablePageStore<TPayload = never> {
  init(payload?: TPayload): void
  dispose(): void
}

export function useStoreLifecycle<TStore extends IDisposablePageStore, TInitPayload extends Parameters<TStore["init"]>>(useStore: TUseStoreInstance<TStore>, initArgs?: TInitPayload) {
  const { init, dispose } = useStoreFields(useStore, ["init", "dispose"])
  useLayoutEffect(() => {
    init?.(...(initArgs ?? []))
    return () => dispose?.()
  }, [])
}
```

init 与 dispose 其实就像是 Vue 的 onMounted 与 onUnmounted。
只是它们不是框架帮我调用的，而是我手动接入 React 的 useLayoutEffect。

这是脱离框架后的代价。
你获得了控制权，却也必须负担生命周期的一切。

## 问题：写法哲学

接下来是更微妙的问题：
同样是 store，我该怎么写？

我曾经反复试过三种写法。

1. 外层直接取 store

   ```ts
   const {
     formStore: { formTemplate, formData },
   } = useTemplifyFormStore.getState()

   const { x } = useXStore.getState()
   const { y } = useYStore.getState()
   const { z } = useZStore.getState()

   const useFormTemplate = () => {
     const prop = "xxx"
     formTemplate.find((x) => x.prop === prop)
     console.log(x)
   }

   const useFormData = () => {
     const prop = "xxx"
     formData[prop]
     console.log(y, z)
   }
   ```

   优点是直接、清晰、性能稳定。
   闭包在组件外初始化，拿到的永远是同一份引用。

   但问题是：

   - 初始化时机不可控，可能早于 Context 或依赖建立；
   - 如果 store 内部需要异步初始化，你得额外判断；
   - 解构太早时，还可能失去响应性。
   - 需要额外手动收集依赖

2. 每个 hook 各自取 store

   ```ts
   const useFormTemplate = () => {
     const {
       formStore: { formTemplate, formData },
     } = useTemplifyFormStore()
     const { x } = useXStore()

     const prop = "xxx"
     formTemplate.find((x) => x.prop === prop)
     console.log(x)
   }

   const useFormData = () => {
     const {
       formStore: { formTemplate, formData },
     } = useTemplifyFormStore()
     const { y } = useYStore()
     const { z } = useZStore()
     const prop = "xxx"
     formData[prop]
     console.log(y, z)
   }
   ```

   这种是最“React 式”的写法——按需取用、结构清晰。
   但一旦项目复杂，store 越来越大，hook 链表就变得臃肿。

   - “每一个组件都像一张解构表。”
   - 我自己看到都觉得头晕。

3. 套一层函数封装上下文
   受到 Vue `setup()` 的启发，我也试过类似方式：

   ```ts
   const setup = () => {
     const {
       formStore: { formTemplate, formData },
     } = useTemplifyFormStore()
     const { x } = useXStore()
     const { y } = useYStore()
     const { z } = useZStore()

     const useFormTemplate = () => {
       const prop = "xxx"
       formTemplate.find((x) => x.prop === prop)
       console.log(x)
     }

     const useFormData = () => {
       const prop = "xxx"
       formData[prop]
       console.log(y, z)
     }

     return {
       useFormTemplate,
       useFormData,
     }
   }
   ```

   这样做的好处是：

   - 生命周期自然契合；
   - 不需要担心初始化时机；
   - 上下文依赖也统一。

我现在依旧采用第 2 种方案——
模块化优先，丑就丑一点。
至少可控。

## 问题：复用

页面级 store 有个天然特点：

- 页面本身几乎不复用；
- store 却往往承载了“很多小逻辑”(hook)的组合。

比如一个页面 store 里，可能长这样：

```ts
export const usePageStore = createUseReactiveStore<IBannerStore>(() => {
  const templifyFormStore = useTemplifyForm()
  const XStore = useX()
  const YStore = useY()
  const ZStore = useZ()
  ...
  return {
    templifyFormStore,
    XStore,
    YStore,
    ZStore,
    init,
    dispose,
  }
})
```

useX / useY / useZ 这些，其实本身就是可复用的逻辑小块。往往就是常说的单一职能原则写的 hook。
你要新开一个 store，完全可以直接复用这些 hook：

```ts
export const useAnotherStore = createUseReactiveStore(() => {
  const templifyFormStore = useTemplifyForm()
  const XStore = useX()
  const OtherStore = useOther()
  ...
  return { templifyFormStore, XStore, OtherStore }
})
```

也就是说：

- 复用的单位，不再是 React 组件，而是 store 内部的逻辑 hook。

但是组件级的复用还是存在，比如`TemplifyForm`。那么，组件级的复用应该如何书写呢。下一篇文章，我们再聊。

回头再看这几个问题，其实都绕不开两个核心：

- 闭包：谁来保存状态？
- 生命周期：谁来决定它何时生，何时死？

一开始我只是想“把状态从 React 手里夺回来”，
但走到这一步，我发现自己绕了一圈——
框架还是得负责时机，只是我多了一个自己控制逻辑的空间。

也许这就是现在的状态：

- store 是我的，生命周期还得跟框架谈谈判。
- 逻辑能不能复用？那就看我 hook 写得漂不漂亮了。

这一篇算是一个小小的中场回顾。
下一篇，Provider Factory Pattern：让复用更优雅。
