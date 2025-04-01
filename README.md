# QBench

## Description
10 classes of challenging problems for classical digital computers

## Problem classes

- [01 Market Split                  ](01-marketsplit)   (multi-dimensional Subset-sum)
- [02 LABS                          ](02-labs)          (Low Autocorrelation Binary Sequences)
- [03 Minimum Birkhoff Decomposition](03-birkhoff)
- [04 Steiner Tree Packing in Graphs](04-steiner)       (VLSI Design/Wire Routing)
- [05 Sports Tournament Scheduling  ](05-sports)
- [06 Portfolio Optimization        ](06-portfolio)     with multiple periods, transaction costs and short selling
- [07 Stable Set                    ](07-stableset)     (Unweighted Maximum Independent Set (MIS))
- [08 Network Design                ](08-network)
- [09 Routing of Vehicles           ](09-routing)       (VRP: TSP + Time Window + Knapsack)
- [10 Topology Design               ](10-topology)      (Graph Golf, Node-Degree-Diameter Problem)

## Structure
In this repository every problem class has its own folder.
The content for each problem class is structured via the following sub-folders.

- `info`        holds relevant information about the problem class such as papers.
- `instances`   holds various problem instances for the respective problem class.
                The format in which the instances are given depend on the problem class.
- `misc`        holds miscallenous files and scripts.
- `models`      holds model descriptions for problem instances given in the `instances` folder.
- `solutions`   holds solutions for problem instances given in the `instances` folder.

## Authors and acknowledgment

Many  people participated in putting together this collection

Thorsten Koch <koch@zib.de>
Christa Zoufal <OUF@zurich.ibm.com>
Stefan Wörner <WOR@zurich.ibm.com>
David Van Bulck <david.vanbulck@ugent.be>
Victor Valls <victor.valls@ibm.com>
Chen Ying <matcheny@nus.edu.sg>
Maximilian Schicker <schicker@zib.de>
Fabian Rivetta <rivetta@zib.de>
Paul Meinhold <meinhold@zib.de>

## License
tbd

## Project status
Status building up

## Best-practice for metric reporting
tbd

## Best-practice for hardware implementation 
A collection of guidelines to run quantum optimization algorithms with Qiskit on hardware that is based on superconducting qubits can be found [here](https://github.com/qiskit-community/qopt-best-practices).
