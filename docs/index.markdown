---
layout: spec
latex: true
---

# Lab 2: Intro to Qiskit - Qubits

Submit to Autograder by 11:55 pm Thu 1/29

[Starter Code](https://eecs479.github.io/lab-2/starter_code.zip)

[Qiskit Tutorials](https://docs.quantum.ibm.com/)

For this assignment, implement the provided functions in `lab_2.py`. Your code must pass all tests listed in `test.py`.

The autograder will confirm your score for the listed test cases, and there are no hidden test cases.

Once completed, we recommend running your code in a Jupyter notebook to try out Qiskit's visualization tools.

## Estimating Qubit Component Values

As discussed in lecture, a single qubit can be represented as a coordinate on the surface of a sphere.

![Placeholder: state examples and XYZ component table](assets/images/image1.png)

For example, the following states correspond to these Bloch vectors:

- \(\lvert 0 \rangle \rightarrow [0,0,1]\)
- \(\lvert + \rangle = \frac{\lvert 0 \rangle + \lvert 1 \rangle}{\sqrt{2}} \rightarrow [1,0,0]\)
- \(\lvert r \rangle = \frac{\lvert 0 \rangle + i\lvert 1 \rangle}{\sqrt{2}} \rightarrow [0,1,0]\)

![Placeholder: Bloch sphere diagram](assets/images/image2.png)

If we are provided a qubit in an unknown state, can we infer the \(X\), \(Y\), \(Z\) coordinates by performing one measurement? Unfortunately not. Quantum measurements are inherently probabilistic, and a single measurement does not provide enough information about the full probability distribution.

Also, the first measurement collapses the qubit into either \(\lvert 0 \rangle\) or \(\lvert 1 \rangle\), so repeated measurements on that same qubit do not recover the original amplitudes.

However, if we can reliably receive multiple identical copies of a single qubit, we can estimate the \(X\), \(Y\), and \(Z\) components by doing multiple transform-and-measure experiments.

The \(Z\) component is easiest because no operations are needed before measurement (standard computational-basis measurement is along \(Z\)).

You can estimate:

\[
Z = \Pr(0) - \Pr(1)
\]

where \(\Pr(A)\) denotes the probability of measuring outcome \(A\).

The \(X\) and \(Y\) components are estimated similarly, but require gate operations first to rotate the desired axis onto \(Z\) before measurement:

- For \(X\): apply the operation that maps \(\lvert + \rangle\) to \(\lvert 0 \rangle\), then measure.
- For \(Y\): apply gate(s) that map \(\frac{\lvert 0 \rangle + i\lvert 1 \rangle}{\sqrt{2}}\) to \(\lvert 0 \rangle\), then measure.

Implement this in the provided starter code and verify against `test.py`.

## Running Your Code in a Notebook

Qiskit provides visualization tools that are helpful for inspecting circuit behavior. These tools work best in a notebook application such as Jupyter.

Install dependencies:

```bash
pip install qiskit==2.3.0 qiskit-ibm-runtime
pip install jupyter
jupyter notebook --no-browser --ip=0.0.0.0
```

This starts a notebook server and prints a URL like:

`http://127.0.0.1:8888/tree?token=...`

Open it in a browser, create a Python notebook, and run your code. Then try:

```python
from qiskit import QuantumCircuit
from qiskit.visualization import plot_bloch_vector
import math

qc = QuantumCircuit(1, 1)
qc.initialize([math.sqrt(.4), 1j*math.sqrt(.6)])
bloch_vector = get_comps(qc)
plot_bloch_vector(bloch_vector)
```

When run correctly, you should see a Bloch sphere visualization.

![Placeholder: notebook Bloch-vector output example](assets/images/image3.png)

You do not need to submit anything for this notebook section, but we recommend it as a debugging/learning aid.
