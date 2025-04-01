# How to contribute?

Each reported benchmark must include a detailed description of the way the problem is modeled, of the used solver, and the hardware resources and software components.
In the submission table, we ask for submitted benchmark solutions to be described by a problem identifier, the number of MIP model vertices, and MIP model density.
In addition, it should provide details on the used solver: It needs to be stated whether the solver is deterministic or probabilistic, which will influence the solution reporting.
Further, it must describe the corresponding runtimes on different hardware platforms. 
One must describe what pre-solver (if any) was used. 
Besides the original problem, one should also report on the problem that remains after applying the pre-solver. This includes but is not limited to the number of remaining variables, the number of constraints, and the density.
For a non-deterministic pre-solver, one should report the result of the run that led to the best-found solution.
Since not every detail can be given in a compact form, e.g., what error mitigation has been used as part of a quantum algorithm, the submitter should also provide a reference to a paper or repository where all details are given. 
More specifically, the reference must further give additional information that are necessary to ensure reproducability of the results, such as hardware specifics and used software (version). This includes GPU memory size, used CPU nodes, used QPU processors and number of qubits, etc.

## Benchmark Reporting Sheet

| Problem  | n | d | Submitter | Date | Deterministic / Probabilistic | Solver | Best Found Objective Value | Best Found Solution |  Lower Bound / Optimality Gap | Number of Runs | Number of Feasible Runs | Number of Successful Runs | Overall Runtime | CPU Runtime | GPU Runtime | Other HW Runtime | QPU Runtime | Pre-Processing Time | Pre-Solve Time| Size after Pre-Solve | Post-Processing Time | Reference |
| -------- | ------- | -------- | ------- | ------- | -------- | ------- | ------- |-------- | ------- | -------- | -------- | -------- | ------- | ------- | ------- | ------- | -------- | ------- | ------- | ------- | ------- | ------- | 

Problem: Problem identifier
n: Number of variables in MIP formulation
d: Density of constraint matrix in MIP formulation
Submitter: Name(s) of submitter(s)
Date: Date of submission.
Deterministic / Probabilistic: Indicate whether the considered algorithm is determinstic or probabilistic.
Solver: What solver was used?
Best Found Objective Value:	The best found objective value by the algorithm.
Best Found Solution: Reference to the solution achieving the best found objective value.
Lower Bound / Optimality Gap: Indicate whether the algorithm could provide a lower bound and the resulting optimality gap for the found solution (takes values in [0, 1], or N/A).
Number of Runs: How often has the experiment been repeated? (for probabilistic algorithms, otherwise = 1)
Number of Feasible Runs: In case of constrained problems, how often has a feasible solution been found during the individual runs?
Number of Successful Runs:	How often was a trial successful such that algorithm led to a feasible solutions with objective values <= (1+eps)*best_found for minimization and >= (1-eps)*best_found for maximization of the best found solution?

[ all runtimes should be reported as arithmetic means over the performed trials ]

Overall Runtime: Arithmetic mean of the individual total runtimes of the performed trials (without queuing)
CPU Runtime: What is the time run on CPUs (across all in case of multiple)
GPU Runtime: What is the time run on GPUs (across all in case of multiple)
Other Runtime: What is the time run on other special purpose processing units such as FPGAs, TPUs, etc.? (across all in case of multiple)
QPU Runtime: What is the time run on QPUs--definition see accompanying paper.
Pre-Processing Time:How long did pre-processing take? (e.g. loading, circuit compilation…)
Pre-Solve Time:	How long did pre-solve take?
Size after Pre-Solve: How much of the original problem was left after pre-solving?
Post-Processing Time: How long did post-processing take? 

Reference: Reference to a paper / repository with more details--including what hardware and software (versions) were used.


