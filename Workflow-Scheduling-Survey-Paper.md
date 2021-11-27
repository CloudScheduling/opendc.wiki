_A survey of domains in workflow scheduling in computing infrastructures: Community and keyword analysis, emerging trends, and taxonomies_

This paper focuses on workflows as workloads, i.e., it does not investigate other possible workloads like bag-of-tasks.

The area of workflow scheduling can be split into four subcategories:
1. Workflow formalism: how to describe workflows formally, e.g. as DAG or Petri net, or using a description language
2. Workflow allocation: assigning work to available resources, considering QoS constraints and optimizing for scheduling targets like resource utilization or power consumption
3. Resource Provisioning: making resources available to a tenant after they have been allocated
4. Applications and Services: concerned with services, environments, and resources offered by cloud providers

> Workflow allocation is the process of placing the workflows onto available resources in such a way that the scheduling targets are met (see Section 5.2) while not violating any constraint. To achieve this, a workflow scheduler needs to take into consideration both global and/or local constraints and focus on a single ormultiple criteria (see Section 5.3).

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

### Summaries

![Overview of selected allocation policies](https://user-images.githubusercontent.com/12916585/141691417-e899dfc2-2278-4d16-96f5-cf3ab6ac12b1.png)

<details>
  <summary>Some algorithms and their applications</summary>
  <p>From "Workflow Scheduling Algorithms for Grid Computing"</p>
  <img src="https://user-images.githubusercontent.com/12916585/143677298-5ecc7ccf-72e7-4648-abf4-c76546b930eb.png" alt="Overview of Best-Effort Scheduling Algorithms">
</details>

<details>
  <summary>Another overview of scheduling algorithms</summary>
  <p>From "A taxonomy and survey on scheduling algorithms for scientific workflows in IaaS cloud computing environments"</p>
  <img src="https://user-images.githubusercontent.com/12916585/143677429-03d538a4-66a3-4e7a-9e3f-18a604432fc8.png" alt="Algorithm classification for the scheduling model">
</details>

### Min-Min
[A Comparison of Eleven Static Heuristics for Mapping a Class of Independent Tasks onto Heterogeneous Distributed Computing Systems](https://doi.org/10.1006/jpdc.2000.1714)

- input:
  1. bag of independent tasks with no intertask data dependencies; number of tasks to execute denoted by 𝜏
  2. number of machines 𝜇
- goal: minimize makespan
- operation mode: static, i.e., without taking runtime information into account; 𝜏 and 𝜇 are known beforehand; local optimization
- operational description: for each task 𝑡 in the set of tasks that are not yet mapped to a machine, for each machine 𝑚, calculate the estimated completion time of 𝑡 on 𝑚. Assign the task with the smallest completion time to the corresponding machine. The completion time is the sum of the start time of a task on a certain machine plus its execution time on this very machine. Rinse and repeat.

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

### COMSE
[Flexible Container-Based Computing Platform on Cloud for Scientific Workflows](https://doi.org/10.1109/ICCCRI.2016.17)

Paper not relevant

### Modified HEFT
[GRP-HEFT: A Budget-Constrained Resource Provisioning Scheme for Workflow Scheduling in IaaS Clouds](https://doi.org/10.1109/TPDS.2019.2961098)

Interesting approach, optimizing within a given budget. Nice paper. But: The assumption is that costs are calculated per hour. Therefore, in their model, adding a task to a host while still keeping the running time below 1 hour does not increase the total costs.
Approach:
1. rank tasks using the upward-rank metric, which means that tasks with more dependent tasks are executed earlier
2. try to schedule these tasks in an order so that the total running time per host instance is a multiple of 1 hour.

But we can consider [HEFT](https://doi.org/10.1109/71.993206), which also ranks the tasks using their upward rank, but does not try to fill the 1-hour timeslots. Instead, it searches for the earliest idle time slot on a processor, beginning at the time the predecessor of the tasks to be scheduled finished.

### Multi-Objective HEFT
[MOHEFT: A Multi-Objective List-based Methodfor Workflow Scheduling](https://doi.org/10.1109/CloudCom.2012.6427573)

- Pareto-based list scheduling heuristic that provides the user with a set of tradeoff optimal solutions from where the one that better suits the user requirements can be manually selected
- That is, a set of solutions is calculated where one is not necessarily better than the other. For example, solution 1 offers better performance, but solution 2 lower costs.
- The preferred solution has to be chosen manually. The question is how we would do this in OpenDC.

### MOWO (Multi-objective Workflow Offloading)
[Multi-objective scheduling of extreme data scientific workflows in Fog](https://doi.org/10.1016/j.future.2019.12.054)

Proposes MOWO (Multi-Objective Workflow Optimization), an algorithm based on NSGA-II (Non-dominated
Sorting Genetic Algorithm II) meta-heuristic, to
solve this problem. NSGA-II is an evolutionary multi-objective optimization algorithm that searches for
Pareto-optimal solutions by promoting the principle of elitism.

This work focuses on scientific workflows like the real-world scientific and biomedical workflow structures with randomly generated characteristics.
The evaluation employs Monte-Carlo simulations.

- Not much relevant for us as it looks extremely complicated, and emphasises that a task 
can be executed either on an end device or offloaded to a Cloud/Fog node.

### Genez et Al
[Time-discretization for speeding-up scheduling of deadline-constrained workflows in clouds](https://dx.doi.org/10.1016/j.future.2017.07.061)

- Applicable to scientific workflows such as astronomy, seismology, bioinformatics and physics.
In general, these applications are cpu- and storage-demanding.
- The ILP-based scheduler considered in this paper is able to produce quickly (in a matter of seconds) low-cost schedules for
small workflow applications, such as DAG with less than approximately 30 nodes and 60 edges as shown in our previous
work.
- Information about the DAG, target execution system, and dead-
  line value are the data furnished as input data to the ILP-based
  scheduler to produce schedules.
- To produce a schedule for a
  workflow, the scheduler uses the time variable to calculate the
  estimated start and finish time of each task execution to satisfy the
  execution order of those tasks that have data dependencies among them
- Doesn't look worthy, as it has sub-optimal and dependent selections!

### NearDeadline (Interesting)!
[Online Multi-User Workflow Scheduling Algorithm for Fairness and Energy Optimization](https://doi.org/10.1109/CCGrid49817.2020.00-36)

The IC-PCPD2 algorithm (Iaas Cloud Partial Critical Path with Deadlines Distribution) uses
the cheapest resources in priority while trying to respect the deadline of the scientific workflow.

Three definitions are used: (1) the workload is the set of all submitted workflows; 
(2) an expected schedule is generated by the scheduling algorithm and contains all the tasks,
files and VMs running or expected to run in the future; 
(3) a configuration, generated from a schedule, contains only the tasks, files and VMs
that are currently running or need to be launched or sent immediately.

- When a new workflow is submitted
  to the platform, the algorithm first computes its rank based on
  its deadline and its estimated execution time computed from
  its critical path (i.e., set of tasks responsible for its overall
  execution time).
- After computing the rank of each submitted workflow (if
  multiple workflows are submitted at the same time), the
  NEAR DEADLINE algorithm sorts them by increasing rank, and
  schedule them one by one.
- the scheduling of a workflow is made in two different phases, the
  first one tries to schedule each task of the workflow, as near
  as possible to their respective deadline. This first scheduling is
  the function SCHEDULE WORKFLOW_ND. In the second phase,
  if this schedule fails, the workflow moves in panic mode and
  will be scheduled in best effort.

### Barika et al
[Cost effective stream workflow scheduling to handle application structural changes](https://doi.org/10.1016/j.future.2020.05.036)

- Focuses on rescheduling **stream** workflow applications in cloud infrastructures
  to respond to different dynamic forms that occur at runtime.
- propose a pluggable dynamic scheduling technique that supports runtime changes
  of in-progress stream workflows.
- Looks not much relevant, given the scope of the project

### SERAS (Is very complex)!
[A smart energy and reliability aware scheduling algorithm for workflow execution in DVFS-enabled cloud environment](https://doi.org/10.1016/j.future.2020.05.040)

Wu et al. scheduled dependent tasks in the cloud environment using DVFS 
(Dynamic Voltage Frequency Scaling) and considered the
errors to meet the reliability requirements.

In this paper, the proposed algorithm (SERAS) achieves the reliability requirements, 
through the use of check-pointing with rollback recovery criterion along with preserving
the energy consumption.

- Initial scheduling phase algorithm: The initial scheduling phase prepares for the deadline
partition phase. It computes and fills the lookup table, which contains the worst execution time for each task at any v m from
  that type on each frequency level
- Deadline partition phase algorithm: The deadline partition phase, reformulates the start time and
  finish time for task τ r and named them the Earliest Start Time
  EST (τ r ) and the Latest Finish Time LFT (τ r )
- Smart DVFS virtual machine selection phase algorithm: After dividing the target deadline fairly across the tasks in the
  previous phase, tasks are ordered in ascending order according to
  their deadline d (τ r ), to guarantee the correct execution of tasks.
  The smart DVFS virtual machine selection phase aims to
  smartly assign tasks to the best vm, which finishes the execution
  of task early and consumes less energy.

### CLOSURE - CLoud scientific wOrkflow SchedUling algoRithm based on attack-defensE game model
[A cloud scientific workflow scheduling algorithm based on attack–defense game model](https://doi.org/10.1016/j.future.2019.11.003)

- Resource provisioning based on attack-defense game model
  In the attack-defense environment for cloud-based scientific workflows, the relationship
  between the attacker and defender is non-cooperative. In the process of attack and defense, the
  attacker and defender will not inform the opponent of the decision information in advance. The
  purpose of the attackers is trying to intrude as many VMs as possible to get the most benefits, while
  defenders try to minimize the affected VMs, which can be modeled as the attack-defense game
  model for scientific workflows (ADGSW)
- Based on ADGSW, we can get the probability distribution of the optimal mixed defense
  strategies, then, RPADG uses the probability to select a series of defense strategies. To prevent the
  attacker from obtaining the information about defense strategies, RPADG switches the defense
  strategies by recycling and re-deploying a part of VMs.
- RPADG will randomly recycle
  some VMs during the workflow execution, so the task—VM mapping algorithm is necessary to be
  self-adjusting in time. Therefore, DHEFT is proposed as a dynamic HEFT algorithm, which will
  adjust the task scheduling strategy when resources changing.
- Interesting, but looks challenging

### Qureshi
[Profile-based power-aware workflow scheduling framework for energy-efficient data centers](https://doi.org/10.1016/j.future.2018.11.010)

The scheduling process in this work considers an important issue, i.e. to rank the tasks
based on certain criterion. We consider two criterions for ranking
the tasks, (i) earliest finishing time of a task, (ii) Lowest Price of
tasks available in the scheduling queue.

- Algorithm 1 lists the process for a workflow arrival in the framework. It analyzes
  every task considering its expected completion time and Price
  which is available in the AP (application profile). The TaskList queue is updated with all
  tasks processed in a workflow and is passed on to the scheduler.
- Once a TaskList queue is completed, the scheduler is called. The VMs, tasks
  and PMs map m k is initialized for workflow w k . For each task
  processed by the controller, the tasks’ time and prices is available in
  the TaskList. The scheduler computes the price of assigning a task
  to a VM based on availability of VMs. Based on the two-criterion
  mentioned earlier (see i and ii in the beginning), an appropriate VM is selected with minimal
  expected runtime and lowest Price and added to the VM map m k .
  This process continues for all tasks in the TaskList. Once a mapping
  is produced, the tasks are removed from the TaskList. The scheduler
  also computes the cost of executing the VM in PMs.

### FDHEFT
[Minimizing cost and makespan for workflow scheduling in cloud using fuzzy dominance sort based HEFT](https://doi.org/10.1016/j.future.2018.10.046)

To reduce the time complexity of MOHEFT (multi-objective) and obtain the trade-
off solutions with better quality, the authors design a fuzzy dominance
sort based heterogeneous earliest-finish-time algorithm named
FDHEFT that incorporates a fuzzy dominance sort based mecha-
nism to determine the best compromised solutions.

A new measure called fuzzy dominance which correlates more directly with the crisp 
definition of dominance and has been shown to produce a quick convergence,
is proposed to solve the defect having drawback of not providing
a complete framework for easy implementation of new methods.

-- ***So complicated, and out of my bounds***!

### WSADF
[Workflow scheduling applying adaptable and dynamic fragmentation (WSADF) based on runtime conditions in cloud computing](https://doi.org/10.1016/j.future.2018.07.041)

WSADF framework comprises a fragmentation algorithm, a scheduling algorithm, a fragment repository, and a scheduler.
The input of fragmentation algorithm is a workflow and its output is the fragments generated from the
workflow. Fragment repository is a repository for storing workflow
and its’ fragments. The next phase is the scheduling algorithm that
takes tasks from the fragment repository and schedule them. Based
on the least bandwidth usage cost, the scheduler allocates virtual
machines to each fragment. The fragments are then executed.
There is also another repository for the runtime data.

- After examining runtime conditions, the workflow is fragmented in terms
of the number of virtual machines. The resulting value (cluster)
denotes the number of tasks, which can be placed in one fragment. 

- Afterwards, by examining the cluster>0 condition, a task is
selected to be placed in one fragment. When this cycle is over, each
generated fragment is sent to the scheduler to receive a resource
to be executed. This cycle continues as long as there are tasks for
fragmentation in the workflow. 

- At the end of the execution, a list of scheduled and executed tasks is printed. After receiving a fragment,
the scheduler selects one virtual machine from the list of virtual
machines and allocates it to the fragment. Then, it checks whether
another (free) resource with less cost is available on the list. If there
is a resource with less cost, the current resource is replaced with
the new one. Otherwise, the task will continue using the current
resource.

-> Idea sounds good, but fragmentation section seems complicated!

### Stavrinides et al.
[An energy-efficient, QoS-aware and cost-effective scheduling approach for real-time workflow applications in cloud computing systems utilizing DVFS and approximate computations](https://doi.org/10.1016/j.future.2019.02.019)

In order to schedule the ready tasks waiting in the queue of the
central scheduler, a heuristic is employed, which consists of two
phases: (a) a task selection phase and (b) a VM selection phase.

- Task selection phase: Tasks are prioritized according to their job’s deadline. 
The task that belongs to the job with the earliest deadline, is selected first
  by the scheduler. Consequently, tasks are prioritized according to
  the Earliest Deadline First (EDF) policy. In case two or more ready
  tasks have the same priority, the task with the largest average
  computational cost is selected first.
- VM selection phase: Once a task is selected by the scheduler, it is allocated to the VM
  that can provide it with the earliest estimated finish time EFT . The
  EFT of a ready task n i on a VM v m k is given by:
  EFT (n i , v m k ) = max { t data (n i , v m k ) , t idle (n i , v m k ) } + Comp(n i , v m k )
  where t data (n i , v m k ) is the time at which all input data of task n i will
  be available on VM v m k , 
 whereas t idle (n i , v m k ) is the time at which
  v m k will be able to execute task n i, 
 and Comp(n i , v m k ) is w i / f j, where each task n i has a weight w i and f j is the operating frequency of VM v m j.
  In order to calculate the term t idle (n i , v m k ), we first determine
  the position that task n i would be placed in the queue of VM
  v m k . This position is determined by taking into account the task’s
  priority and by utilizing possible schedule gaps, using DVFS and
  approximate computations.

-> Again, interesting paper, but looks complicated!

### BDAS
[Budget and Deadline Aware e-Science Workflow Scheduling in Clouds](https://doi.org/10.1109/TPDS.2018.2849396)

In this article, the authors introduce a new heuristic scheduling algorithm, 
Budget Deadline Aware Scheduling (BDAS),
that addresses eScience workflow scheduling under budget and deadline constraints in 
Infrastructure as a Service (IaaS) clouds.

-> Unable to access the paper!

### MOGA (Multi-Objective Genetic Algorithm)
[Multi-objective approach of energy efficient workflow scheduling in cloud environments](https://doi.org/10.1002/cpe.4949)

The authors proposed a new Multi-Objective Genetic Algorithm(MOGA) for workflow scheduling
in a cloud environment. MOGA considered the conflicting interest of the cloud stakeholders
for optimization and provided a solution, which not only minimizes the makespan under the 
budget and deadline constraints but also provided an energy efficient solution using the 
dynamic voltage frequency scaling.

-> Related to genetic algorithm, which is complex!

### PSFS (Pareto-efficient Stepwise Frequency Selection Algorithm), CSFS-H (Cost-based Stepwise Frequency Selection from Heterogeneous Resources)
[A Pareto-based approach for CPU provisioning of scientific workflows on clouds](https://doi.org/10.1016/j.future.2018.12.004)

The authors propose an algorithm to select CPU frequency combinations for the execution of a scientific workflow on a predefined number of cloud
resources identifying Pareto-efficient solutions with different cost and execution
time trade-offs.

The algorithm initially builds workflow execution schedules on
the given number of resources for all different combinations of a small set of
CPU frequencies (the size of this set will affect the efficiency of the algorithm) to
compute an initial set of Pareto-efficient (non-dominated) solutions.

Then, an attempt is made to improve the non-dominated solutions using the Cost-based Step-
wise Frequency Selection from Heterogeneous Resources (CSFS-H) algorithm to
check if better solutions can be achieved by lowering the CPU frequencies of selected resources.

-> Seems too low level, talking about CPU frequencies. Not sure if we can even reproduce this!!

### DNCPSO
[A novel directional and non-local-convergent particle swarm optimization based workflow scheduling in cloud–edge environment](https://doi.org/10.1016/j.future.2019.03.005)

the original PSO (particle swarm optimization) algorithm cannot obtain an optimal solution for the reasons of random search
process and is easily convergent to local extremum. Then this directional and non-local-convergent particle swarm optimization
(DNCPSO) algorithm will be proposed to make up for the short-
comings of PSO.

-> Related to mutation functions, and evolutionary computing. Way too complex to implement!

### Wu et al.
[An integrated algorithm for multi-agent fault-tolerant scheduling based on MOEA](https://doi.org/10.1016/j.future.2018.11.001)

The main contributions of this paper are as follows:

(1) A novel intrinsic plasticity inspired workflow rescheduling
execution model is proposed to deal with the failed tasks efficiently.

(2) An improved environmental selection method based on the
combination of the reference point and the knee point is proposed
to accelerate convergence and promote diversity.

(3) An integrated scheme that combines the scheduling algorithm and the rescheduling algorithm is designed, which shows
excellent performance in HV (hypervolume) and IGD (inverted generational distance).

-> Based on evolutionary algorithm, and amongst the most complex ones!!!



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