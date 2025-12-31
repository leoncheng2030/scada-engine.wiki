# 组件参考 (Component Reference)

## 🎨 ScadaCanvas

核心画布组件，负责组态的编辑与预览。

### Props (属性)

| 属性名 | 类型 | 默认值 | 说明 |
|:-------|:-----|:-------|:-----|
| `auth-code` | `string` | `''` | 授权令牌 (Token) |
| `public-key-pem` | `string` | `undefined` | 授权公钥 (PEM格式) |
| `preview-mode` | `boolean` | `false` | 是否开启预览模式 |
| `custom-footer` | `object` | `undefined` | 自定义底部版权信息 |
| `on-save` | `function` | `undefined` | 自定义保存回调 |

### Events (事件)

| 事件名 | 参数 | 说明 |
|:-------|:-----|:-----|
| `node-click` | `(node: Cell)` | 节点被点击时触发 |
| `node-select` | `(node: Cell)` | 节点被选中时触发 |
| `node-unselect` | `()` | 节点取消选中时触发 |
| `canvas-click` | `()` | 点击画布空白处触发 |
| `save` | `(data: object)` | 保存操作触发 |

### Methods (暴露方法)

通过 `ref` 调用：

```typescript
const canvasRef = ref()
// canvasRef.value?.methodName()
```

| 方法名 | 参数 | 返回值 | 说明 |
|:-------|:-----|:-------|:-----|
| `save()` | - | `void` | 触发保存 |
| `export()` | - | `void` | 导出为 JSON 文件 |
| `import()` | - | `void` | 导入 JSON 文件 |
| `getCanvasData()` | - | `object` | 获取当前画布数据 |
| `loadCanvasData(data)` | `data: object` | `boolean` | 加载画布数据 |
| `zoomIn()` | - | `void` | 放大 |
| `zoomOut()` | - | `void` | 缩小 |
| `clearAll()` | - | `void` | 清空画布 |

---

## 🛠 Header (工具栏)

顶部工具栏组件。

### Props

| 属性名 | 类型 | 说明 |
|:-------|:-----|:-----|
| `title` | `string` | 项目标题 |

### Events

| 事件名 | 说明 |
|:-------|:-----|
| `save` | 点击保存按钮 |
| `export` | 点击导出按钮 |
| `import` | 点击导入按钮 |
| `preview` | 点击预览按钮 |
| `help` | 点击帮助按钮 |

---

## 📦 ComponentLibrary (组件库)

左侧组件拖拽面板。

### Props
无特殊 Props，内部自动加载注册的组件。

---

## ⚙️ PropertyPanel (属性面板)

右侧属性编辑面板。

### Props

| 属性名 | 类型 | 说明 |
|:-------|:-----|:-----|
| `selected-node` | `Cell` | 当前选中的节点对象 (必传) |

### Events

| 事件名 | 参数 | 说明 |
|:-------|:-----|:-----|
| `update-node` | `(data: any)` | 属性变更时触发 |