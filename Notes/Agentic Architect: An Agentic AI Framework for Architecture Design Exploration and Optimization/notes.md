# **Agentic Architect: An Agentic AI Framework for Architecture Design Exploration and Optimization**

---

# 1. OVERVIEW

## 1.1 Abstract

Basically, Agentic Architect is a framework for agentic CPU design-space exploration and optimization, based on the level of Microarchitecture. It is prompted to explore, guided by prior evaluation feedback. The scores and diagnostics (results feedbacks) update the candidate, and decides subsequent iterations.

Agentic Architect is used by the team on several tasks, including prefetching, cache replacement, and branch prediction.

## 1.2 Introduction

Architects traditionally specify the design by proposing, implementing, simulating, evaluating, and iterating this process. With the expansion of design space, it is possible that architects might ignore better designs. Thus AI systems were introduced to speed up this process and apply a larger vision for searching.

However, previous work still have limitations. The exploring process is difficult as performance is workload-dependent; hardware constraints the number of possible designs, and the performance depends on interacting mechanisms and signals.

Thus, the team introduces Agentic Architect, it connects AI, code evolution, simulation and evaluation together. These parts can be changed independently, and AI Agent explores within the sphere established by architects.

Through the process, every candidate in the selection group is scored and evaluated, and the feedback goes together back to the prompt which starts the next iteration. A seed design will be selected to prompt in initialization process.

Agentic Architect performs well with PPA constraints, and the evolved designs perform well on unseen workloads (generalization capacity). Three core tasks are exhibited in the article: prefetching, cache replacement, and branch prediction.

## Clarification & Questions Group 1.

### C1: Population Principle

Agentic Architect uses candidate population, which means it needs to maintain group of candidates instead of a single candidate.

### C2: Scores & Diagnostics

Scores and diagnostics are different. Scores depend on the objective, and it affects the candidate selection. Diagnostics are more like records which saves information and is send to the prompt.

---

# 2. BACKGROUND KNOWLEDGE

## 2.0 Overview of Tools

| **Tool** | **Category** | **Function** |
|---|---|---|
| Claude Opus 5 | Large Language Model | 生成、修改候选设计代码 |
| OpenEvolve | Evolutionary Framework | 管理演化搜索过程 |
| ChampSim | Microarchitectural Simulator | 仿真 CPU 微架构性能 |
| CACTI 7.0 | Hardware Modeling Tool | 估计存储结构的面积、访问能耗和漏电功耗 |
| McPAT | Processor Modeling Tool | 估计处理器其他部分的功耗 |
| SPEC CPU2006/2017 | Benchmark Suite | 提供测试工作负载 |
| PARSEC | Benchmark Suite | 提供并行计算工作负载 |
| Ligra | Graph Processing Framework | 提供图计算工作负载 |
| Google Workload Traces v2 | Workload Traces | 提供未参与搜索的测试工作负载 |

The overall process can be simplified as:

- OpenEvolve (and human architects) decides how to search;
- LLM decides how to change codes;
- ChampSim assesses if the new design works well;
- CACTI & McPAT assess the hardware cost;
- Evaluator decides if the design is worth saving and exploring.



## 2.1 CPU Microarchitecture

Three classical tasks are selected in the article:

### 2.1.1 Cache Replacement

The storage structure of CPU is:

> CPU Core → Registers → L1 Cache → L2 Cache → L3 Cache / LLC → DRAM →Secondary Storage

The closer to CPU, the faster and smaller the storage is, and the cost per storage rises. L1 Cache contains L1D (data cache) and L1I (instruction cache).

- Cache Hit: data needed already exists in the current cache;
- Cache Miss: needs to visit the next level of storage;

There are many cache replacement strategies, for example: LRU (Least Recently Used), DRRIP, SHiP, Hawkeye, Mockingjay (predict the re-use distance of data)

> → **Cache replacement** determines which cache line should be evicted when space is required for incoming data.

### 2.1.2 Hardware Prefetching

There are also many prefetching strategies, like PC-Stride, AMPM, SPP, and MLOP.

> → **Hardware prefetching** predicts future memory accesses and retrieves data before it is explicitly requested, thereby hiding memory access latency.

