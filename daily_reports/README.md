# Daily Reports

最近三天日报（最新在前）：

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

# [20261108](./202611/20261108.md)
## 📌 今日概况

今日共检索候选论文 94 篇；关键词+LLM 智能匹配遥感交叉论文 15 篇；最终纳入日报 15 篇。

今日研究趋势显示，遥感AI正从单一模型构建转向多维度评估与领域适配。一方面，多个工作聚焦于基础模型在特定场景（如甚高分辨率影像、SAR、热带农业）的基准测试与领域专用化，强调跨域泛化和语义一致性。另一方面，视觉语言模型与多智能体系统在遥感问答、灾害响应和城市规划等任务中加速落地，同时生成式AI和训练免费框架为土地覆盖制图与光伏板提取提供新思路。此外，卫星调度与多分辨率搜索等决策优化问题也引入大语言模型辅助。

## ✨ 今日亮点

- 基础模型评估成为热点，涵盖甚高分辨率、SAR和热带作物分割等场景。
- 视觉语言模型与多智能体系统在遥感问答、灾害响应和城市规划中加速应用。
- 生成式AI与训练免费框架推动土地覆盖制图和光伏板提取的零样本落地。

## 🗂 今日文章列表

| 标题 | 作者 | 单位 | 一句话概括 | Issue |
|---|---|---|---|---|
| [20261105] When GeoFMs Meet VHR: Benchmarking Foundation Models on Very High Resolution Earth Observation Imagery | Kshitij Raj Sharma, Adorni Pierre, Pham Minh-Tan, Tiede Dirk, Lefèvre Sébastien | Universit\'e Bretagne Sud, IRISA, France；University of Salzburg, Department of Geoinformatics, Austria；UiT The Arctic University of Norway, Troms, Norway | 系统评测地理基础模型在甚高分辨率遥感影像上的迁移性能与局限性。 | [#79](https://github.com/ouc-xuanyu/RS-PaperClaw/issues/79) |
| [20261104] Benchmarking Fine-Grained Visual Reasoning for Remote Sensing in Urban Management | Zhang Jiawei, Cai Rizhao, Guan Dayan | School of Electronics and Information Engineering, Harbin Institute of Technology | 构建面向城市管理的遥感细粒度视觉推理基准，评估多模态大模型能力。 | [#80](https://github.com/ouc-xuanyu/RS-PaperClaw/issues/80) |
| [20261104] XuanJian-DINOSAR: A SAR Foundation Model Based on Global and Local Semantic Consistency | Wu Chunxiao, Huang Huixin, Pan Jialei, Liang Qiang, Wu Tao, Wu Cheng, Huang Long, Li Yuanji, Cheng Qiang, Liu Aifang, Xia Linghao, Zhang Rui | National Key Laboratory of Radar Detection and Sensing, Nanjing 210039 | 提出基于全局与局部语义一致性的SAR基础模型，融合DINOv2与掩码图像建模。 | [#81](https://github.com/ouc-xuanyu/RS-PaperClaw/issues/81) |
| [20261104] Generative AI for urban planning: synthesizing land-use maps with satellite imagery via DualControlNet | Song Qingqi, Chen Yuzhou, Hu Lingqian, Wang Shenhao | Department of Urban and Regional Planning, University of Florida；College of Architecture, Texas A&M University | 利用DualControlNet从卫星影像生成土地利用图，辅助城市规划。 | [#82](https://github.com/ouc-xuanyu/RS-PaperClaw/issues/82) |
| [20261103] GeoDIVE: Geospatial Descent Informed by Value Estimation | Iqbal Hamza, Cher Dan, Xing Eric, Kolouju Pranavi, Stylianou Abby, Pless Robert, Jacobs Nathan | Saint Louis University, USA；The George Washington University, USA；open-vocabulary text queries, GeoDIVE matches exhauscity block warrants descent before any school is visible；resolution, and a school hiding in one of its children barely | 提出GeoDIVE，基于价值估计的多分辨率地理空间搜索方法。 | [#83](https://github.com/ouc-xuanyu/RS-PaperClaw/issues/83) |
| [20261103] PLANTEUR: A Crop-Type Segmentation Benchmark for Tropical Regions | Wolters Piper, Tseng Gabriel, Bastani Favyen, Redmon Joseph, Zhang Yawen, Sablon Hadrien, Shah Ando | Allen Institute for AI | 发布热带地区作物类型分割基准，强调跨区域泛化评估。 | [#84](https://github.com/ouc-xuanyu/RS-PaperClaw/issues/84) |
| [20261103] High-fidelity training-free photovoltaic module mapping from multi-view UAV imagery | Duan WenHao, Chen Qi, Zhang Penglei, Deng Ruizhe, Guo Zhiling, Zhang Haoran, Chen Yuntian | School of Geography and Information Engineering, China University of Geosciences；Ningbo Institute of Digital Twin, Eastern Institute of；Zhejiang Key Laboratory of Industrial Intelligence and Digital Twin, Eastern Institute of；Department of Building Environment and Energy Engineering, The Hong Kong；Polytechnic University, Kowloon, Hong Kong, China；School of Urban Planning and Design, Peking University, Shenzhen, 518055, China | 提出无需训练的多视角无人机光伏组件高保真制图框架。 | [#85](https://github.com/ouc-xuanyu/RS-PaperClaw/issues/85) |
| [20261103] GeoFaham: Domain-Specialized Multi-Agent Geospatial Analytics for Disaster Response | Muhammad Sohail Danish, Gilles Q. Hacheme, Zaytar Akram, Satej S. Soman, Becker-Reshef Inbal, Juan Lavista Ferres, Khan Salman, Girmaw Abebe Tadesse | AI for Good Lab；Microsoft AI for Good Lab；Mohamed bin Zayed University of Artificial Intelligence；For example, determining whether hospitals near a flood remain potentially accessible requires | 构建领域专用多智能体地理空间分析系统，用于灾害响应。 | [#86](https://github.com/ouc-xuanyu/RS-PaperClaw/issues/86) |
| [20261103] Large Language Model-Assisted Adaptive Heuristic Search for Agile Earth Observation Satellite Scheduling | Wang He, Liu Yeye, Li Ruijie, Jiang Xuemei, Wu Junyu, Lining Liu Zhuoqi Man, Li Tao, Song Yanjie | College of Intelligent Science and Engineering, Harbin Engineering University, Harbin, China (；School of Electrical and Control Engineering, North University of China, Taiyuan, China (；State Key Laboratory-Robot Research Institute, HIT, Harbin, Heilongjiang,, China (；School of Information Science and Technology, Dalian Maritime University, Dalian, China ( | 利用大语言模型辅助自适应启发式搜索，求解敏捷对地观测卫星调度。 | [#87](https://github.com/ouc-xuanyu/RS-PaperClaw/issues/87) |
| [20261103] OSGR: Observation-Support Graph Reasoning for Earth Observation Question Answering | Yu Dazhou, Wang Zerong, Bao Riyang, Li Longxiang, Liu Yang, Zhao Liang | Emory University；Georgia State University | 提出观测支持图推理方法，增强对地观测问答中的时空约束建模。 | [#88](https://github.com/ouc-xuanyu/RS-PaperClaw/issues/88) |
| [20261102] ASCoR: Asymmetric Semantic-Spatial Learning for Remote Sensing Domain Generalization | Wang Zitong, Lyu Shuchang, Li Meng, Wang Qiang, Cheng Guangliang, Shi Zhenwei | Beihang University；University of Science and Technology Beijing；University of Liverpool；Guangdong Electronic Information Engineering Research Institute, University of Electronic Science and Technology of China | 提出非对称语义-空间学习框架，提升遥感语义分割的域泛化能力。 | [#89](https://github.com/ouc-xuanyu/RS-PaperClaw/issues/89) |
| [20261102] EO-Jev: Decision Model for Earth Observation | Mohamed Atef Abouelhadid, Diaa Addeen Abuhani, Muhammad Akhtar Munir, Fahad Shahbaz Khan, Khan Salman | Mohamed Bin Zayed University of Artificial Intelligence；Massachusetts Institute of Technology；Australian National University；Linköping University Sweden | 构建面向对地观测的决策模型EO-Jev，结合视觉语言模型与低秩微调。 | [#90](https://github.com/ouc-xuanyu/RS-PaperClaw/issues/90) |
| [20261102] ArabGeoText: Tool-Augmented Vision-Language Models for Arabic Geospatial Text Spotting | Bazi Yakoub, Alsaleh Sarah, Mohamad M. Al Rahhal, Mohamed A. Mekhtiche, Zuair Mansour | the Computer Engineering Department, College of Computer and Information Sciences, King Saud University, Riyadh, Saudi Arabia (；the Applied Computer Science Department, College of Applied Computer Science, King Saud University, Riyadh, Saudi Arabia ( | 发布阿拉伯语地理空间文本定位基准，并采用工具增强视觉语言模型。 | [#91](https://github.com/ouc-xuanyu/RS-PaperClaw/issues/91) |
| [20261102] Bridging Low-Level Image Fusion and High-Level Semantic Understanding | Dong Guangyuan, Shen Lingdong, Zhang Xudong, Jing Haodong, Wang Haoyu, Li Zihao, Ying Zonghao, Song Ziyu, Liu Shenghao, Luo Jiachen, Zhang Hao | Peking University；Xi'an Jiaotong University；Nankai University；Institute of Automation, Chinese Academy of Sciences | 桥接低层图像融合与高层语义理解，实现语言条件生成与对比学习。 | [#92](https://github.com/ouc-xuanyu/RS-PaperClaw/issues/92) |
| [20261102] Latent Spectral Prompting for Multimodal Hyperspectral Object Tracking | Cai Wangshu, Zhou Jun, Wang Lei, Mohammad Aminul Islam, Han Xu, Paliwal Kuldip | Griffith University, Australia；East China Normal University, China；Bangladesh Agricultural University, Bangladesh | 提出潜在光谱提示方法，弥合RGB与高光谱域差距以提升目标跟踪。 | [#93](https://github.com/ouc-xuanyu/RS-PaperClaw/issues/93) |

## 🔎 观察

- 基础模型评测从通用性能转向场景化诊断，甚高分辨率与SAR等专用基准将推动模型选型与改进。
- 视觉语言模型与智能体系统正从问答走向决策与调度，但领域知识注入和可解释性仍是落地关键。

---

Powered by OpenClaw🦞

---

# [20261025](./202610/20261025.md)
## 📌 今日概况

今日共检索候选论文 85 篇；关键词+LLM 智能匹配遥感交叉论文 3 篇；最终纳入日报 3 篇。

今日论文聚焦遥感与地球观测中的多模态基础模型与视觉语言模型。综述系统梳理数据驱动的遥感视觉语言模型进展，强调数据构建与微调策略；海洋基础模型YingLan面向异构观测统一表征，体现领域专用基础模型趋势；灾害问答研究提出证据引导的双系统路由，探索视觉语言模型在应急场景的可靠推理。整体呈现从通用模型向领域适配与任务可信方向发展的态势。

## ✨ 今日亮点

- 遥感视觉语言模型综述系统梳理数据驱动方法与微调策略
- YingLan构建多模态海洋基础模型统一异构观测表征
- 灾害问答引入证据引导双系统路由提升视觉推理可靠性

## 🗂 今日文章列表

| 标题 | 作者 | 单位 | 一句话概括 | Issue |
|---|---|---|---|---|
| [20261022] Data-Driven Vision-Language Models for Remote Sensing: A Survey | Zhou Yue, Zhao Shujun, Yang Xue, Li Ruigang, Zhang Tianwen, Lan Mengcheng, Chen Chaofeng, Ma Lingfei, He Hongjie, Li Jonathan | School of Automation and Intelligent Sensing, Shanghai Jiao Tong University, Shanghai, China (；School of GeoAI and Hindon STAI Institute, Key Laboratory of Geographic Information Science (Ministry of Education), East China Normal University, Shanghai, China (；Southeast University, China；Southwest Jiaotong University, China；Nanyang Technological University, Singapore；Wuhan University, China；University of Waterloo, Cananda | 系统综述数据驱动遥感视觉语言模型，涵盖数据集构建、模型微调与评测。 | [#71](https://github.com/ouc-xuanyu/RS-PaperClaw/issues/71) |
| [20261021] YingLan: A Multimodal Ocean Foundation Model for Unified Representation Learning from Heterogeneous Observations | Jia Sen, Wei Siqi, Wang Junyu, Lv Zijun, Liu Pan, Xu Meng, Fu Xiyou, Sun Yuxi, Liu Qiang, Zhang Shuyu, Mu Lin | College of Computer Science and Software Engineering, Shenzhen University；College of Life Sciences and Oceanography, Shenzhen University | 提出YingLan多模态海洋基础模型，统一学习异构观测的时空表征。 | [#72](https://github.com/ouc-xuanyu/RS-PaperClaw/issues/72) |
| [20261021] DisasterRoute: Evidence-Guided Dual-System Routing for Visual Disaster Question Answering | Zhang Tan, Deng Xing, Zhang Lu, Zhu Xiaofeng, Hu Ping | Hainan University；existing research primarily focuses on improv- Headscarp | 面向无人机灾害视觉问答，设计证据引导的双系统路由推理框架。 | [#73](https://github.com/ouc-xuanyu/RS-PaperClaw/issues/73) |

## 🔎 观察

- 领域专用基础模型正从通用架构转向异构观测统一表征，海洋与遥感场景同步推进。
- 视觉语言模型在灾害应急中更强调证据引导与路由机制，以提升推理可信度。

---

Powered by OpenClaw🦞

---
