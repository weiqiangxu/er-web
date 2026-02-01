# ER图展示工具

一个基于Vue和Mermaid的纯前端ER图展示网站，用于可视化数据库实体关系图。

## 功能特性

- 简洁的ER图展示界面
- 隐藏的编辑功能，通过弹窗实现
- 支持Mermaid格式的ER图代码编辑
- 实时渲染ER图

## 技术栈

- Vue 3
- Vite
- Mermaid

## 安装依赖

```bash
npm install
```

## 启动开发服务器

```bash
npm run dev
```

开发服务器启动后，访问 http://localhost:5173 即可查看ER图。

## 构建生产版本

```bash
npm run build
```

构建完成后，生产版本文件会生成在 `dist` 目录中。

## 使用方法

1. 访问网站后，默认会显示一个示例ER图
2. 点击页面顶部右侧的"编辑ER图"按钮，打开编辑弹窗
3. 在弹窗中修改Mermaid格式的ER图代码
4. 点击"渲染并关闭"按钮，更新ER图并关闭弹窗
5. 或点击"取消"按钮放弃修改

## ER图代码示例

```mermaid
erDiagram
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
    }
```