### 2.1.3 Branch Prediction

Brach prediction is related to speculative execution, and mis-prediction leads to time penalty.

There are also many predictors, for example: Bimodal, Perceptron, TAGE, TAGE-SC-L.

> → **Branch prediction** estimates the outcome of a branch instruction before it is resolved to reduce control hazards and pipeline stalls.



## 2.2 Evolutionary Search & OpenEvolve

### 2.2.1 Evolutionary Algorithm

Evolutionary Algorithm comes from the evolution of species.

| 生物演化 | Evolutionary Search | 本文中的对应对象 |
|---|---|---|
| 个体 | Individual | 一个微架构设计 |
| 种群 | Population | 多个候选设计 |
| 基因 | Genotype | 设计的实现代码 |
| 亲代 | Parent | 被选中进行修改的设计 |
| 子代 | Offspring | 修改后产生的新设计 |
| 变异 | Mutation | LLM 修改代码 |
| 适应度 | Fitness | 设计评分 |
| 自然选择 | Selection | 选择值得继续探索的候选设计 |

→ It is easy to understand that we need to maintain a population with multiple selections, which keeps the diversity of designs.

- Exploration: try to find new possibilities, with hidden cost of wasting searching budget;
- Exploitation: try to dive deep on existing designs, which might lead to local optimum.

### 2.2.2 How OpenEvolve Works

The working process of OpenEvolve can be divided into four parts:

> LLM Evolver → Evaluator → Solution Database → Prompt Creation



## 2.3 Architectural Simulation & ChampSim

ChampSim is a Trace-Based Simulator used for microarchitecture research.

### 2.3.1 What is a Simulator?

For a new design, we can use softwares to build up a model, which simulates:

- Reading and executing of instructions;
- Cache visit and replacement;
- Access latency of DRAM;
- Branch prediction and mis-prediction penalties;
- Compete between different hardware sources.

### 2.3.2 Trace

Trace can be viewed as the record of a set of events during the execution of program.

| Instruction | Program Counter | Operation | Memory Address |
|---|---|---|---|
| 1 | 0x4000 | LOAD | 0x1000 |
| 2 | 0x4004 | ADD | — |
| 3 | 0x4008 | LOAD | 0x1040 |
| 4 | 0x400C | STORE | 0x2000 |
| 5 | 0x4010 | BRANCH | — |

ChampSim can read Trace collected before, and run instructions on different hardware designs. Therefore, it is a Trace-Driven Simulation (the instructions are fixed and the simulation is fast, compared to execution-driven simulation like gem5)

![Trace-driven simulation](assets/trace-simulation.svg)

### 2.3.3 Cycle-Accurate Simulation

Cycle-Accurate Simulation implies the simulator simulates the hardware behavior on the clock cycle granularity. The results depends on the mechanisms that are included in the simulator.

### 2.3.4 Warmup & Measurement

- Warmup Instructions: when the simulator had just started, the cache is empty and no previous information is in the branch prediction. If we include this period of time in the analysis, the results will definitely be influenced by Cold Start. Thus, a bunch of instructions will be run.
- Measured Instructions: instructions that are taken into evaluation.



## 2.4 Hardware Cost Modeling

### 2.4.1 CACTI

CACTI is a modeling tool used to estimate hardware costs of storage. In the essay, it is mainly responsible for: 

- Area
- Read Energy (energy used per read)
- Write Energy (energy used per write)
- Leakage Power

For example, if LLM designed a prediction table, CACTI can estimate the hardware cost by the capacity, the way organized and other parameters. After that, ChampSim count how many times the table are used in the simulation. Then we can get the dynamic energy consumption, then the dynamic power. Total power is the addition of dynamic power and leakage power.

### 2.4.2 McPAT

McPAT is a hardware modeling framework at processor level. In the essay, McPAT is used to estimate the power consumption in other areas of the processor. It is mainly used on hardware budget, where a candidate design will be declined is the area or power is over 30% from the original seed design.



## 2.5 Evaluation Metrics

Here are some evaluation metrics used in the essay:

