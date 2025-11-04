# Templify Form：从 React Hook Form 到 Form Runtime

## 前言

终于到了 templify-form。

回顾一下，前面五篇讲了响应式、Fiber、精细化渲染、useSyncExternalStore、Reactive Store……
一路走到现在，这个系列的终点自然要落在一个具体的应用上。

我人生的第一个工作是在苏州的 Qisda 担任软件工程师。
可能是制造业的关系，**表格和表单**特别多。
一开始完全不懂，还在用 jQuery。后来一位同事离职，留下了一堆 Vue 的代码，我阴差阳错接手了，那是我和 Vue 的第一次相遇。

第一次摸 Vue 的时候，说真的，挺震撼的。

```tsx
const count = ref(0)
const add = () => {
  count.value++
}

<template>
  <div>{{ count }}</div>
  <button @click="add">add</button>
</template>
```

要是用原生 DOM 或 jQuery，这几行得写半天。
那时候的我真心觉得——这就是未来。

不过 Vue 熟练后我发现问题了。

`ElementUI` 的 `ElTable` 很舒服，传个 `tableData` 再条件渲染 `ElTableColumn` 基本就完事。
我甚至直接封装了一下，通过具名插槽处理特殊列，非常顺滑。

但是表单就不一样了。
表单多、字段多、验证逻辑多，越写越累。
我那时候就想：**能不能让表单也像表格那样，通过模板自动渲染？**

于是最早的 templify 雏形就这样出现了。
条件渲染、加上简单验证，我已经挺满意了。

## 从 Vue 到 React，再到「失控」

后来我换了框架。
换了 React，一切烟消云散。

我不想再去搞 reactive，于是用 useState + formTemplate + formData 重写了一版。
能跑，但不爽。特别是到了日本之后，公司项目里都在用 React Hook Form (RHF)。

RHF 确实强，但问题是：

- 太重；
- 脱不开 Fiber；
- 一旦跨框架，就地爆炸。

我最难受的是：**我失去了对 formData 的掌控权**,我必须在 hooks 里面才能定义真正定义 form,就整个 hook 搞得很臃肿。

每次表单更新都要 rerender 整棵树，tiny-react 写完后我才真正意识到自己想要什么——**我不想被框架绑架**。

我想用 OOP 的思维，从上层去统筹这个问题。
一个能跨端、跨框架的 `runtime form`。

## 实现

其实一开始的想法很简单。

```ts
interface IVaildator {
  validate(value: Record<string, any>): { errors: Record<string, string>; isValid: boolean }
}

interface IFormStore {
  formData: Record<string, any>
  formTemplate: Record<string, any>
  validator: IVaildator
}
```

如果能实现一个 IVaildator，表单逻辑基本就稳了。
用 Zod 做验证其实也很简单。

```ts
export type TValidateRes<TProp extends string> =
  | {
      valid: true
    }
  | {
      error: Record<TProp, string>
      valid: false
    }

export interface IValidator<TForm extends Record<string, any>> {
  validate(value: TForm): TValidateRes<keyof TForm & string>
}

export class ZodValidator<TForm extends Record<string, any>> implements IValidator<TForm> {
  constructor(private _schema: ZodObject<any>) {}
  validate(value: TForm): TValidateRes<keyof TForm & string> {
    const { success, error } = this._schema.safeParse(value)
    if (success) {
      return { valid: success }
    } else {
      const errorNew = error!.issues.reduce((acc, err) => {
        const fieldName = err.path.join(".")
        acc[fieldName as keyof TForm & string] = err.message
        return acc
      }, {} as Record<keyof TForm & string, string>)
      return { error: errorNew, valid: success }
    }
  }
}
```

有了这个之后，验证系统就成型了。
我只要实现这个接口，整个 TemplifyForm 就能自我驱动。

