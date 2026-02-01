<template>
  <div class="app">
    <div class="header">
      <h1>ER图展示工具</h1>
      <button class="edit-btn" @click="showModal = true">编辑ER图</button>
    </div>
    
    <div class="preview">
      <div ref="mermaidContainer"></div>
    </div>
    
    <!-- 编辑弹窗 -->
    <div v-if="showModal" class="modal-overlay" @click.self="showModal = false">
      <div class="modal">
        <div class="modal-header">
          <h2>编辑ER图代码</h2>
          <button class="close-btn" @click="showModal = false">×</button>
        </div>
        <div class="modal-body">
          <textarea v-model="mermaidCode" placeholder="请输入mermaid格式的ER图代码"></textarea>
        </div>
        <div class="modal-footer">
          <button class="cancel-btn" @click="showModal = false">取消</button>
          <button class="render-btn" @click="renderAndClose">渲染并关闭</button>
        </div>
      </div>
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
const showModal = ref(false)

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

const renderAndClose = () => {
  renderDiagram()
  showModal.value = false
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

.header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 20px;
}

h1 {
  color: #333;
  margin: 0;
}

.edit-btn {
  padding: 10px 20px;
  background-color: #4CAF50;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 14px;
}

.edit-btn:hover {
  background-color: #45a049;
}

.preview {
  background-color: white;
  padding: 20px;
  border-radius: 8px;
  box-shadow: 0 0 10px rgba(0,0,0,0.1);
  min-height: 600px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.mermaid {
  width: 100%;
  overflow-x: auto;
  padding: 20px;
  background-color: #f9f9f9;
  border-radius: 4px;
}

/* 弹窗样式 */
.modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background-color: rgba(0, 0, 0, 0.5);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 1000;
}

.modal {
  background-color: white;
  border-radius: 8px;
  width: 90%;
  max-width: 800px;
  max-height: 80vh;
  display: flex;
  flex-direction: column;
  box-shadow: 0 0 20px rgba(0,0,0,0.2);
}

.modal-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 20px;
  border-bottom: 1px solid #ddd;
}

.modal-header h2 {
  margin: 0;
  color: #333;
}

.close-btn {
  background: none;
  border: none;
  font-size: 24px;
  cursor: pointer;
  color: #999;
}

.close-btn:hover {
  color: #333;
}

.modal-body {
  padding: 20px;
  flex: 1;
  overflow: auto;
}

.modal-body textarea {
  width: 100%;
  height: 400px;
  padding: 10px;
  border: 1px solid #ddd;
  border-radius: 4px;
  font-family: monospace;
  font-size: 14px;
  resize: vertical;
}

.modal-footer {
  display: flex;
  justify-content: flex-end;
  padding: 20px;
  border-top: 1px solid #ddd;
  gap: 10px;
}

.cancel-btn {
  padding: 10px 20px;
  background-color: #f1f1f1;
  color: #333;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 14px;
}

.cancel-btn:hover {
  background-color: #e0e0e0;
}

.render-btn {
  padding: 10px 20px;
  background-color: #4CAF50;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 14px;
}

.render-btn:hover {
  background-color: #45a049;
}
</style>