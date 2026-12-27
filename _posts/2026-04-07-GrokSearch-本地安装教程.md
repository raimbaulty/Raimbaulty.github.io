---
layout: mypost
title: GrokSearch 本地安装教程
date: 2026-04-07
published: false
categories: 效率工具
tags: 
 - mcp
 - windows
---

## 准备工作

- 注册 Tavily 并获取 API_KEY
- 注册 XAI 或搭建 Grok2API

## 克隆仓库

```cmd
git clone https://github.com/GuDaStudio/GrokSearch.git
```

## 安装uvx

```pow
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

关闭窗口重开，检查安装

```powershell
uv --version
uvx --version
```

## 配置MCP

打开 ChatWise 快捷键 `Ctrl+,` 打开设置，点击 **MCP** 然后 点击 +，选择 **从剪切板导入JSON**

安装搜索工具并点选 **自动执行工具**

```json
{
  "mcpServers": {
    "grok-search": {
      "command": "uvx",
      "args": [
        "--from",
        "C:/Users/daosu/GrokSearch",
        "grok-search"
      ],
      "env": {
        "GROK_API_KEY": "xai-xxxxxxxxxxxxxxx",
        "GROK_API_URL": "https://api.x.ai/v1",
        "GROK_MODEL": "grok-4.1-fast",
        "TAVILY_API_KEY": "tvly-xxxxxxxxxxxxxxxxx",
        "TAVILY_API_URL": "https://api.tavily.com"
      }
    }
  }
}
```

安装时间工具

```json
{
  "mcpServers": {
    "time": {
      "command": "uvx",
      "args": ["mcp-server-time"]
    }
  }
}
```



## 参考链接

- [grok-with-tavily](https://github.com/GuDaStudio/GrokSearch/tree/grok-with-tavily)

- [ChatWise文档](https://docs.chatwise.app/zh/tools#%E4%BB%8E-json-%E5%AF%BC%E5%85%A5)