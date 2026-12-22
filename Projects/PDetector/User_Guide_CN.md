# PDetector · 用户指南

## 公开源码下载

PDetector 源代码已公开：https://github.com/ZhenwenWan/PDetector。可从 https://github.com/ZhenwenWan/PDetector/archive/refs/heads/main.zip 下载源码 ZIP，或克隆仓库。无需账号或申请访问权限。

## 安装 Python 与依赖

使用 64 位 Python 3.12。解压源码 ZIP，或运行 git clone https://github.com/ZhenwenWan/PDetector.git。在 PDetector 文件夹打开终端，先运行 py -3.12 -m venv .venv，再运行 .\.venv\Scripts\python.exe -m pip install -r pdetector/requirements.txt。首次安装依赖需要网络，可能需要数分钟。

## 启动应用

运行 .\.venv\Scripts\python.exe -m pdetector serve 或 .\run_PDetector.ps1，打开 http://127.0.0.1:8766。保持终端开启，Ctrl+C 停止服务。在 Linux/macOS 中，激活 Python 3.12 虚拟环境、安装 pdetector/requirements.txt 后运行 python -m pdetector serve。

## 保存与更新

配置、任务及模型/实验活动检查点保存在 pdetector/workspace。更新前请导出工作。通过克隆安装时可运行 git pull，并在依赖变化后重新安装依赖。

## 仿真器

编辑五层厚度、掺杂、光照、热条件、网格与反向偏压扫描。运行仿真后，检查 I–V、收敛状态与可切换偏压的深度场。保存或导出输入，并下载完整数值结果。未收敛点不能作为实验真值。

## PINN 代理模型

选择特征范围与完整器件数据划分。生成或选择数据，设置训练控件并训练。检查留出曲线、误差与损失图。核验当前配置时会执行新的原生物理求解。支持导入/导出数值 model.zip。每条留出曲线须通过 2% RMS 与 5% 最大电流误差门限。内置模型范围为 n 层厚度 1.1–1.3 μm、电离缩放 0.9–1.1，其余输入与偏压固定。

## 参数标定

载入示例测量、JSON 或 CSV。CSV 列为 voltage_V,current_A,sigma_A，电流与正值不确定度均使用安培。提供已知器件条件，选择未知量、边界及初值。用已接受模型拟合后，检查原生复核、残差与局部可辨识性。局部秩不证明解在全局唯一。

## 逆向设计

载入目标曲线与设计边界。创建或打开设计任务，运行仿真迭代，或导入已完成实验。查看目标叠加、独立核验误差、剩余候选范围与模型更新的接受/拒绝记录。检查点保存在 pdetector/workspace，重启后的未完成任务会标记为中断。此处实验指独立仿真，搜索包络具有启发性，不证明全局最优。

## 模型范围

这是尚未建立实测器件验证的数值原型。原生模型为一维五层全 InP 局域雪崩模型，未包含异质结带阶、隧穿、非局域雪崩、瞬态/盖革运行及二维/三维器件物理。八个留出器件也用于自适应模型更新门限，因此最终评估需要独立测试数据。
