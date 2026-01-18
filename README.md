# Antigravity Skills / Antigravity 技能库

[English](#english) | [中文](#chinese)

<a name="english"></a>

## 🇬🇧 English

### Introduction

This repository serves as a curated collection of **Skills** and **Workflows** designed for the **Antigravity Agent**. These skills extend the agent's capabilities, enabling it to perform specialized tasks, integrate with external tools (via MCP), and follow complex operational procedures.

### Featured Skills

- **install-anti-skills**: A streamlined workflow to discover and install new skills or MCP servers directly from [Smithery.ai](https://smithery.ai) or GitHub. It handles directory setup, configuration syncing, and cross-platform compatibility (Windows/Mac/Linux).

### Usage

1. **Clone the repository**:
   ```bash
   git clone https://github.com/codeF1x/antigravity-skills.git
   ```
2. **Install the Skill**:
   Copy the **entire skill folder** (e.g., `install-anti-skills`) into your Antigravity skills directory.
   _(Create the directory if it doesn't exist)_
   - **Project-specific**: `.agent/skills/`
   - **Global**: `~/.gemini/antigravity/skills/`

   **Verification**:
   Ensure the final path looks like this:
   - `.agent/skills/install-anti-skills/SKILL.md`

   ### Example Prompt

   Once installed, you can use the skill by asking Antigravity:

   > "Use the install-anti-skills to install the 'writing-plans' skill from GitHub."

---

<a name="chinese"></a>

## 🇨🇳 中文

### 简介

本项目是 **Antigravity Agent** 的精选 **技能 (Skills)** 与 **工作流 (Workflows)** 集合库。这些技能旨在扩展 Agent 的能力边界，使其能够执行特定的专业任务、集成外部工具（通过 MCP 协议），并遵循标准化的操作流程。

### 精选技能

- **install-anti-skills**: 一个自动化的工作流，用于从 [Smithery.ai](https://smithery.ai) 或 GitHub 查找并安装新的 Skills 或 MCP Servers。它自动处理目录结构、配置文件同步以及跨平台兼容性（Windows/Mac/Linux）。

### 使用方法

1. **克隆仓库**:
   ```bash
   git clone https://github.com/codeF1x/antigravity-skills.git
   ```
2. **安装技能**:
   将**整个技能文件夹**（例如 `install-anti-skills`）复制到你的 Antigravity 技能目录中。
   _（如果目录不存在，请先创建它）_
   - **项目专用**: `.agent/skills/`
   - **全局通用**: `~/.gemini/antigravity/skills/`

   **验证**:
   确保最终的文件路径结构如下所示：
   - `.agent/skills/install-anti-skills/SKILL.md`

   ### 使用示例

   安装完成后，你可以通过向 Antigravity 发送指令来使用该技能：

   > "使用 install-anti-skills 从 GitHub 安装 'writing-plans' 技能。"