|   | Cache Replacement | Hardware Prefetching | Branch Prediction |
|---|---|---|---|
| Optimizing Objective | LLC Strategy | L1D、L2 Strategy | Prediction Strategy |
| Seed Design | LRU、Mockingjay | VA/AMPM Lite、PC-Stride | TAGE Series |
| Evolutionary Backend | OpenEvolve | OpenEvolve | OpenEvolve |
| Simulator | ChampSim | ChampSim | ChampSim |
| Fitness Objective | GeoMean IPC | GeoMean IPC | IPC/Watt |
| Hardware Model | CACTI、McPAT | CACTI、McPAT | CACTI、McPAT |
| Evolution Traces | 58 | 58 | 64 |
| Total Traces | 213 | 213 | 191 |
| Search Budget | 100 iterations | 100 iterations | 100 iterations |

---

# 3. IN-DEPTH READING

## 3.1 BackGround

In section 2.1, some microarchitecture design strategies are re-introduced, for example: LRU, DRRIP, PC-based predictors, Hawkeye, Mockingjay in LLC replacement; PC-stride, spatial prefetch, Berti, SPP, MLOP in Hardware Prefetching; Perceptron-based designs, TAGE, TAGE-SC-L in branch prediction. 

Section 2.2 gives an abstract depict of the evolution framework, which is as follow:

![Evolutionary search](assets/evolutionary-search.svg)

Further works are also mentioned. They are mainly based on efficiency improvement and search exploration. Besides, the challenge of suiting hardware interaction and memory hierarchy under cost budget is addressed by guiding mutations with feedbacks on architectural behviour.



## 3.2 Agentic Architect's Design

![Agentic Architect, Figure 1](assets/figure-01.png)

Architecture designs differs in evaluation tools, objectives, constraints and more. Agentic Architect can separate them into initialization step and evolution step.

In the framework, hardware modeling estimates the hardware cost, while simulator provides performance feedback and diagnostics. Evaluator quantifies results, and workloads are separated into training workloads and held-out workloads, the latter one is used to evaluate the final design.

We can also see from the figure that Agentic Architect is modular, so the framework can be adapted into different domains.

Design evolution is performed by the evolutionary framework and LLM. At each iteration, the framework selects a parent, with dynamic prompt send to LLM. LLM produces a new implement, and the new candidate is passed to the evolutionary agent for validation and evaluation.

Evolutionary Agent sits between the design evolution and microarchitecture simulation, it turns the selected evolutionary framework into a constrained architectural design search. In other words, it is responsible for the candidate generation, validation ,simulation, and scoring, giving feedback.

The agent enforces two principles to remove invalid designs out of the simulation list, which saves the execution time.

Simulator is interchangeable, credit to two fixed interface: Design Interface & Measurement Interface. Accepted candidates will be executed on training traces, and domain-specific statistics will be recorded and logged.

The evaluator quantifies the measurements from the simulator, and a scoring function is used to assess how close the performance is to the optimization objective. Also notice that score is different from diagnostics, the former one is used directly to select candidate designs, while the latter one mainly works on guiding the subsequent evolution process.

The prompt to LLM is mainly divided into Static part and Dynamic part. Static part is written by human architect to specify objectives, constraints, etc. and remain fixed through the evolution. Dynamic prompt is consisted of a selected parent design, its score, diagnostic metrics, and feedback from prior evaluations.

Several inputs and configurations are still human architects' work: the seed used for initialization, the objective it optimizes, the constraints must satisfy, the workloads used for training, and the guidance provided through the prompt.



## 3.3 Use Cases for Microarchitectural Design Exploration

### 3.3.1 Cache Replacement

The team mainly seeded design from Mockingjay, and produced EVO-MJ, and evaluated final results relative to LRU as a baseline. The team also seeded from LRU itself to test if with a weaker seed, whether or not Agentic Architect can discover competitive designs. Other strategies like Hawkeye, SHiP and DRRIP are also used in comparison.

The workflow of EVO-MJ is as follow:

![Agentic Architect, Figure 2](assets/figure-02.png)



![EVO-MJ decision flow](assets/evo-mj.svg)

Compared to MJ, EVO-MJ mainly added two new mechanisms:

