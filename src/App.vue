<template>
  <div class="app">
    <h1>ER图展示工具</h1>
    
    <div class="editor">
      <h2>编辑ER图代码</h2>
      <textarea v-model="mermaidCode" placeholder="请输入mermaid格式的ER图代码"></textarea>
      <button @click="renderDiagram">渲染ER图</button>
    </div>
    
    <div class="preview">
      <h2>预览</h2>
      <div ref="mermaidContainer"></div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import mermaid from 'mermaid'

const mermaidCode = ref(`erDiagram
    CUSTOMER ||--o{ ORDER : places
    ORDER ||--|{ LINE-ITEM : contains
    CUSTOMER }|--|{ DELIVERY-ADDRESS : uses
    
    CUSTOMER {
        string name
        string email
        string phone
    }
    
    ORDER {
        int id
        date orderDate
        float total
    }
    
    LINE-ITEM {
        int quantity
        float price
    }
    
    DELIVERY-ADDRESS {
        string street
        string city
        string zipCode
    }`)

const mermaidContainer = ref(null)

onMounted(() => {
  // 首次渲染
  renderDiagram()
})

const renderDiagram = () => {
  if (mermaidContainer.value) {
    // 清除容器内容
    mermaidContainer.value.innerHTML = ''
    
    // 创建一个新的div元素用于渲染
    const diagramDiv = document.createElement('div')
    diagramDiv.className = 'mermaid'
    diagramDiv.textContent = mermaidCode.value
    mermaidContainer.value.appendChild(diagramDiv)
    
    // 渲染图表
    mermaid.run()
  }
}
</script>

<style scoped>
.app {
  max-width: 1200px;
  margin: 0 auto;
  padding: 20px;
  font-family: Arial, sans-serif;
  background-color: #f5f5f5;
  min-height: 100vh;
}

h1 {
  text-align: center;
  color: #333;
  margin-bottom: 30px;
}

.editor {
  background-color: white;
  padding: 20px;
  border-radius: 8px;
  box-shadow: 0 0 10px rgba(0,0,0,0.1);
  margin-bottom: 20px;
}

.editor h2 {
  color: #333;
  margin-bottom: 10px;
}

.editor textarea {
  width: 100%;
  height: 300px;
  padding: 10px;
  border: 1px solid #ddd;
  border-radius: 4px;
  font-family: monospace;
  font-size: 14px;
  resize: vertical;
  margin-bottom: 10px;
}

.editor button {
  padding: 10px 20px;
  background-color: #4CAF50;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 16px;
}

.editor button:hover {
  background-color: #45a049;
}

.preview {
  background-color: white;
  padding: 20px;
  border-radius: 8px;
  box-shadow: 0 0 10px rgba(0,0,0,0.1);
}

.preview h2 {
  color: #333;
  margin-bottom: 10px;
}

.mermaid {
  width: 100%;
  overflow-x: auto;
  padding: 20px;
  background-color: #f9f9f9;
  border-radius: 4px;
}
</style>