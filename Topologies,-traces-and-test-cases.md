# Topologies
1. Intel CPUs
 `private fun createHomogenousHostSpec2(uid: Int): HostSpec {`
        `// Machine model based on: https://www.spec.org/power_ssj2008/results/res2019q3/power_ssj2008-20190520-00966.html`
        `val node = ProcessingNode("Intel", "am64", "Xeon Platinum 8280L", 56)`
        `val cpus = List(node.coreCount) { ProcessingUnit(node, it, 2700.0) }`
        `val memory = List(12) { MemoryUnit("Samsung", "Unknown", 3200.0, 16_000) }`

        `val machineModel = MachineModel(cpus, memory)`

        `return HostSpec(`
            `UUID(0, uid.toLong()),`
            `"host-$uid",`
            `emptyMap(),`
            `machineModel,`
            `SimplePowerDriver(LinearPowerModel(250.0, 50.0)),`
            `SimSpaceSharedHypervisorProvider()`
        `)`
    `}`

2. AMD CPUs 
`private fun createHomogenousHostSpec(uid: Int): HostSpec {`
        `// Machine model based on: https://www.spec.org/power_ssj2008/results/res2020q1/power_ssj2008-20191125-01012.html`
        `val node = ProcessingNode("AMD", "am64", "EPYC 7742", 64)`
        `val cpus = List(node.coreCount) { ProcessingUnit(node, it, 2450.0) }`
        `val memory = List(16) { MemoryUnit("Samsung", "Unknown", 3200.0, 16_000) }`

        `val machineModel = MachineModel(cpus, memory)`

        `return HostSpec(`
            `UUID(0, uid.toLong()),`
            `"host-$uid",`
            `emptyMap(),`
            `machineModel,`
            `SimplePowerDriver(LinearPowerModel(250.0, 50.0)),`
            `SimSpaceSharedHypervisorProvider()`
        `)`
    `}`
### To create heterogenous machines i simply did 

       ` repeat(HOST_COUNT/2) { computeHelper.registerHost(createHomogenousHostSpec(it)) }`
        `repeat(HOST_COUNT/2) { computeHelper.registerHost(createHomogenousHostSpec2(it)) }`

# Traces
1. https://wta.atlarge-research.com/spec_trace-2.html ,  huge workload of workflows, should poll metrics every ~10 - 15 mins
2. https://wta.atlarge-research.com/askalon-new_ee17.html , medium workload of workflows, should poll metrics every ~20 - 30 sec
3. https://wta.atlarge-research.com/askalon-new_ee10.html , small workload of workflows, should poll metrics every ~ 10 sec

# Test cases
I replicated testCase method within the WorkflowServiceTest and changed the following for the subsequent tests:
* Host_Count from 4 to 8 for homogenous test and heterogenous test
* Homogeneity and Heterogeneity for each test
* Metric csv file name to follow this template: metrics-homo/hetero-(un)scaled


Please look at MaxMin's last commit and / or contact me
https://github.com/CloudScheduling/opendc/commit/2860e1bdd78a4dd2b57feb84eeffc0e61c56a72c
