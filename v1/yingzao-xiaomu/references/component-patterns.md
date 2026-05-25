# 组件设计模式映射

## 格门之法 — 参数化组件

适用于：接受配置的功能组件

```typescript
// 标准参数化组件结构
interface PanelProps {
  // 必选：门洞宽度（固定尺寸）
  title: string;
  
  // 可选：窗棂样式（可变装饰）
  variant?: 'default' | 'outlined' | 'filled';
  
  // 子内容：格眼填充
  children: React.ReactNode;
  
  // 回调：开合事件
  onClose?: () => void;
}

function Panel({ title, variant = 'default', children, onClose }: PanelProps) {
  // ...
}
```

## 栏杆之法 — 守卫组件

适用于：输入验证和访问控制

```typescript
// 边界守卫 — 在入口处拦截
function GuardedForm({ onSubmit }: FormProps) {
  const schema = z.object({
    email: z.string().email(),     // 格眼之法：格式校验
    age: z.number().min(0).max(150), // 寻杖之法：范围约束
  });
  
  const form = useForm({ resolver: zodResolver(schema) });
  // 校验在入口完成，内部代码无需再检查
}
```

## 隔截之法 — 分区组件

适用于：关注点分离的布局组件

```typescript
// 功能分区，互不干扰
function DashboardLayout() {
  return (
    <Layout>
      <Sidebar />      {/* 导航区 */}
      <Main>            {/* 内容区 */}
        <Header />      {/* 头部区 */}
        <Content />     {/* 主体区 */}
      </Main>
    </Layout>
  );
}
```

## 佛道帐之法 — 封装组件

适用于：隐藏复杂子系统的 Facade

```typescript
// 外观统一，内部复杂结构隐藏
function PaymentWizard(props: PaymentWizardProps) {
  // 内部管理：步骤状态、表单、验证、支付调用
  // 外部只看到：onSuccess / onError
  return (
    <StepProvider>
      <StepOne />
      <StepTwo />
      <StepThree />
    </StepProvider>
  );
}
```

## 藻井之法 — 装饰层组件

适用于：表现层与逻辑层分离

```typescript
// 业务逻辑与视觉样式独立
function DataTable<T>({ data, columns, renderCell }: DataTableProps<T>) {
  // 数据逻辑：排序、过滤、分页
  const processed = useTableLogic(data, columns);
  
  // 装饰层：样式可替换
  return renderCell 
    ? <CustomTable {...processed} renderCell={renderCell} />
    : <DefaultTable {...processed} />;
}
```
