[VASP-Workbench README.md](https://github.com/user-attachments/files/37039666/VASP-Workbench.README.md)
# VASP-Workbench · VASP 输入文件工作台

> 2026 Qoder 高校创造力大赛（StudyHack 赛道）参赛作品 · 团队「难铜守银摄金」

面向 VASP 初学者和课题组新人的网页工作台：把看懂晶体结构、查清计算参数、配好输入文件整合到一个界面里，无需安装 VASP 即可上手准备输入文件。

在线体验：https://vasp-367ze5kyjjk.qoder.zone/
参赛帖：https://tianchi.aliyun.com/forum/post/1110753

## 为什么做这个

VASP 初学阶段，大量时间耗在查找参数、对齐格式和拼配文件上：INCAR 标签填错、POTCAR 元素顺序对不上、KPOINTS 与结构不匹配。我们把这条链路做成可点击、可查看、能直接生成文件的工具，而不是又一个参数文档站。

## 核心功能

- **晶体结构三维展示**：Three.js 可视化，拖动旋转、滚轮缩放；支持导入 POSCAR / CIF 查看晶胞
- **手势交互**：MediaPipe Hand Landmarker 识别捏合、握拳等手势，旋转/缩放/切换结构
- **INCAR 板块**：内置 103 项常用参数、21 项计算流程与专题；支持按参数名（如 ENCUT）和中文关键词（如磁矩、结构优化）搜索，查看含义与推荐取值
- **POTCAR 板块**：按元素查找、管理赝势文件并自动组装（演示版开放 Fe、N，以 Fe₂N 为例）
- **KPOINTS 板块**：按结构自动生成 k 点网格，可下载 k 点文件
- **FLOW 板块（核心）**：选择计算类型、填写选项后，自动填写参数、组装赝势、生成 k 点网格，一键下载整套输入文件 ZIP
- **AI 参数辅助检查**：接入 DeepSeek API，对参数组合、物理合理性与数值范围给出建议
- 核心功能支持本地离线运行，无需安装 VASP

## 使用流程

1. 打开链接查看晶体展示，或导入自己的结构文件
2. （可选）开启摄像头手势交互
3. 在 INCAR 板块搜索参数、确认取值
4. 在 KPOINTS 板块生成并下载 k 点文件
5. 在 FLOW 板块选择计算类型（如结构优化），一键下载整套输入文件 ZIP

## 技术栈

- 开发工具：Qoder（AI 辅助开发）
- 前端：HTML / Three.js
- 手势识别：MediaPipe Hand Landmarker
- AI 能力：DeepSeek API
- 部署：Qoder Sites

## 团队

两名大一新生组队，材料化学 × 电子信息，人工智能与化学交叉方向。
学 VASP 是进课题组后的第一件「正事」，这个工作台就是边学边做的产物。
分工：网页功能设计 / UI 设计与功能交互。

## 参赛信息

- 赛事：2026 Qoder 高校创造力大赛（Qoder 主办、NVIDIA 赞助、阿里云天池承办）
- 赛道：StudyHack（学习科研）
- 团队：难铜守银摄金
- 官方参赛证书：2026-12-12
