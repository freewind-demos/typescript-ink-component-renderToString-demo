# ink-tab Demo

## 简介

这个 Demo 演示 `ink-tab` 的页签切换。

## 快速开始

### 环境要求

- Node.js 20+
- pnpm 9+

### 安装

```bash
pnpm install
```

### 运行

```bash
pnpm start
```

## 概念讲解

### 第一部分：Tabs

```tsx
<Tabs onChange={(name) => setActiveTabName(name)}>
  <Tab name="overview">Overview</Tab>
  <Tab name="deploy">Deploy</Tab>
  <Tab name="logs">Logs</Tab>
</Tabs>
```

`Tabs` 管当前激活项，`Tab` 只声明每个页签。

### 第二部分：内容联动

```tsx
<Text>当前页签：{activeTabName}</Text>
<Text>{tabDescriptions[activeTabName]}</Text>
```

拿到 `name` 后，直接渲染对应内容即可。

## 完整讲解

这个 Demo 只做一件事：证明 `ink-tab` 适合 CLI 顶部导航。你按方向键、Tab、数字，都能切换 `Overview`、`Deploy`、`Logs`。代码里最关键的是 `onChange`，它把当前页签名回传回来，然后你用这个名字决定下面显示什么内容。真实项目里，常见用法就是“上面 Tabs，下面内容区”。 
