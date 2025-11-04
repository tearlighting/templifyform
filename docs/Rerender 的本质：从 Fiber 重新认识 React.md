# Rerender 的本质：从 Fiber 重新认识 React

## ReRender

现代前端框架的核心都是数据驱动。开发者只需要控制数据，框架帮我们隐藏掉大部分 `DOM` 操作，于是有了那句熟悉的公式：

> UI = f(data)

好处显而易见：你可以专心于业务逻辑，框架会自动帮你更新界面。
毕竟手写 `DOM` 操作（尤其是 `innerHTML`）往往低效又容易出错。

但代价是，`Rerender` 变成了一个**黑箱**。
很多人只是会用，却并不了解它的代价。
想真正理解 `React` 或 `Vue`，必须先理解`Rerender`。

其实最简单的形式就是这样：

```ts
const [count, setCount] = useState(1)
setCount(count + 1)
```

调用 `setCount` → `rerender`。
看似简单，但内部却隐藏着大量复杂的调度、缓存、和性能控制。
只有理解这些，我们才能真正理解框架本身。

## React 的组成

`React` 的架构主要分为三层：

- **Scheduler**（调度器）
- **Reconciler**（协调器）
- **Renderer**（渲染器）

整个流程大致如下,但需要注意的是,React 其实是从 Root 开始更新的,这其实是非常可怕的

```ts
let wip: Fiber //work in progress
let wipRoot: FiberRoot
//Scheduler
function scheduleUpdateOnFiber(fiber: Fiber | FiberRoot) {
  //all updates from root
  wipRoot = getFiberRoot(fiber)
  wip = wipRoot.pendingChildren
  scheduleCallback(workLoop)
}

function workLoop(remainingTime: number) {
  //Reconciler
  while (wip) {
    if (remainingTime < 0) return workLoop
    performUnitOfWork()
  }
  //Renderer
  if (!wip) {
    commit()
  }
}
```

### Fiber：React 的灵魂

`Fiber` 可以说是 `React` 的核心。
所有东西都存在 `Fiber` 上：`DOM`、`Hooks`、`updateQueue`……
本质上它就是一棵链表树结构。

```ts
class Fiber {
  /**
   * ref comes from vnode,if HostFunctionComponent want to use it,then forwardRef is needed.
   */
  ref: VNode["ref"] | null
  /**
   * key comes from vnode.it will be used to diff algorithm
   */
  key: string | null
  /**
   * type comes from vnode,it can be a string,function. it will be use to diff algorithm
   */
  type: string | Function | undefined | null
  /**
   * props comes from vnode,it will be used to diff algorithm,create real dom, mark update,etc.
   */
  props: Partial<{ id: string; children: VNode[] | string; className: string } & Record<string, any>> | null
  /**
   * real dom
   */
  stateNode: HTMLElement | null
  /**
   * tag is defined by type,it can be FunctionComponent、ClassComponent、HostComponent、HostText,etc.
   */
  tag: EFiberTags | null
  /**
   * child fiber node
   */
  child: Fiber | null
  /**
   * sibling fiber node
   */
  sibling: Fiber | null
  /**
   * return fiber node
   */
  return: Fiber | null
  /**
   * marking flags,like Placement,Deletion,Update,Ref,etc.
   */
  flags: EFiberFlags
  /**
   *
   * index is used to diff algorithm to defined Placement and Deletion
   */
  index: number | null
  /**
   * current fiber node when committed
   */
  alternate: Fiber | null
  /**
   * bubble from child fiber node
   */
  subtreeFlags: number = 0
  /**
   * the fiber node need to be delete.coming from diff algorithm
   */
  deletions: Fiber[] = []
  /**
   * the point to hook's (linked list) first node
   */
  memoizedState: Hook | null = null
  /**
   * circular linked list which bubble from child fiber node, like useEffect,useLayoutEffect’s callback,etc.
   */
  updateQueue: UpdateQueue = null
  /**
   * use as key to find context
   */
  contextType:any
  /**
   * context real value
   */
   contextValue: any = null
   ...
}
```

### scheduler

当你触发一次 `Hook`（如 `setState`、`useReducer`、`useSyncExternalStore`）时，
`React`会创建一个更新任务，由`Scheduler`进行调度。

`Scheduler`有两块核心逻辑：