1. No-Reuse Confidence Counter: Agentic Architect added a reuse counter per PC. Giving it the name 'sc', it affects the decision of EVO-MJ. When no RDP is present: cache miss will add 1 to sc, while cache hit will deduct 3 from sc. Thus, higher sc means lower retention tendency. Bypassed data won't be inserted into LLC.
2. Miss-Cost Bit: A bit per line to represent the lost price of cache, 0 means cheap, while 1 means expensive. The price relies on MSHR (Miss Status Holding Register), which records unaccomplished cache miss requests. Lower MSHR occupancy means lower MLP (Memory Level Parallelism), indicating higher miss price. Note that Miss-Cost Bit is only used on ties.

| sc Value | EVO-MJ's Action |
|---|---|
| 0～18 | ETR = 1 |
| 19～30 | ETR = 0 |
| 31 | Bypass suitable LOAD/RFO |

The new path contributes most to the improvement, as the mechanism can distinguish likely streaming dataflow from other unknown PCs.



The team also tried evolution on LRU, which produced EVO-LRU. EVO-LRU uses several methods to calculate the miss cost, which starts from PC-level, and down to line-level.

![Agentic Architect, Figure 3](assets/figure-03.png)

When LLC miss happens in an LOAD instruction, the Miss Cost will be calculated first, then the PC Cost will be calculated, in which cross-PC reuse is also considered. Bank heat and Set Pressure (implying the competitiveness of a cache set) will add in, together form the line cost. Victim is then selected and evicted.

Also, there is an exchange tax, which deduct the new line's price by quarter of the victim's price.

We can see from this evolution that EVO-LRU concerns more about exposed miss cost rather than reuse distance, and it linked two new signals to the MLP-aware ranking: cross-PC reuse and relative memory-bank traffic.



### 3.3.2 Prefetching

EVO-AMPM is a prefetcher evolved from AMPM, however, its gain does not come from a new signal, but from the cooperation and coordination of five engines.

![Agentic Architect, Figure 4](assets/figure-04.png)

In the design, a Shared Region Table records and updates the cache access, and broadcast these information to five predictors. Predictors produces candidates, and an Issuer with no gate is used to coordinate the candidates. Issues are then pushed out, filling cache, or filling next level. 

Prefetch hit, MSHR Pressure, accuracy, and and late prefetch will be logged into the feedback. Feedback will go back to the engines to adjust their future behavior.

EVO-Stride is similar to EVO-AMPM, but there are still differences: instead of a global shared region table, EVO-Stride uses a per-candidate cost gate:

![Agentic Architect, Figure 5](assets/figure-05.png)

Thus, each engine will add a signature to the candidates, which allow later feedback to be distinguished. For each candidate, it learns the benefit of a successful prefetch, the cost of a harmful one, its hit probability, and current MSHR pressure. The feedback is at candidate granularity, and is used to score three actions --- fill L2, fill LLC, drop.

The feedback lets EVO-Stride issues more aggressively, rather than only making decisions to optimize the prefetch accuracy.



### 3.3.3 Branch Prediction

For branch prediction, the team set IPC/Watt as the objective, and compared multiple strategies.

EVO-TAGE is almost different from its original seed, which behaves more like MPP, but added new features and removed some independently specified features.

![Agentic Architect, Figure 6](assets/figure-06.png)

Global history cares about recent Taken; Local History cares about T/NT of a certain instruction; Path History cares about the instruction path.

There are eight prediction tables in EVO-TAGE. T0 only index by PC, learning a general tendency and providing a bias. T1 adds in global history, learning relevance between current branch and previous jumps. T2-T4 adds in path history, T5-T7 adds in local history. Signal mixing is performed by XOR gates.

In each prediction, only one entry of each table is read, which records a 7-bit signed weight. The sign +/- indicates T/NT, while the magnitude indicates confidence. The weighted sum decides the final prediction.

The predictor will update the selected weights after misprediction or when confidence falls below threshold. Generally speaking, bias and weight will increase when matched, and decrease otherwise.

We can see from the five evolutions that Agentic architect can discover new signals and mechanisms, rather than just tuning parameters or state.



## 3.4 Methodology & Experimental Setup

Traces are selected to have MPKI >= 3 when its on the baseline. For cache replacement and prefetching, the baseline is a single-core, with no-prefetching and LRU. Replacement and prefetching uses 213 traces, while branch prediction uses 191 traces.

