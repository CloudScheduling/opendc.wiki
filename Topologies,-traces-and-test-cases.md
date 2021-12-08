# Topologies
1. Intel CPUs - Machine model based on: https://www.spec.org/power_ssj2008/results/res2019q3/power_ssj2008-20190520-00966.html

2. AMD CPUs 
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