- 1. `最小堆算法`（从任务堆中取优先级最高的任务。通过数组模拟二叉树,我第一次见也感觉惊为天人）；
- 2. `MessageChannel`（生成宏任务以异步调度）。

为什么不用 `setTimeout` 或 `requestAnimationFrame`？
因为：

- `setTimeout` 超过 4 层嵌套会强制延迟 4ms；
- `requestAnimationFrame` 在渲染前触发，会阻塞渲染；
- 只有 `MessageChannel` 既稳定又能异步。

```ts
//create task
function useMacroTask({ scheduler }: { scheduler: Heap<ITask> }) {
  const { port2, port1 } = new MessageChannel()
  port2.onmessage = () => {
    let task = scheduler.peek
    while (task) {
      //if do't have time,then break
      if (!haveTime()) {
        break
      }
      const cb = task.callback
      const next = cb?.()
      if (typeof next === "function") {
        task.callback = next as ITask["callback"]
      } else {
        scheduler.extractTop()
      }
      task = scheduler.peek
    }
    // if has remaining task,then schedule again
    if (task) {
      port1.postMessage(null)
    }
  }
  return {
    port2,
    port1,
  }
}

function glueScheduler() {
  const { createTask } = useCreateTask()
  const scheduler = createHeap<ITask>()
  const { port1 } = useMacroTask({ scheduler })
  //add task to scheduler and schedule
  function scheduleCallback(callback: ITask["callback"], priority: EPriorityLevel = EPriorityLevel.normal) {
    const task = createTask(callback, priority)
    scheduler.insert(task)
    port1.postMessage(null)
  }

  return {
    scheduleCallback,
  }
}
```

调用 `setState`，通过`scheduleCallback`就是往 Scheduler 中推入一个任务。
它会被 `MessageChannel` 异步唤醒，进入`workLoop`

### Reconciler

`Reconciler`是`React`的核心，它标记了：

- 哪些节点要更新(`Update`)；
- 哪些要删除(`Deletion`)；
- 哪些要新建(`Placement`)。
- 那些回调要执行(`UpdateQueue`)；

执行逻辑是一个深度优先的循环`child fiber`=>`sibling fiber`=>`return fiber`：

```ts
function performUnitOfWork() {
  //when update, this function will use diff algorithm ,including marking PlaceMent,Deletion
  beginWork(wip)
  //DFS child,then sibling
  if (wip?.child) {
    wip = wip.child
    //return is very strange but this is the core of time slicing
    return
  }
  //when update,this function will mark Update,Ref .etc and bubble flags and updateQueue to parent
  completeWork(wip)

  let next = wip
  //find sibling
  while (next) {
    if (next.sibling) {
      wip = next.sibling
      return
    }
    next = next.return
    completeWork(next)
  }
  wip = null
}
```

这就是所谓的时间切片(`time slicing`)。
React 不是递归，而是“分步推进”。
每次执行一点点，留出时间给主线程，避免阻塞。

#### beginWork

在 concurrent 模式下，会通过`bailoutOnAlreadyFinishedWork`跳出，实现性能的提升。
但是这其实也算是非常苛刻了

- `props`和`context`必须引用相等
- `React.memo`的话是必须`ShadowEqual`
- `lane`决定是跳过整棵子树还是只能跳过当前节点
  可能大家比较常见的也就是`Outlet`组件了吧，要不然 `rerender` 会更加可怕。

