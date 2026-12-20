# Victor Militaru

I graduated in Artificial Intelligence from the University of Pavia. My interests are applied mathematics, quantum information and scientific computing.

I like to derive a prediction from a mathematical model, then write an independent calculation to check it. In my thesis, that meant checking that each pair of distinct signals was orthogonal and that the receiver could recover every message.

## Selected work

### [Generalized Superdense Coding](https://github.com/Balalanca/Generalized-Superdense-Coding)

**Bachelor's thesis · 2026**

How does entanglement change communication capacity? I compared Bell pairs, qudits and multipartite GHZ states, accounting for transmission costs and circuit depth.

My post-thesis reconstruction spans eight NumPy and Qiskit notebooks. **All 214 ideal messages** decoded correctly, including all cases for qudit dimensions 2–6 and GHZ systems of 3–6 qubits. The IBM Fez results come from the original thesis. The raw counts were unavailable and the hardware runs were not repeated.

[Thesis PDF](https://github.com/Balalanca/Generalized-Superdense-Coding/blob/main/thesis/compiled.pdf) · [Reconstruction notes](https://github.com/Balalanca/Generalized-Superdense-Coding/blob/main/docs/thesis-map.md)

### [Cubical Dynamics](https://github.com/Balalanca/Cubical-Dynamics)

**Computational group theory, stochastic dynamics and combinatorial optimisation**

How many times must a fixed sequence of turns be repeated to restore a 3×3×3 cube? Using permutation cycles and integer partitions, I reproduced the exact distribution of all **73 element orders** in the cube group and verified it with a second counting method.

I studied convergence using 580,000 sampled move sequences and 40,000 separate random walks. Exhaustive searches yielded 146 shortest words across two move metrics. In the half-turn metric, order 1,260 takes five moves to reach. Order 11 takes ten.

[Technical report](https://github.com/Balalanca/Cubical-Dynamics/blob/main/report/cubical-dynamics.pdf) · [Shortest-word catalogue](https://github.com/Balalanca/Cubical-Dynamics/blob/main/results/witnesses.csv)

### [Stochastic Neural Dynamics](https://github.com/Balalanca/Stochastic-Neural-Dynamics)

Can similar firing rates conceal different spike timing? I numerically integrated a leaky integrate-and-fire model with threshold and reset, varying constant current, Gaussian noise and excitatory and inhibitory synaptic conductances.

In ten simulated trials, Poisson input and Gaussian current gave similar mean firing rates (37.6 and 36.6 Hz). Spike timing was more variable under Poisson input, with mean interspike interval coefficients of variation of **0.385 versus 0.087**.

[Analysis notebook](https://github.com/Balalanca/Stochastic-Neural-Dynamics/blob/main/analysis.ipynb) · [27 generated figures](https://github.com/Balalanca/Stochastic-Neural-Dynamics/tree/main/results/notebook)

### [Qudiv](https://github.com/Balalanca/Qudiv)

**A C++ library for higher-dimensional quantum circuit simulation · In development**

How should a gate act on one subsystem when the others have different dimensions? Qudiv supports mixed-dimensional registers, complex state vectors and local shift, phase and Fourier gates. Its tests check the action of these gates on basis states and superpositions.

## Mathematical interests

- **Quantum information and mathematical physics** — entanglement, orthogonal state bases and communication capacity
- **Abstract algebra and combinatorics** — finite groups, symmetry and exact enumeration
- **Probability and dynamical systems** — stochastic processes, numerical integration and the statistics of simulated trajectories

## Education

**Bachelor of Artificial Intelligence** · University of Pavia · 2026

[Generalized Superdense Coding in Higher-Dimensional and Multipartite Quantum Systems](https://github.com/Balalanca/Generalized-Superdense-Coding) · [PDF](https://github.com/Balalanca/Generalized-Superdense-Coding/blob/main/thesis/compiled.pdf)

## Scientific computing tools

- **Numerical modelling and analysis** — Python, NumPy, SciPy, pandas and Matplotlib
- **Simulation and implementation** — Qiskit and C++
- **Reproducible work** — Jupyter, LaTeX and Git

## Current work

I’m developing [Qudiv](https://github.com/Balalanca/Qudiv) to bring the higher-dimensional operators from my thesis into a reusable C++ simulator. Controlled addition, measurement sampling and a circuit interface are planned.