### 3.4.1 Evolution Setup

OpenEvolve is used as the evolutionary backend, and each run is set with an iteration budget of 100, thus 100 candidates will be generated.

To limit search cost, evolution uses only the single-core configuration with 50M warmup and 200M measured instructions on random subsets of 58 and 64 traces. Notice that Google traces are excluded from the training traces to test the final generalization capacity.



### 3.4.2 Hardware Cost Model

See 2.4.1 for CACTI and McPAT metrics. Area and power budgets are relative to seeds, and candidates will be rejected when exceeding 30% overhead in either metric.



### 3.4.3 LLM, Prompts and Scoring

Static prompt defines seed policy, objectives, and specifies the LLM output contract, which will be examined by the evolutionary agent before evaluation.

During evolution, cache replacement and prefetching candidates are scored by geometric-mean IPC. For branch prediction, IPC per watt is used.



## 3.5 Evaluation

### 3.5.1 Cache Replacement

Evolved from a stronger seed, EVO-MJ behaved well on different traces, especially Ligra, where its no-reuse counter can prevent cache pollution when streaming data coexists with reusable data.

![Agentic Architect, Figure 9](assets/figure-09.png)

However, both speedup of Mockingjay and EVO-MJ dropped sharply on Google traces, which implies EVO-MJ inherited certain behavior from Mockingjay.



### 3.5.2 Prefetching

On the selected traces, EVO-AMPM is the best L1D prefetcher, and its advantage persists under 4-core contention, proving robustness and generalization capacity.

![Agentic Architect, Figure 10](assets/figure-10.png)



### 3.5.3 Branch Prediction

As the TAGE family already achieved a high prediction accuracy, the optimization goal of branch prediction mainly focused on the design's area and power. 

![Agentic Architect, Figure 11](assets/figure-11.png)

![Agentic Architect, Figure 12](assets/figure-12.png)



Bimodal (a simple dynamic branch predictor with 2-bit saturating counter) is set as the baseline. We can see from the figure that EVO-TAGE's IPC does not increase, but its area and power control is significant (seen in the figure below).

We know from before that EVO-TAGE is more like 8KiB MPP, rather than TAGE the seed. In the performance field, 8KiB MPP performed better than EVO-TAGE (except on Ligra), however, EVO-TAGE possesses better area and power control.



### 3.5.4 Evolution From a Weaker Seed

EVO-LRU is seeded from LRU, with its budget 30% above Mockingjay to allow more aggressiveness. However, we should note that the team explicitly prohibited ETR use because initial searches had repeatedly converged to Mockingjay's ETR.

For data prefetching, the team evolved from PC-Stride, which produced the strongest L2 design.

We can see from the results that a robust seed might affect the favor of evolution, while a weaker seed will provide a larger exploration space for competitive designs.



### 3.5.5 Area Consumption

In prefetching, the evolved designs hit the highest speedup, while retaining the area and power consumption at a low level.

![Agentic Architect, Figure 13](assets/figure-13.png)

In cache replacement, the situation is similar, proving that Agentic Architect can produce competitive designs within the hardware budget and constraints.

![Agentic Architect, Figure 14](assets/figure-14.png)

Branch prediction's area figure is displayed in 3.5.3.



### 3.5.6 Generalization

Prefetching rankings generalize well, and evolved designs are still the strongest design in L1D and L2, on both 1 core and 4 cores.

![Agentic Architect, Figure 15](assets/figure-15.png)

Cache replacement also generalized well, in which EVO-MJ performed the best on training traces, and EVO-LRU performed best on held-out traces.

![Agentic Architect, Figure 16](assets/figure-16.png)

Similar trend can also be seen in branch prediction, where EVO-TAGE do 0.12% better than 8KiB MPP on training traces, and 0.7% slower on held-out traces.

![Agentic Architect, Figure 17](assets/figure-17.png)

The gains persisted in longer simulations, and longer simulation also helped excluding traces that can bias the search by its short-window behavior. This is because different execution state in a trace might expose different sensitivity.

---

# 4. QUESTIONS & INSIGHTS

## 4.1 Technical Clarifications

### 4.1.1 Evolutionary Search & Framework

