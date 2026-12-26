<h1 align="center">
Awesome-ID-Customization 
</h1>
<p align="center">
<font face="黑体" color=orange size=5"> An Awesome Collection for ID Customization  </font>
</p>
<p align="center">
<font face="黑体" color=orange size=5"> 收集和梳理人物自定义相关 </font>
</p>
<p align="center">
  <a href="https://github.com/leeguandong/Awesome-ID-Customization/stargazers"> <img src="https://img.shields.io/github/stars/leeguandong/Awesome-ID-Customization.svg?style=popout-square" alt="GitHub stars"></a>
  <a href="https://github.com/leeguandong/Awesome-ID-Customization/issues"> <img src="https://img.shields.io/github/issues/leeguandong/Awesome-ID-Customization.svg?style=popout-square" alt="GitHub issues"></a>
  <a href="https://github.com/leeguandong/Awesome-ID-Customization/forks"> <img src="https://img.shields.io/github/forks/leeguandong/Awesome-ID-Customization.svg?style=popout-square" alt="GitHub forks"></a>
</p>



本项目持续收集和梳理人物/主体自定义（ID Customization、Subject-Driven Generation）相关的开源模型、论文、测评与数据集。重点关注参考身份或主体的一致性保持，以及一致性、提示词遵循、可编辑性和生成多样性之间的平衡。目前 DiT、Flow Transformer 与统一多模态生成模型已成为主要技术路线，本项目同时保留经典 UNet 方法，并覆盖图像与视频自定义。

如果本项目能给您带来一点点帮助，麻烦点个⭐️吧～

同时也欢迎大家贡献本项目未收录的开源模型、应用、数据集等。提供新的仓库信息请发起 PR，并按照本项目的格式提供仓库链接、Star 数、简介等相关信息，感谢～

## 收录范围

- **收录**：以一张或多张参考图像/身份为条件，在新文本、场景、姿态、布局或视频运动中保持人物 ID 或通用主体特征的方法。
- **单独整理**：直接服务于主体一致性生成的测评指标、benchmark 和训练数据集。
- **暂不收录**：仅做检索/识别、隐私攻击与防护、换装/妆发迁移、图像修复、换脸、纯 3D Avatar 或 Talking Head，且没有通用自定义生成贡献的工作。


