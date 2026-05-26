A curated list of papers, datasets, benchmarks, and resources for **sports video understanding with multimodal large language models (MLLMs)**.

This repository accompanies the anonymous survey project:

> **Perception, Analysis, and Reasoning: A Survey of Multimodal Large Language Models for Sports Video Understanding**

## Table of Contents

- [Overview](#overview)
- [Taxonomy](#taxonomy)
- [Papers and Resources](#papers-and-resources)
  - [Perception](#perception)
  - [Analysis](#analysis)
  - [Reasoning](#reasoning)
  - [Cross-layer resources](#cross-layer-resources)

## Overview

Sports video understanding is different from general video understanding because it requires fine temporal grounding, high-speed motion perception, domain rules, tactical knowledge, and long-horizon context. Recent work is moving from low-level perception toward analysis and reasoning: from detecting events, to explaining technique and tactics, to answering rule-grounded or coaching-oriented questions.

This list focuses on MLLM-based sports image and video-to-text work. Text-only sports analytics, tabular prediction, social media mining, and non-video sensor-only studies are treated as out of scope unless they are needed as background.

## Taxonomy

We use three primary capability layers:

| Layer | Core question | Typical outputs |
|---|---|---|
| **Perception** | What happened? | actions, events, timestamps, tracks, captions |
| **Analysis** | How good was it, and why? | scores, technical parsing, tactical commentary, feedback |
| **Reasoning** | What decision follows, or what should happen? | QA, referee decisions, explanations, tool-augmented reasoning |

The taxonomy is capability-driven rather than sport-driven. A paper may primarily contribute to one layer while also supporting another layer; for example, commentary can be perception-level when it describes visible events and analysis-level when it explains tactics or technique.

## Papers and Resources

This paper map follows the current survey manuscript and bibliography. It lists all unique paper titles in the current bibliography, not only the works cited in the main text.

### Perception

#### Event Spotting & Temporal Localization

- **CVPRW 2018** — [SoccerNet: A Scalable Dataset for Action Spotting in Soccer Videos](https://doi.org/10.1109/CVPRW.2018.00223).
- **CVPR 2020 Oral** — [FineGym: A Hierarchical Video Dataset for Fine-Grained Action Understanding](https://openaccess.thecvf.com/content_CVPR_2020/html/Shao_FineGym_A_Hierarchical_Video_Dataset_for_Fine-Grained_Action_Understanding_CVPR_2020_paper.html).
- **ICCV 2021** — [MultiSports: A Multi-Person Video Dataset of Spatio-Temporally Localized Sports Actions](https://openaccess.thecvf.com/content/ICCV2021/html/Li_MultiSports_A_Multi-Person_Video_Dataset_of_Spatio-Temporally_Localized_Sports_Actions_ICCV_2021_paper.html).
- **CVPRW 2021** — [SoccerNet-v2: A Dataset and Benchmarks for Holistic Understanding of Broadcast Soccer Videos](https://doi.org/10.1109/CVPRW53098.2021.00508).
- **CVPR 2024** — [FineSports: A Multi-person Hierarchical Sports Video Dataset for Fine-grained Action Understanding](https://openaccess.thecvf.com/content/CVPR2024/html/Xu_FineSports_A_Multi-person_Hierarchical_Sports_Video_Dataset_for_Fine-grained_Action_CVPR_2024_paper.html).
- **IJCNLP-AACL 2025** — [Do We Need Large VLMs for Spotting Soccer Actions?](https://aclanthology.org/2025.ijcnlp-srw.6/).
- **CVPRW 2025** — [Domain Adaptation of VLM for Soccer Video Understanding](https://doi.org/10.1109/CVPRW67362.2025.00608).
- **ICLR 2025** — [F3Net: Towards Analyzing Fast, Frequent, and Fine-grained Events from Videos](https://openreview.net/forum?id=vlg5WRKHxh).
- **ACM MM 2025** — [FineBadminton: A Multi-Level Dataset for Fine-Grained Badminton Video Understanding](https://doi.org/10.1145/3746027.3758218).
- **arXiv 2025** — [SoccerMaster: A Vision Foundation Model for Soccer Understanding](https://arxiv.org/abs/2512.11016).
- **CVPR 2025** — [Towards Universal Soccer Video Understanding](https://openaccess.thecvf.com/content/CVPR2025/html/Rao_Towards_Universal_Soccer_Video_Understanding_CVPR_2025_paper.html).

#### Multi-object, Interaction & Game State

- **Scientific Data 2022** — [Scaling up SoccerNet with Multi-view Spatial Localization and Re-identification](https://doi.org/10.1038/s41597-022-01469-1).
- **ICCV 2023** — [SportsMOT: A Large Multi-Object Tracking Dataset in Multiple Sports Scenes](https://openaccess.thecvf.com/content/ICCV2023/html/Cui_SportsMOT_A_Large_Multi-Object_Tracking_Dataset_in_Multiple_Sports_Scenes_ICCV_2023_paper.html).
- **CVPRW 2024** — [SoccerNet Game State Reconstruction: End-to-End Athlete Tracking and Identification on a Minimap](https://doi.ieeecomputersociety.org/10.1109/CVPRW63382.2024.00334).
- **CVPR 2024** — [SportsHHI: A Dataset for Human-Human Interaction Detection in Sports Videos](https://openaccess.thecvf.com/content/CVPR2024/html/Wu_SportsHHI_A_Dataset_for_Human-Human_Interaction_Detection_in_Sports_Videos_CVPR_2024_paper.html).
- **CVPRW 2024** — [TeamTrack: A Dataset for Multi-Sport Multi-Object Tracking in Full-pitch Videos](https://doi.ieeecomputersociety.org/10.1109/CVPRW63382.2024.00340).

#### Descriptive Commentary & Dense Captioning

- **ECCV 2022** — [Sports Video Analysis on Large-Scale Data](https://link.springer.com/chapter/10.1007/978-3-031-19836-6_2).
- **CIKM 2023** — [GOAL: A Challenging Knowledge-Grounded Video Captioning Benchmark for Real-Time Soccer Commentary Generation](https://doi.org/10.1145/3583780.3615120).
- **CVPRW 2023** — [SoccerNet-Caption: Dense Video Captioning for Soccer Broadcasts Commentaries](https://doi.org/10.1109/CVPRW59228.2023.00536).
- **ACM MM 2024** — [A Descriptive Basketball Highlight Dataset for Automatic Commentary Generation](https://dl.acm.org/doi/10.1145/3664647.3681178).
- **EMNLP 2024** — [MatchTime: Towards Automatic Soccer Game Commentary Generation](https://aclanthology.org/2024.emnlp-main.99/).
- **arXiv 2024** — [SCBench: A Sports Commentary Benchmark for Video LLMs](https://arxiv.org/abs/2412.17637).
- **ICCV 2025** — [Player-Centric Multimodal Prompt Generation for Large Language Model Based Identity-Aware Basketball Video Captioning](https://openaccess.thecvf.com/content/ICCV2025/html/Xi_Player-Centric_Multimodal_Prompt_Generation_for_Large_Language_Model_Based_Identity-Aware_ICCV_2025_paper.html).
- **ACM MM 2025** — [TimeSoccer: An End-to-End Multimodal Large Language Model for Soccer Commentary Generation](https://doi.org/10.1145/3746027.3755077).
- **arXiv 2026** — [BoxComm: Benchmarking Category-Aware Commentary Generation and Narration Rhythm in Boxing](https://arxiv.org/abs/2604.04419).
- **LREC 2026** — [Real-Time Generation of Game Video Commentary with Multimodal LLMs: Pause-Aware Decoding Approaches](https://doi.org/10.63317/5m3djogm95q9).

### Analysis

#### Action Quality Assessment & Technical Parsing

- **ECCV 2014** — [Assessing the Quality of Actions](https://link.springer.com/chapter/10.1007/978-3-319-10599-4_36).
- **WACV 2017** — [Action Quality Assessment Dataset](https://ieeexplore.ieee.org/document/8658709).
- **TCSVT 2019** — [Learning to Score Figure Skating Sport Videos](https://doi.org/10.1109/TCSVT.2019.2927118).
- **CVPR 2019** — [What and How Well You Performed? A Multitask Learning Approach to Action Quality Assessment](https://openaccess.thecvf.com/content_CVPR_2019/html/Parmar_What_and_How_Well_You_Performed_A_Multitask_Learning_Approach_CVPR_2019_paper.html).
- **ICCV 2021** — [Group-Aware Contrastive Regression for Action Quality Assessment](https://openaccess.thecvf.com/content/ICCV2021/html/Yu_Group-Aware_Contrastive_Regression_for_Action_Quality_Assessment_ICCV_2021_paper.html).
- **CVPR 2022** — [FineDiving: A Fine-Grained Dataset for Procedure-Aware Action Quality Assessment](https://openaccess.thecvf.com/content/CVPR2022/html/Xu_FineDiving_A_Fine-Grained_Dataset_for_Procedure-Aware_Action_Quality_Assessment_CVPR_2022_paper.html).
- **CVPR 2023** — [LOGO: A Long-Form Video Dataset for Group Action Quality Assessment](https://openaccess.thecvf.com/content/CVPR2023/html/Zhang_LOGO_A_Long-Form_Video_Dataset_for_Group_Action_Quality_Assessment_CVPR_2023_paper.html).
- **CVPR 2024** — [FineParser: A Fine-Grained Spatio-Temporal Action Parser for Human-Centric Action Quality Assessment](https://openaccess.thecvf.com/content/CVPR2024/html/Xu_FineParser_A_Fine-grained_Spatio-temporal_Action_Parser_for_Human-centric_Action_Quality_CVPR_2024_paper.html).
- **CVPR 2024** — [Narrative Action Evaluation with Prompt-Guided Multimodal Interaction](https://openaccess.thecvf.com/content/CVPR2024/html/Zhang_Narrative_Action_Evaluation_with_Prompt-Guided_Multimodal_Interaction_CVPR_2024_paper.html).
- **ECCV 2024** — [RICA^2: Rubric-Informed, Calibrated Assessment of Actions](https://link.springer.com/chapter/10.1007/978-3-031-73036-8_9).
- **CVPR 2025** — [BASKET: A Large-Scale Video Dataset for Fine-Grained Skill Estimation](https://openaccess.thecvf.com/content/CVPR2025/html/Pan_BASKET_A_Large-Scale_Video_Dataset_for_Fine-Grained_Skill_Estimation_CVPR_2025_paper.html).
- **CVPR 2025** — [FSBench: A Figure Skating Benchmark for Advancing Artistic Sports Understanding](https://openaccess.thecvf.com/content/CVPR2025/html/Gao_FSBench_A_Figure_Skating_Benchmark_for_Advancing_Artistic_Sports_Understanding_CVPR_2025_paper.html).
- **arXiv 2026** — [Can Vision Language Models Judge Action Quality? An Empirical Evaluation](https://arxiv.org/abs/2604.08294).

#### Analytical Commentary & Tactical Insight

- **arXiv 2026** — [TennisExpert: Towards Expert-Level Analytical Sports Video Understanding](https://arxiv.org/abs/2603.13397).
- **ICME 2026** — [Towards Automatic Soccer Commentary Generation with Knowledge-Enhanced Visual Reasoning](https://arxiv.org/abs/2604.00057).

#### Skill Assessment, Coaching & Feedback

- **T-BME 2014** — [JIGSAWS: JHU-ISI Gesture and Skill Assessment Working Set](https://cirl.lcsr.jhu.edu/research/hmm/datasets/jigsaws_release/).
- **ICCV 2019** — [HowTo100M: Learning a Text-Video Embedding by Watching Hundred Million Narrated Video Clips](https://www.di.ens.fr/willow/research/howto100m/).
- **CVPR 2024** — [Ego-Exo4D: Understanding Skilled Human Activity from First- and Third-Person Perspectives](https://openaccess.thecvf.com/content/CVPR2024/html/Grauman_Ego-Exo4D_Understanding_Skilled_Human_Activity_from_First-_and_Third-Person_Perspectives_CVPR_2024_paper.html).
- **ECCV 2024** — [EgoExo-Fitness: Towards Egocentric and Exocentric Full-Body Action Understanding](https://link.springer.com/chapter/10.1007/978-3-031-72661-3_21).
- **CVPR 2024** — [EgoExoLearn: A Dataset for Bridging Asynchronous Ego- and Exo-centric View of Procedural Activities in Real World](https://openaccess.thecvf.com/content/CVPR2024/html/Huang_EgoExoLearn_A_Dataset_for_Bridging_Asynchronous_Ego-_and_Exo-centric_View_CVPR_2024_paper.html).
- **NeurIPS 2024** — [What to Say and When to Say It: Video Question Answering and Feedback for Fitness Exercises](https://proceedings.neurips.cc/paper_files/paper/2024/file/8aa695b5d6bf9e958d4e56b22c9b859d-Paper-Datasets_and_Benchmarks_Track.pdf).
- **JMIR 2025** — [Evaluation Strategies for Large Language Model-Based Models in Exercise and Health Coaching: Scoping Review](https://www.jmir.org/2025/1/e79217).
- **NeurIPS 2025** — [ExAct: A Video-Language Benchmark for Expert Action Analysis](https://proceedings.neurips.cc/paper_files/paper/2025/file/0ab3ba1baa38a47a5820b01f1124b7ed-Paper-Datasets_and_Benchmarks_Track.pdf).
- **CVPR 2025** — [ExpertAF: Expert Actionable Feedback from Video](https://openaccess.thecvf.com/content/CVPR2025/html/Ashutosh_ExpertAF_Expert_Actionable_Feedback_from_Video_CVPR_2025_paper.html).
- **arXiv 2025** — [FLEX: A Large-Scale Multi-Modal Multi-Action Dataset for Fitness Action Quality Assessment](https://arxiv.org/abs/2506.03198).
- **WACV 2026** — [Generalizing Sports Feedback Generation by Watching Competitions and Reading Books: A Rock Climbing Case Study](https://openaccess.thecvf.com/content/WACV2026/html/Rai_Generalizing_Sports_Feedback_Generation_by_Watching_Competitions_and_Reading_Books_WACV_2026_paper.html).
- **arXiv 2026** — [Learning Consistent Temporal Grounding between Related Tasks in Sports Coaching](https://arxiv.org/abs/2603.18453).
- **arXiv 2026** — [SportSkills: Physical Skill Learning from Sports Instructional Videos](https://arxiv.org/abs/2603.25163).
- **AAAI 2026** — [TechCoach: Towards Technical-Point-Aware Descriptive Action Coaching](https://doi.org/10.1609/aaai.v40i8.37601).

### Reasoning

#### Sports QA & Multi-level Reasoning

- **NAACL 2024** — [SportQA: A Benchmark for Sports Understanding in Large Language Models](https://aclanthology.org/2024.naacl-long.283/).
- **ACM MM 2025** — [FineQuest: Adaptive Knowledge-Assisted Sports Video Understanding via Agent-of-Thoughts Reasoning](https://doi.org/10.1145/3746027.3754885).
- **ICLR 2025** — [SPORTU: A Comprehensive Sports Understanding Benchmark for Multimodal Large Language Models](https://openreview.net/forum?id=x1yOHtFfDh).
- **arXiv 2025** — [TennisTV: Do Multimodal Large Language Models Understand Tennis Rallies?](https://arxiv.org/abs/2509.15602).
- **ICCIP 2026** — [BasketVision: Benchmarking MLLMs' Grasp of Complex Dynamic Systems](https://doi.org/10.1145/3784833.3784850).
- **arXiv 2026** — [EgoEsportsQA: An Egocentric Video Benchmark for Perception and Reasoning in Esports](https://arxiv.org/abs/2604.12320).
- **ICLR 2026** — [SportR: A Benchmark for Multimodal Large Language Model Reasoning in Sports](https://openreview.net/forum?id=cPCGB402ff).
- **IJCV 2026** — [Sports-QA: A Large-Scale Video Question Answering Benchmark for Complex and Professional Sports](https://doi.org/10.1007/s11263-026-02734-1).
- **arXiv 2026** — [Towards Temporal Compositional Reasoning in Long-Form Sports Videos](https://arxiv.org/abs/2604.22226).

#### Officiating, Decision & Explanation

- **CVPR 2023** — [VARS: Video Assistant Referee System for Automated Soccer Decision Making from Multiple Views](https://doi.org/10.1109/CVPRW59228.2023.00537).
- **CVPRW 2024** — [X-VARS: Introducing Explainability in Football Refereeing with Multi-Modal Large Language Models](https://doi.org/10.1109/CVPRW63382.2024.00332).
- **arXiv 2025** — [FERA: A Pose-Based Framework for Rule-Grounded Multimedia Decision Support with a Foil Fencing Case Study](https://arxiv.org/abs/2509.18527).
- **arXiv 2026** — [RefereeBench: Are Video MLLMs Ready to be Multi-Sport Referees?](https://arxiv.org/abs/2604.15736).
- **ISACE 2026** — [SoccerRef-Agents: Multi-Agent System for Automated Soccer Refereeing](https://arxiv.org/abs/2604.23392).

#### Unified Sports MLLM & Agentic Reasoning

- **arXiv 2025** — [DeepSport: A Multimodal Large Language Model for Comprehensive Sports Video Reasoning via Agentic Reinforcement Learning](https://arxiv.org/abs/2511.12908).
- **arXiv 2025** — [SoccerChat: Integrating Multimodal Data for Enhanced Soccer Game Understanding](https://arxiv.org/abs/2505.16630).
- **arXiv 2026** — [SoccerLens: Grounded Soccer Video Understanding Beyond Accuracy](https://arxiv.org/abs/2605.09598).

### Cross-layer resources

#### General Video-MLLM Benchmarks

- **NeurIPS 2023** — [EgoSchema: A Diagnostic Benchmark for Very Long-form Video Language Understanding](https://proceedings.neurips.cc/paper_files/paper/2023/hash/90ce332aff156b910b002ce4e6880dec-Abstract-Datasets_and_Benchmarks.html).
- **NeurIPS 2024** — [LongVideoBench: A Benchmark for Long-context Interleaved Video-Language Understanding](https://proceedings.neurips.cc/paper_files/paper/2024/file/329ad516cf7a6ac306f29882e9c77558-Paper-Datasets_and_Benchmarks_Track.pdf).
- **NeurIPS 2024** — [MMBench-Video: A Long-Form Multi-Shot Benchmark for Holistic Video Understanding](https://proceedings.neurips.cc/paper_files/paper/2024/file/a2326c9715a516c91174132e0170073a-Paper-Datasets_and_Benchmarks_Track.pdf).
- **CVPR 2024** — [MVBench: A Comprehensive Multi-modal Video Understanding Benchmark](https://cvpr.thecvf.com/virtual/2024/poster/31654).
- **CVPR 2025** — [MLVU: Benchmarking Multi-task Long Video Understanding](https://openaccess.thecvf.com/content/CVPR2025/html/Zhou_MLVU_Benchmarking_Multi-task_Long_Video_Understanding_CVPR_2025_paper.html).
- **NeurIPS 2025** — [RTV-Bench: Benchmarking MLLM Continuous Perception, Understanding and Reasoning through Real-Time Video](https://proceedings.neurips.cc/paper_files/paper/2025/file/19e4ea30dded58259665db375885e412-Paper-Datasets_and_Benchmarks_Track.pdf).
- **CVPR 2025** — [Video-MME: The Comprehensive Evaluation Benchmark of Multi-modal LLMs in Video Analysis](https://openaccess.thecvf.com/content/CVPR2025/html/Fu_Video-MME_The_First-Ever_Comprehensive_Evaluation_Benchmark_of_Multi-modal_LLMs_in_CVPR_2025_paper.html).
- **arXiv 2026** — [Video-MME-v2: Towards the Next Stage in Benchmarks for Comprehensive Video Understanding](https://arxiv.org/abs/2604.05015).

#### Streaming and Long-video Systems

- **CVPR 2019** — [AdaFrame: Adaptive Frame Selection for Fast Video Recognition](https://openaccess.thecvf.com/content_CVPR_2019/html/Wu_AdaFrame_Adaptive_Frame_Selection_for_Fast_Video_Recognition_CVPR_2019_paper.html).
- **CVPR 2024** — [VideoLLM-online: Online Video Large Language Model for Streaming Video](https://openaccess.thecvf.com/content/CVPR2024/html/Chen_VideoLLM-online_Online_Video_Large_Language_Model_for_Streaming_Video_CVPR_2024_paper.html).
- **CVPR 2025** — [BOLT: Boost Large Vision-Language Model Without Training for Long-form Video Understanding](https://openaccess.thecvf.com/content/CVPR2025/html/Liu_BOLT_Boost_Large_Vision-Language_Model_Without_Training_for_Long-form_Video_CVPR_2025_paper.html).
- **CVPR 2025** — [LiveCC: Learning Video LLM with Streaming Speech Transcription at Scale](https://openaccess.thecvf.com/content/CVPR2025/html/Chen_LiveCC_Learning_Video_LLM_with_Streaming_Speech_Transcription_at_Scale_CVPR_2025_paper.html).
- **arXiv 2025** — [LiveStar: Live Streaming Assistant for Real-World Online Video Understanding](https://arxiv.org/abs/2511.05299).
- **NeurIPS 2025** — [Video-R1: Reinforcing Video Reasoning in MLLMs](https://proceedings.neurips.cc/paper_files/paper/2025/file/8eb3976840e08b80dda9667562574246-Paper-Conference.pdf).
- **ICLR 2026** — [StreamingVLM: Real-Time Understanding for Infinite Video Streams](https://openreview.net/forum?id=gVbPWbA97s).
- **arXiv 2026** — [Video Streaming Thinking: VideoLLMs Can Watch and Think Simultaneously](https://arxiv.org/abs/2603.12262).

#### Backbones & Video-MLLM Foundations

- **ICLR 2021** — [An Image is Worth 16x16 Words: Transformers for Image Recognition at Scale](https://openreview.net/forum?id=YicbFdNTTy).
- **ICML 2021** — [Is Space-Time Attention All You Need for Video Understanding?](https://proceedings.mlr.press/v139/bertasius21a.html).
- **ICML 2021** — [Learning Transferable Visual Models From Natural Language Supervision](https://proceedings.mlr.press/v139/radford21a.html).
- **NeurIPS 2022** — [VideoMAE: Masked Autoencoders are Data-Efficient Learners for Self-Supervised Video Pre-Training](https://proceedings.neurips.cc/paper_files/paper/2022/file/416f9cb3276121c42eebb86352a4354a-Paper-Conference.pdf).
- **EMNLP 2024** — [Video-LLaVA: Learning United Visual Representation by Alignment Before Projection](https://aclanthology.org/2024.emnlp-main.342/).
- **arXiv 2025** — [InternVL3.5: Advancing Open-Source Multimodal Models in Versatility, Reasoning, and Efficiency](https://arxiv.org/abs/2508.18265).
- **arXiv 2025** — [InternVideo2.5: Empowering Video MLLMs with Long and Rich Context Modeling](https://arxiv.org/abs/2501.12386).
- **arXiv 2025** — [Qwen2.5-VL Technical Report](https://arxiv.org/abs/2502.13923).
- **arXiv 2025** — [Qwen3-VL Technical Report](https://arxiv.org/abs/2511.21631).

#### Reasoning, Tool Use & Evaluation Foundations

- **Book 2001** — [A Taxonomy for Learning, Teaching, and Assessing: A Revision of Bloom's Educational Objectives](https://archive.org/details/taxonomyforlearn0000unse).
- **NeurIPS 2022** — [Chain-of-Thought Prompting Elicits Reasoning in Large Language Models](https://proceedings.neurips.cc/paper_files/paper/2022/file/9d5609613524ecf4f15af0f7b31abca4-Paper-Conference.pdf).
- **TMLR 2023** — [Beyond the imitation game: Quantifying and extrapolating the capabilities of language models](https://openreview.net/forum?id=uyTL5Bvosj).
- **EMNLP 2023** — [G-Eval: NLG Evaluation using GPT-4 with Better Human Alignment](https://aclanthology.org/2023.emnlp-main.153/).
- **NeurIPS 2023** — [Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena](https://proceedings.neurips.cc/paper_files/paper/2023/file/91f18a1287b398d378ef22505bf41832-Paper-Datasets_and_Benchmarks.pdf).
- **ICLR 2023** — [ReAct: Synergizing Reasoning and Acting in Language Models](https://openreview.net/forum?id=WE_vluYUL-X).
- **NeurIPS 2023** — [Toolformer: Language Models Can Teach Themselves to Use Tools](https://proceedings.neurips.cc/paper_files/paper/2023/file/d842425e4bf79ba039352da0f658a906-Paper-Conference.pdf).
- **arXiv 2024** — [A Survey on LLM-as-a-Judge](https://arxiv.org/abs/2411.15594).
- **NeurIPS 2024** — [Gorilla: Large Language Model Connected with Massive APIs](https://proceedings.neurips.cc/paper_files/paper/2024/file/e4c61f578ff07830f5c37378dd3ecb0d-Paper-Conference.pdf).
- **EMNLP 2024** — [Prometheus 2: An Open Source Language Model Specialized in Evaluating Other Language Models](https://aclanthology.org/2024.emnlp-main.248/).
- **ICLR 2024** — [ToolLLM: Facilitating Large Language Models to Master 16000+ Real-world APIs](https://openreview.net/forum?id=dHng2O0Jjr).

#### Related Surveys

- **TMM 2022** — [A Survey on Video Action Recognition in Sports: Datasets, Methods and Applications](https://doi.org/10.1109/TMM.2022.3232034).
- **arXiv 2024** — [Language and Multimodal Models in Sports: A Survey of Datasets and Applications](https://arxiv.org/abs/2406.12252).
- **TVCG 2025** — [A Survey of Deep Learning in Sports Applications: Perception, Comprehension, and Decision](https://doi.org/10.1109/TVCG.2025.3554801).
- **JMIR Medical Informatics 2025** — [Using Large Language Models to Enhance Exercise Recommendations and Physical Activity in Clinical and Healthy Populations: Scoping Review](https://doi.org/10.2196/59309).
- **Pattern Recognition 2026** — [A Comprehensive Survey of Action Quality Assessment: Method and Benchmark](https://arxiv.org/abs/2412.11149).
- **IJCV 2026** — [A Decade of Action Quality Assessment: Largest Systematic Survey of Trends, Challenges, and Future Directions](https://doi.org/10.1007/s11263-025-02672-4).
- **ACL Findings 2026** — [A Survey of Large Models in Sports](https://openreview.net/forum?id=n9cC7NdrJo).
- **TCSVT 2026** — [Video Understanding with Large Language Models: A Survey](https://ieeexplore.ieee.org/document/10982110/).

#### Peripheral Sports-Language & User-Facing Applications

- **SIGIR 2025** — [A System for Triggering Sports Instant Answers on Search Engines](https://doi.org/10.1145/3726302.3731953).
- **NAACL 2025** — [Sports and Women's Sports: Gender Bias in Text Generation with Olympic Data](https://aclanthology.org/2025.naacl-short.17/).
- **PacificVis 2025** — [SportsBuddy: Designing and Evaluating an AI-Powered Sports Video Storytelling Tool Through Real-World Deployment](https://doi.org/10.1109/PacificVis64226.2025.00027).
