A curated list of papers, datasets, benchmarks, and resources for **sports video understanding with multimodal large language models (MLLMs)**.

This repository accompanies the working survey project:

> **Perception, Analysis, and Reasoning: A Survey of Multimodal Large Language Models for Sports Video Understanding**


## Table of Contents

- [Overview](#overview)
- [Taxonomy](#taxonomy)
- [Papers](#papers)
  - [Perception](#perception)
  - [Analysis](#analysis)
  - [Reasoning](#reasoning)
  - [Cross-layer resources](#cross-layer-resources)



## Overview

Sports video understanding is different from general video understanding because it requires fine temporal grounding, high-speed motion perception, domain rules, tactical knowledge, and long-horizon context. Recent work is moving from low-level perception toward analysis and reasoning: from detecting events, to explaining technique and tactics, to answering rule-grounded or coaching-oriented questions.

This list focuses on **video-centric** work. Text-only sports analytics, tabular prediction, social media mining, and non-video sensor-only studies are treated as out of scope unless they are needed as background.

The repository is organized as both an awesome list and a survey companion. The awesome-list sections provide the curated literature map; the `data/`, `docs/`, `assets/`, and `overleaf/` directories provide the structured metadata, taxonomy notes, figures, and manuscript source.

## Taxonomy

We use three primary capability layers:

| Layer | Core question | Typical outputs |
|---|---|---|
| **Perception** | What happened? | actions, events, timestamps, tracks, captions |
| **Analysis** | How good was it, and why? | scores, technical parsing, tactical commentary, feedback |
| **Reasoning** | What decision follows, or what should happen? | QA, referee decisions, explanations, tool-augmented reasoning |

Each paper in [`data/sports_video_understanding_literature.csv`](data/sports_video_understanding_literature.csv) has `Primary Layer`, `Taxonomy_L2`, `Role in Survey`, `Breadth_Depth`, and `Cross_Cutting_Tags`.

## Papers


## Perception

### Event Spotting & Temporal Localization

- **CVPRW 2018** — [SoccerNet: A Scalable Dataset for Action Spotting in Soccer Videos](https://arxiv.org/abs/1804.04527). *Soccer*. `Upstream CV Dataset / Perception Anchor`
- **CVPR 2020 Oral** — [FineGym: A Hierarchical Video Dataset for Fine-grained Action Understanding](https://arxiv.org/abs/2004.06704). *Gymnastics*. `Upstream CV Dataset / Perception Anchor`
- **ICCV 2021** — [MultiSports: A Multi-Person Video Dataset of Spatio-Temporally Localized Sports Actions](https://arxiv.org/abs/2105.07404). *Basketball, Volleyball, Football, Gymnastics*. `Upstream CV Dataset / Perception Anchor`
- **CVPRW 2021** — [SoccerNet-v2: A Dataset and Benchmarks for Holistic Understanding of Broadcast Soccer Videos](https://arxiv.org/abs/2011.13367). *Soccer*. `Upstream CV Dataset / Perception Anchor`
- **CVPR 2024** — [FineSports: A Multi-person Hierarchical Sports Video Dataset for Fine-grained Action Understanding](https://openaccess.thecvf.com/content/CVPR2024/html/Xu_FineSports_A_Multi-person_Hierarchical_Sports_Video_Dataset_for_Fine-grained_Action_CVPR_2024_paper.html). *Basketball*. `Upstream CV Dataset / Perception Anchor`
- **IJCNLP SRW 2025** — [Do We Need Large VLMs for Spotting Soccer Actions?](https://aclanthology.org/anthology-files/pdf/ijcnlp/2025.ijcnlp-srw.6.pdf). *Soccer*. `Upstream CV Dataset / Perception Anchor`
- **CVPRW 2025** — [Domain Adaptation of VLM for Soccer Video Understanding](https://cvpr.thecvf.com/virtual/2025/35508). *Soccer*. `Core Sports Video Method/System`
- **ICLR 2025** — [F3Set: Towards Analyzing Fast, Frequent, and Fine-grained Events from Videos](https://proceedings.iclr.cc/paper_files/paper/2025/file/1c8e2cd11daf2d0a8c68663d504a841d-Paper-Conference.pdf). *Multi-sport / fast events*. `Upstream CV Dataset / Perception Anchor`
- **ACM MM 2025 / arXiv** — [FineBadminton: A Multi-Level Dataset for Fine-Grained Badminton Video Understanding](https://arxiv.org/abs/2508.07554). *Badminton*. `Upstream CV Dataset / Perception Anchor`
- **CVPR 2025** — [Towards Universal Soccer Video Understanding](https://arxiv.org/abs/2412.01820). *Soccer*. `Core Sports Video Benchmark`

### Multi-object, Interaction & Game State

- **Scientific Data 2022** — [Scaling up SoccerNet with Multi-view Spatial Localization and Re-identification](https://www.nature.com/articles/s41597-022-01469-1). *Soccer*. `Upstream CV Dataset / Perception Anchor`
- **ICCV 2023** — [SportsMOT: A Large Multi-Object Tracking Dataset in Multiple Sports Scenes](https://openaccess.thecvf.com/content/ICCV2023/html/Cui_SportsMOT_A_Large_Multi-Object_Tracking_Dataset_in_Multiple_Sports_Scenes_ICCV_2023_paper.html). *Basketball, Volleyball, Football*. `Upstream CV Dataset / Perception Anchor`
- **CVPRW 2024** — [SoccerNet Game State Reconstruction: End-to-End Athlete Tracking and Identification on a Minimap](https://www.soccer-net.org/tasks/game-state-reconstruction). *Soccer*. `Upstream CV Dataset / Perception Anchor`
- **CVPR 2024** — [SportsHHI: A Dataset for Human-Human Interaction Detection in Sports Videos](https://openaccess.thecvf.com/content/CVPR2024/html/Wu_SportsHHI_A_Dataset_for_Human-Human_Interaction_Detection_in_Sports_Videos_CVPR_2024_paper.html). *Basketball, Volleyball*. `Upstream CV Dataset / Perception Anchor`
- **CVPRW 2024** — [TeamTrack: A Dataset for Multi-Sport Multi-Object Tracking in Full-pitch Videos](https://github.com/AtomScott/TeamTrack). *Soccer, Basketball, Handball*. `Upstream CV Dataset / Perception Anchor`

### Descriptive Commentary & Dense Captioning

- **ECCV 2022** — [Sports Video Analysis on Large-Scale Data](https://www.ecva.net/papers/eccv_2022/papers_ECCV/html/7351_ECCV_2022_paper.php). *Basketball / NBA*. `Commentary Benchmark / Method`
- **ACM MM 2023** — [GOAL: A Challenging Knowledge-grounded Video Captioning Benchmark for Real-time Soccer Commentary Generation](https://arxiv.org/abs/2303.14655). *Soccer*. `Commentary Benchmark / Method`
- **CVPRW 2023** — [SoccerNet-Caption: Dense Video Captioning for Soccer Broadcasts Commentaries](https://arxiv.org/abs/2304.04565). *Soccer*. `Commentary Benchmark / Method`
- **ACM MM 2024** — [A Descriptive Basketball Highlight Dataset for Automatic Commentary Generation](https://openreview.net/forum?id=6F5SQCoNG6). *Basketball*. `Commentary Benchmark / Method`
- **EMNLP 2024 Oral** — [MatchTime: Towards Automatic Soccer Game Commentary Generation](https://aclanthology.org/2024.emnlp-main.99/). *Soccer*. `Commentary Benchmark / Method`
- **arXiv 2024** — [SCBench: A Sports Commentary Benchmark for Video LLMs](https://arxiv.org/abs/2412.17637). *Multi-sport*. `Commentary Benchmark / Method`
- **ACM MM 2025 / arXiv** — [TimeSoccer: An End-to-End Multimodal Large Language Model for Soccer Commentary Generation](https://arxiv.org/abs/2504.17365). *Soccer*. `Commentary Benchmark / Method`
- **arXiv 2026** — [BoxComm: Benchmarking Category-Aware Commentary Generation and Narration Rhythm in Boxing](https://arxiv.org/abs/2604.04419). *Boxing*. `Commentary Benchmark / Method`
- **arXiv 2026** — [Real-Time Generation of Game Video Commentary with Multimodal LLMs: Pause-Aware Decoding Approaches](https://arxiv.org/abs/2603.02655). *Racing games, fighting games, sports/esports-like livestreams*. `Commentary Benchmark / Method`


## Analysis

### Action Quality Assessment & Technical Parsing

- **Classic AQA dataset / to verify original venue** — [MIT Olympic Scoring Dataset: MIT-Dive and MIT-Skating](https://openaccess.thecvf.com/content/CVPR2025/papers/Pan_BASKET_A_Large-Scale_Video_Dataset_for_Fine-Grained_Skill_Estimation_CVPR_2025_paper.pdf). *Diving, figure skating*. `Analysis/AQA Anchor`
- **Classic AQA dataset / to verify original venue** — [AQA-7 / UNLV Action Quality Assessment Dataset](https://pmc.ncbi.nlm.nih.gov/articles/PMC6806217/). *Diving, vault, skiing, snowboarding, trampoline*. `Analysis/AQA Anchor`
- **Classic AQA dataset / to verify original venue** — [Fis-V: Figure Skating Video Dataset](https://link.springer.com/article/10.1007/s11263-025-02638-6). *Figure skating*. `Analysis/AQA Anchor`
- **CVPR 2019** — [What and How Well You Performed? A Multitask Learning Approach to Action Quality Assessment](https://github.com/ParitoshParmar/MTL-AQA). *Diving*. `Analysis/AQA Anchor`
- **ICCV 2021** — [Group-Aware Contrastive Regression for Action Quality Assessment](https://openaccess.thecvf.com/content/ICCV2021/html/Yu_Group-Aware_Contrastive_Regression_for_Action_Quality_Assessment_ICCV_2021_paper.html). *AQA benchmarks including diving / surgical skill*. `Analysis/AQA Anchor`
- **CVPR 2022** — [FineDiving: A Fine-grained Dataset for Procedure-aware Action Quality Assessment](https://arxiv.org/abs/2204.03646). *Diving*. `Analysis/AQA Anchor`
- **CVPR 2023** — [LOGO: A Long-Form Video Dataset for Group Action Quality Assessment](https://openaccess.thecvf.com/content/CVPR2023/html/Zhang_LOGO_A_Long-Form_Video_Dataset_for_Group_Action_Quality_Assessment_CVPR_2023_paper.html). *Artistic swimming*. `Analysis/AQA Anchor`
- **CVPR 2024** — [FineParser: A Fine-grained Spatio-temporal Action Parser for Human-centric Action Quality Assessment](https://arxiv.org/abs/2405.06887). *Diving*. `Analysis/AQA Anchor`
- **CVPR 2024** — [Narrative Action Evaluation with Prompt-Guided Multimodal Interaction](https://arxiv.org/abs/2404.14471). *Gymnastics, Diving*. `Analysis/AQA Anchor`
- **ECCV 2024** — [RICA^2: Rubric-Informed, Calibrated Assessment of Actions](https://www.ecva.net/papers/eccv_2024/papers_ECCV/html/8001_ECCV_2024_paper.php). *Diving / AQA benchmarks*. `Analysis/AQA Anchor`

### Analytical Commentary & Tactical Insight

- **CVPR 2025** — [BASKET: A Large-Scale Video Dataset for Fine-Grained Skill Estimation](https://arxiv.org/abs/2503.20781). *Basketball*. `Analysis/AQA Anchor`
- **CVPR 2025** — [FSBench: A Figure Skating Benchmark for Advancing Artistic Sports Understanding](https://arxiv.org/abs/2504.19514). *Figure skating*. `Analysis/AQA Anchor`
- **arXiv 2026** — [TennisExpert: Towards Expert-Level Analytical Sports Video Understanding](https://arxiv.org/abs/2603.13397). *Tennis*. `Commentary Benchmark / Method`
- **arXiv 2026 / with TennisExpert** — [TennisVL: A Large-scale Tennis Benchmark for Analytical Sports Video Understanding](https://arxiv.org/abs/2603.13397). *Tennis*. `Commentary Benchmark / Method`
- **arXiv 2026** — [Towards Automatic Soccer Commentary Generation with Knowledge-Enhanced Visual Reasoning](https://arxiv.org/abs/2604.00057). *Soccer*. `Commentary Benchmark / Method`

### Skill Assessment, Coaching & Feedback

- **IEEE TBE / classic surgical skill dataset** — [JIGSAWS: JHU-ISI Gesture and Skill Assessment Working Set](https://cirl.lcsr.jhu.edu/research/hmm/datasets/jigsaws_release/). *Surgical skill (non-sports)*. `Peripheral / Contextual Fill-in`
- **CVPR 2024 / IJCV 2025** — [Ego-Exo4D: Understanding Skilled Human Activity from First- and Third-Person Perspectives](https://arxiv.org/abs/2311.18259). *Multi-domain including sports and skilled activities*. `Instructional / Skill Background`
- **ECCV 2024** — [EgoExo-Fitness: Towards Egocentric and Exocentric Full-Body Action Understanding](https://eccv.ecva.net/virtual/2024/poster/1820). *Fitness / exercise*. `Instructional / Skill Background`
- **CVPR 2024** — [EgoExoLearn: A Dataset for Bridging Asynchronous Ego- and Exo-centric View of Procedural Activities in Real World](https://openaccess.thecvf.com/content/CVPR2024/html/Huang_EgoExoLearn_A_Dataset_for_Bridging_Asynchronous_Ego-_and_Exo-centric_View_CVPR_2024_paper.html). *Daily/procedural activities; skill learning context*. `Instructional / Skill Background`
- **NeurIPS 2024 Datasets & Benchmarks** — [What to Say and When to Say It: Video Question Answering and Feedback for Fitness Exercises](https://proceedings.neurips.cc/paper_files/paper/2024/file/8aa695b5d6bf9e958d4e56b22c9b859d-Paper-Datasets_and_Benchmarks_Track.pdf). *Fitness / exercise*. `Instructional / Skill Background`
- **NeurIPS 2025** — [ExAct: A Video-Language Benchmark for Expert Action Analysis](https://arxiv.org/abs/2506.06277). *Multiple expert activities including sports/fitness*. `Instructional / Skill Background`
- **CVPR 2025** — [ExpertAF: Expert Actionable Feedback from Video](https://arxiv.org/abs/2408.00672). *Basketball, Soccer, fitness-like skilled activities*. `Instructional / Skill Background`
- **arXiv 2025 / updated 2026** — [FLEX: A Largescale Multimodal, Multiview Dataset for AI-Coach](https://arxiv.org/abs/2506.03198). *Fitness / exercise*. `Instructional / Skill Background`
- **arXiv 2026** — [Generalizing Sports Feedback Generation by Watching Competitions and Reading Books: A Rock Climbing Case Study](https://arxiv.org/abs/2602.08996). *Rock climbing*. `Instructional / Skill Background`
- **arXiv 2026** — [Learning Consistent Temporal Grounding between Related Tasks in Sports Coaching](https://arxiv.org/abs/2603.18453). *Sports coaching tasks*. `Instructional / Skill Background`
- **arXiv 2026** — [SportSkills: Physical Skill Learning from Sports Instructional Videos](https://arxiv.org/abs/2603.25163). *55 sports*. `Instructional / Skill Background`
- **AAAI 2026** — [TechCoach: Towards Technical Keypoint-Aware Descriptive Action Coaching](https://arxiv.org/abs/2411.17130). *Skilled physical actions / sports coaching*. `Instructional / Skill Background`
- **Skill-estimation dataset / to verify** — [BEST Skill Estimation Dataset](https://openaccess.thecvf.com/content/CVPR2025/papers/Pan_BASKET_A_Large-Scale_Video_Dataset_for_Fine-Grained_Skill_Estimation_CVPR_2025_paper.pdf). *Daily/procedural tasks*. `Peripheral / Contextual Fill-in`


## Reasoning

### Sports QA & Multi-level Reasoning

- **arXiv 2024** — [SPORTU: A Comprehensive Sports Understanding Benchmark for Multimodal Large Language Models](https://arxiv.org/abs/2410.08474). *Multi-sport*. `Core Sports Video Benchmark`
- **arXiv 2024 / IJCV 2026** — [Sports-QA: A Large-Scale Video Question Answering Benchmark for Complex and Professional Sports](https://arxiv.org/abs/2401.01505). *Multi-sport*. `Core Sports Video Benchmark`
- **arXiv 2025** — [FineQuest: Adaptive Knowledge-Assisted Sports Video Understanding via Agent-of-Thoughts Reasoning](https://arxiv.org/abs/2509.11796). *Multi-sport*. `Core Sports Video Benchmark`
- **arXiv 2025 / ICLR 2026 under review** — [SportR: A Benchmark for Multimodal Large Language Model Reasoning in Sports](https://arxiv.org/abs/2511.06499). *Multi-sport*. `Core Sports Video Benchmark`
- **arXiv 2025** — [TennisTV: Do Multimodal Large Language Models Understand Tennis Rallies?](https://arxiv.org/abs/2509.15602). *Tennis*. `Core Sports Video Benchmark`
- **arXiv 2026** — [EgoEsportsQA: An Egocentric Video Benchmark for Esports Question Answering](https://arxiv.org/abs/2604.12320). *Esports*. `Core Sports Video Benchmark`

### Officiating, Decision & Explanation

- **CVPR 2023 / SoccerNet-MVFoul** — [VARS: Video Assistant Referee System for Automated Soccer Decision Making from Multiple Views](https://www.soccer-net.org/tasks/multi-view-foul-recognition). *Soccer*. `Officiating / Rule-Reasoning Anchor`
- **CVPRW 2024 / SoccerNet-XFoul** — [X-VARS: Introducing Explainability in Football Refereeing with Multi-Modal Large Language Models](https://academia.kaust.edu.sa/en/publications/x-vars-introducing-explainability-in-football-refereeing-with-mul/). *Football / Soccer*. `Officiating / Rule-Reasoning Anchor`
- **arXiv 2026** — [RefereeBench: Are Video MLLMs Ready to be Multi-Sport Referees?](https://arxiv.org/abs/2604.15736). *11 sports*. `Officiating / Rule-Reasoning Anchor`

### Unified Sports MLLM & Agentic Reasoning

- **arXiv 2025** — [DeepSport: A Multimodal Large Language Model for Comprehensive Sports Video Reasoning via Agentic Reinforcement Learning](https://arxiv.org/abs/2511.12908). *Multi-sport*. `Core Sports Video Benchmark`


## Cross-layer resources

### General Video-MLLM Benchmarks

- **arXiv 2024** — [LongVideoBench: A Benchmark for Long-context Interleaved Video-Language Understanding](https://arxiv.org/abs/2407.15754). *General long video*. `General Video-MLLM Background`
- **CVPR 2024 / arXiv** — [MVBench: A Comprehensive Multi-modal Video Understanding Benchmark](https://arxiv.org/abs/2311.17005). *General video*. `General Video-MLLM Background`
- **arXiv 2024** — [Video-MME: The First-Ever Comprehensive Evaluation Benchmark of Multi-modal LLMs in Video Analysis](https://arxiv.org/abs/2405.21075). *General video; includes sports-like content*. `General Video-MLLM Background`
- **arXiv 2025** — [RTV-Bench: Benchmarking MLLM Continuous Perception, Understanding and Reasoning through Real-Time Video](https://arxiv.org/abs/2505.02064). *General real-time video; includes sports-like dynamic scenarios*. `General Video-MLLM Background`

### Domain Foundation & Instructional Video Background

- **ICCV 2019** — [HowTo100M: Learning a Text-Video Embedding by Watching Hundred Million Narrated Video Clips](https://www.di.ens.fr/willow/research/howto100m/). *Instructional videos, including fitness-like activities*. `Instructional / Skill Background`

### Backbones & Video-MLLM Foundations

- **arXiv 2025** — [InternVL3.5: Advancing Open-Source Multimodal Models in Versatility, Reasoning, and Efficiency](https://arxiv.org/abs/2508.18265). *General multimodal / video*. `Backbone / Model Reference`
- **arXiv 2025** — [InternVideo2.5: Empowering Video MLLMs with Long and Rich Context Modeling](https://arxiv.org/abs/2501.12386). *General video*. `Backbone / Model Reference`
- **arXiv 2025** — [Qwen2.5-VL Technical Report](https://arxiv.org/abs/2502.13923). *General multimodal / video*. `Backbone / Model Reference`
- **arXiv 2025** — [Qwen3-VL Technical Report](https://arxiv.org/abs/2511.21631). *General multimodal / video*. `Backbone / Model Reference`

### Related Surveys

- **arXiv 2024** — [A Comprehensive Survey of Action Quality Assessment](https://arxiv.org/abs/2412.11149). *AQA across sports and related domains*. `Competing Survey / Related Survey`
- **arXiv 2024** — [Language and Multimodal Models in Sports: A Survey of Datasets and Applications](https://arxiv.org/abs/2406.12252). *Multi-sport*. `Competing Survey / Related Survey`
- **arXiv 2025 / IJCV 2026** — [A Decade of Action Quality Assessment: Largest Systematic Survey of Trends, Challenges, and Future Directions](https://arxiv.org/abs/2502.02817). *AQA across sports and related domains*. `Competing Survey / Related Survey`
- **arXiv / TCSVT accepted** — [Video Understanding with Large Language Models: A Survey](https://arxiv.org/abs/2312.17432). *General video*. `Competing Survey / Related Survey`
- **OpenReview / ACL ARR 2026 submission** — [A Survey of Large Models in Sports](https://openreview.net/forum?id=n9cC7NdrJo). *Multi-sport*. `Competing Survey / Related Survey`


Thanks to the authors of the papers and benchmarks listed here.