```ts
function beginWork(wip: Fiber) {
  //refine diff logic.if don't have update,just return
  if (bailoutOnAlreadyFinishedWork(wip)) return
  const tag = wip.tag!
  const func = (isFiberTag(tag) ? tagsStrategy[tag] : null) ?? tagsStrategy.default
  func(wip)
}

const tagsStrategy: Partial<Record<EFiberTags, (wip: Fiber | null) => any>> & {
  default: (wip: Fiber | null) => any
} = {
  default: () => {},
  [EFiberTags.Fragment]: () => {},
  [EFiberTags.HostComponent]: reconcilerHostComponentChildren,
  [EFiberTags.ClassComponent]: reconcilerClassComponentChildren,
  [EFiberTags.FunctionComponent]: reconcilerFunctionComponentChildren,
  [EFiberTags.HostText]: reconcilerHostTextChildren,
  [EFiberTags.ForwardRef]: reconcilerFunctionComponentChildren,
}

export function reconcilerFunctionComponentChildren(wip: Fiber) {
  //handle hooks. I will explain it in hooks chapter.
  renderWithHooks(wip)
  //nomally, ref is not in props.if you want to use ref,you need to use forwardRef to pass it.
  const children = wip.tag === EFiberTags.ForwardRef ? wip.type(wip.props, wip.ref) : wip.type(wip.props)
  //diff Fiber with VNode
  reconcilerChildren(wip, children)
}

export function reconcilerChildren(returnFiber: Fiber, children: VNode | string | (VNode | string)[]) {
  //normalize
  const newChildren = normalizeChildren(children)
  /**
   * the fiber was handled last time.it use to create linked list.
   */
  let previousNewFiber: Fiber | null = null
  function linkFiber(newFiber: Fiber) {
    if (previousNewFiber) {
      previousNewFiber.sibling = newFiber
    } else {
      returnFiber.child = newFiber
    }
    previousNewFiber = newFiber
  }
  /**
   * child on the alternate tree
   */
  let oldFiber = returnFiber.alternate?.child ?? null
  /**
   *  newChildren's index
   */
  let i = 0
  /**
   * use to marking Placement if need.
   */
  let lastPlacedIndex = 0
  /**
   *is mount or update
   */
  let shouldTrackSideEffects = !!returnFiber.alternate
  /**
   * the fiber was handled next time.it use to create linked list.
   */
  let nextOldFiber = null
  /**
   * reuse alternate
   * @param newFiber
   * @param oldFiber
   */
  function reuseAlternateFiber(newFiber: Fiber, oldFiber: Fiber) {
    newFiber.alternate = oldFiber
    oldFiber.alternate = newFiber
  }
  //mount. don't need to reuse. just create new fiber
  if (!oldFiber) {
    for (; i < newChildren.length; i++) {
      const newChildrenVNode = newChildren[i]
      if (newChildrenVNode === null) {
        continue
      }
      const newFiber = createFiber(newChildrenVNode, returnFiber)
      //try to marking placeMent
      lastPlacedIndex = placeChild(newFiber, lastPlacedIndex, i, shouldTrackSideEffects)
      linkFiber(newFiber)
    }
  } else {
    //update
    //try to reuse old fiber.
    for (; oldFiber && i < newChildren.length; i++) {
      const newChildrenVNode = newChildren[i]
      if (newChildrenVNode === null) {
        continue
      }

      //if the order is changed, we need break the loop by set oldFiber equal null.
      //for exmaple. when old fiber'child index is 1,2,3,4,5, but new order is 5,4,3,2,1.
      if (oldFiber.index && oldFiber.index > i) {
        nextOldFiber = oldFiber
        oldFiber = null
      } else {
        //prepare for next loop
        nextOldFiber = oldFiber.sibling
      }
      //compare key and tag.if they are same,that we can reuse it.
      if (!sameNode(newChildrenVNode, oldFiber)) {
        //if we can't reuse it. we need to recover the old fiber.
        if (!oldFiber) oldFiber = nextOldFiber
        break
      }
      //reuse it
      const newFiber = createFiber(newChildrenVNode, returnFiber)
      reuseAlternateFiber(newFiber, oldFiber!)
      //try to marking placeMent
      lastPlacedIndex = placeChild(newFiber, lastPlacedIndex, i, shouldTrackSideEffects)
      linkFiber(newFiber)
      oldFiber = nextOldFiber
    }

    //if all of new children can be reused, we need marking the rest old fiber to deletion.
    if (i === newChildren.length) {
      oldFiber && deleteRemainingChildren(returnFiber, oldFiber)
    } else {
      //create a map to cache the remaining old fiber. O(1) time to find the old fiber by key.
      const map = mapRemainingChildren(oldFiber)
      //start new loop to reuse old fiber
      while (i < newChildren.length) {
        const newChildrenVNode = newChildren[i]
        const newFiber = createFiber(newChildrenVNode, returnFiber)
        newFiber.index = i
        const key = newFiber.key ?? newFiber.index!.toString()
        if (map.has(key)) {
          const alternate = map.get(key)
          reuseAlternateFiber(newFiber, alternate!)
          map.delete(key)
        }
        lastPlacedIndex = placeChild(newFiber, lastPlacedIndex, i, shouldTrackSideEffects)
        linkFiber(newFiber)
        i++
      }
      //marking the remaining old fiber to deletion.
      for (let [_, alternate] of map.entries()) {
        deleteRemainingChildren(returnFiber, alternate)
      }
    }
  }
}
```

