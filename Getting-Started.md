# 快速开始 (Getting Started)

## 安装

```bash
npm install @nywqs/scada-engine
# 或
yarn add @nywqs/scada-engine
```

确保安装 Peer Dependencies：
```bash
npm install vue@^3.4.0 @antv/x6@^2.18.0 echarts pinia
```

## 引入样式

在你的主入口文件 (main.ts) 中：
```typescript
import '@nywqs/scada-engine/dist/scada-engine.css'
```

## 基础编辑器

创建一个全功能的编辑器页面：

```vue
<template>
  <div class="editor-container">
    <!-- 顶部工具栏 -->
    <Header @save="onSave" @preview="onPreview" />
    
    <div class="content">
      <!-- 左侧组件库 -->
      <ComponentLibrary />
      
      <!-- 画布核心 -->
      <ScadaCanvas 
        ref="canvasRef"
        @node-select="onNodeSelect"
      />
      
      <!-- 右侧属性面板 -->
      <PropertyPanel 
        v-if="selectedNode" 
        :selected-node="selectedNode"
      />
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import { 
  ScadaCanvas, 
  Header, 
  ComponentLibrary, 
  PropertyPanel 
} from '@nywqs/scada-engine'

const canvasRef = ref()
const selectedNode = ref(null)

const onNodeSelect = (node) => {
  selectedNode.value = node
}

const onSave = () => {
  canvasRef.value?.save()
}
</script>

<style scoped>
.editor-container {
  height: 100vh;
  display: flex;
  flex-direction: column;
}
.content {
  flex: 1;
  display: flex;
  overflow: hidden;
}
</style>
```