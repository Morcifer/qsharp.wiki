Deconstructing Issue [#1185](https://github.com/microsoft/qsharp/issues/1185):

- [ ] [BasicGates](https://github.com/microsoft/QuantumKatas/blob/main/BasicGates): makes sense to split it, add tasks 1.1-1.7 to the end of the Single-Qubit Gates kata, 1.8-1.10 - to the end of the Multi-Qubit Systems kata, 2.1-2.6 - to Multi-Qubit Gates kata.
    - [x] Task 1.1. State flip: |0> to |1> and vice versa
    - [ ] Task 1.2. Basis change: |0> to |+> and |1> to |-> (and vice versa)
    - [ ] Task 1.3. Sign flip: |+> to |-> and vice versa.
    - [ ] Task 1.4. Amplitude change: |0> to cos /alpha |0> + sin /alpha |1>
    - [ ] Task 1.5. Phase flip
    - [ ] Task 1.6. Phase change
    - [ ] Task 1.7. Global phase change ℹ️ There's a `single_qubit_gates__global_phase_i`, but it should be preceded by this phrase change.
    - [ ] Task 1.8. Bell state change - 1
    - [ ] Task 1.9. Bell state change - 2
    - [ ] Task 1.10. Bell state change - 3
    - [ ] **Task 2.1. Two-qubit gate - 1**
    - [ ] **Task 2.2. Two-qubit gate - 2**
    - [ ] **Task 2.3. Two-qubit gate - 3**
    - [ ] **Task 2.4. Two-qubit gate - 4**
    - [x] Task 2.5. Toffoli gate
    - [x] Task 2.6. Fredkin gate


- [ ] [Superposition](https://github.com/microsoft/QuantumKatas/blob/main/Superposition): I started migration already, need to finish the rest of the tasks (note that the current infrastructure doesn’t support solutions without adjoint, so we'll hold off on those alternative solutions until I update that)
    - [x] Task 1.1. Plus state.
    - [x] Task 1.2. Minus State.
    - [x] Task 1.3. Superposition of all basis vectors on two qubits.
    - [x] Task 1.4. Superposition of basis vectors with phase flip.
    - [x] Task 1.5. Superposition of basis vectors with phases.
    - [x] Task 1.6. Bell state |\Phi +>
    - [x] Task 1.7. All Bell states.
    - [ ] ...

- [ ] [Measurements](https://github.com/microsoft/QuantumKatas/blob/main/Measurements): add as a standalone kata after Multi-Qubit Measurements, testing infra should be similar to that one. ⚠️ There already is a `katas/content/single_qubit_measurements` and `katas/content/multi_qubit_measurements`, and it's almost certain that they already cover a lot.

- [ ] BLOCKED? [DistinguishUnitaries](https://github.com/microsoft/QuantumKatas/blob/main/DistinguishUnitaries): add as a standalone kata after Measurements, needs its own infra but should be similar to existing Measurements

- [ ] BLOCKED [Teleportation](https://github.com/microsoft/QuantumKatas/blob/main/Teleportation): add after DistinguishUnitaries

- [ ] BLOCKED [SuperdenseCoding](https://github.com/microsoft/QuantumKatas/blob/main/SuperdenseCoding): add after Teleportation

- [ ] BLOCKED [MarkingOracles](https://github.com/microsoft/QuantumKatas/blob/main/MarkingOracles): add after existing Oracles kata, see issues https://github.com/microsoft/qsharp/issues/1156 and https://github.com/microsoft/qsharp/issues/1159 for potential extra tasks to be added