而`reconcilerChildren`就是大名鼎鼎的 `diff` 算法了。我这里就不做太多赘述。

简单来说，react 官方认为，大部分的 `dom` 只是属性的变更，所以现在的逻辑是顺序比较，通过 `type` 和 `key` 来判断复用，能复用就复用。不想就跳出循环，生成一个 Map 去找复用，然后通过位运算打标记。

#### completeWork

可以看到新增的离屛 dom 是直接创建等上树的，而更新的 挂载 DOM、标记更新、冒泡 effect 队列，最终冒泡到 root 上。

```ts
function completeWork(wip: Fiber) {
  const current = wip.alternate
  const tag = wip.tag!
  //mount
  if (!current) {
    //createInstance
    tagsCreateInstanceStrategy[tag]?.(wip)
    //apendChild
    if (wip.stateNode && tag === EFiberTags.HostComponent) {
      appendAllChildren(wip.stateNode as HTMLElement, wip.child)
    }
    //add props to dom
    finalizeInitialChildren(wip)
  } else {
    //reuse dom,diff Props,mark update
    tagsUpdateComponetStrategy[tag]?.(wip)
    //mark ref
    markRef(wip)
  }
  //bubble flags and updateQueue
  bubbleProperties(wip)
}

function bubbleProperties(wip: Fiber) {
  let effectQueue: Effect | null = null
  let child = wip.child ?? (wip as unknown as FiberRoot).pendingChildren
  let subtreeFlags = 0
  while (child) {
    subtreeFlags |= child.subtreeFlags
    subtreeFlags |= child.flags
    if (child.tag === EFiberTags.FunctionComponent || child.tag === EFiberTags.ForwardRef) {
      effectQueue = mergeEffectQueues(effectQueue, child.updateQueue)
    }
    child = child.sibling
  }
  wip.subtreeFlags |= subtreeFlags
  if (wip.tag === EFiberTags.FunctionComponent || wip.tag === EFiberTags.ForwardRef) {
    if (effectQueue) wip.updateQueue = mergeEffectQueues(wip.updateQueue as Effect, effectQueue)
  } else {
    const host = getHostFunctionComponentFiber(wip)
    if (host && effectQueue) {
      host.updateQueue = mergeEffectQueues(host.updateQueue as Effect, effectQueue)
    }
  }
}
```

### Renderer

`commitWork`又可以分为`beforeMutation`,`mutation`,`layout`三个阶段.`beforeMutation`卸载 Ref,`mutation`根据 dom 的标记来更新 dom,`layout`执行重新绑定，执行 `useLayoutEffect`的回调。最后异步调用`useEffect`的回调

Renderer 分三个阶段：

- 1. `beforeMutation`：卸载旧 `ref`；

- 2. `mutation`：根据 `flags` 更新 `DOM`；

- 3. `layout`：重新绑定 `ref`，执行 `layoutEffect`。

```ts
function commit() {
  if (!wipRoot || !wipRoot.pendingChildren) return
  commitWork(wipRoot.pendingChildren)
  //excharge alternate
  wipRoot.current = wipRoot.pendingChildren
  wipRoot.pendingChildren = createWorkInProgress(wipRoot.current)
  wipRoot.pendingChildren.return = wipRoot as any
  /**
   * commit layout effects synchronously
   */
  flushEffects(wipRoot.updateQueue, [EEffectTag.layoutEffect, EEffectTag.imperativeHandle, EEffectTag.syncExternalStore])
  const rootEffects = wipRoot.updateQueue as Effect | null
  /**
   * comit passive effects asynchronously
   */
  setTimeout(() => {
    flushEffects(rootEffects, [EEffectTag.passiveEffect])
  })
  wipRoot!.updateQueue = null
  wip = null
}

export function commitWork(fiber: Fiber) {
  //mount
  if (!fiber.alternate) {
    appendAllChildren(fiber.return!.stateNode!, fiber.child)
    const wipRoot = getFiberRoot(fiber)
    commitAttachRef(wipRoot.pendingChildren)
  } else {
    //  because of recursing, layout don't call layout Effects before exchange alternate
    if (!(fiber.flags === 0 && fiber.subtreeFlags === 0)) {
      beforeMutation(fiber)
      mutation(fiber)
      layout(fiber)
      commitWork(fiber.child)
    }
    commitWork(fiber.sibling)
  }
}

function beforeMutation(fiber: Fiber) {
  // 1. getSnapshotBeforeUpdate
  // if (wip.tag === EFiberTags.ClassComponent && wip.instance?.getSnapshotBeforeUpdate) {
  //   const snapshot = wip.instance.getSnapshotBeforeUpdate()
  //   wip.instance.__snapshot = snapshot
  // }
  // 2.remove old ref
  if (fiber.flags! & EFiberFlags.Ref) {
    patchRef(fiber.alternate?.ref!, null)
  }
  // 3. can do other things to control old dom
}
/**
 * update dom by flags
 * @param fiber
 */
function mutation(fiber: Fiber) {
  if (fiber.flags & EFiberFlags.Placement) {
    commitPlacement(fiber)
  }
  if (fiber.flags & EFiberFlags.Update) {
    // console.log(fiber.flags & EFiberFlags.Update, fiber)
    commitUpdate(fiber)
  }
  if (fiber.flags & EFiberFlags.Deletion) {
    commitDeletion(fiber)
  }
}
function layout(fiber: Fiber) {
  if (fiber.flags & EFiberFlags.Ref) {
    // set new ref
    patchRef(fiber.ref!, fiber.stateNode)
  }
}
```

