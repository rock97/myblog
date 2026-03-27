# 程序员技术博客

使用 Hugo + GitHub Pages 构建的程序员技术博客，专注于电商、供应链等技术领域。

## 特性

- **技术分类**：电商、供应链、架构设计、后端、前端
- **代码高亮**：支持多种编程语言的语法高亮
- **流程图支持**：集成 Mermaid 流程图
- **响应式设计**：适配各种设备
- **自动部署**：GitHub Actions 自动部署到 GitHub Pages

## 技术分类

| 分类 | 说明 |
|------|------|
| 电商 | 订单系统、支付系统、促销系统、购物车 |
| 供应链 | 库存管理、WMS、采购系统、物流系统 |
| 架构 | 微服务、分布式系统、高并发、性能优化 |
| 后端 | Java、Spring Boot、数据库、缓存 |
| 前端 | Vue、React、Node.js、工程化 |

## 快速开始

### 安装 Hugo

```bash
brew install hugo
```

### 本地预览

```bash
hugo server -D
```

访问 http://localhost:1313

### 创建新文章

```bash
# 创建电商类文章
hugo new content posts/电商/文章名.md

# 创建供应链类文章
hugo new content posts/供应链/文章名.md

# 创建架构类文章
hugo new content posts/架构/文章名.md
```

## 文章格式

```markdown
+++
title = '文章标题'
date = '2026-03-27T23:30:00+08:00'
draft = false
categories = ['电商']
tags = ['架构', '订单系统']
description = '文章描述'
+++

## 标题

正文内容...

### 代码块

```java
public class Hello {
    public static void main(String[] args) {
        System.out.println("Hello, World!");
    }
}
```

### 流程图

```mermaid
graph TB
    A[开始] --> B[处理]
    B --> C[结束]
```
```

## 部署到 GitHub Pages

### 1. 创建 GitHub 仓库

创建仓库 `zhihuali.github.io`

### 2. 推送到 GitHub

```bash
git remote add origin https://github.com/zhihuali/zhihuali.github.io.git
git add .
git commit -m "Initial commit"
git push -u origin main
```

### 3. 配置 GitHub Pages

1. 进入仓库 Settings -> Pages
2. Source 选择 "GitHub Actions"

### 4. 自动部署

每次推送到 main 分支会自动触发部署。

## 项目结构

```
myblog/
├── content/
│   └── posts/
│       ├── 电商/           # 电商技术文章
│       ├── 供应链/         # 供应链技术文章
│       ├── 架构/           # 架构设计文章
│       ├── 后端/           # 后端技术文章
│       └── 前端/           # 前端技术文章
├── layouts/
│   └── partials/
│       └── mermaid.html    # Mermaid 流程图支持
├── themes/ananke/          # 主题
├── .github/workflows/      # GitHub Actions
├── hugo.toml               # Hugo 配置
└── README.md               # 本文件
```

## 配置说明

### hugo.toml

- `baseURL`: 网站地址
- `languageCode`: 语言代码
- `title`: 网站标题
- `theme`: 主题名称

### 代码高亮

在 `hugo.toml` 中配置：

```toml
[markup]
  [markup.highlight]
    style = 'github'
    lineNos = true
    codeFences = true
```

### Mermaid 流程图

在文章 frontmatter 中添加：

```toml
mermaid = true
```

## 参考

- [Hugo 文档](https://gohugo.io/documentation/)
- [Ananke 主题](https://github.com/theNewDynamic/gohugo-theme-ananke)
- [Mermaid 文档](https://mermaid-js.github.io/)
- [GitHub Pages](https://pages.github.com/)

## License

MIT License
