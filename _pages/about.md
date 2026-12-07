---
permalink: /
title: ""
excerpt: ""
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

{% if site.google_scholar_stats_use_cdn %}
{% assign gsDataBaseUrl = "https://cdn.jsdelivr.net/gh/" | append: site.repository | append: "@" %}
{% else %}
{% assign gsDataBaseUrl = "https://raw.githubusercontent.com/" | append: site.repository | append: "/" %}
{% endif %}
{% assign url = gsDataBaseUrl | append: "google-scholar-stats/gs_data_shieldsio.json" %}

<span class='anchor' id='about-me'></span>

# Welcome to Jin Zhao’s Homepage

[Jin Zhao](http://faculty.hust.edu.cn/zhaojin123/zh_CN/index.htm) is an associate professor at [School of Computer Science and Technology](https://cs.hust.edu.cn/) in [Huazhong University of Science and Technology (HUST)](https://www.hust.edu.cn/). He obtained the PhD degree at September 2022 from the __Huazhong University of Science and Technology__ under the supervision of [Prof. Xiaofei Liao](http://faculty.hust.edu.cn/xfliao/zh_CN/index.htm). He has published about 50 research papers in top-tier conferences and journals, including ISCA, MICRO, HPCA, ASPLOS, SC, PPoPP, Eurosys, DAC, ACM TACO, IEEE TC, and IEEE TKDE. His research interests mainly focus on High Performance Computing, Computer Architecture, Graph Processing, and Intelligent Computing System (LLM inference and training).

**I am looking for self-motivated Master and Undergraduate students. Please send me an email with your CV if you are interested in the above areas.**

# 🔥 News
- *2026.07*: &nbsp;🎉🎉 Our paper "HyperPIM: A Redundancy-Aware Heterogeneous PIM Accelerator for Hypergraph Neural Networks" is accepted by IEEE TCAD!
- *2026.07*: &nbsp;🎉🎉 Our papers "TempGNN: An Efficient Real-Time TGNN Inference Accelerator via Target-centric Dependency Packets" and "Maze: A Distributed Framework for Large Language Model Agents" are accepted by SC 2026!
- *2026.03*: &nbsp;🎉🎉 Our paper "TAGT: An Efficient Graph Transformer Accelerator with Topology-aware Sparsification and Merging" is accepted by ISCA 2026!
- *2026.02*: &nbsp;🎉🎉 Our three papers are accepted by DAC 2026!
- *2025.11*: &nbsp;🎉🎉 Our paper "DTMiner: A Data-centric System for Efficient Temporal Motif Mining" is accepted by PPoPP 2026!
- *2025.06*: &nbsp;🎉🎉 Our paper "TaGNN: An Efficient Topology-aware Accelerator for High-performance Dynamic Graph Neural Network" is accepted by SC 2025!
- *2025.06*: &nbsp;🎉🎉 Our paper "Provable Higher-order Graph Clustering: the Power of Peeling-based Approaches" is accepted by IEEE TKDE!
- *2025.04*: &nbsp;🎉🎉 Our paper "TempGraph: An Efficient Chain-driven Temporal Graph Computing Framework on the GPU" is accepted by ASPLOS 2025!
- *2025.02*: &nbsp;🎉🎉 Our papers "A Data-Centric Hardware Accelerator for Efficient Adaptive Radix Tree" and "PairGraph: An Efficient Search-space-aware Accelerator for High-performance Concurrent Pairwise Queries" are accepted by DAC 2025!
- *2025.01*: &nbsp;🎉🎉 Our paper "OHMiner: An Overlap-centric System for Efficient Hypergraph Pattern Mining" is accepted by EuroSys 2025!

# 📝 Publications 
## 2027
- **[HPCA 2027]** [CoHG: An Efficient Correlation-aware Accelerator for High-performance Heterogeneous GNN]() ```CCF A``` <br /> Qiyuan Niu, Yu Zhang, Ligang He, **<ins>Jin Zhao</ins>**, Zhongtian Long, Yutao Fu, Hai Jin  <br />  ***Proceedings of the 33rd IEEE International Symposium on High-Performance Computer Architecture***, 2027
- **[HPCA 2027]** [DeHGNN: A Dependency-Driven Hardware Accelerator for Efficient Hypergraph Neural Network]() ```CCF A``` <br /> Zixiao Wang, Hui Yu, Yu Zhang, Tianyi Zhang, Yuluo Guo, **<ins>Jin Zhao</ins>**, Hai Jin  <br />  ***Proceedings of the 33rd IEEE International Symposium on High-Performance Computer Architecture***, 2027
- **[KDD 2027]** [LATCH: LLM-Guided Text-Attributed Hypergraph Clustering via Risk-Aware Hyperedge Correction]() ```CCF A``` <br /> Yihan Wang, Longlong Lin, **<ins>Jin Zhao</ins>**, Zeli Wang  <br />  ***Proceedings of the 33rd SIGKDD Conference on Knowledge Discovery and Data Mining***, 2027
- **[ICDE 2027]** [HonorCut: Higher-order Attributed Normalized Cut for Neural Attributed Graph Clustering]() ```CCF A``` <br /> Quanao Li, Longlong Lin, Zeli Wang, Li Ni, **<ins>Jin Zhao</ins>**, Ruikun Luo, Rong-Hua Li  <br />  ***Proceedings of the 43rd IEEE International Conference on Data Engineering***, 2027

## 2026
- **[PPoPP 2026]** [DTMiner: A Data-centric System for Efficient Temporal Motif Mining](https://dl.acm.org/doi/pdf/10.1145/3774934.3786416) ```CCF A``` <br /> Yinbo Hou, Hao Qi, Ligang He, **<ins>Jin Zhao (Corresponding author)</ins>**, Yu Zhang,  Hui Yu, Longlong Lin, Lin Gu, Wenbin Jiang, Xiaofei Liao, Hai Jin  <br />  ***Proceedings of the 31st ACM SIGPLAN Annual Symposium on Principles and Practice of Parallel Programming***, 2026 
- **[DAC 2026]** [A Locality-Aware Temporal Motif Mining Accelerator with Chunk-Based Search Tree Expansion]() ```CCF A``` <br /> Yinbo Hou, Hao Qi, **<ins>Jin Zhao (Corresponding author)</ins>**, Yu Zhang, Yiling Lu, Hui Yu, Longlong Lin, Wenbin Jiang, Xiaofei Liao, Hai Jin <br /> ***Proceedings of the 63rd IEEE/ACM Design Automation Conference***, 2026
- **[SC 2026]** [TempGNN: An Efficient Real-Time TGNN Inference Accelerator via Target-centric Dependency Packets]() ```CCF A``` <br /> Hui Yu, Wei Zhang, Ligang He, **<ins>Jin Zhao</ins>**, Yu Zhang, Carol Jingyi Li, Zixiao Wang, Jiang Xu <br /> ***Proceedings of the 2026 International Conference for High Performance Computing, Networking, Storage, and Analysis***, 2026
- **[SC 2026]** [Maze: A Distributed Framework for Large Language Model Agents]() ```CCF A``` <br /> Jing Gu, Zhuang Xing, Yiheng Yang, Bowen Lv, Jiale Wang, Shuo Yuan, Zijin Chen, **<ins>Jin Zhao</ins>**, Pengfei Zuo, Long Zheng, Xiaofei Liao, Hai Jin, Qinbin Li <br /> ***Proceedings of the 2026 International Conference for High Performance Computing, Networking, Storage, and Analysis***, 2026
- **[ISCA 2026]** [TAGT: An Efficient Graph Transformer Accelerator with Topology-aware Sparsification and Merging](https://ieeexplore.ieee.org/document/11617945) ```CCF A``` <br /> Hui Yu, Wei Zhang, Ligang He, **<ins>Jin Zhao</ins>**, Yu Zhang, Zixiao Wang <br /> ***Proceedings of the 53rd Annual International Symposium on Computer Architecture***, 2026
- **[DAC 2026]** [PiHG: A Redundancy-Free Heterogeneous Graph Neural Network Accelerator via a Pivot-Centric Approach]() ```CCF A``` <br /> Qiyuan Niu, Yu Zhang, Lin Gu, Zhongtian Long, Ruida Xin, Yutao Fu, **<ins>Jin Zhao</ins>**, Hai Jin <br /> ***Proceedings of the 63rd IEEE/ACM Design Automation Conference***, 2026
- **[DAC 2026]** [TDH-GNN: An Efficient Topology-driven Accelerator for Dynamic Heterogeneous GNN]() ```CCF A``` <br /> Hui Yu, Wei Zhang, Ligang He, **<ins>Jin Zhao</ins>**, Yu Zhang, Zixiao Wang <br /> ***Proceedings of the 63rd IEEE/ACM Design Automation Conference***, 2026
- **[WWW 2026]** [LNAHC: Lightweight Neural Attributed Hypergraph Clustering via Multi-hop Attributed HNCut]() ```CCF A``` <br /> Yihan Wang, Longlong Lin, **<ins>Jin Zhao</ins>**, Zeli Wang  <br />  ***Proceedings of the 2026 ACM Web Conference***, 2026
- **[WWW 2026]** [Scalable and Provable Biclique-Preserving Clustering: The Power of Counting-based Approaches](https://dl.acm.org/doi/epdf/10.1145/3774904.3792116) ```CCF A``` <br /> Longlong Lin, Zeli Wang, Rong-Hua Li, Xiaohai Dai, Li Ni, **<ins>Jin Zhao</ins>**  <br />  ***Proceedings of the 2026 ACM Web Conference***, 2026
- **[IEEE TCAD]** [HyperPIM: A Redundancy-Aware Heterogeneous PIM Accelerator for Hypergraph Neural Networks](https://doi.org/10.1109/TCAD.2026.3718794) ```CCF A``` <br /> Zhongtian Long, Wenju Zhao, Mo Zou, Hongrui Guo, **<ins>Jin Zhao (Corresponding author)</ins>**, Qiyuan Niu, Yutao Fu, Shunsen Lv, Zixiao Wang, Yuluo Guo, Yongwei Zhao, Yu Zhang, Hai Jin <br /> ***IEEE Transactions on Computer-Aided Design of Integrated Circuits & Systems***, 2026
- **[IEEE TCAD]** [Graph4Matrix: A Unified Hardware Accelerator for Sparse Matrix Multiplication from Graph View]() ```CCF A``` <br /> Yu Zhang, Zixiao Wang, Ligang He, Bingsheng He, Yuluo Guo, **<ins>Jin Zhao (Corresponding author)</ins>** <br /> ***IEEE Transactions on Computer-Aided Design of Integrated Circuits & Systems***, 2026
- **[IEEE TCAD]** [TAGFM: A Topology-Aware Accelerator for GNN-Transformer Fusion Models]() ```CCF A``` <br /> Shaoxuan Hou, Yutao Fu, Yu Zhang, **<ins>Jin Zhao</ins>**, Bingsheng He <br /> ***IEEE Transactions on Computer-Aided Design of Integrated Circuits & Systems***, 2026
- **[IEEE TMC]** [Fair and Efficient Resource Allocation in UAV-Enhanced Edge Computing: A Dual-Layer Auction Approach]() ```CCF A``` <br /> Li Lin, Heming Jiang, Jinbo Xiong, **<ins>Jin Zhao</ins>**, Peng Li, Xuan Li, Limei Lin, Deze Zeng <br /> ***IEEE Transactions on Mobile Computing***, 2026
- **[IEEE TCAD]** [COSH: An Efficient Cross-Snapshot Accelerator for High-performance Dynamic Heterogeneous GNN]() ```CCF A``` <br />  Qiyuan Niu, Yu Zhang, Lin Gu, Zhongtian Long, **<ins>Jin Zhao</ins>**, Hai Jin <br /> ***IEEE Transactions on Computer-Aided Design of Integrated Circuits and Systems***, 2026
- **[NPC 2026]** [Efficient Large-Scale Temporal Graph Computing on the GPU]() ```CCF C``` <br /> Jie Yang, Jiarun Li, **<ins>Jin Zhao (Corresponding author)</ins>**, Yu Zhang, Qinggang Wang, Xiaofei Liao, Hai Jin <br /> ***Proceedings of the 22nd Annual IFIP International Conference on Network and Parallel Computing***, 2026
- **[ICCD 2026]** [ReHyper: A Redundancy-Eliminated Accelerator for Dynamic Hypergraph Neural Networks]() ```CCF B``` <br /> Zhongtian Long, Mo Zou, Qiyuan Niu, Wenju Zhao, Yutao Fu, Jiaqi Zhai, Shunsen Lv, Zixiao Wang, Yuluo Guo, Yuanyuan Liang, Hongrui Guo, **<ins>Jin Zhao</ins>**, Yu Zhang <br /> ***Proceedings of the 44th IEEE International Conference on Computer Design***, 2026
- **[APPT 2026]** [Hardware-Accelerated Streaming Graph Processing with Fast Refinement](https://link.springer.com/chapter/10.1007/978-981-92-4805-6_30) ```CCF C``` <br /> Jingrui Yuan, Qinggang Wang, Haoran Zhu, **<ins>Jin Zhao</ins>**, Xiaofei Liao <br /> ***Proceedings of the 17th International Symposium on Advanced Parallel Processing Technology***, 2026
- **[SSI]** [A High-Efficiency 3D-Stacked Accelerator for Deep Graph Neural Network Inference]() (in Chinese) <br /> Zhongtian Long, Yu Zhang, Yutao Fu, Qiyuan Niu, Shunsen Lv, Jiaqi Zhai, Wenjv Zhao, Yingqi Zhao, **<ins>Jin Zhao</ins>**, Hai Jin <br /> ***SCIENTIA SINICA Informationis***, 2026
  
## 2025
- **[ASPLOS 2025]** [TempGraph: An Efficient Chain-driven Temporal Graph Computing Framework on the GPU](https://dl.acm.org/doi/10.1145/3676642.3736116) ```CCF A``` <br /> **<ins>Jin Zhao</ins>**, Qian Wang, Ligang He, Yu Zhang, Sheng Di, Bingsheng He, Xinlei Wang, Hui Yu, Hao Qi, Longlong Lin, Linchen Yu, Xiaofei Liao, Hai Jin <br />  ***Proceedings of the 30th ACM International Conference on Architectural Support for Programming Languages and Operating Systems***, 2025
- **[DAC 2025]** [A Data-Centric Hardware Accelerator for Efficient Adaptive Radix Tree](https://ieeexplore.ieee.org/document/11132959) ```CCF A``` <br /> **<ins>Jin Zhao</ins>**, Yu Zhang, Jun Huang, Weihang Yin, Hui Yu, Hao Qi, Zixiao Wang, Longlong Lin, Xiaofei Liao, Hai Jin <br />  ***Proceedings of the 62nd IEEE/ACM Design Automation Conference***, 2025
- **[SC 2025]** [TaGNN: An Efficient Topology-aware Accelerator for High-performance Dynamic Graph Neural Network](https://dl.acm.org/doi/epdf/10.1145/3712285.3759818) ```CCF A``` <br />  Hui Yu, Yu Zhang, Ligang He, Bing Peng, **<ins>Jin Zhao</ins>**, Zixiao Wang, Hao Qi, Hai Jin <br /> ***Proceedings of the 2025 International Conference for High Performance Computing, Networking, Storage, and Analysis***, 2025
- **[DAC 2025]** [PairGraph: An Efficient Search-space-aware Accelerator for High-performance Concurrent Pairwise Queries](https://ieeexplore.ieee.org/document/11132889) ```CCF A``` <br /> Yutao Fu, Zhongtian Long, Yu Zhang, Zirui He, **<ins>Jin Zhao</ins>**, Qiyuan Niu, Zixiao Wang, Hai Jin <br /> ***Proceedings of the 62nd IEEE/ACM Design Automation Conference***, 2025
- **[Eurosys 2025]** [OHMiner: An Overlap-centric System for Efficient Hypergraph Pattern Mining](https://dl.acm.org/doi/10.1145/3689031.3717474) ```CCF A``` <br />  Hao Qi, Kang Luo, Ligang He, Yu Zhang, Minzhi Cai, Jingxin Dai, Bingsheng He, Hai Jin, Zhan Zhang, **<ins>Jin Zhao</ins>**, Hengshan Yue, Hui Yu, Xiaofei Liao <br /> ***Proceedings of the 20th European Conference on Computer Systems***, 2025
- **[APPT 2025]** [Achieving Efficient Temporal Graph Transformation on the GPU](https://link.springer.com/chapter/10.1007/978-981-95-1021-4_20) <br /> Linchen Yu, Zihan Li, **<ins>Jin Zhao (Corresponding author)</ins>**, Longlong Lin, Hengshan Yue <br /> ***Proceedings of the 16th International Symposium on Advanced Parallel Processing Technology***, 2025
- **[ACM TACO]** [An Efficient ReRAM-based Accelerator for Asynchronous Iterative Graph Processing](https://dl.acm.org/doi/pdf/10.1145/3689335) ```CCF A``` <br /> **<ins>Jin Zhao</ins>**, Yu Zhang, Donghao He, Qikun Li, Weihang Yin, Hui Yu, Hao Qi, Xiaofei Liao, Hai Jin, Haikun Liu, Linchen Yu, Zhang Zhan <br /> ***ACM Transactions on Architecture and Code Optimization***, 2025
- **[IEEE TKDE]** [NCSAC: Effective Neural Community Search via Attribute-augmented Conductance](https://ieeexplore.ieee.org/document/11235568) ```CCF A``` <br />  Longlong Lin, Quanao Li, Miao Qiao, Zeli Wang, **<ins>Jin Zhao</ins>**, Rong-Hua Li, Xin Luo, Tao Jia <br /> ***IEEE Transactions on Knowledge and Data Engineering***, 2025
- **[IEEE TKDE]** [Provable Higher-order Graph Clustering: the Power of Peeling-based Approaches](https://ieeexplore.ieee.org/document/11036599) ```CCF A``` <br />  Longlong Lin, Zeli Wang, Rong-Hua Li, Qiyu Liu, Hongchao Qin, **<ins>Jin Zhao</ins>** <br /> ***IEEE Transactions on Knowledge and Data Engineering***, 2025
- **[SSI]** [An Efficient High Throughput System of Hypergraph Neural Network under CPU-GPU Heterogeneous Environments](https://www.sciengine.com/SSI/doi/10.1360/SSI-2024-0282) (in Chinese) <br /> Hui Yu, Yu Zhang, Xintao Li, Zikang Chen, Yingqi Zhao, **<ins>Jin Zhao</ins>**, Hao Qi, Xiaofei Liao, Hai Jin <br /> ***SCIENTIA SINICA Informationis***, 2025
- **[SSI]** [An Efficient Out-of-Core Graph Processing System for Second-Order Random Walks]() (in Chinese) <br /> Yuluo Guo, Zikang Chen, Yu Zhang, **<ins>Jin Zhao</ins>**, Zixiao Wang, Hui Yu, Xiaofei Liao, Hai Jin <br /> ***SCIENTIA SINICA Informationis***, 2025

## 2024
- **[MICRO 2024]** 	[RAHP: A Redundancy-aware Accelerator for High-performance Hypergraph Neural Network](https://ieeexplore.ieee.org/document/10764461) `CCF A` <br />  Hui Yu, Yu Zhang, Ligang He, Yingqi Zhao, Xintao Li, Ruida Xin, **<ins>Jin Zhao</ins>**, Xiaofei Liao, Haikun Liu, Bingsheng He, Hai Jin <br /> ***Proceedings of the 57th IEEE/ACM International Symposium on Microarchitecture***, 2024
- **[Eurosys 2024]** [LSGraph: A Locality-centric High-performance Streaming Graph Engine](https://dl.acm.org/doi/10.1145/3627703.3650076) `CCF A` <br /> Hao Qi, Yiyang Wu, Ligang He, Yu Zhang, Kang Luo, Minzhi Cai, Hai Jin, Zhan Zhang, **<ins>Jin Zhao</ins>** <br /> ***Proceedings of the 19th European Conference on Computer Systems***, 2024
- **[DAC 2024]**	[CDA-GNN: A Chain-driven Accelerator for Efficient Asynchronous Graph Neural Network](https://dl.acm.org/doi/10.1145/3649329.3656240) `CCF A` <br /> Hui Yu, Yu Zhang, Ligang He, Donghao He, Qikun Li, **<ins>Jin Zhao</ins>**, Xiaofei Liao, Hai Jin, Lin Gu and Haikun Liu <br /> ***Proceedings of the 61st ACM/IEEE Design Automation Conference***, 2024
- **[DAC 2024]**	[RTGA: A Redundancy-free Accelerator for High-Performance Temporal Graph Neural Network Inference](https://doi.org/10.1145/3649329.3656241) `CCF A` <br /> Hui Yu, Yu Zhang, Andong Tan, Chenze Lu, **<ins>Jin Zhao</ins>**, Xiaofei Liao, Hai Jin and Haikun Liu <br /> ***Proceedings of the 61st ACM/IEEE Design Automation Conference***, 2024
- **[SIGKDD 2024]** [PSMC: Provable and Scalable Algorithms for Motif Conductance Based Graph Clustering](https://dl.acm.org/doi/10.1145/3637528.3671666) `CCF A` <br /> Longlong Lin, Tao Jia, Zeli Wang, **<ins>Jin Zhao</ins>**, Rong-Hua Li <br /> ***Proceedings of the 30th ACM SIGKDD Conference on Knowledge Discovery and Data Mining***, 2024
- **[CIKM 2024]** [PSNE: Efficient Spectral Sparsification Algorithms for Scaling Network Embedding](https://dl.acm.org/doi/10.1145/3627673.3679540) `CCF B` <br /> Longlong Lin, Yunfeng Yu, Zihao Wang, Zeli Wang, Yuying Zhao, **<ins>Jin Zhao</ins>**, Tao Jia <br /> ***Proceedings of the 33rd ACM International Conference on Information and Knowledge Management***, 2024
- **[JCST]** [Towards High-Performance Graph Processing: From a Hardware/Software Co-Design Perspective](https://link.springer.com/article/10.1007/s11390-024-4150-0) `CCF B` <br /> Xiaofei Liao, Wen-Ju Zhao, Hai Jin, Pengcheng Yao, Yu Huang, Qinggang Wang, **<ins>Jin Zhao</ins>**, Long Zheng, Yu Zhang, Zhiyuan Shao <br /> ***Journal of Computer Science and Technology***, 2024
- **[IEEE IoT]** [Computing Power Networking Meets Blockchain: A Reputation-enhanced Trading Framework for Decentralized IoT Cloud Services](https://ieeexplore.ieee.org/document/10414371) `CCF C` <br /> Li Lin, Jiapeng Wu, Zhi Zhou,  **<ins>Jin Zhao (Corresponding author)</ins>**, Peng Li, Jinbo Xiong <br /> ***IEEE Internet of Things Journal***, 2024
- **[CRAD]** [Review of Key Technologies in Graph Processing Architectures and Systems Software](https://crad.ict.ac.cn/cn/article/pdf/preview/10.7544/issn1000-1239.202220778.pdf) (in Chinese) <br /> Yu Zhang, Xinyu Jiang, Hui Yu, **<ins>Jin Zhao (Corresponding author)</ins>**, Hao Qi, Xiaofei Liao, Hai Jin, Biao Wang, Ting Yu <br /> ***Journal of Computer Research and Development***, 2024


## 2023
- **[DAC 2023]** [SaGraph: A Similarity-aware Hardware Accelerator for Temporal Graph Processing](https://ieeexplore.ieee.org/document/10247966/) `CCF A` <br /> **<ins>Jin Zhao</ins>**, Yu Zhang, Jian Cheng, Yiyang Wu, Chuyue Ye, Hui Yu, Zhiying Huang, Hai Jin, Xiaofei Liao, Lin Gu, Haikun Liu<br /> ***Proceedings of the 60th Design Automation Conference***, 2023
- **[DAC 2023]** [PSMiner: A Pattern-Aware Accelerator for High-Performance Streaming Graph Pattern Mining](https://ieeexplore.ieee.org/document/10247902)  `CCF A` <br /> Hao Qi, Yu Zhang, Ligang He, Kang Luo, Jun Huang, Haoyu Lu, **<ins>Jin Zhao</ins>**, Hai Jin<br /> ***Proceedings of the 60th Design Automation Conference***, 2023
- **[ACM TACO]** [GraphTune: An Efficient Dependency-Aware Substrate to Alleviate Irregularity in Concurrent Graph Processing](https://dl.acm.org/doi/pdf/10.1145/3600091) `CCF A` <br /> **<ins>Jin Zhao</ins>**, Yu Zhang, Ligang He, Qikun Li, Xiang Zhang, Hui Yu, Xiaofei Liao, Hai Jin, Lin Gu, Haikun Liu, Bingsheng He, Ji Zhang, Xianzheng Song, Lin Wang, Jun Zhuo  <br /> ***ACM Transactions on Architecture and Code Optimization***, 2023
- **[ACM TACO]** [RACE: An Efficient Redundancy-aware Accelerator for Dynamic Graph Neural Network](https://dl.acm.org/doi/pdf/10.1145/3617685) `CCF A` <br /> Hui Yu, Yu Zhang, **<ins>Jin Zhao</ins>**, Yujian Liao, Zhiying Huang, Donghao He, Lin Gu, Hai Jin, Xiaofei Liao, Haikun Liu <br /> ***ACM Transactions on Architecture and Code Optimization***, 2023
- **[IEEE TKDE]** [EGraph: Efficient Concurrent GPU-based Dynamic Graph Processing](https://dl.acm.org/doi/pdf/10.1145/3617685) `CCF A` <br /> Yu Zhang, Yuxuan Liang, **<ins>Jin Zhao</ins>**, Fubing Mao, Lin Gu, Xiaofei Liao, Hai Jin, Haikun Liu, Song Guo, Yangqing Zeng, Hang Hu <br /> ***IEEE Transactions on Knowledge and Data Engineering***, 2023
- **[IEEE TC]** [Accelerating Graph Convolutional Networks Through a PIM-Accelerated Approach](https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=10070790) `CCF A` <br /> Hai Jin, Dan Chen, Long Zheng, Yu Huang, Pengcheng Yao, **<ins>Jin Zhao</ins>**, Xiaofei Liao, Wenbin Jiang <br /> ***IEEE Transactions on Computers***, 2023
- **[SSI]** [An Efficient Hardware Accelerator for Monotonic Graph Algorithms on Dynamic Directed Graphs](https://www.sciengine.com/SSI/doi/10.1360/SSI-2022-0191) (in Chinese) <br /> Yun Yang, Hui Yu, **<ins>Jin Zhao</ins>**, Yu Zhang, Xiaofei Liao, Xinyu Jiang, Haikun Liu, Fubing Mao, Ji Zhang, Biao Wang <br /> ***SCIENTIA SINICA Informationis***, 2023
- **[SSI]** [Research on the Application of Graph Processing in ATPG](https://www.sciengine.com/SSI/doi/10.1360/SSI-2021-0267) (in Chinese) <br /> Fubing Mao, Da Peng, Yu Zhang, Xiaofei Liao, Xinyu Jiang, Yun Yang, Hai Jin, **<ins>Jin Zhao</ins>**, Haikun Liu, Liuzheng Wang <br /> ***SCIENTIA SINICA Informationis***, 2023


## 2022
- **[ISCA 2022]** [TDGraph: A Topology-Driven Accelerator for High-Performance Streaming Graph Processing](https://dl.acm.org/doi/10.1145/3470496.3527409) `CCF A` <br /> **<ins>Jin Zhao</ins>**, Yun Yang, Yu Zhang, Xiaofei Liao, Lin Gu, Ligang He, Bingsheng He, Hai Jin, Haikun Liu, Xinyu Jiang, Hui Yu <br /> ***Proceedings of the 2022 IEEE/ACM International Symposium on Computer Architecture***, 2022
- **[IEEE TC]** [A Structure-aware Storage Optimization for Out-of-Core Concurrent Graph Processing](https://ieeexplore.ieee.org/document/9495260) `CCF A` <br /> Xiaofei Liao, **<ins>Jin Zhao</ins>**, Yu Zhang, Bingsheng He, Ligang He, Hai Jin, Lin Gu <br /> ***IEEE Transactions on Computer*** ```Featured Paper of the Month```, 2022
- **[JCST]** [Toward High-Performance Delta-Based Iterative Processing with a Group-Based Approach](https://link.springer.com/article/10.1007/s11390-022-2101-1) `CCF B` <br /> Hui Yu, Xinyu Jiang, **<ins>Jin Zhao</ins>**, Hao Qi, Yu Zhang, Xiaofei Liao, Haikun Liu, Fubing Mao, Hai Jin <br /> ***Journal of Computer Science and Technology***, 2022
- **[IEEE TBD]** [GGraph: An Efficient Structure-aware Approach for Iterative Graph Processing](https://ieeexplore.ieee.org/document/9178464/) `CCF C` <br /> Beibei Si, Yuxuan Liang,  **<ins>Jin Zhao</ins>**, Yu Zhang, Xiaofei Liao, Hai Jin, Haikun Liu, Lin Gu <br /> ***IEEE Transactions on Big Data***, 2022
- **[Intelligent Computing]** [Software Systems Implementation and Domain-Specific Architectures towards Graph Analytics](https://spj.science.org/doi/10.34133/2022/9806758) <br /> Hai Jin, Hao Qi, **<ins>Jin Zhao</ins>**, Xinyu Jiang, Yu Huang, Chuangyi Gui, Qinggang Wang, Xinyang Shen, Yi Zhang, Ao Hu, Dan Chen, Chaoqiang Liu, Haifeng Liu, Haiheng He, Xiangyu Ye, Runze Wang, Jingrui Yuan, Pengcheng Yao, Yu Zhang, Long Zheng, Xiaofei Liao <br /> ***Intelligent Computing***, 2022
- **[SSI]** [An Efficient Storage System Towards High Throughput of Concurrent Graph Processing Jobs](https://www.sciengine.com/SSI/doi/10.1360/SSI-2021-0020) (in Chinese) <br /> **<ins>Jin Zhao</ins>**, Xinyu Jiang, Yu Zhang, Xiaofei Liao, Hai Jin, Haikun Liu, Yun Yang, Ji Zhang, Biao Wang, Ting Yu  <br /> ***SCIENTIA SINICA Informationis***, 2022

## Before 2022
- **[SC 2021]** [LCCG: A Locality-centric Hardware Accelerator for High Throughput of Concurrent Graph Processing](https://dl.acm.org/doi/10.1145/3458817.3480854) `CCF A` <br /> **<ins>Jin Zhao</ins>**, Yu Zhang, Xiaofei Liao, Ligang He, Bingsheng He, Hai Jin, Haikun Liu <br /> ***Proceedings of the 2021 International Conference for High Performance Computing, Networking, Storage, and Analysis***, 2021
- **[SC 2019]** [GraphM: An Efficient Storage System for High Throughput of Concurrent Graph Analytics](https://dl.acm.org/doi/10.1145/3295500.3356143) `CCF A` <br /> **<ins>Jin Zhao</ins>**, Yu Zhang, Xiaofei Liao, Ligang He, Bingsheng He, Hai Jin, Haikun Liu, Yicheng Chen  <br />  ***Proceedings of the 2019 International Conference for High Performance Computing, Networking, Storage, and Analysis***, 2019
- **[ACM TOS]** [CGraph: A Distributed Storage and Processing System for Concurrent Iterative Graph Analysis Jobs](https://dl.acm.org/doi/10.1145/3319406) `CCF A` <br /> Yu Zhang, **<ins>Jin Zhao</ins>**, Xiaofei Liao, Hai Jin, Lin Gu, Haikun Liu, Bingsheng He, Ligang He <br /> ***ACM Transactions on Storage***, 2019
- **[SSI]** [An Efficient Incremental Strongly Connected Components Algorithm for Evolving Directed Graph](https://www.sciengine.com/SSI/doi/10.1360/N112018-00125) (in Chinese) <br /> Xiaofei Liao, Yicheng Chen, Yu Zhang, Hai Jin, Haikun Liu, **<ins>Jin Zhao</ins>** <br /> ***SCIENTIA SINICA Informationis***, 2019

# 🎖 Honors and Awards
- Selected for Young Elite Scientists Sponsorship Program by CAST (2023)
- Outstanding Doctoral Dissertation Award of China Computer Federation (2023)
- Outstanding Doctoral Dissertation Award of CCF TCARCH (2023)
- IEEE TC Featured Paper of the Month (2022)
- Won first place in the Graph 500 and Green Graph 500 rankings

# 📖 Educations
- 2017.09-2022.09, Ph.D Candidate in the School of Computer Science and Technology in Huazhong University of Science and Technology, China.
- 2013.09-2017.06, Bachelor in the School of Computer Science, China University of Geosciences (Wuhan), China.

# 💬 Invited Talks
- 2024.07, CCF Computility 2024 “分布式图计算技术” 论坛，论坛主席.
- 2023.09, A Joint Workshop on Hot Topics on Big data and AI，“High-performance Graph Processing over Streaming Graphs”.
- 2023.08, HPC China 2023 “第二届高性能图计算优化技术” 论坛，报告：动态图计算优化技术研究.
- 2023.08, CCFSys 2023 “高性能图计算体系结构和系统软件” 论坛，论坛主席.
- 2022.12, CNCC 2022 “面向复杂图计算应用的新型高能效体系结构” 论坛，报告：拓扑驱动的动态图计算硬件加速机制研究.
- 2022.06, 鲲鹏开发者峰会 2022，报告：基于鲲鹏BoostKit，打造全球领先的图计算系统.
- 2019.08, HPC China 2019 “ 第五届HPC Plus论坛”，报告：面向并发图计算任务的存储系统.

# 💻 Internships
- 2019.05-2019.09, National University of Singapore (Advisor: [Prof. Bingsheng He](https://www.comp.nus.edu.sg/~hebs/research.html)), Singapore.

# 📝 Projects
- **国家自然科学青年基金**（主持） 高性能时序图处理系统关键技术研究（No.62402457）
- **CCF-蚂蚁科研基金**（主持） 高性能分布式图神经网络系统优化技术研究（No.RF20220211） 
- **之江实验室青年基金** （主持）图结构感知的高性能图处理优化技术研究（No.K2023PI0AA01）
- **博士后特别资助（站前）**（主持）高性能动态图处理系统关键技术研究（No.2023TQ0325）
- **国家重点研发计划项目（青年科学家项目）**（核心骨干）动态图计算机的高效高层次综合系统（No.2024YFB4504200）