#### Q1. How does a population emerge if each iteration selects only one parent and generates one offspring? Can a parent be selected multiple times?

A parent can remain in the population after producing an offspring and be selected again in later iterations. Multiple evolutionary branches can therefore develop from the same ancestor.

#### Q2. Do 100 iterations correspond to 100 evolutionary generations?

No. Each iteration represents a candidate generation and evaluation cycle. The depth of an evolutionary lineage depends on which parents the framework selects.

#### Q3. How are candidate islands organized, and how do they maintain search diversity?

Islands maintain partially isolated subpopulations that evolve independently. Periodic migration allows them to share promising candidates. The paper does not specify the full island configuration used in the experiments.

#### Q4. What is the difference between the two design principles introduced in Section 3.3?

Machine-checkable candidates follow an output contract that allows automatic validation. Hardware feasibility requires designs to stay within the specified resource budgets.

#### Q5. What does the Design Interface in Section 3.4 provide, and how does it differ from the Measurement Interface?

The Design Interface defines which architectural signals a candidate can observe and which actions it can perform. The Measurement Interface reports performance metrics and diagnostic statistics after execution.

#### Q6. Does the LLM generate synthesizable RTL or simulator-level implementations?

The LLM generates simulator-compatible implementations of microarchitectural mechanisms. The authors estimate hardware costs using models. The paper does not report RTL synthesis or physical implementation.

### 4.1.2 Architectural Mechanisms

#### Q7. Why can a cache replacement policy achieve higher IPC despite introducing more LLC misses?

Different misses expose different amounts of execution latency. Eliminating expensive misses while introducing inexpensive ones can improve performance even when the total miss count increases.

#### Q8. In EVO-MJ, is the no-reuse confidence counter updated only when the RDP has no prediction?

No. Section 4.1.1 describes counter updates for eligible LOAD and RFO accesses. The absence of an RDP prediction determines when EVO-MJ uses the counter for fallback ETR assignment and bypass decisions.

#### Q9. Why does Mockingjay rank cache lines by the absolute value of ETR?

A large positive ETR indicates distant predicted reuse. A large negative ETR means the predicted reuse time has already passed without another access. Both conditions suggest low retention priority.

#### Q10. Why does EVO-LRU distinguish between DRAM row hits, row misses, and row conflicts?

These events incur different memory access latencies. Distinguishing them helps estimate the base cost of an LLC miss before accounting for memory-level parallelism.

#### Q11. Why does EVO-TAGE use global history in both table indexing and weighted summation?

Global history helps select a weight from each history-based table. A particular history bit then determines whether the predictor adds or subtracts that weight.

### 4.1.3 Experimental Methodology & Evaluation

#### Q12. Why are evolved designs evaluated relative to common baselines such as LRU, no prefetching, and Bimodal, instead of their respective seeds?

Common baselines provide a consistent reference for comparing competing designs. Direct comparisons with individual seeds additionally measure the incremental benefits of evolution.

#### Q13. Why use a common baseline for workload selection instead of the corresponding evolutionary seed?

Filtering traces separately for each seed could produce different workload sets. A common selection baseline makes comparisons between seeds easier to interpret.

#### Q14. Does the additional storage overhead of EVO-MJ and EVO-LRU necessarily undermine their architectural value?

No. Assessing the trade-off requires comparing the performance gains with the additional storage, modeled area, power consumption, and implementation complexity.

#### Q15. Why are cache replacement and prefetching evaluated on multiple cores, while branch prediction is evaluated only on a single core?

Replacement and prefetching directly affect shared resources such as LLC capacity and memory bandwidth. Branch prediction primarily affects execution within an individual core, although indirect multicore interactions remain possible.

#### Q16. Does the performance degradation of Mockingjay and EVO-MJ on Google traces necessarily demonstrate poor generalization?

It demonstrates a limitation on one unseen workload source. A broader conclusion would require evidence across additional workload distributions and evaluation configurations.

## 4.2 Open Questions & Research Directions

### 4.2.1 Evolutionary Search & Design Innovation

#### R1. To what extent does the LLM’s prior knowledge constrain architectural innovation?

