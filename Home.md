# Flywheel Agent：快速了解与试用

 > Flywheel Agent 是一套 Agent 工作流的设计项目。当前可运行的是本地合成数据演示：它模拟 Gate 判断、收集和整理、回读验证及双水位推进。它不是可连接软件的自主 Agent：不调用真实 LLM，不操控 Obsidian、微信或其他应用，也不读取或处理个人数据。

## 这个项目是什么？

Flywheel Agent 探索一种围绕“行动—记录—复盘—提炼可复用经验”持续循环的 Agent 工作方法。它希望能保留用户的决定权，并允许未来更换工作主题（主语）和运行平台。

目前公开仓库包含设计说明、Gate 决策示例和一个可运行的合成数据演示。它不是可直接部署的完整 Agent。

## 下载并运行演示

已验证环境：Windows + Python 3.12.10。其他操作系统和 Python 版本尚未验证；无需安装第三方 Python 包。

1. 在仓库页面选择 **Code → Download ZIP** 并解压。
2. 在解压后的仓库根目录打开终端。
3. 运行：

   ```bash
   python examples/run_demo.py
   ```