```ts
export interface ITemplifyForm<
  TScheme extends ZodObject<any>,
  TResolveCxt extends any,
  TFormData extends z.infer<TScheme> = z.infer<TScheme>,
  TKey extends string & keyof z.infer<TScheme> = string & keyof z.infer<TScheme>,
  TFormTemplate extends IFormTemplateItem<TKey, TResolveCxt, TFormData> = IFormTemplateItem<TKey, TResolveCxt, TFormData>
> {
  /**
   * publish 单行错误
   * @param prop
   * @returns
   */
  validateField: (prop: TKey) => void
  /**
   *
   * publish 所有错误
   */
  validateAll: () => void
  /**
   * 手动设置错误并publish
   * @param key
   * @param error
   * @returns
   */
  setError: (key: TKey, error: string) => void
  /**
   * 重新设置formData,并清空所有错误,最后publish
   */
  reset(data?: Partial<TFormData>): void
  getSnapshot(): Readonly<{
    readonly isValid: boolean
    readonly errors: Partial<Record<TKey, string>>
    readonly formData: TFormData
    readonly formTemplate: TFormTemplate[]
  }>
  /**
   * 设置formData,并publish,react的change事件用
   * @param data
   * @param needPublish 是否触发publish，假如我是自动触发错误的，那我这里其实触发是没有意义的
   * @returns
   */
  setFormData: (data: Partial<TFormData>, needPublish?: boolean) => void
  /**
   * 设置formTemplate,并publish,react修改表单结构用
   */
  setFormTemplate: (
    data: Partial<Record<TKey, Partial<IFormTemplateItem<TKey, TResolveCxt, TFormData>> | ((payload: { formTemplate: TFormTemplate[] }) => Partial<IFormTemplateItem<TKey, TResolveCxt, TFormData>>)>>
  ) => void
}
```

写完这块其实本来可以收工了。实现细节就不过多阐述了。

## 问题：多语言与动态内容

但是——我在日本。
自然就遇到了多语言问题。

label、error、placeholder……
这些如果只是 string，就没法动态切换。

当然，最简单的做法是用 `t()` 包一层。
但是你是条件渲染,你万一有点地方不要用`t()`这就很麻烦，果然是想定义的时候就决定怎么用，我想让**模板本身**就能自适应上下文。

于是我换了思路：
既然 string 不够灵活，那我干脆用 函数对象 来表达。
当然最好就是定义的时候直接注入进去 `context`,但是吧，遇到 React 会很难受，你只能在 hook 里面才能拿到值的话，又要被 fiber 绑架了。
那既然这样，我不如函数调用的时候当参数传入，这样我就可以在组件里面直接调用了。

```ts
export class ResolvableValue<TCtx = any> {
  constructor(private _value: string = "", protected _transformer: (ctx: TCtx, value: string) => string = (_, value) => value) {}
  setValue(value: string) {
    this._value = value
  }
  resolve(ctx: TCtx) {
    return this._transformer(ctx, this._value)
  }
}
```

这样，我就能让一个字段在解析时动态接收上下文。
像 Vue 的 computed，只不过是显式可控版。

之后甚至继承他写了一个控制隐藏错误的 class

```ts
export function createUseTemplifyFormStore<TProp extends string, TTypes extends Partial<Record<TProp, ETemplateType>>, TShape extends Record<TProp, ZodType>, TResolveCxt>({
  formDataPayload,
  formTemplatePayload,
}: IUseFormParam<TProp, TTypes, TShape, TResolveCxt>) {
  const initFormStore = () => {
    //...
    return formStore
  }
  const formStoreIns = initFormStore()

  let autoValidate = false

  const formStore = reactive({ ...formStoreIns.getSnapshot() })

  const subscribeFormStoreChange = () => {
    Object.assign(formStore, formStoreIns.getSnapshot())
  }
  const unsubscribe = formStoreIns.subscribe(subscribeFormStoreChange)
  let unsubscribed = false
  const unsubscribeWrapper = () => {
    if (unsubscribed) return
    unsubscribe()
    unsubscribed = true
  }
  const setError = formStoreIns.setError.bind(formStoreIns)
  const reset = (data?: Partial<typeof formStore.formData>) => {
    data = data ?? (formDataPayload.defaultValues as any)
    formStoreIns.reset(data as any)
  }
  const validateAll = formStoreIns.validateAll.bind(formStoreIns)
  const validateField = formStoreIns.validateField.bind(formStoreIns)
  const setField = <K extends keyof typeof formStore.formData & string>(key: K, value: (typeof formStore.formData)[K]) => {
    formStoreIns.setFormData({ [key]: value } as any, !autoValidate)
    if (autoValidate) {
      formStoreIns.validateField(key as any)
    }
  }
  const setFormTemplate = formStoreIns.setFormTemplate.bind(formStoreIns)

  const enableAutoValidate = () => {
    autoValidate = true
  }
  const disableAutoValidate = () => {
    autoValidate = false
  }
  return createUseStore(() => {
    return {
      formStore,
      unsubscribe: unsubscribeWrapper,
      setError,
      reset,
      validateAll,
      validateField,
      setField,
      setFormTemplate,
      enableAutoValidate,
      disableAutoValidate,
    }
  })
}
```

