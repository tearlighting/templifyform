# Vue 的 reactive 本质：effect → track → trigger → cleanup → retrack

## 前言

很多人都知道 Vue 是响应式的。
但你要真问一句：它到底是怎么做到的？
九成的人会模糊回答「Proxy 劫持」。

其实不全是。
Proxy 只是入口，真正的灵魂是五个词：

effect → track → trigger → cleanup → retrack

这就是 Vue 响应式的完整生命周期。
今天我们就把它完整地复现一遍。

## reactive：一层 Proxy 的开始

Vue 的 reactive 很简单，就是包一层 Proxy，
在 get 的时候收集依赖，在 set 的时候触发更新。

我们先写个最小实现：

```ts
function reactive(target: Record<string, any>) {
  return new Proxy(target, {
    get(obj, key, receiver) {
      track(obj, key)
      return Reflect.get(target, key, receiver)
    },
    set(obj, key, value, receiver) {
      obj[key] = value
      trigger(obj, key)
      return Reflect.set(target, key, value, receiver)
    },
  })
}
```

没错，这就已经是 Vue 响应式的雏形。
所有复杂的东西都藏在 track 和 trigger 里。
但是，现在你还不知道 callback 是什么，这就需要 effect 来帮忙了。

## effect：响应式的入口函数

Vue 不会在 get/set 时直接执行回调。
它是靠 effect 来告诉系统“我现在要依赖这个值”。

```ts
let activeEffect: (() => void) | null = null
const effectStack: Function[] = []

function effect(fn: Function) {
  const reactiveEffect = () => {
    cleanup(reactiveEffect)
    activeEffect = reactiveEffect
    effectStack.push(reactiveEffect)
    fn()
    effectStack.pop()
    activeEffect = effectStack[effectStack.length - 1]
  }
  reactiveEffect.deps = []
  reactiveEffect()
}
```

简单解释一下：

执行 fn() 时访问的所有 reactive 值都会触发 get → track()；

effect 会被记录下来，存进依赖表；

下次这个值变化时，通过 trigger() 再次执行这个 effect。

这就是响应式循环的基础。

## track：依赖收集

我们需要用两层 Map 存储依赖：

```ts
const targetMap = new WeakMap<Object, WeakMap<string, Set<Effect>>>() // target -> key -> deps
function track(target: object, key: string | symbol) {
  if (!activeEffect) return
  let depsMap = targetMap.get(target)
  if (!depsMap) targetMap.set(target, (depsMap = new Map()))
  let dep = depsMap.get(key)
  if (!dep) depsMap.set(key, (dep = new Set()))
  dep.add(activeEffect)
  activeEffect.deps.push(dep)
}
```

- 每个对象（target）对应一个 depsMap；
- 每个属性（key）对应一个 dep 集合；
- dep 里放着依赖它的所有 effect。

当 get 被调用时，就自动完成了依赖收集。

## trigger：依赖触发

一旦 set 被触发，我们就找到所有依赖它的 effect 并执行：

```ts
function trigger(target: object, key: string | symbol) {
  const depsMap = targetMap.get(target)
  if (!depsMap) return
  //if you don't get snapshot, it will cause infinite loop
  const effects = getSnapShot(depsMap.get(key))
  effects?.forEach((effectFn) => effectFn())
}
```

就这么简单。
每个依赖这个属性的当前 effect 都会被重新执行。

## cleanup：依赖清理

Vue 有一个非常重要的优化：
每次重新执行 effect 前，要先清理旧依赖。

```ts
function cleanup(effectFn: Effect) {
  const deps = effectFn.deps
  if (deps.length) {
    for (const dep of deps) dep.delete(effectFn)
    deps.length = 0
  }
}
```

否则的话，你每次执行 effect 都会多一份旧依赖，
最后就变成“过期订阅”。
这也是为什么要先 cleanup → 再重新 track。

## retrack：重新收集依赖

当 effect 重新执行时，会重新读取响应式值，
于是又会重新触发 get → track → 把自己重新注册进去。

这就是 retrack ——
响应式系统自我修正的一步。

整个链路形成一个闭环：

```scss
effect(fn)
   ↓
执行 fn → get → track(effect)
   ↓
set → trigger(effect)
   ↓
cleanup + retrack

```

每次修改值，都会重新执行 fn，
而 fn 内部读取了哪些响应式值，就决定了新的依赖关系。

## 总结

这就是 Vue 响应式系统的完整生命周期：
effect → track → trigger → cleanup → retrack。

其实经过上一篇文章的介绍，你完全可以按照这个思路来简化一下

effect->subscribe->publish->unsubscribe->resubscribe
你完全可以按照这样实现一个属于自己的响应式系统。响应式本身其实很简单。

# 后记
