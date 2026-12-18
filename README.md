# 透视工坊 · HoloSight（PICO Space Program 参赛作品）

> **完整 Unity C# 源码公开仓库（欢迎评委与开发者查阅）**：  
> 👉 **https://github.com/TH1747759174/HoloSight-Spatial-Unity**  
> 本仓库（`HoloSight-Spatial-PICO`）为面向 **PICO Vibe Lab 云打包（Method B）** 导出的 Android Gradle 预编译发布工程；完整的 Unity `6000.3.25f1` 源工程、全部 C# 视觉追踪与空间交互脚本、场景源文件、CAD/ONNX 资产以及离线仿真回归文档均完整开源在上述 `HoloSight-Spatial-Unity` 仓库中。

---

## 项目简介

**《透视工坊 · HoloSight》**（`com.holosight.spatialdemo`，当前版本 **`V1.1.0`**）是一款专为 **PICO Space Pro（PICO OS 6.3 空间引擎）** 打造的虚实融合硬件拆装透视助手。佩戴头显即可实时透视任天堂 Switch 白色 OLED 右手柄（HAC-016）内部 **77 个工业级 CAD 零件**，并结合 **后盖四颗三翼螺丝动态拆解指引**、**高危排线预警** 与 **2D → 3D 破窗揪出把玩**，让精密维修与硬件学习变成“所见即所得”的空间交互体验。

## V1.1.0 核心能力

- **空间识别资产库 & 演练/实物双模**：从资产库选择 HAC-016 设备进入「透视结构」或「拆解指南」；无实物手柄时可一键开启「模型演练」完整体验 77 零件全息 CAD，举起真实手柄对准镜头即可自动切为 1:1 原位虚实贴合。
- **后盖螺丝动态拆解指引**：面向手柄后盖时结合 VST 视觉与深度复核定位 4 颗三翼螺丝孔位，呈现逆时针旋松动态动画与手动完成/撤销/重置进度标记。
- **端侧 ONNX + SpatialML 融合追踪升级**：基于 PICO `RectifiedVstAccessOperator` 与 `DepthOperator`，实现受保护的均匀采样与轻量深度防穿墙约束、基于 CAD 多视角匹配的侧/背面姿态纠偏、手指/袖口遮挡局部特征恢复，以及工作台位置与实物手柄解耦的 3D 空间校准球。
- **77 零件原位透视 & 7 层 CAD 爆炸拆解**：支持头瞄焦点透视、全身透视、3 档剖层检视、SL/SR 排线与电池排插高危脉冲预警，以及双手裸手捏合展开 7 层内部结构。
- **2D 窗口 → 3D 标本“破窗揪出”把玩**：从零件列表捏出真实 3D 零件标本，支持原位归属光丝、单手 360° 翻转、双手缩放与磁吸归位。

## 技术栈与构建说明

| 项目 | 配置 |
| :--- | :--- |
| 引擎与 SDK | Unity `6000.3.25f1` + PICO Unity SDK Spatial `6.3.2` (`isSpatialAdapter=1`) |
| 渲染与架构 | Vulkan · IL2CPP (`arm64-v8a`) · Android Target SDK 36 |
| 感知与交互 | PICO SpatialML（Rectified VST + DepthOperator）· Unity Inference Engine（ONNX）· Unity XR Hands |
| 发布构建 | PICO Vibe Lab Unity Method B（`:unityLibrary:buildIl2Cpp` 预编译跳过，`:launcher:assembleRelease` 独立构建，APK 约 `88.9 MB`） |
| 完整源码仓库 | https://github.com/TH1747759174/HoloSight-Spatial-Unity |

## 团队信息

- **协作开发**：TH1747759174、倪一铭
- **AI 协作工具**：Antigravity（Gemini4Neon）