When evolution repeatedly converges on an existing state-of-the-art mechanism, how can we distinguish the influence of prior knowledge from genuine convergence on an effective solution?

#### R2. How can an evolutionary framework prevent designs originating from weak seeds from simply reproducing existing state-of-the-art mechanisms without explicitly prohibiting them?

#### R3. Can deliberately excluding dominant architectural mechanisms encourage more innovative or more generalizable designs?

In particular, could the improved generalization of EVO-LRU be partly attributed to the explicit prohibition of ETR?

#### R4. Under what conditions can a weaker seed produce a better final design than a stronger seed?

How can experiments isolate the contributions of seed selection, prompt restrictions, hardware budgets, and stochastic search?

#### R5. How much of Agentic Architect’s improvement comes from the LLM’s architectural reasoning, and how much comes from evolutionary selection across numerous candidates?

#### R6. How sensitive are the final designs to random seeds, LLM sampling parameters, and repeated search runs?

### 4.2.2 Architectural Design & Mechanism Interpretation

#### R7. Why does EVO-MJ assign ETR = 0 when the no-reuse confidence counter reaches 19, while assigning ETR = 1 at lower counter values?

Given that a higher counter value suggests less reuse, why does the fallback mechanism initially assign a higher retention priority? Does this preserve compatibility with Mockingjay’s original behavior, help control streaming accesses, or reflect a configuration discovered empirically during evolution?

#### R8. Can compulsory misses during cold start cause EVO-MJ to misclassify reusable data as streaming data?

Could subsequent bypass decisions reinforce the misclassification by preventing future cache hits from correcting the no-reuse confidence counter?

#### R9. How sensitive is EVO-MJ to its specific counter update rules and thresholds?

Would alternative increments, decrements, and bypass thresholds achieve comparable or better performance across different workloads?

#### R10. How accurately does MSHR occupancy approximate the effective cost of a cache miss?

Could workloads with similar MSHR occupancy exhibit substantially different exposed miss latencies because of instruction dependencies and execution criticality?

#### R11. How much does each newly introduced mechanism contribute independently to EVO-LRU’s performance?

What are the individual contributions of cross-PC reuse, DRAM bank heat, set pressure, and the replacement tax?

#### R12. How does EVO-AMPM attribute prefetching benefits and penalties to individual engines when multiple engines predict the same address?

Could global feedback unintentionally suppress an effective specialized predictor because other engines generate inaccurate requests?

### 4.2.3 Workload Selection & Generalization

#### R13. Is baseline MPKI sufficient to determine whether a workload has meaningful optimization potential?

How would workload selection change if it also accounted for memory-level parallelism, exposed miss latency, reuse characteristics, and resource utilization?

#### R14. Why do Mockingjay and EVO-MJ experience substantial performance degradation on Google traces, while EVO-LRU generalizes better?

To what extent can this discrepancy be attributed to inherited architectural mechanisms, workload distribution shifts, or insufficient training coverage?

#### R15. Why do prefetching mechanisms generalize particularly well in the comparisons in Figures 15–17, especially at L2, where several policies achieve higher speedups on held-out traces?

Do these results reflect stronger generalization, greater optimization headroom, or differences in workload composition and baseline performance?

#### R16. How does excluding workloads with low baseline MPKI affect the representativeness of the reported results?

Would the evolved mechanisms remain competitive on workloads that already achieve relatively low miss rates under conventional policies?

### 4.2.4 Simulation Efficiency & Evaluation Reliability

#### R17. Can an architectural agent estimate the optimization potential of a target workload before conducting an expensive evolutionary search and dynamically allocate simulation budgets accordingly?

#### R18. Can Agentic Architect automatically terminate evolution when the current design is sufficiently competitive or further improvements become unlikely?

How can the framework distinguish genuine convergence from temporary stagnation around a local optimum?

#### R19. Can short simulation windows reliably preserve the relative rankings of candidate designs?

Instead of manually excluding traces such as 607.cactuBSSN\_s, could the framework automatically detect unrepresentative execution windows and select more representative program phases?

#### R20. Can the framework automatically determine when a more detailed or computationally expensive simulation configuration is necessary?

For example, can architectural signals collected during single-core simulation indicate that multicore contention may significantly alter candidate rankings?