也可以看到`useEffect`队列是异步执行的

## React Hooks: 链表、闭包与顺序

`Hook` 的本质就是一个链表。
每个 `Hook` 都记录上一次的状态（`memoizedState`），
形成一条链。

```ts
interface Hook<T = any> {
    /**
     * The memorized state of the hook
     */
    memorizedState?: Effect | State | Ref | Memo | Callback
    /**
     * The queue of updates for the hook
     */
    queue?: Update<T> | null
    /**
    /**
     * The next hook in the chain
     */
    next?: Hook | null
    /**
     * update for useState
     */
    updateQueue: {
      /**
       *circular linked list to update useState
       */
      pending: Update<T> | null
}

/**
 * FunctionComponent fiber is rendering
 */
let currentlyRenderingFiber: Fiber | null = null
/**
 * use it to link linked list
 */
let workInProgressHook: Hook | null = null
/**
 * alternate's memoizedState Hooks
 */
export let currentHook: Hook | null = null
export function renderWithHooks(wip: Fiber) {
  //initialize
  currentlyRenderingFiber = wip
  currentlyRenderingFiber.memoizedState = null
  workInProgressHook = null
  currentlyRenderingFiber.updateQueue = null
}

export function updateWorkInProgressHook(): Hook {
  let hook: Hook
  const current = currentlyRenderingFiber!.alternate
  // Mount
  if (!current) {
    hook = { memorizedState: null, next: null, updateQueue: { pending: null } }
    if (workInProgressHook) {
      //add hook to linked list
      workInProgressHook = workInProgressHook.next = hook
    } else {
      //memoizedState will point to the first hook
      currentlyRenderingFiber!.memoizedState = workInProgressHook = hook
    }
  } else {
    //Update
    currentHook = currentHook?.next ?? current.memoizedState!
    //clone to avoid change old value
    hook = cloneHook(currentHook)
    if (workInProgressHook) {
      workInProgressHook = workInProgressHook.next = hook
    } else {
      workInProgressHook = currentlyRenderingFiber!.memoizedState = hook
    }
  }
  //compute new state for useState
  processUpdateQueue(hook)
  return hook
}

```

`React` 在渲染组件时重新走一遍`Hook` 链表，
每个 `Hook` 更新自己的状态。
因为链表顺序固定，所以不能在条件或循环里写`Hook`。

你可以理解为：

- `Hook` 是一条“记忆链”，每次渲染都要完整重走一遍。

