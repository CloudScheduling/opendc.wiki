Fabian provided an entry point to understand OpenDC: opendc-workflow/opendc-workflow-service/src/test/kotlin/org/opendc/workflow/service/WorkflowServiceTest.kt

# Highlevel: What are (some of) the classes doing?
- MeterProvider - class that captures metrics for us. Comes from [OpenTelemetry](https://opentelemetry.io/)
- [MachineModel](https://github.com/CloudScheduling/opendc/blob/master/opendc-simulator/opendc-simulator-compute/src/main/kotlin/org/opendc/simulator/compute/model/MachineModel.kt) - simple container for the specs of a physical or virtual machine (a computer)
   - contains CPUs, memory, networking and storage
- [ComputeServiceHelper](https://github.com/CloudScheduling/opendc/blob/master/opendc-compute/opendc-compute-workload/src/main/kotlin/org/opendc/compute/workload/ComputeServiceHelper.kt): allows to replaying a workload trace (says it helps to simulate VM-based workloads)
- [HostSpec](https://github.com/CloudScheduling/opendc/blob/master/opendc-compute/opendc-compute-workload/src/main/kotlin/org/opendc/compute/workload/topology/HostSpec.kt): a physical host that is associated with a machine
- [Job](https://github.com/CloudScheduling/opendc/blob/master/opendc-workflow/opendc-workflow-api/src/main/kotlin/org/opendc/workflow/api/Job.kt): consists of a set of tasks as well as an ID (and other things)
## Setup the environment
- create a scheduler ([here](https://github.com/CloudScheduling/opendc/blob/a921c9f847aabe72bdef42574d96f905d9fb2468/opendc-workflow/opendc-workflow-service/src/test/kotlin/org/opendc/workflow/service/WorkflowServiceTest.kt#L69)
- create four hosts with a single machine ([here](https://github.com/CloudScheduling/opendc/blob/a921c9f847aabe72bdef42574d96f905d9fb2468/opendc-workflow/opendc-workflow-service/src/test/kotlin/org/opendc/workflow/service/WorkflowServiceTest.kt#L75))
   - 32 cores and 128GB RAM per machine

## Configure WorkflowService (does the scheduling onto the machines)
- have a WorkFlowScheduler that holds several policies that include scheduling of jobs and tasks (not our kind of policies though, details can be found in the doc-String for the individual policies)
- [WorkflowServiceHelper](https://github.com/CloudScheduling/opendc/blob/master/opendc-workflow/opendc-workflow-workload/src/main/kotlin/org/opendc/workflow/workload/WorkflowServiceHelper.kt) allows replaying the trace, it gets therefore information about the clients, the clock and the scheduler

## Replay trace
- open from file ([here](https://github.com/CloudScheduling/opendc/blob/a921c9f847aabe72bdef42574d96f905d9fb2468/opendc-workflow/opendc-workflow-service/src/test/kotlin/org/opendc/workflow/service/WorkflowServiceTest.kt#L88))
- traces need to be converted into jobs ([here]())
- replay trace ([here]())
   - execution is a bit strange:
      - the workflowHelper executes a series of jobs (from the trace)
      - for each of the jobs [coroutines are created](https://github.com/CloudScheduling/opendc/blob/a921c9f847aabe72bdef42574d96f905d9fb2468/opendc-workflow/opendc-workflow-workload/src/main/kotlin/org/opendc/workflow/workload/WorkflowServiceHelper.kt#L114), that finally end up at the class [WorkflowServiceImpl](https://github.com/CloudScheduling/opendc/blob/master/opendc-workflow/opendc-workflow-service/src/main/kotlin/org/opendc/workflow/service/internal/WorkflowServiceImpl.kt)
      - in that class you find several stages of the reference architecture for the scheduler. The stage R5, that is where our policy comes into action, was pointed out by Fabian to be [here](https://github.com/CloudScheduling/opendc/blob/a921c9f847aabe72bdef42574d96f905d9fb2468/opendc-workflow/opendc-workflow-service/src/main/kotlin/org/opendc/workflow/service/internal/WorkflowServiceImpl.kt#L349)

# Where to add our policies?
[[/images/seqDiagram.png|ALT TEXT]]
- WorkflowServiceImpl (can distribute work) invokes a Server (server instance running on VM/physical machine)
   - "start" changes state of server to "provisioning" and requests a schedule from ComputeServiceImpl
- ComputeServiceImpl gets invoked after some time by TimerScheduler (can invoke execution of tasks in the future, basically like cron) (doSchedule)
- doSchedule then invokes the FilterScheduler to decide on which Host (VM/physical machine) the task shall run
   - FilterSchedule selects based on filters regarding Ram, CPU, Instances,...
   - filtered list is then weighted based on criteria like Ram, CPU,.... 

It seems like the _ComputeScheduler_ interface is responsible for selecting the right resources. Therefore, we probably need to either add filter to the _FilterScheduler_ or implement our own scheduler (which I highly doubt).

![Inkodo-27 11 2021_211309](https://user-images.githubusercontent.com/12916585/143722222-a656dccd-a600-4514-8414-0debf0a4077c.png)