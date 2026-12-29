# Neurons

Personal study notes and computational implementations for learning neural networks from biological neuron dynamics to mathematical models and algorithms.

The learning path follows the public **Neural Networks** lectures listed by the University of Waterloo. This repository grows as each topic is studied; it does not claim to contain the whole course.

## Study modules

| Module | Focus | Materials |
|---|---|---|
| 01 — Hodgkin–Huxley | Biological neurons, membrane potential, action potentials, voltage-gated channels, nonlinear ODEs, and Forward Euler simulation | [Theory and results](01-hodgkin-huxley/README.md) · [Notebook](01-hodgkin-huxley/Hodgkin_Huxley_Documented.ipynb) |

## Run the notebook

Install the dependencies in a Python environment:

```bash
pip install -r requirements.txt
jupyter notebook
```

Open the notebook for a module and run its cells in order. The first module includes saved plots and an explanation of its numerical results.

## Course resources

- [Neural Networks course overview — University of Waterloo](https://jorchard.github.io/cs479.github.io/)
- [Lecture videos](https://jorchard.github.io/cs479.github.io/lectures.html)
- [First lecture: Hodgkin–Huxley Neuron Model](https://youtu.be/uBHW5Rs7qsA)

Study documentation maintained by **Maram Alhajri**. Course materials and adapted examples remain attributed to their respective authors. Verify the course source's redistribution terms before publishing adapted code publicly.
