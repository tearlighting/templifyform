# Pub-Sub 与 Observer Pattern 从 JSONP 到 useSyncExternalStore

在上一篇文章中，我聊了 `React` 的 `rerender` 原理和精细化渲染。
这次我们来看看另一种更底层的东西——**通知机制**。

不论是 `useSyncExternalStore`、`Zustand`、`Vue reactive` 还是最古早的事件系统，
它们其实都是同一思想的不同实现：**在合适的时机调用 callback**。

## 回调的原点：JSONP 是浏览器的第一个 Pub-Sub

Pub-Sub 这种思想其实在前端世界里很早就存在了。
要追溯它的起点，得回到一个古老的时代——
AJAX 还不能跨域的年代。

当时浏览器有同源策略，a.com 不能直接请求 b.com 的数据。
但人们发现，<script> 标签居然能跨域执行！
于是“黑科技” JSONP (JSON with Padding) 出现了：

```html
<script src="https://b.com/api?callback=onData"></script>
<script>
  function onData(data) {
    console.log("Got:", data)
  }
</script>
```

服务器返回的不是 JSON，而是一段可执行 JS：

```js
onData({ message: "Hello JSONP" })
```

这不就是最原始的发布订阅吗？

- 你注册了一个函数名（订阅者）
- 服务器执行这个函数（发布者）
- 数据传回来时自动触发 callback

核心思想依旧是两个字：时机 + 回调。

只不过这种方式太野了：

- 服务端能执行任意 JS（安全隐患）
- 只能 GET 请求，不能 POST
- 无法捕获错误，也不能取消

后来 CORS、fetch、WebSocket 出现后，JSONP 被时代淘汰。
但它的灵魂——“通过回调触发异步通知”——一直活着。当然他也不是一无是处，他还在 dev 的热更新里面发光发热。

## Observer Pattern：最早的“响应式”雏形

在软件工程中，Observer Pattern（观察者模式） 是最早成型的通知机制。
它的本质很简单：

> 被观察者（Subject）保存一组观察者（Observers），
> 当状态变化时，通知它们执行。

我们可以写一个最简单的 EventEmitter 来实现它：

```ts
interface IEmitter {
  addListener(type: string, callback: Function): () => void
  removeListener(type: string, callback: Function): void
  emit(type: string, ...args: any[]): void
}
class IEmitter implements IEmitter {
  private _listeners: Map<string, Function[]> = new Map()
  addListener(type: string, callback: Function): () => void {
    if (!this._listeners.has(type)) {
      this._listeners.set(type, [])
    }
    this._listeners.get(type)?.push(callback)
    return () => {
      this.removeListener(type, callback)
    }
  }
  removeListener(type: string, callback: Function): void {
    const callbacks = this._listeners.get(type)
    if (callbacks) {
      const index = callbacks.indexOf(callback)
      if (index !== -1) {
        callbacks.splice(index, 1)
      }
    }
  }

  emit(type: string, ...args: any[]): void {
    const callbacks = this._listeners.get(type)
    if (callbacks) {
      callbacks.forEach((callback) => callback(...args))
    }
  }
}
```

这其实就是现代所有“事件系统”的祖宗。
它能满足几乎所有“订阅变化”的需求。

但问题也很明显：

- 所有 callback 都堆在一起，难以追踪；
- 逻辑分散，无法复用；
- 一旦忘记 removeListener，直接内存泄漏。

当系统复杂后，点对点的观察者模式就显得混乱。
于是更高层的模式——Pub-Sub（发布订阅） 出现了

## Pub-Sub Pattern：解耦的中介者

Pub-Sub 和 Observer 最大的区别是：
引入了中介（Broker）。

在这里，发布者（Publisher）和订阅者（Subscriber）互不认识，
所有通信都交给 Broker 这个“邮局”：

