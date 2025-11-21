# Provider Factory Pattern：让复用更优雅

## 前言

虽然说 store 用起来很舒服——完全不被框架绑架，可以在任何地方运行。但现实中，总会遇到一个问题：组件复用。
页面级 store 本质上只是多个 hook 的组合，逻辑和视图并非强绑定。
然而，当我们真的想复用一个带逻辑的组件时，问题就出现了。

## 方法

### 当视图与逻辑无强绑定时

如果组件只是负责样式或展示，例如按钮、标题栏、容器类 UI，那么直接用 props drilling 是最直接的做法。

```tsx
<MyButton label="Submit" onClick={handleSubmit} />
```

这样的组件完全独立，也不会受 `store` 影响。
逻辑与视图的分离在这里是自然的——它只接收外部数据，不感知内部状态。

### 当逻辑与视图强绑定时

但有些组件并不只是“显示”。

比如 `TemplifyForm`，它的渲染逻辑高度依赖 `formTemplate` 和 `formData`：

- 每个 `formItem` 的变化都会触发数据同步；
- `formData` 的变化又会触发错误计算；
- 最终通过 `publish` 通知 `React` 执行精细化渲染。

在这种情况下，我们需要将 `store` 传递给内部组件。

最直观的方式是 `props`：

```tsx
<TemplifyForm formStore={useFormStore} />
```

但问题是显而易见的：
随着层级加深，props drilling 很快就变得臃肿。
如果你只是想在某个子组件里改下样式，还得一路传递所有依赖参数，这显然不优雅。

### 引入 Context：让 store 成为隐式依赖

这时就该用 `Context` 了。
通过把 `store` 放到 `Context` 里，我们可以让所有内部组件都能“自然”地访问逻辑层，而不用一层一层传参。

```tsx
export const TemplifyForm = ({ formStore, customFields, ...rest }: ITemplifyFormProvider & ITemplifyFormContentProps) => {
  const value = useMemo(
    () => ({
      formStore,
      customFields: customFields ?? {},
    }),
    [formStore, customFields]
  )

  return (
    <TemplifyFormProvider value={value}>
      <TemplifyFormContent {...rest} />
    </TemplifyFormProvider>
  )
}
```

这样一来，内部组件便可直接通过 `hook` 获取当前的 `formStore`：

```tsx
const { formStore } = useTemplifyForm()
```

这就实现了逻辑复用与样式复用的彻底解耦。

### 组件复用示例

```tsx
<TemplifyForm
  className="grid! grid-cols-[1fr_1fr] items-start!"
  formStore={useFormStore}
  customFields={{
    title: <DefaultFormItem prop="title" className="col-span-full required" />,
    description: <DefaultFormItem prop="description" className="col-span-full" />,
    stream_thumbnail_url: <StreamThumbnailUrl />,
  }}
/>
```

Tailwind IDE 友好，复用灵活。
核心逻辑没变，只是展示方式不同。

### 自定义组件 + 逻辑复用

当你要做自己的 `FormItem` 时，也可以在内部直接订阅 `store`：

```tsx
export function useTemplifyFieldSubscription({ prop }: { prop: string }) {
  const { formStore } = useTemplifyForm()

  // 监听值变化
  formStore((s) => s.formStore.formData[prop])

  // 监听模板变化（注意 i18n 对象需要特殊处理）
  const preItem = useRef({} as any)
  formStore((s) => {
    const item = s.formStore.formTemplate?.find((item) => item.prop === prop)!
    for (const key in item) {
      if (!Object.is(preItem.current[key], item[key])) {
        preItem.current = { ...item }
        break
      }
    }
    return preItem.current
  })

  // 监听错误变化
  formStore((s) => s.formStore.errors[prop])
}
```

你甚至可以直接在组件里写：

```tsx
export const StreamThumbnailUrl = () => {
  useTemplifyFieldSubscription({ prop: "stream_thumbnail_url" })
  const {
    formStore: { formData, formTemplate },
  } = useFormStore()
  ...
}
```

这种写法就像手动收集依赖一样直观。
逻辑层在 store，表现层在组件，两者通过 `Context` 自然衔接。

## 总结

`Provider Factory` 的意义在于：
**让组件复用时不再需要纠结“逻辑在哪、状态在哪**。

- 逻辑统一在 `store`；
- `store` 统一在 `Context`；
- `Provider` 只负责一件事：注册依赖关系

这就是`Factory`的由来——它不是生成组件，而是生成上下文。

有了它，你可以：

- 像 React 一样写 UI；
- 像 Vue 一样控制响应；
- 像 Solid 一样细粒度更新；
- 但一切都在你掌控之中。