## 目录
- [收录范围](#收录范围)
- [目录](#目录)
  
  - [1. 人物自定义模型](#1-人物自定义模型)
    
    - [1.1 方法全景表](#11-方法全景表)
    - [1.2 基于 DiT / Flow Transformer 架构](#dit-models)
    - [1.3 基于 UNet 架构](#unet-models)
    - [1.4 自回归与其他架构](#other-models)
    - [1.5 视频自定义](#video-models)
  - [2. 测评](#2-测评)
  - [3. 数据集](#3-数据集)
  
- [Star History](#star-history)

###  1. <a name='模型'></a>人物自定义模型

#### 1.1 方法全景表

| 方法 | 年份 | 基座/架构 | 任务范式 | ID/主体能力 | 链接 |
|------|------|-----------|----------|-------------|------|
| **EditID** | 2025 | Flux / DiT | Training-free editable ID customization | 单人 ID，可编辑性 | [GitHub](https://github.com/leeguandong/IBench) |
| **EditIDv2** | 2025 | Flux / DiT | Data-lubricated ID feature integration | 单人 ID，长文本编辑 | [GitHub](https://github.com/typemovie/EditIDv2) |
| **PuLID** | 2024 | SD / Flux | Contrastive ID alignment | 单人 ID，轻量快速 | [GitHub](https://github.com/ToTheBeginning/PuLID) |
| **FLUX-customID** | 2024 | Flux | ID adapter / customization | 单人 ID，真实感定制 | [GitHub](https://github.com/damo-cv/FLUX-customID) |
| **ConsisID** | 2024 | CogVideoX / Video DiT | Frequency decomposition for IPT2V | 单人 ID 视频 | [GitHub](https://github.com/PKU-YuanGroup/ConsisID) |
| **InfiniteYou** | 2025 | Flux / DiT | Flexible photo recrafting | 单人 ID，照片重绘 | [GitHub](https://github.com/bytedance/InfiniteYou) |
| **UNO** | 2025 | DiT | In-context subject generation | 单/多主体，少样本上下文 | [GitHub](https://github.com/bytedance/UNO) |
| **ACE++** | 2025 | DiT | Instruction image creation/editing | 上下文填充，主体/风格编辑 | [GitHub](https://github.com/ali-vilab/ACE_plus) |
| **Personalize Anything** | 2025 | DiT | Free personalization | 通用主体定制 | [GitHub](https://github.com/fenghora/personalize-anything) |
| **Diptych** | 2025 | Flux / Inpainting | Zero-shot subject-driven generation | 任意主体，inpainting 条件 | [GitHub](https://github.com/wuyou22s/Diptych) |
| **DynamicID** | 2025 | DiT | Zero-shot multi-ID personalization | 多 ID，脸部可编辑 | [arXiv](https://arxiv.org/abs/2503.06505) |
| **InstantCharacter** | 2025 | DiT | Scalable character personalization | 角色一致性 | [GitHub](https://github.com/Tencent/InstantCharacter) |
| **RealCustom++** | 2025 | DiT | Real-word representation | 实时主体定制 | [GitHub](https://github.com/bytedance/RealCustom) |
| **DreamO** | 2025 | DiT | Unified image customization | 通用图像定制 | [GitHub](https://github.com/bytedance/DreamO) |
| **FlexIP** | 2025 | DiT | Preservation / personality control | 保真度与个性化可控 | [arXiv](https://arxiv.org/abs/2504.07405) |
| **XVerse** | 2025 | DiT | DiT modulation | 多主体 ID + 语义属性控制 | [GitHub](https://github.com/bytedance/XVerse) |
| **UMO** | 2025 | DiT / RL | Matching reward optimization | 多 ID 一致性与防混淆 | [GitHub](https://github.com/bytedance/UMO) |
| **FaceCLIP** | 2025 | DiT | Joint ID-textual representation | ID-文本联合表征 | [GitHub](https://github.com/bytedance/FaceCLIP) |
| **USO** | 2025 | DiT | Style / subject disentanglement | 风格 + 主体统一生成 | [GitHub](https://github.com/bytedance/USO) |
| **IC-Custom** | 2025 | DiT | In-context image customization | 上下文主体定制 | [GitHub](https://github.com/TencentARC/IC-Custom) |
| **WithAnyone** | 2025 | DiT | Controllable ID-consistent generation | 人物 ID 可控生成 | [GitHub](https://github.com/Doby-Xu/WithAnyone) |
| **MagicMirror** | 2025 | Video DiT | ID-preserved video generation | 单人 ID 视频 | [GitHub](https://github.com/JIA-Lab-research/MagicMirror) |
| **ExpPortrait** | 2026 | DiT | Expressive portrait generation | 表情化肖像定制 | [arXiv](https://arxiv.org/abs/2602.19900) |
| **AnyPhoto** | 2026 | DiT | Location-canvas ID modulation | 多人 ID，位置绑定 | [arXiv](https://arxiv.org/abs/2603.14770) |
| **PositionIC** | 2025 | DiT | Position + identity consistency | 位置控制 + ID 一致 | [GitHub](https://github.com/MeiGen-AI/PositionIC) |
| **MultiCrafter** | 2025 | DiT | Disentangled attention + preference alignment | 多主体高保真生成 | [arXiv](https://arxiv.org/abs/2509.21953) |
| **LatentUnfold** | 2025 | Flux / DiT | Training-free subject activation | 无训练主体驱动生成 | [GitHub](https://github.com/bytedance/LatentUnfold) |
| **Scone** | 2026 | Unified model | Composition + distinction modeling | 多主体组合与目标主体区分 | [GitHub](https://github.com/Ryann-Ran/Scone) |
| **MagicView** | 2025 | DiT | Priors-guided in-context learning | 单图到多视角 ID 一致 | [arXiv](https://arxiv.org/abs/2511.00293) |
| **Proteus-ID** | 2025 | Video DiT | ID-consistent video customization | 单人 ID，运动一致视频 | [GitHub](https://github.com/grenoble-zhang/Proteus-ID) |
| **DivRL** | 2026 | Post-training / RL | Identity-diversity reward optimization | 主体一致性 + 多样性 | [GitHub](https://github.com/QianWangX/DivRL) |
| **Pose-ICL** | 2026 | FLUX / DiT | 3D-aware in-context learning | 主体 ID + 连续视角/姿态控制 | [arXiv](https://arxiv.org/abs/2606.10902) |
| **CustomShift** | 2026 | SD3 / MM-DiT | Attention distribution shift | 多参考主体一致性 + 文本对齐 | [arXiv](https://arxiv.org/abs/2606.16866) |
| **RAVA** | 2026 | FLUX.2 / DiT | Retrieval-augmented viewpoint alignment | 跨主体视角对齐 + 多参考选择 | [arXiv](https://arxiv.org/abs/2606.17619) |
| **Aura** | 2026 | Wan2.2 / Video DiT | VLM-grounded multi-reference conditioning | 多人物/物体/场景一致视频 | [arXiv](https://arxiv.org/abs/2607.04311) |
| **MOSAIC** | 2025 | FLUX / DiT | Correspondence alignment + feature disentanglement | 多主体语义对应 + 防属性泄漏 | [Project](https://bytedance-fanqie-ai.github.io/MOSAIC/) |
| **ContextGen** | 2025 | FLUX / DiT | Contextual layout anchoring | 多实例布局 + ID 一致性 | [GitHub](https://github.com/nenhang/ContextGen) |
| **LayerComposer** | 2025 | FLUX Kontext / DiT | Layered-canvas conditioning | 多人物交互式位置/尺寸控制 | [Project](https://snap-research.github.io/layercomposer/) |
| **IdGlow** | 2026 | Flow Matching / DiT | Dynamic identity modulation | 可变数量多 ID + 结构变形 | [arXiv](https://arxiv.org/abs/2603.00607) |
| **DisCo** | 2026 | FLUX / DiT | Identity-text disentangle and re-couple | 主体保真度 + 文本可控性 | [arXiv](https://arxiv.org/abs/2604.00849) |
| **ASTRA** | 2026 | DiT | Retrieval-augmented pose guidance | 多主体 ID + 复杂姿态 | [arXiv](https://arxiv.org/abs/2604.13938) |
| **Sparse Context** | 2026 | FLUX.2 / DiT | Reference-token dropping | 多参考条件加速 + 显存节省 | [Project](https://sparsecontext.github.io/) |
| **DeGu** | 2026 | Backbone-agnostic | Decoupled subject/context guidance | 保真度与可编辑性独立控制 | [arXiv](https://arxiv.org/abs/2607.00766) |
| **Identity Tuning** | 2026 | FLUX / DiT | Training-free latent identity directions | 细粒度脸部属性编辑 + ID 稳定 | [Project](https://garibida.github.io/IdentityTuning/) |
| **CopyCat** | 2026 | FLUX / DiT | One-time LoRA self-reconstruction refinement | 细粒度主体细节，秒级精修 | [arXiv](https://arxiv.org/abs/2608.00674) |
| **Holistic-ID (DBS)** | 2026 | FLUX / DiT | Dual-branch dynamic balancing scaling | 人脸细节 + 整体外观联合保持 | [arXiv](https://arxiv.org/abs/2607.25622) |
| **LILAC** | 2026 | Qwen-Image-Edit / DiT | Layer-wise independent LoRAs + cascaded conditioning | 多概念组合，免联合训练 | [GitHub](https://github.com/marianlupascu/LILAC) |
| **StructPred** | 2026 | FLUX / DiT | Intermediate structural (Canny) prediction | 高频细节/文字 logo 保持 | [arXiv](https://arxiv.org/abs/2605.20807) |
| **Customized-GRPO** | 2025 | FLUX / DiT + RL | Synergy-aware reward shaping + time-aware weighting | 保真度与提示词遵循协同优化 | [arXiv](https://arxiv.org/abs/2510.18263) |
| **Masked-CFM** | 2025 | FLUX / DiT | Latent concatenation + masked conditional flow matching | ID 一致性与提示词多样性平衡 | [arXiv](https://arxiv.org/abs/2511.08061) |
| **CRAFT** | 2026 | FLUX.2-klein-9B / MM-DiT | Reference-only attention reward fine-tuning | 单/多主体，免合成目标图监督 | [Project](https://jihun999.github.io/projects/CRAFT/) |
| **RefCompose** | 2026 | FLUX.2-dev / MM-DiT | Fixed reference canvas + dual LoRA streams | 多参考布局与外观分离，固定条件长度 | [arXiv](https://arxiv.org/abs/2609.32389) |
| **V-Engram** | 2026 | SD3.5 / MM-DiT | Trigger-indexed external memory | 少样本主体记忆 + 多概念按需组合 | [arXiv](https://arxiv.org/abs/2609.37198) |
| **MorphSIG** | 2026 | Flux / DiT | Decoupled anchoring + pseudo-flow feature transport | 无训练主体驱动生成，兼顾姿态多样性与主体保真 | [GitHub](https://github.com/LukasYan30/MorphSIG) |
| **FrameForge** | 2026 | HunyuanVideo 1.5 / MM-DiT | Temporal expert routing + latent temporal reasoning | 视频先验驱动的主体图像生成与编辑 | [GitHub](https://github.com/Lyne1/FrameForge) |
| **WaveletLoRA** | 2026 | Z-Image / DiT | Wavelet-specific LoRAs + dense MoE aggregation | 单图主体/风格解耦与重组 | [GitHub](https://github.com/PinkYearwww/WaveletLoRA) |
| **Post-Hoc Subject Refinement** | 2026 | OminiControl / FLUX.1-dev | Domain-specific triplet supervision + LoRA | 生成后的主体细节纠正与背景保持 | [arXiv](https://arxiv.org/abs/2612.10368) |
| **Minimax H3 Restyle** | 2026 | H3 FL2VA 33B / DiT | Temporal reference separation + Anti-CFG-Distillation | 视频先验驱动的主体组合与内容保持风格迁移 | [GitHub](https://github.com/witcherofresearch/minimax-h3-image-restyle) |
| **PromptRoute** | 2026 | Qwen-Image-Edit-2511 / DiT | Prompt-based task routing | 多参考主体生成与风格迁移统一建模 | [GitHub](https://github.com/witcherofresearch/PromptRoute) |
| **PortraitBooth** | 2023 | UNet | Fast portrait personalization | 单人肖像定制 | [Project](https://portraitbooth.github.io/) |
| **DreamIdentity** | 2023 | UNet | Face-identity preserved generation | 单人 ID，编辑性增强 | [arXiv](https://arxiv.org/abs/2307.00300) |
| **ConsistentID** | 2024 | UNet | Multimodal fine-grained ID preserving | 单人肖像生成 | [GitHub](https://github.com/JackAILab/ConsistentID) |
| **PhotoMaker** | 2024 | UNet / SDXL | Stacked ID embedding | 单人/多人照片定制 | [GitHub](https://github.com/TencentARC/PhotoMaker) |
| **IDAdapter** | 2024 | UNet | Mixed feature adapter | Tuning-free 个性化 | [arXiv](https://arxiv.org/abs/2403.13535) |
| **InstantID** | 2024 | UNet / SDXL | Plug-and-play IdentityNet | 单图零样本 ID 保持 | [GitHub](https://github.com/instantX-research/InstantID) |
| **Character-Adapter** | 2024 | UNet | Region-controlled character adapter | 角色区域控制 | [GitHub](https://github.com/Character-Adapter/Character-Adapter) |
| **Face Adapter** | 2024 | UNet | Fine-grained ID / attribute adapter | ID + 属性控制 | [GitHub](https://github.com/FaceAdapter/Face-Adapter) |
| **FastComposer** | 2023 | UNet | Localized attention | 多主体免训练生成 | [GitHub](https://github.com/open-mmlab/mmagic/tree/main/configs/fastcomposer) |
| **IC-Portrait** | 2025 | UNet | In-context portrait matching | 视角一致肖像生成 | [arXiv](https://arxiv.org/abs/2501.17159) |
| **MasterWeaver** | 2024 | UNet | Editability / identity balancing | 人物个性化编辑 | [GitHub](https://github.com/csyxwei/MasterWeaver) |
| **PhotoVerse** | 2023 | UNet | Tuning-free image customization | 图像主体定制 | [GitHub](https://github.com/idonahum/photoVerse) |
| **UniPortrait** | 2024 | UNet | Unified single / multi-human personalization | 单人/多人 ID | [GitHub](https://github.com/junjiehe96/UniPortrait) |
| **RealisID** | 2024 | UNet | Local-global complementation | 小脸/位置/姿态可控 | [arXiv](https://arxiv.org/abs/2412.16832) |
| **FlashFace** | 2024 | UNet | High-fidelity human personalization | 高保真人脸定制 | [GitHub](https://github.com/ali-vilab/FlashFace) |
| **CrossFaceID** | 2024 | UNet | Cross-training data | FaceID customization | [GitHub](https://github.com/ShuheSH/CrossFaceID) |
| **DreamID** | 2024 | UNet | Triplet ID group learning | 快速高保真人脸交换 | [GitHub](https://github.com/superhero-7/DreamID) |
| **ID-Booth** | 2023 | UNet | Identity-consistent face generation | 单人脸生成 | [GitHub](https://github.com/dariant/ID-Booth) |
| **FaceSnap** | 2026 | UNet | ID-fidelity network | Tuning-free portrait customization | [arXiv](https://arxiv.org/abs/2602.00627) |
| **Diff-PC** | 2026 | UNet | 3D-aware controllable diffusion | 零样本肖像定制 | [arXiv](https://arxiv.org/abs/2602.00639) |
| **UniID** | 2025 | UNet | Training for identity, inference for control | 免调参人脸个性化 | [GitHub](https://github.com/lyuPang/UniID) |
| **SPaRa-DCAL** | 2026 | SDXL / UNet | Stage-aware LoRA + candidate calibration | 单主体 ID、文本与多样性平衡 | [arXiv](https://arxiv.org/abs/2607.07173) |
| **AnyMS** | 2025 | SDXL / UNet | Training-free attention decoupling | 多主体布局 + 文本/ID 平衡 | [arXiv](https://arxiv.org/abs/2512.23537) |
| **FlowFixer** | 2026 | SDXL / UNet | Reference-guided detail refinement | 跨尺度/视角高频细节恢复 | [arXiv](https://arxiv.org/abs/2602.21402) |
| **MS-CustomNet** | 2026 | LDM / UNet | Hierarchical relational semantics | 多主体层级关系 + 空间布局 | [arXiv](https://arxiv.org/abs/2603.21136) |
| **SwiftPie** | 2026 | SD 1.5/SDXL / UNet | One-step identity injection | 单步实时主体个性化 | [arXiv](https://arxiv.org/abs/2605.01510) |
| **MultiCompose** | 2026 | SDXL / UNet | Per-concept tuning + spatially exclusive composition | 多概念组合 + 逐主体属性绑定 | [GitHub](https://github.com/I2-Multimedia-Lab/MultiCompose) |
| **LCP-Diffusion** | 2025 | UNet | Dynamic-static visual refining + dual layout control | 多主体布局可控 + 免调参 | [arXiv](https://arxiv.org/abs/2505.20909) |
| **IMA** | 2026 | SD 1.5 + IP-Adapter / UNet | In-loop adaptation + coupled latent-noise guidance | 推理中逐步适配主体，兼顾文本对齐 | [arXiv](https://arxiv.org/abs/2608.09244) |
| **Dual-FDM** | 2026 | SDXL + IP-Adapter / UNet | Frequency-aware dual-reference disentanglement | 主体与风格双参考组合 | [GitHub](https://github.com/htyjers/Dual-FDM) |
| **Identity Memory + Reranking** | 2026 | SDXL / UNet | Character LoRA + persistent memory + Best-of-K selection | 多帧卡通故事中的角色一致性 | [GitHub](https://github.com/MerryWex/character-consistency-visual-storytelling) |
| **MSO-Diff** | 2026 | SD 1.5 / UNet | Training-free spatial attention routing + token binding | 多人物与配饰组合，减少身份混合和属性错绑 | [GitHub](https://github.com/MRifqiFz/MSO-Diff) |
| **DreamVAR** | 2026 | Visual Autoregressive | Subject pre-filling + GRPO | 自回归主体一致生成 | [arXiv](https://arxiv.org/abs/2601.22507) |
| **WithEveryone** | 2026 | HunyuanImage 3.5-preview / Unified MoT | Identity tokens + layout reasoning + grounded ID loss | 5–10 人身份、人数与布局绑定 | [GitHub](https://github.com/doby-xu/WithEveryone) |
| **Vera** | 2026 | Wan2.2 / Video DiT | Identity-aligned data + reference-preserving attention | 单/多人 S2V，防属性互换 | [arXiv](https://arxiv.org/abs/2607.20247) |
| **GroupVideo** | 2026 | Video DiT | Multimodal identity alignment + ID localization | 多 ID 视频，防 copy-paste | [arXiv](https://arxiv.org/abs/2607.21027) |
| **HOMIE** | 2026 | Wan2.x / Video DiT | MLLM global guidance + modality-reference embedding | 人-物交互视频个性化 | [Project](https://yiyangcai.github.io/homie-page.github.io/) |
| **ID-V2V** | 2026 | Wan2.x / Video DiT | Relighting-based identity control | ID + 表演保持的视频重风格化 | [GitHub](https://github.com/Eyeline-Labs/ID-V2V) |
| **DreamVideo-Omni** | 2026 | Video DiT / RL | Omni-motion control + latent identity reward | 多主体视频 + 全粒度运动控制 | [Project](https://dreamvideo-omni.github.io) |
| **PolyVivid** | 2025 | HunyuanVideo / MM-DiT | VLLM text-image fusion + 3D-RoPE enhancement | 多主体视频交互一致 | [Project](https://sjtuplayer.github.io/projects/PolyVivid) |
| **IaD** | 2026 | Video DiT | Identity-action decoupling losses | 单人 ID 视频 + 表情可控 | [arXiv](https://arxiv.org/abs/2606.22347) |
| **KeyID** | 2026 | Modular video pipeline | Video drafting + sparse keyframe ID editing | 多参考身份保持 + 连续动作生成 | [GitHub](https://github.com/WISLab-GDUT/KeyID) |
| **AESR** | 2026 | API-based video pipeline | Agentic prompt enhancement + semantic repair | 黑盒视频模型的 ID 与指令修复 | [GitHub](https://github.com/oceanflowlab/AESR) |
| **BEACON** | 2026 | Wan 14B / Video DiT | Decoupled appearance and behavior conditioning | 肖像 ID + 人物特有表情动态 | [arXiv](https://arxiv.org/abs/2609.13264) |
| **DIAL** | 2026 | Video DiT | Intrinsic attention guidance + preference optimization | 逐主体保真度可控，缓解语义漂移 | [arXiv](https://arxiv.org/abs/2609.11507) |
| **SubjectAnchor** | 2026 | Wan2.2-I2V-A14B / Video DiT | Subject-aware memory retrieval + temporal RoPE | 跨镜头多主体身份与出入镜控制 | [arXiv](https://arxiv.org/abs/2609.34502) |
| **Expression-Diverse References** | 2026 | Stand-In / Wan2.2-T2V-A14B | Multi-expression reference conditioning | 强表情下 ID 保持 + 表情分层测评 | [arXiv](https://arxiv.org/abs/2610.11023) |
| **Chronos** | 2026 | Video DiT | Sequential temporal anchoring | 多主体身份保持 + 时间控制 | [arXiv](https://arxiv.org/abs/2611.05893) |
| **One Image Is Enough** | 2026 | Pose-driven Video Diffusion | Test-time self-generated supervision | 单图测试时个性化 + 姿态驱动视频 | [GitHub](https://github.com/SadmanPinon/one-image-is-enough) |
| **TokenStream** | 2026 | Video DiT | Token-wise LoRA + guided attention | 多主体视频个性化 + 独立适配器组合 | [arXiv](https://arxiv.org/abs/2611.16897) |
| **MultiBinder** | 2026 | Wan2.1-T2V-1.3B / Video DiT | Entity-reference binding + narrative-aware arrangement | 多主体视频身份绑定与防属性泄漏 | [arXiv](https://arxiv.org/abs/2611.26164) |
| **MoTIF** | 2026 | Video DiT | Factorized identity/trajectory/motion controls + regional attention | 多主体身份、轨迹与动作独立控制 | [Project](https://motif-video.github.io/) |
| **MotionID** | 2026 | Wan2.2 + LTX-2.3 / Modular pipeline | Training-free motion-aware identity anchoring | 按运动结构规划身份关键帧与视频重建 | [arXiv](https://arxiv.org/abs/2612.12409) |
| **CineRef** | 2026 | LTX-2.3 / Audio-video DiT | Dual-anchor alignment + trajectory consistency + audio-visual binding | 大幅运镜、跨镜头及音画参考中的主体一致性 | [arXiv](https://arxiv.org/abs/2612.39190) |

> 备注：年份按论文或项目公开时间粗略标注，详细信息以下方条目与原论文/仓库为准。

<a id="12-flux模型"></a>

#### 1.2 <a id="dit-models"></a>基于 DiT / Flow Transformer 架构

* **EditID: Training-Free Editable ID Customization for Text-to-Image Generation**
  
  * 地址：https://github.com/leeguandong/IBench ![](https://img.shields.io/github/stars/leeguandong/IBench.svg)
  * 架构图：
  
   ![image](pic/editid.png)

* **EditIDv2: Editable ID Customization with Data-Lubricated ID Feature Integration for Text-to-Image Generation**
  
  * 地址：https://github.com/typemovie/EditIDv2 ![](https://img.shields.io/github/stars/typemovie/EditIDv2.svg)
  * 架构图：
  
  ![image](pic/editidv2.png)

* **PuLID: Pure and Lightning ID Customization via Contrastive Alignment**
  
  * 地址：https://github.com/ToTheBeginning/PuLID ![](https://img.shields.io/github/stars/ToTheBeginning/PuLID.svg)  
  * 架构图：
  
   ![image](pic/pulid.png)
  
* **FLUX-customID: Realistically Customize Your Personal ID to Perfection**
  
  * 地址：https://github.com/damo-cv/FLUX-customID ![](https://img.shields.io/github/stars/damo-cv/FLUX-customID.svg)    
  * [comfyui](https://github.com/leeguandong/ComfyUI_FluxCustomId)：
  
   ![image](pic/flux-customid.png)
  
* **Identity-Preserving Text-to-Video Generation by Frequency Decomposition**
  
  * 地址：https://github.com/PKU-YuanGroup/ConsisID ![](https://img.shields.io/github/stars/PKU-YuanGroup/ConsisID.svg)
  * 架构图：
  
  ![image](pic/consistid.png)

* **InfiniteYou: Flexible Photo Recrafting While Preserving Your Identity**
  
  * 地址：https://github.com/bytedance/InfiniteYou ![](https://img.shields.io/github/stars/bytedance/InfiniteYou.svg)
  * 架构图：
  
  ![image](pic/infunet.png)

* **Less-to-More Generalization: Unlocking More Controllability by In-Context Generation**
  
  * 地址：https://github.com/bytedance/UNO ![](https://img.shields.io/github/stars/bytedance/UNO.svg)
  * 架构图：
  
  ![image](pic/uno.png)

* **ACE++: Instruction-Based Image Creation and Editing via Context-Aware Content Filling**
  
  * 地址：https://github.com/ali-vilab/ACE_plus ![](https://img.shields.io/github/stars/ali-vilab/ACE_plus.svg)
  * 架构图：
  
  ![image](pic/ace++.png)

* **Personalize Anything for Free with Diffusion Transformer**
  
  * 地址：https://github.com/fenghora/personalize-anything ![](https://img.shields.io/github/stars/fenghora/personalize-anything.svg)
  * 架构图：
  
  ![image](pic/personalize_anything.png)

* **Large-Scale Text-to-Image Model with Inpainting is a Zero-Shot Subject-Driven Image Generator**
  
  * 地址：https://github.com/wuyou22s/Diptych ![](https://img.shields.io/github/stars/wuyou22s/Diptych.svg)
  * 架构图：
  
  ![image](pic/diptych.png)

* **DynamicID: Zero-Shot Multi-ID Image Personalization with Flexible Facial Editability**
  
  * 地址：https://arxiv.org/abs/2503.06505
  * 架构图：
  
  ![image](pic/dynamicid.png)

* **InstantCharacter: Personalize Any Characters with a Scalable Diffusion Transformer Framework**
  
  * 地址：https://github.com/Tencent/InstantCharacter ![](https://img.shields.io/github/stars/Tencent/InstantCharacter.svg)
  * 架构图：
  
  ![image](pic/instantcharacter.png)

* **RealCustom++: Representing Images as Real Text Word for Real-Time Customization**
  
  * 地址：https://github.com/bytedance/RealCustom ![](https://img.shields.io/github/stars/bytedance/RealCustom.svg)
  * 架构图：
  
  ![image](pic/realcustom++.jpg)

* **DreamO: A Unified Framework for Image Customization**
  
  * 地址：https://github.com/bytedance/DreamO ![](https://img.shields.io/github/stars/bytedance/DreamO.svg)
  * 架构图：
  
  ![image](pic/dreamo.png)

* **FlexIP: Dynamic Control of Preservation and Personality for Customized Image Generation**
  
  * 地址：https://arxiv.org/abs/2504.07405
  * 架构图：
  
  ![image](pic/flexip.jpg)

* **XVerse: Consistent Multi-Subject Control of Identity and Semantic Attributes via DiT Modulation**
  
  * 地址：https://github.com/bytedance/XVerse ![](https://img.shields.io/github/stars/bytedance/XVerse.svg)
  * 架构图：
  
  ![image](pic/xverse.png)

* **UMO: Scaling Multi-Identity Consistency for Image Customization via Matching Reward**
  
  * 地址：https://github.com/bytedance/UMO ![](https://img.shields.io/github/stars/bytedance/UMO.svg)
  * 架构图：
  
  ![image](pic/umo.png)

* **Learning Joint ID-Textual Representation for ID-Preserving Image Synthesis**
  
  * 地址：https://github.com/bytedance/FaceCLIP ![](https://img.shields.io/github/stars/bytedance/FaceCLIP.svg)
  * 架构图：
  
  ![image](pic/faceclip.jpeg)

* **USO: Unified Style and Subject-Driven Generation via Disentangled and Reward Learning**

  * 地址：https://github.com/bytedance/USO ![](https://img.shields.io/github/stars/bytedance/USO.svg)
  * 架构图：

  ![image](pic/uso.png)

* **IC-Custom: Diverse Image Customization via In-Context Learning**

  * 地址：https://github.com/TencentARC/IC-Custom ![](https://img.shields.io/github/stars/TencentARC/IC-Custom.svg)
  * 架构图：

  ![image](pic/ic-custom.png)

* **WithAnyone: Towards Controllable and ID Consistent Image Generation**

  * 地址：https://github.com/Doby-Xu/WithAnyone ![](https://img.shields.io/github/stars/Doby-Xu/WithAnyone.svg)
  * 后续进展（2026-09）：作者公布面向 5–10 人合照的 [WithEveryone](https://github.com/doby-xu/WithEveryone)，详见 1.4 小节；新项目代码与权重仍待发布。
  * 架构图：

  ![image](pic/withanyone.png)

* **MagicMirror: ID-Preserved Video Generation in Video Diffusion Transformers**

  * 地址：https://github.com/JIA-Lab-research/MagicMirror ![](https://img.shields.io/github/stars/JIA-Lab-research/MagicMirror.svg)
  * 架构图：

  ![image](pic/magicmirror.png)

* **ExpPortrait: Expressive Portrait Generation via Personalized Representation**

  * 地址：https://arxiv.org/abs/2602.19900
  * 架构图：

  ![image](pic/expportrait.jpg)

* **AnyPhoto: Multi-Person Identity Preserving Image Generation with ID Adaptive Modulation on Location Canvas**

  * 地址：https://arxiv.org/abs/2603.14770
  * 架构图：

  ![image](pic/anyphoto.png)

* **PositionIC: Unified Position and Identity Consistency for Image Customization**

  * 地址：https://github.com/MeiGen-AI/PositionIC ![](https://img.shields.io/github/stars/MeiGen-AI/PositionIC.svg)
  * 架构图：

  ![image](pic/positionic.png)

* **MultiCrafter: High-Fidelity Multi-Subject Generation via Disentangled Attention and Identity-Aware Preference Alignment**

  * 地址：https://arxiv.org/abs/2509.21953
  * 架构图：

  ![image](pic/multicrafter.png)

* **Flux Already Knows: Activating Subject-Driven Image Generation without Training**

  * 地址：https://github.com/bytedance/LatentUnfold ![](https://img.shields.io/github/stars/bytedance/LatentUnfold.svg)
  * 架构图：

  ![image](pic/latentunfold.png)

* **Scone: Bridging Composition and Distinction in Subject-Driven Image Generation via Unified Understanding-Generation Modeling**

  * 地址：https://github.com/Ryann-Ran/Scone ![](https://img.shields.io/github/stars/Ryann-Ran/Scone.svg)
  * 架构图：

  ![image](pic/scone.png)

* **MagicView: Multi-View Consistent Identity Customization via Priors-Guided In-Context Learning**

  * 地址：https://arxiv.org/abs/2511.00293
  * 架构图：

  ![image](pic/magicview.png)

* **Proteus-ID: ID-Consistent and Motion-Coherent Video Customization**

  * 地址：https://github.com/grenoble-zhang/Proteus-ID ![](https://img.shields.io/github/stars/grenoble-zhang/Proteus-ID.svg)
  * 架构图：

  ![image](pic/proteus-id.jpg)

* **DivRL: Disentangled Self-Similarity Rewards for Diverse Subject-Driven Generation**

  * 地址：https://github.com/QianWangX/DivRL ![](https://img.shields.io/github/stars/QianWangX/DivRL.svg)
  * 架构图：

  ![image](pic/divrl.png)

* **Pose-ICL: 3D-Aware In-Context Learning for Pose-Controllable Subject Customization**

  * 地址：https://arxiv.org/abs/2606.10902
  * 架构图：

  ![image](pic/pose-icl.png)

* **CustomShift — Redirecting the Flow: Image Customization through Attention Distribution Shift**

  * 地址：https://arxiv.org/abs/2606.16866
  * 架构图：

  ![image](pic/customshift.png)

* **RAVA: Retrieval-Augmented Viewpoint Alignment for Subject-Driven Image Generation**

  * 地址：https://arxiv.org/abs/2606.17619
  * 架构图：

  ![image](pic/rava.png)

* **Aura: Consistent Multi-Subject Video Generation via VLM-Grounded Semantic Alignment**

  * 地址：https://arxiv.org/abs/2607.04311
  * 架构图：

  ![image](pic/aura.png)

* **MOSAIC: Multi-Subject Personalized Generation via Correspondence-Aware Alignment and Disentanglement**

  * 地址：https://bytedance-fanqie-ai.github.io/MOSAIC/
  * 架构图：

  ![image](pic/mosaic.png)

* **ContextGen: Contextual Layout Anchoring for Identity-Consistent Multi-Instance Generation**

  * 地址：https://github.com/nenhang/ContextGen ![](https://img.shields.io/github/stars/nenhang/ContextGen.svg)
  * 架构图：

  ![image](pic/contextgen.png)

* **LayerComposer: Multi-Human Personalized Generation via Layered Canvas**

  * 地址：https://snap-research.github.io/layercomposer/
  * 架构图：

  ![image](pic/layercomposer.png)

* **IdGlow: Dynamic Identity Modulation for Multi-Subject Generation**

  * 地址：https://arxiv.org/abs/2603.00607
  * 架构图：

  ![image](pic/idglow.png)

* **DisCo — Disentangling to Re-couple: Resolving the Similarity-Controllability Paradox in Subject-Driven Text-to-Image Generation**

  * 地址：https://arxiv.org/abs/2604.00849
  * 架构图：

  ![image](pic/disco.png)

* **ASTRA: Enhancing Multi-Subject Generation with Retrieval-Augmented Pose Guidance and Disentangled Position Embedding**

  * 地址：https://arxiv.org/abs/2604.13938
  * 架构图：

  ![image](pic/astra.png)

* **Sparse Context — Keep The Essentials: Efficient Reference Conditioned Generation via Token Dropping**

  * 地址：https://sparsecontext.github.io/
  * 架构图：

  ![image](pic/sparse-context.png)

* **DeGu — Decoupled Guidance: Disentangling Subject and Context Pathways in Text-to-Image Personalization**

  * 地址：https://arxiv.org/abs/2607.00766
  * 架构图：

  ![image](pic/degu.png)

* **Latent-Identity Tuning in Text-to-Image Personalization Models**

  * 地址：https://garibida.github.io/IdentityTuning/
  * 架构图：

  ![image](pic/identity-tuning.png)

* **CopyCat: Improving Fine-Grained Subject Consistency in Subject-to-Image Models within Seconds**

  * 地址：https://arxiv.org/abs/2608.00674
  * 架构图：

  ![image](pic/copycat.png)

* **Beyond Facial Consistency: Personalized Person Image Generation with Holistic Identity Preservation**

  * 地址：https://arxiv.org/abs/2607.25622
  * 架构图：

  ![image](pic/holisticid.png)

* **LILAC: Layer-Wise Independent LoRAs and Cascaded Conditioning for Multi-Concept Customization of Diffusion Models**

  * 地址：https://github.com/marianlupascu/LILAC ![](https://img.shields.io/github/stars/marianlupascu/LILAC.svg)
  * 架构图：

  ![image](pic/lilac.png)

* **StructPred — Decomposing Subject-Driven Image Generation via Intermediate Structural Prediction**

  * 地址：https://arxiv.org/abs/2605.20807
  * 架构图：

  ![image](pic/structpred.png)

* **Customized-GRPO — From Competition to Synergy: Unlocking Reinforcement Learning for Subject-Driven Image Generation**

  * 地址：https://arxiv.org/abs/2510.18263
  * 方法示意（SARS 奖励整形）：

  ![image](pic/customized-grpo.png)

* **Taming Identity Consistency and Prompt Diversity in Diffusion Models via Latent Concatenation and Masked Conditional Flow Matching**

  * 地址：https://arxiv.org/abs/2511.08061
  * 架构图：

  ![image](pic/maskedcfm.png)


* **CRAFT: Constrained Reward via Attention Fine-Tuning for Subject Personalization without Composed Targets**

  * 地址：https://jihun999.github.io/projects/CRAFT/
  * 论文（2026-08-14）：https://arxiv.org/abs/2608.14403
  * 简介：在已有参考图条件能力的 FLUX.2-klein-9B 上，用约 1 万张参考图及主体掩码进行单步奖励微调；注意力对齐与掩码约束的身份奖励共同监督主体绑定，无需合成主体在新场景中的目标图。
  * 发布状态（2026-10-09 核验）：项目页已公开，代码标注为 Coming Soon。
  * 架构图（[原论文 Figure 1](https://arxiv.org/html/2608.14403v1#S3.F1)）：

  ![CRAFT 架构图](pic/craft.png)

* **RefCompose: Multi-Reference Image Generation via LoRA-Conditioned Diffusion**

  * 地址：https://arxiv.org/abs/2609.32389
  * 论文日期：2026-09-26。
  * 简介：将多主体参考压入固定分辨率画布，由生成模型诱导布局，再以独立 LoRA 流分别注入深度结构和主体外观；在固定输出设置下，条件 token 数不随参考数量增长。
  * 架构图（[原论文 Figure 2](https://arxiv.org/html/2609.32389v1#S3.F2)）：

  ![RefCompose 架构图](pic/refcompose.png)

* **V-Engram: Trigger-Indexed External Memory for Modular Text-to-Image Personalization**

  * 地址：https://arxiv.org/abs/2609.37198
  * 论文日期：2026-09-29。
  * 简介：为少样本主体学习按触发词索引的外部记忆，通过门控残差注入冻结的 SD3.5 文本编码器与 MMDiT；支持按提示词加载记忆及多概念组合，无需合并主体模型权重。
  * 架构图（[原论文 Figure 2](https://arxiv.org/html/2609.37198v1#S1.F2)）：

  ![V-Engram 架构图](pic/v-engram.png)

* **MorphSIG: Subject-Driven Image Generation via Decoupled Anchoring and Feature Transport**

  * 地址：https://github.com/LukasYan30/MorphSIG ![](https://img.shields.io/github/stars/LukasYan30/MorphSIG.svg)
  * 论文（2026-10-29）：https://arxiv.org/abs/2610.39530
  * 简介：将主体驱动图像生成重构为伪视频特征传输；渐进式解耦锚定在早期去噪中打破结构锁定，再以伪流引导的特征传输精确对齐主体语义，在无训练条件下兼顾姿态多样性和主体保真度。
  * 架构图（[原论文 Figure 3](https://arxiv.org/html/2610.39530v1#S3.F3)）：

  ![MorphSIG 架构图](pic/morphsig.png)

* **FrameForge: Harnessing Priors of Video Foundation Models for Unified Image Generation**

  * 地址：https://github.com/Lyne1/FrameForge ![](https://img.shields.io/github/stars/Lyne1/FrameForge.svg)
  * 论文（2026-10-27）：https://arxiv.org/abs/2610.36545
  * 简介：基于 HunyuanVideo 1.5，将参考图与目标图建模为具有虚拟时间关系的条件帧和目标帧；以时序 RoPE 专家路由选择条件间隔，并通过中间推理潜变量学习条件到目标的变换，统一支持主体驱动图像生成、Canny 条件生成与指令编辑。
  * 发布状态（2026-12-01 核验）：推理代码已公开，仓库提供 LoRA 权重下载链接；公开示例使用 512×512 图像与 50 步采样，尚未进行本地推理验证。
  * 架构图（[原论文 Figure 2](https://arxiv.org/html/2610.36545v1#S3.F2)）：

  ![FrameForge 架构图](pic/frameforge.png)

* **WaveletLoRA: Frequency-Aware Content-Style Decomposition for Personalized Image Generation**

  * 地址：https://github.com/PinkYearwww/WaveletLoRA ![](https://img.shields.io/github/stars/PinkYearwww/WaveletLoRA.svg)
  * 论文（2026-11-11）：https://arxiv.org/abs/2611.15617
  * 简介：冻结 Z-Image 基座，从单张参考图训练七个小波子带对应的 LoRA 分支；低频分支学习风格，高频分支经稠密 MoE 聚合保留主体结构与细节，结合频域约束和风格统计对齐实现主体/风格的独立迁移与重组。
  * 发布状态（2026-12-01 核验）：官方仓库目前仅有 README 和示意图，文档中的训练/推理命令尚无对应源码，WaveBench 数据也未包含在仓库中。
  * 架构图（[原论文 Figure 2](https://arxiv.org/html/2611.15617v1#S2.F2)）：

  ![WaveletLoRA 架构图](pic/waveletlora.png)

* **Post-Hoc Domain-Specific Subject Refinement for Generated Commercial Imagery**

  * 地址：https://arxiv.org/abs/2612.10368
  * 论文日期：2026-12-07。
  * 简介：以已有生成图和主体参考图为输入，在保留布局、姿态和背景的前提下纠正 logo、文字、材质及光照等主体细节；用领域化三元组监督训练 OminiControl / FLUX.1-dev 的 LoRA，无需新增专用模块或推理时掩码引导。
  * 发布状态与边界（2026-12-26 核验）：本次未确认官方代码与权重入口；极端参考视角差仍会失败，部分评测使用人工筛选的伪目标，不宜据此推断绝对模型排名。
  * 数据构造示意（[原论文 Figure 5：跨光照三元组](https://arxiv.org/html/2612.10368v1#S3.F5)）：

  ![Post-Hoc Subject Refinement 数据构造示意](pic/posthoc-subject-refinement.png)

* **Minimax H3 Restyle: Taming 33B Video Generation Models for Content-Preserving Style Transfer**

  * 地址：https://github.com/witcherofresearch/minimax-h3-image-restyle ![](https://img.shields.io/github/stars/witcherofresearch/minimax-h3-image-restyle.svg)
  * 论文（2026-12-13；v2 2026-12-16）：https://arxiv.org/abs/2612.20806
  * 简介：将 33B H3 FL2VA 视频模型适配为图像生成器，以不同时间位置区分内容参考、风格参考和目标图，并用 Anti-CFG-Distillation 损失训练 LoRA；除内容保持风格迁移外，也支持多参考主体图像组合。
  * 发布状态与边界（2026-12-26 核验）：官方仓库提供 LoRA [模型链接](https://huggingface.co/witcherderivia/minimax-h3-image-restyle)，安装说明与推理代码仍待发布；本次未验证权重下载，论文主要展示定性对比。
  * 架构图（[原论文 Figure 1](https://arxiv.org/html/2612.20806v2#S1.F1)）：

  ![Minimax H3 Restyle 架构图](pic/h3-restyle.png)

* **PromptRoute: Routing Different Image Customization Tasks in a Unified Model via Simple Prompts**

  * 地址：https://github.com/witcherofresearch/PromptRoute ![](https://img.shields.io/github/stars/witcherofresearch/PromptRoute.svg)
  * 论文（2026-12-16；v2 2026-12-21）：https://arxiv.org/abs/2612.26844
  * 简介：基于 Qwen-Image-Edit-2511，在约 70 万组训练三元组中用显式任务提示区分多参考主体生成与内容保持风格迁移；通过提示路由而非新增专用架构统一两种任务，推理结合分布匹配蒸馏。
  * 发布状态与边界（2026-12-26 核验）：推理脚本和 pipeline 已公开，仓库提供 LoRA [模型链接](https://huggingface.co/witcherderivia/PromptRoute)；本次未验证权重下载。论文主要展示定性案例，不能据此认定主体保真度全面优于基座或商业模型。
  * 任务示例（[官方仓库示例图，非架构图](https://github.com/witcherofresearch/PromptRoute/blob/main/promptroute.png)）：

  ![PromptRoute 任务对比示例](pic/prompt-route.png)


<a id="13-unet模型"></a>

#### 1.3 <a id="unet-models"></a>基于 UNet 架构

* **PortraitBooth: A Versatile Portrait Model for Fast Identity-preserved Personalization**
  
  * 地址：https://portraitbooth.github.io/
  * 架构图：
  
  ![image](pic/portraitBooth.png)
  
* **DreamIdentity: Improved Editability for Efficient Face-identity Preserved Image Generation**
  
  * 地址：https://arxiv.org/abs/2307.00300
  * 架构图：
  
  ![image](pic/dreamidentity.png)
  
* **ConsistentID : Portrait Generation with Multimodal Fine-Grained Identity Preserving**
  
  * 地址：https://github.com/JackAILab/ConsistentID ![](https://img.shields.io/github/stars/JackAILab/ConsistentID.svg)  
  * 架构图：
  
  ![image](pic/consistantid.png)
  
* **PhotoMaker: Customizing Realistic Human Photos via Stacked ID Embedding**

  * 地址：https://github.com/TencentARC/PhotoMaker ![](https://img.shields.io/github/stars/TencentARC/PhotoMaker.svg)
  * 架构图：

  ![image](pic/photomaker.png)

* **IDAdapter: Learning Mixed Features for Tuning-Free Personalization of Text-to-Image Models**

  * 地址：https://arxiv.org/abs/2403.13535
  * 架构图：

  ![image](pic/idadapter.png)

* **InstantID: Zero-shot Identity-Preserving Generation in Seconds**

  * 地址：https://github.com/instantX-research/InstantID ![](https://img.shields.io/github/stars/instantX-research/InstantID.svg)
  * 架构图：

  ![image](pic/instantid.png)
  
* **Character-Adapter: Prompt-Guided Region Control for High-Fidelity Character Customization**

  * 地址：https://github.com/Character-Adapter/Character-Adapter ![](https://img.shields.io/github/stars/Character-Adapter/Character-Adapter.svg)
  * 架构图：

  ![image](pic/character-adapter.png)

* **Face Adapter for Pre-Trained Diffusion Models with Fine-Grained ID and Attribute Control**

  * 地址：https://github.com/FaceAdapter/Face-Adapter ![](https://img.shields.io/github/stars/FaceAdapter/Face-Adapter.svg)
  * 架构图：

  ![image](pic/faceadapter.png)

* **FastComposer: Tuning-Free Multi-Subject Image Generation with Localized Attention**

  * 地址：https://github.com/open-mmlab/mmagic/tree/main/configs/fastcomposer ![](https://img.shields.io/github/stars/open-mmlab/mmagic.svg)
  * 架构图：

  ![image](pic/fastcomposer.png)

* **IC-Portrait: In-Context Matching for View-Consistent Personalized Portrait Generation**

  * 地址：https://arxiv.org/abs/2501.17159
  * 架构图：

  ![image](pic/ic-portrait.png)

* **MasterWeaver: Taming Editability and Identity for Personalized Text-to-Image Generation**

  * 地址：https://github.com/csyxwei/MasterWeaver ![](https://img.shields.io/github/stars/csyxwei/MasterWeaver.svg)
  * 架构图：

  ![image](pic/masterweaver.jpg)

* **PhotoVerse: Tuning-Free Image Customization with Text-to-Image Diffusion Models**

  * 地址：https://github.com/idonahum/photoVerse ![](https://img.shields.io/github/stars/idonahum/photoVerse.svg)
  * 架构图：

  ![image](pic/photoverse.png)

* **UniPortrait: A Unified Framework for Identity-Preserving Single- and Multi-Human Image Personalization**

  * 地址：https://github.com/junjiehe96/UniPortrait ![](https://img.shields.io/github/stars/junjiehe96/UniPortrait.svg)
  * 架构图：

  ![image](pic/uniportrait.png)

* **RealisID: Scale-Robust and Fine-Controllable Identity Customization via Local and Global Complementation**

  * 地址：https://arxiv.org/abs/2412.16832
  * 架构图：

  ![image](pic/realisid.png)

* **FlashFace: Human Image Personalization with High-fidelity Identity Preservation**

  * 地址：https://github.com/ali-vilab/FlashFace ![](https://img.shields.io/github/stars/ali-vilab/FlashFace.svg)
  * 架构图：

  ![image](pic/flashface.png)

* **Turn That Frown Upside Down:FaceID Customization via Cross-Training Data**

  * 地址：https://github.com/ShuheSH/CrossFaceID ![](https://img.shields.io/github/stars/ShuheSH/CrossFaceID.svg)
  * 架构图：

  ![image](pic/crossid.png)

* **DreamID: High-Fidelity and Fast diffusion-based Face Swapping via Triplet ID Group Learning**

  * 地址：https://github.com/superhero-7/DreamID ![](https://img.shields.io/github/stars/superhero-7/DreamID.svg)
  * 架构图：

  ![image](pic/dreamid.png)

* **ID-Booth: Identity-consistent Face Generation with Diffusion Models**

  * 地址：https://github.com/dariant/ID-Booth ![](https://img.shields.io/github/stars/dariant/ID-Booth.svg)
  * 架构图：
  
  ![image](pic/id_booth.png)

* **FaceSnap: Enhanced ID-fidelity Network for Tuning-free Portrait Customization**

  * 地址：https://arxiv.org/abs/2602.00627
  * 架构图：

  ![image](pic/facesnap.jpg)

* **Diff-PC: Identity-preserving and 3D-aware Controllable Diffusion for Zero-shot Portrait Customization**

  * 地址：https://arxiv.org/abs/2602.00639
  * 架构图：

  ![image](pic/diff-pc.jpg)

* **Training for Identity, Inference for Controllability: A Unified Approach to Tuning-Free Face Personalization**

  * 地址：https://github.com/lyuPang/UniID ![](https://img.shields.io/github/stars/lyuPang/UniID.svg)
  * 架构图：

  ![image](pic/uniid.jpg)

* **SPaRa-DCAL: Stage-Aware Adaptation and Distribution Calibration for Subject-Driven Personalized Text-to-Image Generation**

  * 地址：https://arxiv.org/abs/2607.07173
  * 架构图：

  ![image](pic/spara-dcal.png)

* **AnyMS: Bottom-up Attention Decoupling for Layout-guided and Training-free Multi-subject Customization**

  * 地址：https://arxiv.org/abs/2512.23537
  * 架构图：

  ![image](pic/anyms.png)

* **FlowFixer: Towards Detail-Preserving Subject-Driven Generation**

  * 地址：https://arxiv.org/abs/2602.21402
  * 架构图：

  ![image](pic/flowfixer.png)

* **MS-CustomNet: Controllable Multi-Subject Customization with Hierarchical Relational Semantics**

  * 地址：https://arxiv.org/abs/2603.21136
  * 架构图：

  ![image](pic/ms-customnet.png)

* **SwiftPie: Lightning-fast Subject-driven Image Personalization via One-step Diffusion**

  * 地址：https://arxiv.org/abs/2605.01510
  * 架构图：

  ![image](pic/swiftpie.png)

* **MultiCompose: Multi-Concept Personalized Composition with Per-Subject Attribute Binding**

  * 地址：https://github.com/I2-Multimedia-Lab/MultiCompose ![](https://img.shields.io/github/stars/I2-Multimedia-Lab/MultiCompose.svg)
  * 架构图：

  ![image](pic/multicompose.png)

* **Create Anything Anywhere: Layout-Controllable Personalized Diffusion Model for Multiple Subjects**

  * 地址：https://arxiv.org/abs/2505.20909
  * 架构图：

  ![image](pic/lcp-diffusion.png)

* **IMA — In-Loop Model Adaptation with Coupled Latent-Noise Guidance for High-Fidelity Subject-Driven Text-to-Image Generation**

  * 地址：https://arxiv.org/abs/2608.09244
  * 论文日期：2026-08-10。
  * 简介：基于 SD 1.5 与 IP-Adapter，在采样过程中逐步更新图像交叉注意力的 Key/Value 参数；用 DDIM 反演潜变量和纯文本预测噪声联合约束主体保真度与文本对齐，每个样本独立适配。
  * 架构图（[原论文 Figure 2](https://arxiv.org/html/2608.09244v1#S2.F2)）：

  ![IMA 架构图](pic/ima.png)

* **Dual-FDM — Disentangling Dual Image References in Frequency Aware Diffusion Models for Personalized Generation**

  * 地址：https://github.com/htyjers/Dual-FDM ![](https://img.shields.io/github/stars/htyjers/Dual-FDM.svg)
  * 论文（2026-10-06）：https://arxiv.org/abs/2610.07684
  * 简介：基于 SDXL / IP-Adapter，以频域掩码分离主体参考和风格参考，利用中频替换实现主体定制与风格迁移的组合；同一框架另支持颜色与风格双参考。
  * 架构图（[原论文 Figure 3](https://arxiv.org/html/2610.07684v1#S1.F3)）：

  ![Dual-FDM 架构图](pic/dual-fdm.png)

* **Identity Memory + Reranking — Improving Character Identity Consistency in Diffusion-Based Visual Story Generation through Identity Memory and Automatic Reranking**

  * 地址：https://github.com/MerryWex/character-consistency-visual-storytelling ![](https://img.shields.io/github/stars/MerryWex/character-consistency-visual-storytelling.svg)
  * 论文（2026-11-24）：https://arxiv.org/abs/2611.32383
  * 简介：以 SDXL、角色 LoRA、IP-Adapter 和 ControlNet 姿态条件生成多帧故事图，再结合持久身份记忆与 Best-of-K 候选重排缓解角色漂移；同时扩展 StoryDiffusion 的批量生成与评测流程，实验主要面向不同难度的卡通角色故事。
  * 发布状态（2026-12-01 核验）：生成流程、评测源码和 benchmark 配置已公开；效果结论来自论文自建故事测评集，尚未进行本地复现。
  * 架构图（[官方仓库流程图](https://github.com/MerryWex/character-consistency-visual-storytelling/blob/main/figures/proposed_pipeline.png)）：

  ![Identity Memory + Reranking 架构图](pic/identity-memory-reranking.png)

* **MSO-Diff: Tuning-Free Controlled Multi-Subject and Multi-Object Personalization in Text-to-Image Diffusion Models**

  * 地址：https://github.com/MRifqiFz/MSO-Diff ![](https://img.shields.io/github/stars/MRifqiFz/MSO-Diff.svg)
  * 论文日期：2026-12-01；https://arxiv.org/abs/2612.01052
  * 简介：在 SD 1.5 的推理注意力中，以空间硬掩码将参考主体特征路由到指定框，再将人物与配饰的文本 token 绑定至对应区域，缓解多主体身份混合及配饰错绑；无需额外训练，但需要用户提供布局框和 token 区域映射。
  * 发布状态与边界（2026-12-26 核验）：官方仓库目前提供论文、项目页和示意图，推理与评测代码仍标为待发布；实验基于 40 个受控场景、每场景 5 个种子及 512×512 输出。
  * 架构图（[官方仓库方法图](https://github.com/MRifqiFz/MSO-Diff/blob/main/docs/assets/figs/MSO-Diff-Architecture.png)）：

  ![MSO-Diff 架构图](pic/mso-diff.png)


#### 1.4 <a id="other-models"></a>自回归与其他架构

* **DreamVAR: Taming Reinforced Visual Autoregressive Model for High-Fidelity Subject-Driven Image Generation**

  * 地址：https://arxiv.org/abs/2601.22507
  * 架构图：

  ![image](pic/dreamvar.png)

* **WithEveryone: Unified Planning and Identity Grounding for Group Image Generation**

  * 地址：https://github.com/doby-xu/WithEveryone ![](https://img.shields.io/github/stars/doby-xu/WithEveryone.svg)
  * 论文（2026-08-20；v2 2026-09-14）：https://arxiv.org/abs/2608.20336
  * 简介：基于 HunyuanImage 3.5-preview 的统一理解—生成模型，先为参考身份分配 ID token 并推理人物布局，再以布局约束身份损失监督对应人脸；评测覆盖 5–10 人合照，关注漏人、重复身份和贴脸伪影。
  * 发布状态（2026-10-09 核验）：论文与项目页已公开；研究版基座许可不允许发布其权重，作者正在训练可开放发布的版本，代码与权重待发布。
  * 架构图（[原论文 Figure 3](https://arxiv.org/html/2608.20336v2#S3.F3)）：

  ![WithEveryone 架构图](pic/witheveryone.png)


#### 1.5 <a id="video-models"></a>视频自定义

> 本小节收录以参考图像/身份为条件的视频自定义方法。较早的 ConsisID、MagicMirror、Proteus-ID、Aura 仍列在 1.2 小节。

* **Vera: Identity-Faithful Human Subject-to-Video Generation**

  * 地址：https://arxiv.org/abs/2607.20247
  * 架构图：

  ![image](pic/vera.png)

* **GroupVideo: Multi-Identity Customized Text-to-Video Generation**

  * 地址：https://arxiv.org/abs/2607.21027
  * 架构图：

  ![image](pic/groupvideo.png)

* **HOMIE: Human-object Centric Video Personalization via Multimodal Intelligent Enhancement**

  * 地址：https://yiyangcai.github.io/homie-page.github.io/
  * 架构图：

  ![image](pic/homie.png)

* **ID-V2V: Identity-Preserving Video Restylization**

  * 地址：https://github.com/Eyeline-Labs/ID-V2V ![](https://img.shields.io/github/stars/Eyeline-Labs/ID-V2V.svg)
  * 架构图：

  ![image](pic/id-v2v.png)

* **DreamVideo-Omni: Omni-Motion Controlled Multi-Subject Video Customization with Latent Identity Reinforcement Learning**

  * 地址：https://dreamvideo-omni.github.io
  * 架构图：

  ![image](pic/dreamvideo-omni.png)

* **PolyVivid: Vivid Multi-Subject Video Generation with Cross-Modal Interaction and Enhancement**

  * 地址：https://sjtuplayer.github.io/projects/PolyVivid
  * 架构图：

  ![image](pic/polyvivid.png)

* **IaD — Customizing Video Portraits via Identity-Action Decoupling**

  * 地址：https://arxiv.org/abs/2606.22347
  * 架构图：

  ![image](pic/iad.png)

* **KeyID: Decoupled Drafting and Keyframe Editing for Identity-Preserving Video Generation**

  * 地址：https://github.com/WISLab-GDUT/KeyID ![](https://img.shields.io/github/stars/WISLab-GDUT/KeyID.svg)
  * 论文（2026-08-17）：https://arxiv.org/abs/2608.16154
  * 简介：先生成符合动作与文本要求的视频草稿，再选择稀疏关键帧注入目标身份并进行运动插值；无需额外训练，支持多参考与复杂连续动作。
  * 发布状态（2026-12-26 核验）：官方仓库已提供 Track1 / Track2 流程源码、配置和模型下载说明；运行依赖 LightX2V、FaceFusion、LTX-2 等外部项目及视觉/文本模型 API，尚未进行本地推理验证。
  * 架构图（[原论文 Figure 2](https://arxiv.org/html/2608.16154v1#S3.F2)）：

  ![KeyID 架构图](pic/keyid.png)

* **AESR — Identity-Preserving Text-to-Video Generation via Agentic Enhancement and Semantic Repair**

  * 地址：https://github.com/oceanflowlab/AESR ![](https://img.shields.io/github/stars/oceanflowlab/AESR.svg)
  * 论文（2026-08-21）：https://arxiv.org/abs/2608.20749
  * 简介：面向黑盒视频 API，以可复用经验库增强提示词，再通过 VLM 定位错误片段、编辑关键帧并驱动视频修复；官方仓库提供编排代码与 playbook，运行仍需外部模型服务。
  * 架构图（[原论文 Figure 2](https://arxiv.org/html/2608.20749v1#S2.F2)）：

  ![AESR 架构图](pic/aesr.png)

* **BEACON: Behavior and Appearance Control for Subject-Specific Video Generation**

  * 地址：https://arxiv.org/abs/2609.13264
  * 论文日期：2026-09-07。
  * 简介：以参考肖像提供外观身份、参考视频提供人物特有的表情动态，解耦两路条件来控制文本驱动视频；基于 Wan 14B，仅训练约 1% 参数，并支持跨人物身份—表情组合。
  * 架构图（[原论文 Figure 2](https://arxiv.org/html/2609.13264v1#S3.F2)）：

  ![BEACON 架构图](pic/beacon.png)

* **DIAL — Harnessing Intrinsic Subject-Aware Attention for Controllable Multi-Subject Video Generation**

  * 地址：https://arxiv.org/abs/2609.11507
  * 论文日期：2026-09-10。
  * 简介：利用 DiT 内部的主体空间定位注意力：低噪声阶段在推理时分别控制各主体保真度，高噪声阶段构造偏好对并执行 DPO，以缓解主体消失、属性漂移与多参考混淆。
  * 架构图（[原论文 Figure 3（推理引导）](https://arxiv.org/html/2609.11507v1#S3.F3)）：

  ![DIAL 架构图](pic/dial-guidance.png)

  * 偏好优化（[原论文 Figure 4](https://arxiv.org/html/2609.11507v1#S3.F4)）：

  ![DIAL 偏好优化流程](pic/dial-dpo.png)

* **SubjectAnchor: Subject-Aware Memory-to-Video for Multi-Shot Storytelling**

  * 地址：https://arxiv.org/abs/2609.34502
  * 论文日期：2026-09-28。
  * 简介：基于 Wan2.2-I2V-A14B，按当前镜头所需主体检索历史关键帧，并结合主体区分的时间 RoPE 与记忆注意力分区，维持跨镜头身份、场景和人物出入镜约束。
  * 架构图（[原论文 Figure 4](https://arxiv.org/html/2609.34502v1#S3.F4)）：

  ![SubjectAnchor 架构图](pic/subjectanchor.png)

* **Expression-Diverse References for Identity-Preserving Video Generation**

  * 地址：https://arxiv.org/abs/2610.11023
  * 论文日期：2026-10-08。
  * 简介：扩展 Stand-In / Wan2.2，使用同一人物的多表情参考图库改善强表情下的身份保持；单图输入时可合成辅助表情，并用图库匹配及轻度、强烈、极端表情分层统计改进身份评估。
  * 架构图（[原论文 Figure 7](https://arxiv.org/html/2610.11023v1#S4.F7)）：

  ![Expression-Diverse References for Identity-Preserving Video Generation 架构图](pic/expression-diverse.png)

* **Chronos: Sequential Identity-Preserving Video Generation by Temporal Anchoring**

  * 地址：https://arxiv.org/abs/2611.05893
  * 论文日期：2026-11-04。
  * 简介：先通过语义提示锚定明确文本与参考主体，再生成可控的帧锚点并进行时间锚定，支持多主体视频生成中的身份保持和灵活时间控制。
  * 架构图（[原论文 Figure 2](https://arxiv.org/html/2611.05893v1#S3.F2)）：

  ![Chronos 架构图](pic/chronos.png)

* **One Image Is Enough: Self-Generated Supervision for Personalizing Human Video Diffusion at Test Time**

  * 地址：https://github.com/SadmanPinon/one-image-is-enough ![](https://img.shields.io/github/stars/SadmanPinon/one-image-is-enough.svg)
  * 论文（2026-11-02）：https://arxiv.org/abs/2611.02964
  * 简介：仅用一张参考图和目标姿态序列，在测试时合成伪监督帧并个性化姿态驱动视频扩散模型；不需要主体视频、人工标注或预先收集的多姿态真值。
  * 架构图（[原论文 Figure 2](https://arxiv.org/html/2611.02964v1#S3.F2)）：

  ![One Image Is Enough 架构图](pic/one-image-is-enough.png)

* **TokenStream: Multi-Subject Personalized Video Generation with Token-wise LoRA and Guided Attention**

  * 地址：https://arxiv.org/abs/2611.16897
  * 论文日期：2026-11-12。
  * 简介：每个主体只需一张参考图，分别学习独立主体适配器，并在推理时将 Token-wise LoRA 限定到对应文本 token 的 value 投影；冻结的文本到视频引导流提供 Q/K，使多个主体适配器能够组合生成视频。
  * 架构图（[原论文 Figure 2](https://arxiv.org/html/2611.16897v1#S3.F2)）：

  ![TokenStream 架构图](pic/tokenstream.png)

* **MultiBinder: Preventing Multi-Subject Identity Leakage in Personalized Video Generation**

  * 地址：https://arxiv.org/abs/2611.26164
  * 论文日期：2026-11-19。
  * 简介：基于 Wan2.1-T2V-1.3B，先用实体感知 Q-Former 将各主体参考图与对应文本实体绑定，再由冻结的 Qwen2.5-VL-3B 根据叙事提示安排主体动作与角色，通过专用条件通路注入视频 DiT，减少多主体身份混淆和属性泄漏；采用适配器预对齐及 DiT 联合训练。
  * 发布状态（2026-12-01 核验）：论文已公开，本次未确认官方代码与权重的公开入口。
  * 架构图（[原论文 Figure 2](https://arxiv.org/html/2611.26164v1#S2.F2)）：

  ![MultiBinder 架构图](pic/multibinder.png)

* **MoTIF: Motion, Trajectory, and Identity Factorization for Multi-Subject Video Generation**

  * 地址：https://motif-video.github.io/
  * 论文（2026-12-06）：https://arxiv.org/abs/2612.10066
  * 简介：为每个主体独立指定身份图、边界框轨迹及去除位置和视角的主体中心动作；以主体/动作索引和区域注意力绑定参考条件，支持多个动作片段、姿态关键帧与无动作约束区间的时间组合，通过视频 DiT 的 LoRA 训练实现。
  * 发布状态与边界（2026-12-26 核验）：论文与项目演示已公开，本次未确认官方代码和权重入口；论文未明确披露所用预训练视频基座型号，因此全景表仅标注 Video DiT。
  * 模型示意（[官方项目页 Method](https://motif-video.github.io/#method)，对应[原论文 Figure S1(b)](https://arxiv.org/html/2612.10066v1#A1.F1)）：

  ![MoTIF 模型示意](pic/motif-modeling.png)

* **MotionID: Motion-Aware Identity Anchoring for Identity-Preserving Video Generation**

  * 地址：https://arxiv.org/abs/2612.12409
  * 论文日期：2026-12-08。
  * 简介：先生成运动连贯的视频草稿，再依据光流表征的运动结构分配身份锚点，经局部候选身份筛选后用关键帧插值重建视频；实现采用 Wan2.2 草稿生成、显式人脸身份精修与 LTX-2.3 重建，无需额外训练。
  * 发布状态与边界（2026-12-26 核验）：本次未确认官方代码与权重入口；论文结果基于 OpenS2V-Eval Human-Domain，锚点规划并非简单地对运动幅度大的片段增加关键帧。
  * 架构图（[原论文 Figure 2](https://arxiv.org/html/2612.12409v1#S3.F2)）：

  ![MotionID 架构图](pic/motionid.png)

* **CineRef: Cinematic Reference-Guided Video Generation**

  * 地址：https://arxiv.org/abs/2612.39190
  * 论文日期：2026-12-23；v2 2026-12-24。
  * 简介：基于 LTX-2.3，以人脸身份与自然内容双锚点建立参考对应，再通过身份轨迹一致性和音画参考绑定，应对大幅运镜、视角变化及多镜头切换；仅使用人物中心训练数据，同时展示向非人物参考的泛化。
  * 发布状态与边界（2026-12-26 核验）：本次未确认官方代码与权重入口；论文除 OpenS2V 外另用自建 CineSet 测评，人物身份保持、说话人相似度、音画同步和美学指标应分别比较，不能将身份收益等同于所有维度领先。
  * 架构图（[原论文 Figure 2](https://arxiv.org/html/2612.39190v2#S1.F2)）：

  ![CineRef 架构图](pic/cineref.png)


###  2. <a name='评测'></a>测评



* **SconeEval: Benchmark for Subject-Driven Composition and Distinction**

  * 地址：https://huggingface.co/datasets/Ryann829/SconeEval
  * 简介：面向 subject-driven image generation 的组合与区分能力测评集，覆盖复杂参考图、多主体组合和目标主体辨别。

* **DSH-Bench: A Difficulty- and Scenario-Aware Benchmark with Hierarchical Subject Taxonomy for Subject-Driven Text-to-Image Generation**

  * 地址：https://arxiv.org/abs/2603.08090
  * 简介：面向 subject-driven T2I 的分难度、分场景层级测评体系，包含 Subject Identity Consistency Score 等评估指标。

* **MultiBind: A Benchmark for Attribute Misbinding in Multi-Subject Generation**

  * 地址：https://arxiv.org/abs/2603.21937
  * 简介：基于真实多人照片构建的多主体属性错绑测评，分别检查人脸身份、外观、姿态和表情在不同主体之间的混淆。

* **MaSC: A Masked Similarity Metric for Evaluating Concept-Driven Generation**

  * 地址：https://arxiv.org/abs/2605.22469
  * 简介：利用前景主体掩码区分概念保持与提示词遵循，通过单次 SigLIP2 编码同时评估主体一致性和背景语义对齐。

* **RefVNLI: Towards Scalable Evaluation of Subject-driven Text-to-image Generation**

  * 地址：https://arxiv.org/abs/2504.17502
  * 简介：以单次推理联合评估文本对齐和主体保持的低成本指标，覆盖动物、物体等多类主体，并针对人类判断一致性进行训练。

* **Beyond the Pixels: VLM-based Evaluation of Identity Preservation in Reference-Guided Synthesis**

  * 地址：https://arxiv.org/abs/2511.08087
  * 简介：将身份评估分解为类型、风格、属性和具体特征的层级推理，并提供 1,078 组图像—提示词压力测试样本。

* **When Identities Collapse: A Stress-Test Benchmark for Multi-Subject Personalization**

  * 地址：https://arxiv.org/abs/2603.26078
  * 简介：针对 2–10 个主体及普通、遮挡、交互三档场景评估身份坍塌，弥补全局 CLIP 指标难以诊断局部主体混淆的问题。

* **MSP-Bench: Multi-Subject Personalization Benchmark**

  * 地址：https://github.com/I2-Multimedia-Lab/MultiCompose
  * 简介：MultiCompose 提出的多主体测评，在 T2I-CompBench++ 基础上以双通路协议联合评估身份保真度、属性绑定准确性和属性错绑程度。

* **Finer-Personalization Rank: Fine-Grained Retrieval Examines Identity Preservation for Personalized Generation**

  * 地址：https://arxiv.org/abs/2512.19026
  * 简介：把身份保持评估转为检索排序问题，以生成图为 query 在视觉相似的真实图库中检索，用 mAP 等指标衡量细粒度身份细节。

* **Persistent Identity Preservation in Generative Image Models: A Benchmark and Evaluation System**

  * 地址：https://arxiv.org/abs/2609.04151
  * 论文：2026-09-03。
  * 简介：比较参考图上下文、主体 LoRA 与持久身份层三种范式，覆盖主体生成、迭代编辑、小尺度人物和多人组合等身份压力场景；收录其评估协议，模型排名以论文中的具体实验设置为准。

* **UFO / UFO-Bench: Chain-of-Evaluation for Omni-Condition Alignment in Multi-Modal Image Generation**

  * 地址：https://arxiv.org/abs/2609.12397
  * 论文：2026-09-11。
  * 简介：将图文条件拆为原子评估单元并逐项验证，联合检查主体保持与用户要求的编辑，避免分别计算相似度造成误判；UFO-Bench 含 660 个案例，覆盖四种编辑范式和三档难度。

* **DynSC-Eval — Towards Subject Consistency over Dynamic Subject Sets in Video Generation**

  * 地址：https://arxiv.org/abs/2610.01052
  * 论文：2026-10-01。
  * 简介：跟踪视频中动态出现与消失的主体，以六项物体级指标区分局部突变和全局身份漂移；覆盖 5、15、60 秒视频，并探索把一致性指标转为后训练奖励。

* **Visual Jev Rewards: Reference-Bound Verification for Multi-Subject Image Generation**

  * 地址：https://arxiv.org/abs/2610.09328
  * 论文：2026-10-07。
  * 简介：以 Qwen3.5-4B 验证“指定参考主体是否满足属性、动作与关系”，将二分类 Yes 概率汇总为 Qwen-Image-Edit-2511 的 GRPO 奖励；结果来自筛选后的 897 个 MICo-Bench 任务及每种奖励单次训练，论文未确立相对直接大模型评分的统计显著优势。

* **FreeMatching — Beyond Spatio-Temporal Priors: A Generalizable Approach for Dense Correspondence Matching**

  * 地址：https://github.com/luping-liu/FreeMatching ![](https://img.shields.io/github/stars/luping-liu/FreeMatching.svg)
  * 论文（2026-10-08）：https://arxiv.org/abs/2610.12421
  * 简介：结合生成与语义特征估计图像编辑、参考生成前后的密集对应关系，并用于量化身份保持；本项目收录其与人类判断相关的身份评估用途。

* **TF-VSM — A Threshold-Free Visual-Semantic Matching Metric for Evaluating Consistency in Subject-Driven Image Generation**

  * 地址：https://github.com/bwshan/TF-VSM ![](https://img.shields.io/github/stars/bwshan/TF-VSM.svg)
  * 论文（2026-11-15；v2 2026-11-17）：https://arxiv.org/abs/2611.19780
  * 简介：以连续语义匹配置信度对局部视觉对应进行加权，替代硬阈值筛选，评估主体在不同姿态和环境下的细粒度一致性；结合双分支特征聚合网络重训练，可作为 CLIP/DINO 全局相似度之外的补充指标。
  * 发布状态（2026-12-01 核验）：训练、评测和消融代码已公开，仓库给出独立的 checkpoint 选择集与保留测试集评估流程。

* **AnchorEvaluation — Beyond Copy-Paste: How Well Do Subject-Driven Video Models Understand Their Subjects?**

  * 地址：https://github.com/wz0919/AnchorEvaluation ![](https://img.shields.io/github/stars/wz0919/AnchorEvaluation.svg)
  * 论文（2026-11-28）：https://arxiv.org/abs/2611.38456
  * 简介：以新视角控制与退化视频恢复两种锚定任务，要求模型根据参考主体推断未直接展示的目标内容；比较普通参考与目标真值参考带来的收益，区分主体泛化能力和参考外观复制能力，仅需调整 flow-matching 视频模型的采样流程，无需重训练。
  * 发布状态（2026-12-01 核验）：Phantom/VACE 推理与评测代码已公开，并提供数据链接及重建说明；公开退化恢复集为 DR91，因 9 条源视频失效，与论文使用的 100 条视频不同。

* **ANIMACT: What Breaks When Characters Meet? A Capability Taxonomy for Multi-Reference Animated Video Generation**

  * 地址：https://arxiv.org/abs/2612.13992
  * 论文日期：2026-12-08。
  * 简介：以 317 个经人工核验的故事、64 个角色和 13 件道具评估多参考动画视频，覆盖 14 项总体标准与 8 类针对性能力探针，联合检查身份、角色分工、交互及时间/空间稳定性。
  * 测评边界：论文比较 6 个系统的 1,902 条视频，每个故事—模型组合仅生成一次，主要面向约 10 秒动画片段；VLM 评委更适合判断总体模型趋势，尚不能替代逐案例的人类细粒度判断。本次未确认独立数据下载入口。

* **CompJudge / CompILIAS: Fine-Grained Comparative Evaluation using Multimodal LLM for Subject-Driven Generation**

  * 地址：https://arxiv.org/abs/2612.23734
  * 论文日期：2026-12-15。
  * 简介：在绝对打分难以区分细微身份错误时，对同分结果进行成对比较，并用 Bradley–Terry 模型校正分数；CompILIAS 提供 1,114 组参考图、身份保持图与身份退化图三元组，使用人工核验的二元标签检查评委能否识别主体细节错误。
  * 测评边界：受控合成退化不等同于自然生成错误的真实分布，成对比较也增加推理成本；论文另以 DreamBench++ 检验真实生成结果。本次未确认官方代码与数据下载入口。

* **FaceRoute: Reweighting Reference Access for Multi-Person Identity Preservation**

  * 地址：https://arxiv.org/abs/2612.30379
  * 论文日期：2026-12-18。
  * 简介：通过免训练的参考注意力增强研究多人身份保持，分别比较输入参考相似度、同人未见照片相似度和复制粘贴偏好，区分“像输入照片”与“保持同一身份”；评测覆盖 Qwen-Image-Edit-2511 和 FLUX.2-klein-base-9B。
  * 关键发现：增强参考访问可提升平均身份相似度，但复制倾向也上升、美学略有下降；在匹配参考增强幅度后，论文未观察到路由相对强度基线的可靠额外收益。多人评测应逐身份检查收益与代价，不能只比较整体均值。


###  3. <a name='数据集'></a>数据集

* **OpenSubject: Leveraging Video-Derived Identity and Diversity Priors for Subject-driven Image Generation and Manipulation**

  * 地址：https://arxiv.org/abs/2512.08294
  * 简介：从视频中构造的 subject-driven generation / manipulation 数据集与 benchmark，包含跨帧身份先验和复杂场景样本。

* **Proteus-Bench: Benchmark for Video Identity Customization**

  * 地址：https://grenoble-zhang.github.io/Proteus-ID/
  * 简介：Proteus-ID 提出的身份一致视频定制训练与测评数据，覆盖身份保持、文本对齐和运动质量评估。

* **PairHuman: A High-Fidelity Photographic Dataset for Customized Dual-Person Generation**

  * 地址：https://arxiv.org/abs/2511.16712
  * 简介：面向双人肖像定制的 10 万级高质量摄影数据集，包含场景、服饰、人物交互、关键点、位置和属性标注。

* **SemAlign-MS: Multi-Subject Dataset with Semantic Point Correspondences**

  * 地址：https://bytedance-fanqie-ai.github.io/MOSAIC/
  * 简介：为多主体生成构建的大规模细粒度语义对应数据集，提供参考主体与目标图像之间的密集语义点对齐监督。

* **IMIG-100K: Image-Guided Multi-Instance Generation Dataset**

  * 地址：https://github.com/nenhang/ContextGen
  * 简介：面向图像引导多实例生成的 10 万级数据集，同时提供多实例身份参考与详细布局标注。

* **MSI: Multi-Subject Customization Dataset with Hierarchical Relational Semantics**

  * 地址：https://arxiv.org/abs/2603.21136
  * 简介：从 COCO 派生的多主体训练集，组合多视角参考主体、布局图与层级关系语义，用于显式控制主体间结构和空间位置。

* **Vera Identity-Aligned Human Image-Video Dataset**

  * 地址：https://arxiv.org/abs/2607.20247
  * 简介：通过人物级跨片段检索构建的百万级图像—视频配对数据，提供显式身份对应关系和姿态、视角多样的参考图，用于人物中心 S2V 训练。

* **GroupVideo Multi-Character Video Dataset**

  * 地址：https://arxiv.org/abs/2607.21027
  * 简介：面向多 ID 视频定制的 2 万条高分辨率多人视频数据，覆盖多角度人像与自然交互动作，缓解多人视频训练数据稀缺问题。

* **TextingSubject (StructPred)**

  * 地址：https://arxiv.org/abs/2605.20807
  * 简介：全自动流程构建的 10 万级文字感知配对数据，强调跨视角文本一致性，用于提升 logo、图案和文字等高频身份细节的保持能力。

* **RefVideo-6M: A Reliable Reference-Based Dataset for Instructional Video Editing**

  * 地址：https://huggingface.co/datasets/RefVideo6M/RefVideo6M
  * 论文（2026-08-26）：https://arxiv.org/abs/2608.26101
  * 公开状态（2026-10-09 核验）：论文声明数据集已公开；本次未能直连 Hugging Face，下载可用性待核验。
  * 简介：包含 500 万视频编辑样本、100 万图像编辑样本及约 600 万视觉参考，以真实视频作为目标并反向构造编辑输入；其中人物、物体参考条件支持身份保持与主体一致性编辑，论文另提供 Ref-MoT 验证数据有效性。


## Star History

<a href="https://star-history.com/#leeguandong/Awesome-ID-Customization&Date">

  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=leeguandong/Awesome-ID-Customization&type=Date&theme=dark" />
    <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/svg?repos=leeguandong/Awesome-ID-Customization&type=Date" />
    <img alt="Star History Chart" src="https://api.star-history.com/svg?repos=leeguandong/Awesome-ID-Customization&type=Date" />
  </picture>
</a>
