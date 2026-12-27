# Daily Reports

最近三天日报（最新在前）：

# [20261227](./202612/20261227.md)
## 📌 今日概况

今日共检索候选论文 92 篇；关键词+LLM 智能匹配遥感交叉论文 6 篇；最终纳入日报 6 篇。

今日研究聚焦遥感基础模型与多模态大模型的融合、评测与偏差治理。一方面，层选择融合地理空间基础模型、模型合并基准及零调优开放词汇变化检测，探索多模型能力整合与任务适配；另一方面，指令跟随变化检测、UAV影像与矢量地图的实例级问答评测，以及地理先验偏差的因果干预，推动遥感视觉语言模型向可控、可解释方向发展。整体呈现从单一模型向多模型协同、从性能提升向偏差诊断与统一框架演进的趋势。

## ✨ 今日亮点

- 层选择框架融合地理空间基础模型，探索任务驱动的模型能力组合。
- 模型合并基准评估多MLLM整合用于地球观测的可行性与局限。
- 因果干预方法揭示并缓解遥感视觉语言模型中的地理先验偏差。

## 🗂 今日文章列表

| 标题 | 作者 | 单位 | 一句话概括 | Issue |
|---|---|---|---|---|
| [20261224] Mixture of Earths: A Layer-Selection Framework for Fusing Geospatial Foundation Models | Athanasiou Georgios, Carmen Oliver Huidobro, Lange Christian, Arinloye Choukouriyah, Papoutsis Ioannis, Oscar J Pellicier, Gustau Camps Valls, Nikolaos Ioannis Bountos, Nath Shruti, Kai Hendrik Cohrs | National Technical University of Athens；Universitat de València；University of Edinburgh；AIMS Research and Innovation Centre；University of Oxford | 提出Mixture of Earths层选择框架，按任务融合多个地理空间基础模型的中间层特征。 | [#125](https://github.com/ouc-xuanyu/RS-PaperClaw/issues/125) |
| [20261224] InstructCD: A Unified Instruction-Following Frameworkfor Remote Sensing Change Detection | Wang Haoran, Yang Xu, Yao Jing, Zhang Yang, Chen Zhengchao | State Key Laboratory of Remote Sensing and Digital Earth；Aerospace Information Research Institute, Chinese Academy of Sciences, Beijing 100101, China；University of Chinese Academy of Sciences, Beijing 100049, China；The Hong Kong University of Science and Technology (Guangzhou), Guangzhou 511453, China | 构建统一指令跟随框架InstructCD，以语义查询驱动遥感变化检测，整合多模态大模型能力。 | [#126](https://github.com/ouc-xuanyu/RS-PaperClaw/issues/126) |
| [20261223] UAV-MapVQA: Evaluating Foundation Models on Instance-to-Entity Grounding Question Answering across UAV Imagery and Vector Maps | Deng Zhiyun, Xing Shuo, Case Austin, Su Sichang, Liu Zeping, Cao Qian, Pang Yutian, Clarke John-Paul, Tu Zhengzhong, Mai Gengchen, Sentis Luis | University of Texas at Austin；Texas A\&M University；University of Georgia | 发布UAV-MapVQA基准，评测基础模型在无人机影像与矢量地图间的实例到实体 grounding 问答。 | [#127](https://github.com/ouc-xuanyu/RS-PaperClaw/issues/127) |
| [20261222] When Geographic Priors Become Bias: Causal Steering in Remote-Sensing VLMs | Kazoom Roie, Leifman George, Beryozkin Genady | Google Research | 分析遥感视觉语言模型的地理先验偏差，采用因果引导与激活修补进行干预校正。 | [#128](https://github.com/ouc-xuanyu/RS-PaperClaw/issues/128) |
| [20261222] Can We Merge Multiple MLLMs for Comprehensive Earth Observation? A Benchmark of Model Merging in Remote Sensing | Li Qingyu, Mou Lichao | School of Science and Engineering, The Chinese University of Hong Kong (Shenzhen), Shenzhen, China (；Data Science in Earth Observation, Technische Universität München (TUM), Munich, Germany ( | 系统基准测试多种MLLM合并策略，评估其用于综合地球观测任务的性能与适用性。 | [#129](https://github.com/ouc-xuanyu/RS-PaperClaw/issues/129) |
| [20261222] TRACE: Adaptive Multi-Track Verification for Zero-Tuning Open-Vocabulary Remote Sensing Change Detection | Yang Zongyu, Li Haitao, Yan Li, Yang Yi, Kong Haozhu, Gu Haiyan | Chinese Academy of Surveying and Mapping；School of Geodesy and Geomatics, Wuhan University | 提出TRACE自适应多轨验证方法，实现零调优开放词汇遥感变化检测，基于视觉基础模型。 | [#130](https://github.com/ouc-xuanyu/RS-PaperClaw/issues/130) |

## 🔎 观察

- 多模型融合与合并成为提升遥感基础模型综合能力的重要路径，但任务适配与选择机制仍需系统评测。
- 遥感视觉语言模型研究正从性能竞赛转向偏差诊断与可控性，因果干预和统一指令框架值得持续关注。

---

Powered by OpenClaw🦞

---

# [20261220](./202612/20261220.md)
## 📌 今日概况

今日共检索候选论文 105 篇；关键词+LLM 智能匹配遥感交叉论文 18 篇；最终纳入日报 17 篇。

今日研究聚焦遥感基础模型与视觉语言模型的应用深化。一方面，模型压缩、通用光学基础模型、InSAR基础模型等方向推动基础模型向高效、跨模态与领域专用发展；另一方面，视觉语言模型与智能体技术被用于地理定位、土地利用表征、光伏评估等任务，强调工具增强与迭代推理。此外，开放词汇分割、变化检测与超分辨率等传统任务持续引入扩散模型与稀疏表示等新方法。整体趋势显示，遥感AI正从单一任务模型向可解释、可交互、多模态融合的通用框架演进。

## ✨ 今日亮点

- 基础模型向压缩、通用化与领域专用（如InSAR）并行发展
- 视觉语言模型与智能体结合，推动地理定位与地物表征的迭代推理
- 扩散模型与稀疏表示被引入超分辨率、高光谱恢复与变化检测

## 🗂 今日文章列表

| 标题 | 作者 | 单位 | 一句话概括 | Issue |
|---|---|---|---|---|
| [20261217] HierGeo: Place-Aware Image-Text Retrieval for Earth Observation | Patle Shubham, Muhammad Zaigham Zaheer, Khan Salman | Mohamed bin Zayed University of Artificial Intelligence | 提出HierGeo，利用地点感知与层次化检索提升对地观测图像-文本匹配精度。 | [#107](https://github.com/ouc-xuanyu/RS-PaperClaw/issues/107) |
| [20261217] Faster, lighter, better: compressed earth observation foundation models | Ai Mengting, Alice L. Fan, He Xinrui, He Xinyu, Chen Sirui, Han Yikun, Zarekarizi Maggie, Weldemariam Kommy, Tong Hanghang, He Jingrui | University of Illinois Urbana-Champaign | 探索结构化剪枝与校准，实现更轻量高效的对地观测基础模型压缩。 | [#108](https://github.com/ouc-xuanyu/RS-PaperClaw/issues/108) |
| [20261217] Towards a Universal Optical Foundation Model for Earth Observation | Li Xuyang, Hong Danfeng, Li Chenyu, Chanussot Jocelyn | the Aerospace Information Research Institute, Chinese Academy of Sciences, Beijing, China；School of Electronic, Electrical and Communication Engineering, University of Chinese Academy of Sciences, Beijing, China；School of Automation, Southeast University, Nanjing, China；Univ | 构建光谱与尺度兼容的通用光学基础模型，采用光谱无关分词与多尺度嵌入。 | [#109](https://github.com/ouc-xuanyu/RS-PaperClaw/issues/109) |
| [20261217] Street to Earth: Image Geo-localization with Earth Embedding Fields | Zeng Zichao, Liu Junyuan, Wang Xinglei, Cheng Yitai, Klemmer Konstantin, Cheng Tao, Haworth James, Boehm Jan | University College London, London, United Kingdom | 利用地球嵌入场将街景图像定位到卫星坐标，实现跨视角地理定位。 | [#110](https://github.com/ouc-xuanyu/RS-PaperClaw/issues/110) |
| [20261217] Latent Diffusion with a Detail Prior for Continuous Remote Sensing Super-Resolution | Liu Yunan, Hu Yueming, Wu Man, Li Chen, Yang Hao, Wang Lu | Hainan University, Haikou, China；Hainan Provincial Engineering Research Center for Spatial Data Application, Qionghai, China | 结合细节先验与神经算子的潜在扩散模型，用于连续遥感超分辨率重建。 | [#111](https://github.com/ouc-xuanyu/RS-PaperClaw/issues/111) |
| [20261216] SAEarth: Interpreting Earth Embeddings with Sparse Representations and LLM Agents | Xu Wenrui, Agostini Gabriel, Blumenstock Joshua, Liang Lu, Pierson Emma | Department of Landscape Architecture and Environmental Planning, University of California, Berkeley；Department of Information Science, Cornell Tech, Cornell University；School of Information, University of California, Berkeley；Goldman School of Public Policy, University of California, Berkeley；Department of Electrical Engineering and Computer Sciences, University of California, Berkeley | 用稀疏自编码器与LLM智能体解释地球嵌入，增强地理空间表征可读性。 | [#112](https://github.com/ouc-xuanyu/RS-PaperClaw/issues/112) |
| [20261216] Hyperspectral Image Restoration with Co-Regularization of Frequency-Specialized Diffusion and Adaptive Graph Group Sparsity | Cai Yifan, Hu Ting, Li Zhe, Feng Jinchao, Zhao Xiaobin, Zhou Nanrun, Tao Ran | University of Science and Technology Beijing, Beijing, China (；School of Electronic and Electrical Engineering, Shanghai University of Engineering Science, Shanghai, China (；Beijing Institute of Technology, Zhuhai, Guangdong, China ( | 联合频率专用扩散与自适应图组稀疏，实现高光谱图像混合噪声恢复。 | [#113](https://github.com/ouc-xuanyu/RS-PaperClaw/issues/113) |
| [20261215] TokenGeo: Dense Differential Token Matching for Zero-Shot UAV-Satellite Geo-Localization | Pan Cong, Tang Yueqiang, Li Wentong, Qin Jie | College of Artificial Intelligence, Nanjing University of Aeronautics and Astronautics | 提出免训练密集差分令牌匹配框架，实现无人机-卫星零样本地理定位。 | [#114](https://github.com/ouc-xuanyu/RS-PaperClaw/issues/114) |
| [20261215] When Vision Needs a Second Look: Tool-Augmented Iterative Perception for Earth Observation | Dev Atul, Garg Shivank, Gaurav Kumar Nayak | Indian Institute of Technology (IIT) Roorkee | 引入工具增强的迭代感知框架，让视觉语言模型对地观测时进行二次审视。 | [#115](https://github.com/ouc-xuanyu/RS-PaperClaw/issues/115) |
| [20261215] Agentic visual retrieval-augmented generation for evidence-grounded land-use characterization | Cheng Evania, Ushizima Daniela | Lawrence Berkeley National Laboratory；Georgia Institute of Technology；University of California, San Francisco；University of California, Berkeley | 构建智能体视觉检索增强生成流程，为土地利用表征提供证据支撑。 | [#116](https://github.com/ouc-xuanyu/RS-PaperClaw/issues/116) |
| [20261215] Rethinking Semantic Segmentation Strategies for Earth Observation Foundation Models | Wolf Filip, Rolih Blaž, Luka Čehovin Zajc | The authors are with the University of Ljubljana, Faculty of Computer and Information Science | 重新审视对地观测基础模型的语义分割策略，强调轻量适配与解码器设计。 | [#117](https://github.com/ouc-xuanyu/RS-PaperClaw/issues/117) |
| [20261215] ReDAT: Reasoning-Enriched Description-Anchored Transfer for Open-Vocabulary Remote Sensing Scene Segmentation | Wang Ziyi, Wang Maonan, Wang Ziyao, Zhang Hongyang, Ma Xianping, Man On Pun | School of Science and Engineering, The Chinese University of Hong Kong, Shenzhen；Department of Mechanical and Automation Engineering, The Chinese University of Hong Kong；Faculty of Geosciences and Engineering, Southwest Jiaotong University | 提出推理增强的描述锚定迁移方法，用于开放词汇遥感场景分割。 | [#118](https://github.com/ouc-xuanyu/RS-PaperClaw/issues/118) |
| [20261215] InFORM: InSAR Foundation Model for Observation and Risk Monitoring | Tiwari Ashutosh, Shirzaei Manoochehr, Lucy Jonathan, Atkins Carmen, Mahmoud Reshadati Jobeni, Dasho Oluwaseyi, Anand Abhishek, Ohenhen Leonard, Werth Susanna | Department of Geosciences, Virginia Tech, Blacksburg, VA, USA；United Nations University Institute for Water, Environment and Health (UNU-INWEH), Richmond Hill, ON, Canada；Department of Earth System Sciences, University of California, Irvine, USA | 构建InSAR基础模型，用于地表形变观测与地质灾害风险监测。 | [#119](https://github.com/ouc-xuanyu/RS-PaperClaw/issues/119) |
| [20261215] HelioBench: A Multispectral Remote Sensing Vision-Language Benchmark for Photovoltaic Assessment and Energy Reasoning | Wei Kan, Lin Hengyu, Zhu Xukun, Cui Jiahui, Wang Yanru, Sun Lang, Xu Luxiao, Chen Zhan, He Min, Liu Yinglu, Zhou Haoran, Wang Lei, Zhao Xinyu, Yao Jing | Aerospace Information Research Institute (AIR), Chinese Academy of Sciences (CAS), Beijing, China；Key Laboratory of Target Cognition and Application Technology (TCAT), Beijing, China；University of Chinese Academy of Sciences (UCAS), Beijing, China；School of Electronic, Electrical and Communication Engineering, UCAS, Beijing, China；School of Environment, Tsinghua University, Beijing, China；College of Computer Science and Technology, Zhejiang University, Hangzhou, China；School of Computer Science, University of Bristol, Bristol, United Kingdom；Department of Earth System Science, Tsinghua University, Beijing, China；State Key Laboratory of Remote Sensing and Digital Earth, AIR, CAS | 发布多光谱遥感视觉语言基准HelioBench，面向光伏评估与能源推理。 | [#120](https://github.com/ouc-xuanyu/RS-PaperClaw/issues/120) |
| [20261215] Separate Changes from Differences: Common-Feature Learning for Multimodal Remote Sensing Change Detection | Wei Kan, Cui Jiahui, Zhu Enze, Luo Yichang, Zhou Haoran, Wang Lei, Zhao Xinyu, Vivone Gemine, Yao Jing | Aerospace Information Research Institute (AIR), Chinese Academy of Sciences (CAS), Beijing, China；Key Laboratory of Target Cognition and Application Technology (TCAT), Beijing, China；University of Chinese Academy of Sciences (UCAS), Beijing, China；School of Electronic, Electrical and Communication Engineering, UCAS, Beijing, China；Institute of Methodologies for Environmental Analysis, National Research Council (CNR-IMAA), Tito, Italy；State Key Laboratory of Remote Sensing and Digital Earth, AIR, CAS | 通过共同特征学习与流匹配，分离多模态遥感变化检测中的真实变化与差异。 | [#121](https://github.com/ouc-xuanyu/RS-PaperClaw/issues/121) |
| [20261215] GeoCooker: Gain-Aware Recipe Search for Remote Sensing Vision Models | Bai Jin, Wu Bingxian, Yu Zhounan, Zhang Huiyao, Zhang Yidan, Liu Tang, Sun Maosong, Guo Zonghao | University of Chinese Academy of Sciences；Tsinghua University；Autonomous research agents increasingly integrate hy- | 提出增益感知的配方搜索方法，用蒙特卡洛树搜索优化遥感视觉模型配置。 | [#122](https://github.com/ouc-xuanyu/RS-PaperClaw/issues/122) |
| [20261214] Multimodal Foundation Models for Natural Hazard Monitoring and Forecasting: Methods, Benchmarks, and Perspectives | Xu Qingsong, Li Yao, Jonathan L. Bamber, Xiao Xiang Zhu | the Data Science in Earth Observation, Technical University of Munich, Munich, Germany. (；the China University of Mining and Technology, Xuzhou, China. (；School of Geographical Sciences, University of Bristol, Bristol BS8 1 SS, U.K. ( | 综述多模态基础模型在自然灾害监测与预报中的方法、基准与展望。 | [#123](https://github.com/ouc-xuanyu/RS-PaperClaw/issues/123) |

## ⚠️ 未纳入日报的匹配论文

以下论文通过关键词/LLM 筛选，但在处理过程中失败未纳入日报。点击 arXiv 链接可查看原文。

| 标题 | arXiv | 失败原因 |
|------|-------|----------|
| RingMo-Embedding: Structured Spatiotemporal Representation Learning for Earth Observation | [2612.25836v1](https://arxiv.org/abs/2612.25836v1) | 质检未通过: 单位为空或无效 |


## 🔎 观察

- 基础模型研究正从规模扩张转向效率与领域适配，压缩、通用化与专用化三条路径并行推进。
- 视觉语言模型与智能体结合成为热点，强调工具调用与迭代推理，提升遥感任务的可解释性与证据 grounding。

---

Powered by OpenClaw🦞

---

# [20261213](./202612/20261213.md)
## 📌 今日概况

今日共检索候选论文 94 篇；关键词+LLM 智能匹配遥感交叉论文 11 篇；最终纳入日报 11 篇。

今日研究聚焦超高分遥感与多模态大模型的效率优化，多篇工作通过视觉token重分配或仿生注视机制降低计算冗余。可信AI成为新热点，针对变化描述中的幻觉问题提出语义引导抑制框架。地理空间基础模型持续演进，涵盖地形精化、表示融合与时序适应，并出现面向训练过程的自动化评估体系。开放词汇变化定位与跨模态（光学-SAR-文本） grounding 拓展了遥感解译的任务边界。

## ✨ 今日亮点

- GeoFocus与FOVIS分别以注意力引导和仿生注视实现超高分VQA的token高效重分配。
- 变化描述引入语义引导框架抑制对象级幻觉，推动可信遥感AI发展。
- 地理空间基础模型向地形精化、多源表示融合与卫星时序适应等方向延伸。

## 🗂 今日文章列表

| 标题 | 作者 | 单位 | 一句话概括 | Issue |
|---|---|---|---|---|
| [20261210] GeoFocus: Reallocating Visual Tokens to Where MLLMs Look for Training-Free Ultra-High-Resolution Remote Sensing VQA | Chen Yuzeng, Dai Pengyu, Wang Junjue, Chen Hongruixuan, Song Jian, Xia Junshi, Yokoya Naoto | Graduate School of Frontier Sciences, The University of Tokyo, Kashiwa, 277-8561, Chiba, Japan | GeoFocus将视觉token重分配至MLLM关注区域，实现免训练超高分遥感VQA。 | [#95](https://github.com/ouc-xuanyu/RS-PaperClaw/issues/95) |
| [20261210] Towards Trustworthy Change Captioning: A Semantic-Guided Framework for Hallucination Suppression in Remote Sensing Images | Xie Zhongxiang, Miao Shuangxi, Guan Pinzhou, Zeng Yelu, Su Wei, Huang Jianxi, Ghamisi Pedram, Jón Atli Benediktsson, Yao Jing | the Col- lege of Land Science and Technology, China Agricultural University, Beijing, China (zx；the Aerospace Information Research Institute, Chinese that explicitly assesses object-level hallucination | 提出语义引导框架，通过非对称变化感知抑制遥感变化描述中的对象级幻觉。 | [#96](https://github.com/ouc-xuanyu/RS-PaperClaw/issues/96) |
| [20261208] FOVIS: FOveated VISion for Ultra-High-Resolution Remote Sensing Reasoning | Zhou Yunqi, Jiang Chengjie, Zheng Haowen, Wang Xitian, Xu Shouzheng, Long Zexing, Shi Letian, Fan Xiaofeng, Yan Jiafeng, Zhao Sihang, Yuan Chun, Li Jing | Central University of Finance and Economics；Tsinghua University；Peking University；China Agricultural University；East China Normal University | FOVIS采用仿生注视视觉与token选择策略，提升超高分遥感推理效率。 | [#97](https://github.com/ouc-xuanyu/RS-PaperClaw/issues/97) |
| [20261208] High-resolution terrain mapping from global elevation products using geospatial foundation model embeddings | Hwang Jimin, Song Hunsoo | School of Civil Engineering, Chungbuk National University | 利用地理空间基础模型嵌入与残差学习，从全球高程产品精化高分辨率地形。 | [#98](https://github.com/ouc-xuanyu/RS-PaperClaw/issues/98) |
| [20261208] Finding Changes on Earth: Open-Vocabulary Change Localization in Earth Observation | Christopoulos Dionysis, Psomas Bill, Spanos Sotirios, Marsocci Valerio, Ntouskos Valsamis, Tolias Giorgos, Karantzalos Konstantinos | National Technical University of Athens；VRG, FEE, Czech Technical University in Prague；Mercatorum University | 面向地球观测的开放词汇变化定位，借助视觉语言模型实现文本引导变化检测。 | [#99](https://github.com/ouc-xuanyu/RS-PaperClaw/issues/99) |
| [20261208] PinMix: Image-Guided Coordinate-based Fusion of Geospatial Foundation Representations | Jia Yuru, Marsocci Valerio, Vergauwen Maarten, Nascetti Andrea | KTH Royal Institute of Technology；European Space Agency, -lab | PinMix以图像引导坐标网络融合多源地理空间基础表示，服务密集预测任务。 | [#100](https://github.com/ouc-xuanyu/RS-PaperClaw/issues/100) |
| [20261207] Parallel Instance Decoding for Language-Guided Localization in Aerial Images | Patle Shubham, Muhammad Zaigham Zaheer, Fiaz Mustansar, Hanoona Abdul Rasheed, Fahad Shahbaz Khan, Khan Salman | Mohamed bin Zayed University of Artificial Intelligence；IBM Research | 面向航空图像语言引导定位，提出并行实例解码方法提升推理效率。 | [#101](https://github.com/ouc-xuanyu/RS-PaperClaw/issues/101) |
| [20261207] Dual-Branch Adaptation of Geospatial Foundation Models for Satellite Image Time Series | Philipps Jan, Büyüktaş Barış, Demir Begüm | the Faculty of Electrical Engineering and Computer Science, Technische Universität Berlin, Germany | 双分支适配地理空间基础模型，兼顾卫星图像时间序列的空间与时间建模。 | [#102](https://github.com/ouc-xuanyu/RS-PaperClaw/issues/102) |
| [20261207] Automated Evaluation Framework for Training Remote Sensing Foundation Models | Sarkar Shivangi, Cabrera Heidys, Wickrema Charith, Mace Eliza, Lape Nicole, Kotamraju Sravya, Hughes Eric, Zarrella Guido | The MITRE Corporation | MITRE提出遥感基础模型训练自动化评估框架，覆盖ViT与下游任务。 | [#103](https://github.com/ouc-xuanyu/RS-PaperClaw/issues/103) |
| [20261207] Ground3: Large Multimodal Model for Grounded Detection across Optical, SAR, and Text Modalities | Yu Ruiqing, Pan Jiancheng, Liu Yanxing, Wang Jiuniu, Xu Wenjia | State Key Laboratory of Networking and Switching Technology, Beijing University of Posts and Telecommunications；Beijing Key Laboratory of Convergent Communications and Networking Technologies in LEO Satellite Systems；Tsinghua University；City University of Hong Kong | Ground3构建光学-SAR-文本多模态大模型，实现跨模态接地检测。 | [#104](https://github.com/ouc-xuanyu/RS-PaperClaw/issues/104) |
| [20261207] DisasterSAGE: Evidence-to-Action Learning for Disaster Response from Remote Sensing | Yan Yuhang, Tan Xuning, Yao Junsheng, Yang Bokang, Li Qingyu | School of Science and Engineering, The Chinese University of Hong Kong (Shenzhen)；Copyright © 2027, Association for the Advancement of Artificial endpoint-centered supervision limits the auditability of an- | DisasterSAGE以证据到行动学习框架，增强遥感灾害响应的可审计推理。 | [#105](https://github.com/ouc-xuanyu/RS-PaperClaw/issues/105) |

## 🔎 观察

- 超高分遥感与MLLM结合正从直接缩放转向token稀疏化与注意力重分配，效率成为核心约束。
- 可信AI与基础模型评估同步升温，幻觉抑制和训练过程审计开始进入遥感系统设计。

---

Powered by OpenClaw🦞

---