```ts
interface IBlocker<TTopic extends string> {
  subscribe: (topic: TTopic, callback: Function) => () => void // unsubscribe
  unsubscribe(topic: TTopic): void
  publish: (topic: TTopic, data: any) => void
}

interface IPublisher<TTopic extends string> {
  publish(topic: TTopic, ...payload: any[]): void
}

interface ISubscriber<TTopic extends string> {
  subscribe(topic: TTopic, callback: (data: any) => void): () => void // return unsubscribe function
  unsubscribe(topic: TTopic): void
}

export class Blocker<TTopic extends string> implements IBlocker<TTopic> {
  private _listeners: Map<TTopic, Function[]> = new Map()
  subscribe(topic: TTopic, callback: Function) {
    if (!this._listeners.has(topic)) {
      this._listeners.set(topic, [])
    }
    const listenersAlias = this._listeners.get(topic)!
    listenersAlias.push(callback)
    return () => listenersAlias.splice(listenersAlias.indexOf(callback), 1)
  }
  unsubscribe(topic: TTopic) {
    this._listeners.has(topic) && this._listeners.delete(topic)
  }
  publish(topic: TTopic, data?: any) {
    const listeners = this._listeners.get(topic) || []
    listeners.forEach((listener) => listener(data))
    // console.log(listeners)
  }
}
export class Publisher<TTopic extends string> implements IPublisher<TTopic> {
  private _blocker: IBlocker<TTopic>
  constructor(blocker: IBlocker<TTopic>) {
    this._blocker = blocker
  }
  publish(topic: TTopic, data?: any) {
    this._blocker.publish(topic, data)
  }
}
export class Subscriber<TTopic extends string> implements ISubscriber<TTopic> {
  private _subTopics: Set<TTopic>
  private _blocker: IBlocker<TTopic>
  constructor(blocker: IBlocker<TTopic>) {
    this._subTopics = new Set()
    this._blocker = blocker
  }
  subscribe(topic: TTopic, callback: (data: any) => void) {
    this._subTopics.add(topic)
    const unsubscribe = this._blocker.subscribe(topic, callback)
    return () => {
      // this._subTopics.delete(topic)
      unsubscribe()
    }
  }

  unsubscribe(topic: TTopic) {
    this._subTopics.delete(topic)
    this._blocker.unsubscribe(topic)
  }
}
```

这种模式的优点显而易见：

- 订阅和发布彻底解耦；
- 不再关心是谁触发的，只管响应事件；
- 更容易进行横向抽离和复用。

但更重要的是，它成为了现代前端状态系统的灵魂。

## React：useSyncExternalStore = 官方 Pub-Sub

React 的 useSyncExternalStore 本质上就是一个 官方 Pub-Sub 桥梁。
只不过它的发布者是你的外部 store，
订阅者是 React 内部的 Fiber。

```ts
const state = store.getSnapshot()

useSyncExternalStore(
  store.subscribe, // 注册监听
  store.getSnapshot // 获取最新值
)
```

每当 store.publish() 时，React 的内部回调会被触发，
然后对比新旧 snapshot，
如果不同，就标记该 fiber 为 dirty，
从 root fiber 开始重新 reconcile。

这不就是你手写的 Pub-Sub 吗？
只不过 React 把它系统化了。

Zustand 做的事也差不多，只是加上了 selector 和浅比较。
selector 返回的值一旦变化，就触发 listener，这也是发布订阅的一个变种。

## Vue：极致自动化的 Observer

而 Vue 则是另一条路线。
它不让你显式订阅，而是自动帮你收集依赖。

```ts
const state = reactive({ count: 0 })
effect(() => {
  console.log(state.count)
})
state.count++
```

这就是标准的 Observer Pattern。
每个响应式属性在 get 时记录依赖，
在 set 时触发 trigger，
然后调度对应的 effect 重新执行。

所以：

- React → 手动发布订阅；
- Vue → 自动观察触发；

其实 signal 也大差不差

# 后记

所以不论是 Vue、React、Signal,甚至是 Promise，它们的内核都是同一件事，**在正确的时机，调用一个回调**。下一篇将着重介绍一下 Vue 的响应式, 其实非常简单。

目录：
【2】[精细化渲染与 useSyncExternalStore：为什么 Zustand 让我难受](https://tearlighting.com/rerender/)
【3】[Pub-Sub 与 Observer Pattern](https://tearlighting.com/useSyncExternalStore/)
【4】[Vue 的 reactive 本质：effect → track → trigger → cleanup → retrack](https://tearlighting.com/store/)
【5】[Reactive Store：让 Vue reactive 通知 React 组件]
【6】Templify Form：从 React Hook Form 到 Form Runtime
【7】Store 的问题：闭包、生命周期与写法哲学
【8】Provider Factory Pattern：让复用更优雅
【9】感想与展望：框架是用来驾驭，不是被驾驭