最后就可以像下面这样用：

定义:

```tsx
const props = ["userName", "password", "code"] as const

const zodMap = createZodErrorMap<(typeof props)[number], TI18nKey>()({
  userName: {
    max: "defaultForm.userName.errors.maxLength",
    min: "defaultForm.userName.errors.required",
  },
  password: {
    max: "defaultForm.password.errors.maxLength",
    min: "defaultForm.password.errors.required",
  },
  code: {
    min: "defaultForm.code.errors.required",
  },
})
export const useForm = createUseTemplifyFormWithI18nResolvor({
  formTemplatePayload: {
    props: [...props],
    labels: {
      userName: ({ t }) => t("defaultForm.userName"),
      password: ({ t }) => t("defaultForm.password"),
      code: ({ t }) => t("defaultForm.code"),
    },
    errors: {
      password: ({ t }, value) => {
        return value && t(value as TI18nKey)
      },
      userName: ({ t }, value) => {
        return value && t(value as TI18nKey)
      },
      code: ({ t }, value) => {
        return value && t(value as TI18nKey)
      },
    },
  },
  formDataPayload: {
    shapes: {
      userName: z.string().max(10, zodMap.userName.max).min(1, zodMap.userName.min),
      password: z.string().max(10, zodMap.password.max).min(1, zodMap.password.min),
      code: z.string().length(4, zodMap.code.min),
    },
    defaultValues: {
      userName: "admin",
      password: "123456",
      code: "1234",
    },
  },
})
```

使用:

```tsx
const { formStore, setField } = useForm()
<Form>
  {formStore.formTemplate.map((item) => (
    <Form.Item
      key={item.prop}
      label={item.label.resolve({ t })}
      help={item.error.resolve({ t })}
    >
      <Input value={formStore.formData[item.prop]} onChange={(e) => setField(item.prop, e.target.value)} />
    </Form.Item>
  ))}
</Form>
```

看似复杂，其实就是「Form Runtime」。
一个跨端、可扩展、基于 reactive 的表单系统。

## 问题：Rerender

在 React 里我最讨厌的事，就是一整个 form rerender。
我的目标是——字段级更新。
表单模板变化才重绘，表单项变化独立更新。

所以应该是这样写

```tsx
<Form>
  {formTemplate.map((item) => (
    <TemplifyFormItem key={item.prop} prop={item.prop} />
  ))}
</Form>

const TemplifyFormItem = ({ prop }: { prop: string }) => {
   const {
    formStore: { formTemplate },
    setField,
  } = useTemplifyForm()
  const value = formStore((s) => s.formStore.formData[prop]) as any
  const item = formTemplate?.find((item) => item.prop === prop)!

 return <Form.Item
      label={<span className={item.formItemLabelClassName}>{item.label.resolve({ t })}</span>}
      help={item.error.resolve({ t })}
      validateStatus={item.error.resolve({ t }) ? "error" : ""}
      className={`templifyFormItem ${item.formItemClassName}`}
    >
          {item.type === ETemplateType.input && <Input size="large" value={value} onChange={(e) => setField(item.prop, e.target.value)} className={item.formItemContentClassName} ></input>}
 </Form.Item>
}


```

每个 `TemplifyFormItem` 都自己订阅 `store`，
`formData` 改变只更新自己。
其他字段毫无波动。
真正的「精细化渲染」。

## 后记

到这里，templify-form 已经不再是“表单库”了。
它是一个 runtime form engine。
表单只是表现形式，底层是响应式 + 发布订阅 + DI。

templify-form 让我重新掌控一切。
