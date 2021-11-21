_A survey of domains in workflow scheduling in computing infrastructures: Community and keyword analysis, emerging trends, and taxonomies_

This paper focuses on workflows as workloads, i.e., it does not investigate other possible workloads like bag-of-tasks.

The area of workflow scheduling can be split into four subcategories:
1. Workflow formalism: how to describe workflows formally, e.g. as DAG or Petri net, or using a description language
2. Workflow allocation: assigning work to available resources, considering QoS constraints and optimizing for scheduling targets like resource utilization or power consumption
3. Resource Provisioning: making resources available to a tenant after they have been allocated
4. Applications and Services: concerned with services, environments, and resources offered by cloud providers

> Workflow allocation is the process of placing the workflowsontoavailableresourcesinsuchawaythattheschedulingtargetsare met (see Section 5.2) while not violating any constraint. To achieve this, a workflow scheduler needs to take into considera-tion both global and/or local constraints and focus on a single ormultiple criteria (see Section 5.3).

## Optimization targets (Section 5.2)
- Makespan/runtime: total time elapsed between thestart and finish of the entire job;
  can be minimized using Particle-Swarm-optimization, simulated annealing, or min-cut/max-flow
- Deadline: total turn-around time, which is composed of wait time(s), makespan, and latency of submitting and obtaining a response
- Cost: minimize the time a resource is used, since cloud providers offer pay-as-you-go model and second-based billing
- Energy consumption: maximizing number of flops per watt
- Resource utilization: using as few servers as possible (i.e., each with highest possible utilization) to support current workloads, sometimes using autoscalers for provisioning; higher utilization can reduce cost but might lead to higher latency or failure rate
- Load balance: distribute load equally across servers; measured, for instance, as CPU or RAM utilization; can be used to impact latency, cost, throughput, and response time
- Fairness: multiple definitions
- (User-defined) priority: e.g. free vs. paid tier
- Risk: Allowing resource contention to reduce cost while still metting QoS constraints
- Data locality: e.g. allocating machines in same cluster; reduces runtime and cost of IO-intensive workflows (e.g. Map-Reduce)
- Throughput: number of tasks completed per unit of time
- Response time: total time from sending request to receiving response

Strategies for optimizations include focusing on a single criterion vs. multiple criteria, or taking into account local or global constraints.

## Scheduler structures
Schedulers can be implemented in a centralized, decentralized, or hierarchical manner. They can easier be responsible for a single or multiple clusters.

I am not sure how relevant this is for our project.

## Allocation techniques
Scheduling tasks is NP-hard, hence computing an optimal solution (exhaustive search) is not practical.

- Greedy algorithms
- Using game theory
- Random: e.g. FIFO, lottery ticket scheduling
- Heuristic: best-efforts that work well for a given setting
- Meta-heuristic: heuristics that are problem-independent
- (Non-)linear programming
- Ordinal optimization

## Allocation policies

![Overview of selected allocation policies](https://user-images.githubusercontent.com/12916585/141691417-e899dfc2-2278-4d16-96f5-cf3ab6ac12b1.png)

### Min-Min
[A Comparison of Eleven Static Heuristics for Mapping a Class of Independent Tasks onto Heterogeneous Distributed Computing Systems](https://doi.org/10.1006/jpdc.2000.1714)

- input:
  1. bag of independent tasks with no intertask data dependencies; number of tasks to execute denoted by 𝜏
  2. number of machines 𝜇
- goal: minimize makespan
- operation mode: static, i.e., without taking runtime information into account; 𝜏 and 𝜇 are known beforehand; local optimization
- operational description: for each task 𝑡 in the set of tasks that are not yet mapped to a machine, for each machine 𝑚, calculate the estimated completion time of 𝑡 on 𝑚. Assign the task with the smallest completion time to the corresponding machine. Rinse and repeat.

See section 3.2. of referenced paper for other ± simple allocation policies.

[Blythe et al. (2005)](https://doi.org/10.1109/CCGRID.2005.1558639) adapt the algorithm for data-dependent tasks. They also present a version that looks at the completion time of the whole workflow rather than single tasks (Greedy randomized adaptive search).

### Titan
[GridFlow: Workflow Management for Grid Computing](https://doi.org/10.1109/CCGRID.2003.1199369)

A "global" algorithm takes a sub-workflow whose pre-sub-workflows (i.e., sub-workflows it depends on) has already been scheduled. A start time for this sub-workflow is set and handed over to a "local" algorithm that finds a machine that can finish this sub-workflow at the earliest time. The local algorithm deals with conflicts etc. and calculates the end time of the sub-workflow and assigns it to a machine. The end time is the start time of dependent sub-workflows.

### SCS
[Auto-scaling to minimize cost and meet application deadlines in cloud workflows](https://doi.org/10.1145/2063384.2063449)

Given a workflow and a soft deadline for each job, calculates a scheduling plan that minimizes the costs while still trying to meet all deadlines. One strategy to reduce the costs is, for example, to assign IO-intensive tasks to high-memory machines and compute-intensive tasks to high-CPU machines.

### IaaS Cloud Partial Critical Paths
[Deadline-constrained workflow scheduling algorithms for Infrastructure as a Service Clouds](https://doi.org/10.1016/j.future.2012.05.004)

Minimizes total execution cost of a workflow while satisfying a user-defined deadline.

### NN-DNSGA-II
[Neural network based multi-objective evolutionary algorithm for dynamic workflow scheduling in cloud computing](https://doi.org/10.1016/j.future.2019.08.012)

Evolutionary algorithm, not relevant for our project.

### Ebadifard et Babamir
[Scheduling scientific workflows on virtual machines using a Pareto and hypervolume based black hole optimization algorithm](https://doi.org/10.1007/s11227-020-03183-4)

"Evolutionary multiobjective algorithm" which seems very complex to implement.
[Flexible Container-Based Computing Platform on Cloud for Scientific Workflows](https://doi.org/10.1109/ICCCRI.2016.17)

### COMSE
[Flexible Container-Based Computing Platform on Cloud for Scientific Workflows](https://doi.org/10.1109/ICCCRI.2016.17)

Paper not relevant

### GRP-HEFT
[GRP-HEFT: A Budget-Constrained Resource Provisioning Scheme for Workflow Scheduling in IaaS Clouds](https://doi.org/10.1109/TPDS.2019.2961098)

Interesting approach, optimizing within a given budget. Nice paper. Will summarize soon.

## Schedulers
- [Google Omega](https://dl.acm.org/doi/abs/10.1145/2465351.2465386?casa_token=cuFZB77nUGgAAAAA:_y3orotGP7qPC-fCX-Up17I3Wrk3AX0LiRs-wURFFF5BwAk_jLOU1mfMYovCZZmQobxxlQFoa26i7g)
- HTCondor
- [Firmament](https://www.usenix.org/conference/osdi16/technical-sessions/presentation/gog)
- [OurGrid](https://link.springer.com/chapter/10.1007/10968987_4)
- [Flux](https://www.sciencedirect.com/science/article/pii/S0167739X19317169?casa_token=rq2dg1yj46UAAAAA:e7qlSWw2Oprldep00T7Yh1ZXXIpYExFF_Zb9CBkaOVDgJBdfbUP2Kugh3akQKFprFRr0Lvcb8-E)
- PUNCH
- CCS
- Moab/Torque
- KOALA-C