```ts
function useReducer<T extends any>(reducer: ((state: T) => T) | null, initialState: T | (() => T)) {
  const hook = updateWorkInProgressHook()
  //mount
  if (!currentlyRenderingFiber?.alternate) {
    hook.memorizedState = initialState instanceof Function ? initialState() : initialState

    const dispatch = (action: T | ((pre: T) => T)) => {
      dispatchReducerAction(currentlyRenderingFiber!, hook, reducer, action)
    }
    hook.updateQueue = { pending: null, dispatch }
  }
  return [hook.memorizedState, hook.updateQueue.dispatch] as [T, (action: T | ((pre: T) => T)) => void]
}

interface Update<T> {
  action: T | ((prev: T) => T)
  next: Update<T> | null
}

function dispatchReducerAction<T extends any>(fiber: Fiber, hook: Hook, reducer: ((state: T) => T) | null, action: T | ((pre: T) => T)) {
  const update: Update<T> = { action: reducer ?? action, next: null }
  if (hook.updateQueue?.pending === null) {
    hook.updateQueue.pending = update
  }
  const queue = hook.updateQueue.pending
  //create circular linked list
  if (queue.next === null) {
    update.next = update
  } else {
    update.next = queue.next
    queue.next = update
  }
  //point to last node
  hook.updateQueue.pending = update
  const wip = { ...fiber }
  wip.alternate = fiber
  fiber.alternate = wip
  //start update(scheduler and workloop)
  //this is the core of reactive
  scheduleUpdateOnFiber(wip)
}
```

再来看 useReducer,`dispatchReducerAction`内部他帮你调用了`scheduleUpdateOnFiber`,这下是不是都通了，这就是`rerender`的本质。

## React rerender 的问题

其实知道原理之后，你会发现一些问题，至少对我来说的问题，用的不爽的地方。

- 1. `setState`的不可控异步

Scheduler 异步调度后，更新何时完成？不可知。
复杂逻辑里必须依赖 useEffect，容易失控。
就比如说，我之前做过一个 日期 Scheduler 的组件，可以无限滚动显现工作，日期随着滚动内容而变化，同时也可以主动选择日期滚到对于位置，而且加载数据方式也不相同。起初我并没有使用 context，只能通过 useEffect 监听+状态机来控制，就感觉绕了一大圈。

- 2. hooks 的局限性

`Hook` 依附于 `Fiber`，脱离`React`就没生命。
无法跨框架、无法跨页面、状态分散。
props drilling,这无意与饮鸩止渴

- 3. fiber 的局限性

每次都要从`rootFiber`开始更新，虽然有`bailout`,但肯定从定义`hook`的 fiber 开始进行`rerender`。
除非手动加 `React.memo`，否则整个子树都会重新执行函数体。
每次调用一个 `setState`，整棵树都得重新走一遍。
自由的代价，就是性能。

## 解药 useSyncExternalStore

我第一次感到恐惧。
越学越明白，越明白越害怕。
我开始怀疑——是不是没有什么能真正让我“掌控”更新？

直到遇见`useSyncExternalStore`。
`Zustand`让我看到一丝希望。
只有通知才会更新,如果内部使用的数据变化,我不通知外部,我就可以 `bailout` 更多的 `fiber`。

我突然想起以前写过的 Sokoban 跨端渲染，
当时我用过类似机制，只是没意识到它的意义。
现在我明白了：

- 不管是 `Store` 还是 `Hook`，本质都是闭包。
- 而闭包，被 `React` 藏在内部，开发者根本无法掌控。

既然如此——那就自己写。
我自己管理闭包，我自己控制`publish`。
不依赖任何框架，也能通知任意 UI 层。
这才是真正的自由。

## Store 的发想

那一刻，我第一次产生了一个念头：

- `UI = f(data)`
- 那么，是否可以进一步——
- `data = store？`

这个想法像恶魔的低语，一直在我脑海回荡。
我知道，我必须实现它。

## 后记

这是`templify-form`系列的第一篇文章，主要阐述了 `React` 的 `rerender` 原理，以及一些的问题。具体请参考我的[tiny-react](https://tearlighting.com/tiny-react/)记录。下一篇我将具体阐述`useSyncExternalStore`以及`store`的感想。
目录：
【2】[精细化渲染与 useSyncExternalStore：为什么 Zustand 让我难受](https://tearlighting.com/rerender/)
【3】[Pub-Sub 与 Observer Pattern](https://tearlighting.com/useSyncExternalStore/)
【4】[Vue 的 reactive 本质：effect → track → trigger → cleanup → retrack](https://tearlighting.com/store/)
【5】[Reactive Store：让 Vue reactive 通知 React 组件]
【6】Templify Form：从 React Hook Form 到 Form Runtime
【7】Store 的问题：闭包、生命周期与写法哲学
【8】Provider Factory Pattern：让复用更优雅
【9】感想与展望：框架是用来驾驭，不是被驾驭
