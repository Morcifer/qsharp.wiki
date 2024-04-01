Deconstructing Issue [#1185](https://github.com/microsoft/qsharp/issues/1185):

[BasicGates](https://github.com/microsoft/QuantumKatas/blob/main/BasicGates): makes sense to split it, add tasks 1.1-1.7 to the end of the Single-Qubit Gates kata, 1.8-1.10 - to the end of the Multi-Qubit Systems kata, 2.1-2.6 - to Multi-Qubit Gates kata
[Superposition](https://github.com/microsoft/QuantumKatas/blob/main/Superposition): I started migration already, need to finish the rest of the tasks (note that the current infrastructure doesn’t support solutions without adjoint, so we'll hold off on those alternative solutions until I update that)
[Measurements](https://github.com/microsoft/QuantumKatas/blob/main/Measurements): add as a standalone kata after Multi-Qubit Measurements, testing infra should be similar to that one
[DistinguishUnitaries](https://github.com/microsoft/QuantumKatas/blob/main/DistinguishUnitaries): add as a standalone kata after Measurements, needs its own infra but should be similar to existing Measurements
[Teleportation](https://github.com/microsoft/QuantumKatas/blob/main/Teleportation): add after DistinguishUnitaries
[SuperdenseCoding](https://github.com/microsoft/QuantumKatas/blob/main/SuperdenseCoding): add after Teleportation
[MarkingOracles](https://github.com/microsoft/QuantumKatas/blob/main/MarkingOracles): add after existing Oracles kata, see issues https://github.com/microsoft/qsharp/issues/1156 and https://github.com/microsoft/qsharp/issues/1159 for potential extra tasks to be added