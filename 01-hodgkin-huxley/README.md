# Hodgkin–Huxley Neuron Model

**Course:** Neural Networks — University of Waterloo (CS 479/679 lecture index; CS 489 label in the supplied lecture notes)  
**Lecture:** [Hodgkin–Huxley Neuron Model](https://youtu.be/uBHW5Rs7qsA)  
**Study notes and implementation:** Maram Alhajri

This notebook follows the first lecture on biologically motivated neuron models. Its objective is to understand how a biological neuron produces electrical activity, then simulate the underlying membrane voltage and ionic channel dynamics as a system of coupled ordinary differential equations (ODEs).

The theory follows the handwritten notes and lecture screenshots. The implementation is the supplied study notebook adapted from the lecture's example, not a claim of original authorship of the lecture code.


## 1. Biological neurons

A neuron is a specialized cell that receives, integrates, and transmits signals. A typical neuron has three main structures:

- **Dendrites:** branched extensions that receive signals.
- **Soma (cell body):** integrates incoming activity and supports the cell.
- **Axon:** carries electrical activity away from the soma toward synaptic terminals, where signals can be conveyed to other cells.

The handwritten notes include a neuron drawing attributed to Santiago Ramón y Cajal, illustrating the dendritic branches, soma, and axon. Axons vary enormously in length; the lecture mentions an exceptional example of up to 50 m. That exact maximum was not independently established here and is not a typical human neuron length. The important point is that neurons can transmit signals over substantial distances.

```mermaid
flowchart LR
  A[Dendrites] --> B[Soma]
  B --> C[Axon]
  C --> D[Synaptic terminals]
```

## 2. Membrane potential and ion transport

Ions are atoms or molecules with a net electrical charge because the number of electrons differs from the number of protons. Sodium ($\mathrm{Na^+}$) and potassium ($\mathrm{K^+}$) are positively charged ions relevant to the neuron model.

The cell membrane is a lipid bilayer that limits the passage of charged ions. Embedded ion channels provide selective pathways through the membrane. In typical neuronal conditions, sodium can flow inward and potassium can flow outward when their respective channels open; the actual direction is determined by the electrochemical driving force.

The **sodium–potassium pump** uses ATP to move three $\mathrm{Na^+}$ ions out of the cell and two $\mathrm{K^+}$ ions into the cell per cycle. It maintains a higher sodium concentration outside and a higher potassium concentration inside, transporting one net positive charge outward each cycle. Together with selective membrane permeability and ionic concentration gradients, it contributes to the negative interior voltage. The bulk fluids remain approximately electrically neutral; the membrane voltage results from a small separation of charge near the membrane.

Define the membrane potential as

$$V = V_{\mathrm{inside}} - V_{\mathrm{outside}}.$$

It is often around $-70\,\mathrm{mV}$ in resting neurons, although the exact resting value varies. The equations and parameter conventions in this notebook give a zero-current equilibrium near $-65\,\mathrm{mV}$.

## 3. Action potential

An action potential is a rapid, transient change in membrane voltage. When sufficiently excited, voltage-dependent sodium activation produces rapid depolarization. Sodium inactivation and slower potassium activation then promote repolarization and sometimes a brief hyperpolarization.

The electrical signal propagates along the axon to synaptic terminals. This notebook models the time evolution at a single membrane compartment rather than spatial propagation along an axon.


## 4. Hodgkin–Huxley model

Alan Lloyd Hodgkin and Andrew Fielding Huxley developed their quantitative model of nerve excitation in 1952 using experiments on the squid giant axon. Their work on ionic mechanisms of excitation contributed to the 1963 Nobel Prize in Physiology or Medicine, which they shared with John Eccles.

The model describes a nonlinear feedback loop: membrane voltage determines the opening and closing of voltage-gated sodium and potassium channels, while ion movement changes membrane voltage. Thus voltage and channel states cannot be solved independently.

### Potassium channel: $n$

The variable $n(t)\in[0,1]$ describes the probability of activation of an individual potassium subgate. Under the model's independent-gate assumption, four activation subgates must be active, so the open-channel fraction is $n(t)^4$:

$$
\frac{dn}{dt}=\frac{n_\infty(V)-n}{\tau_n(V)}.
$$

Here $n_\infty(V)$ is the steady-state value at fixed voltage, and $\tau_n(V)$ describes its relaxation timescale. At fixed voltage, the solution is

$$
n(t)=n_\infty(V)+[n(0)-n_\infty(V)]e^{-t/\tau_n(V)}.
$$

The curve in the handwritten notes illustrates this exponential approach. If the initial value lies above $n_\infty$, the approach instead decreases.

### Sodium channel: $m$ and $h$

In the model, sodium conductance involves three activation gates and one availability (inactivation) gate. Therefore, the open-channel fraction is $m(t)^3h(t)$, with

$$
\frac{dm}{dt}=\frac{m_\infty(V)-m}{\tau_m(V)},
\qquad
\frac{dh}{dt}=\frac{h_\infty(V)-h}{\tau_h(V)}.
$$

The activation probabilities $m_\infty$ and $n_\infty$ increase as voltage rises, while the availability probability $h_\infty$ decreases. These are steady-state **subgate** probabilities, not the probability that an entire channel is open. In the lecture graph, $m_\infty(-40\,\mathrm{mV})\approx0.5$; the notebook evaluates it as approximately 0.501. This corrects the approximate value written in the handwritten graph.

### Rate functions and time constants

Each gate $x\in\{n,m,h\}$ has voltage-dependent transition rates $\alpha_x(V)$ and $\beta_x(V)$:

$$
\dot{x}=\alpha_x(V)(1-x)-\beta_x(V)x.
$$

Rearranging yields the form used in the lecture:

$$
x_\infty(V)=\frac{\alpha_x(V)}{\alpha_x(V)+\beta_x(V)},
\qquad
\tau_x(V)=\frac{1}{\alpha_x(V)+\beta_x(V)}.
$$

A smaller time constant means quicker adjustment toward the corresponding steady state. The rate constants are empirical functions of voltage. The implementation uses:

| Gate | $\alpha_x(V)$ | $\beta_x(V)$ |
|---|---|---|
| $n$ | $\frac{0.01(V+55)}{1-e^{-0.1(V+55)}}$ | $0.125e^{-0.0125(V+65)}$ |
| $m$ | $\frac{0.1(V+40)}{1-e^{-0.1(V+40)}}$ | $4e^{-0.0556(V+65)}$ |
| $h$ | $0.07e^{-0.05(V+65)}$ | $\frac{1}{1+e^{-0.1(V+35)}}$ |

At $V=-55$ mV for $\alpha_n$ and $V=-40$ mV for $\alpha_m$, direct evaluation is $0/0$. The continuous limits are respectively $0.1$ and $1.0$ per millisecond, and the code uses these values near the singularities.

![Exponential relaxation of the potassium gate](figures/gate_relaxation.png)

## 5. Membrane-voltage equation

The membrane stores charge and behaves approximately as a capacitor. The current balance is

$$
C_m\frac{dV}{dt}=J_{\mathrm{in}}-I_L-I_{Na}-I_K,
$$

where the three ionic currents are

$$
\begin{aligned}
I_L &= g_L(V-E_L),\\
I_{Na} &= \bar g_{Na}m^3h(V-E_{Na}),\\
I_K &= \bar g_Kn^4(V-E_K).
\end{aligned}
$$

Therefore,

$$
C_m\frac{dV}{dt}=J_{\mathrm{in}}-g_L(V-E_L)-\bar g_{Na}m^3h(V-E_{Na})-\bar g_Kn^4(V-E_K).
$$

| Symbol | Meaning |
|---|---|
| $C_m$ | Membrane capacitance per area |
| $J_{\mathrm{in}}$ | Applied input current density (e.g., representing external input to the neuron) |
| $g_L,\bar g_{Na},\bar g_K$ | Leak and maximal channel conductances per area |
| $m^3h,n^4$ | Open-channel fractions that modulate sodium and potassium conductances |
| $E_L,E_{Na},E_K$ | Reversal (zero-current) potentials, written $V_L,V_{Na},V_K$ in the lecture |
| $V-E_i$ | Driving force relative to the corresponding reversal potential |

A reversal potential is the voltage at which the respective modeled current becomes zero. Current is positive outward under this sign convention; an inward current then increases $V$ through the minus sign in the voltage balance.

The state vector in the notebook is $\mathbf{y}(t)=[V(t),m(t),h(t),n(t)]^T$. Together, the three gate equations and voltage equation form a four-dimensional nonlinear ODE system, $\dot{\mathbf y}=\mathbf F(t,\mathbf y)$.

The code uses these parameters:

| Parameter | Value |
|---|---:|
| $C_m$ | 0.02 |
| $g_L$ | 0.003 |
| $\bar g_K$ | 0.36 |
| $\bar g_{Na}$ | 1.2 |
| $E_L$ | −54.387 mV |
| $E_K$ | −77 mV |
| $E_{Na}$ | +50 mV |

The parameter magnitudes have been preserved from the lecture. A consistent interpretation is $\mu\mathrm{F/mm^2}$ for capacitance, $\mathrm{mS/mm^2}$ for conductance, and $\mu\mathrm{A/mm^2}$ for current density. The original lecture screenshot's unit comments are ambiguous, so current plot labels retain model units.


## 6. Numerical simulation: Forward Euler

The model is a continuous-time dynamical system. To simulate it, approximate the derivative by advancing each state over a small time step:

$$
\mathbf y_{k+1}=\mathbf y_k+\Delta t\,\mathbf F(t_k,\mathbf y_k).
$$

The notebook calculates all four derivatives from the current state in `slope(t)`, then applies them simultaneously in `step(dt)`. The public simulation interface accepts time in seconds and converts to milliseconds for the gating equations. Here $\Delta t=10^{-5}$ seconds, or $0.01$ ms.

| Code component | Mathematical or computational role |
|---|---|
| `Neuron` | Base class with an outgoing-connection interface |
| `HH(Neuron)` | Stores the state variables, derivatives, and model constants |
| `nGate(V)`, `mGate(V)`, `hGate(V)` | Return steady-state gate values and time constants |
| `slope(t)` | Evaluates the right-hand side of the four ODEs |
| `step(dt)` | Updates state using Forward Euler |
| `simulate(tspan, dt)` | Advances the state and stores time and state histories |
| `axon_output()` | Rectified voltage helper; not a spatial axon or an event detector |

Euler is a first-order numerical approximation. Accuracy and stability depend on the time step; the present implementation is not an adaptive ODE solver.


## 7. Experiment: changing the injected current

Apply a piecewise constant input during 0.8 seconds:

| Time interval (s) | Input (model units) |
|---|---:|
| $0<t<0.2$ | −0.2 |
| $0.2\leq t<0.4$ | 0 |
| $0.4\leq t<0.6$ | 0.1 |
| $0.6\leq t\leq0.8$ | 0.6 |

The function returns zero at exactly $t=0$. The values test negative, zero, slightly positive, and more positive stimulation, as requested in the lecture.

**Initialization note:** the original notebook defines `z0`, but does not assign it to the `HH` object. Its actual initial state is $[0,0,0,0]^T$. This non-equilibrium start is retained to preserve the submitted experiment. It should not be confused with the physiological resting state or the unused `z0` values. To use `z0` in a separate experiment, assign `hh.v, hh.m, hh.h, hh.n = z0` before calling `simulate`.


## 8. Results and interpretation

The supplied code was run again successfully: it returned 80,001 states of dimension four, with finite numerical values and gate variables within $[0,1]$.

- Negative input: the voltage is driven downward (hyperpolarization), from the non-equilibrium initial state.
- Zero input: removing the negative current produces a rebound spike in this run, followed by relaxation toward approximately −65 mV.
- Slightly positive input (0.1): repeated action-potential-like spikes appear; the later positive peaks are about 25.4 mV, separated by roughly 16.6 ms.
- Stronger positive input (0.6): the oscillations become more frequent, with later peaks around −1.9 mV and an approximate inter-peak interval of 8.8 ms. The peak amplitude drops, so counting only crossings of zero mV would substantially undercount these peaks.

These are observations from this particular set of parameters, stimulus history and initial conditions. They are not universal firing thresholds, and a strong input need not increase both frequency and spike amplitude.

The central result is that electrical activity emerges from the coupled dynamics of the membrane potential and gating variables, rather than from a fixed activation function.

### Steady-state gate probabilities
![Steady-state gate probabilities](figures/steady_state_gates.png)
### Gating time constants
![Gating time constants](figures/gating_time_constants.png)
### Input-current profile
![Injected current](figures/injected_current.png)
### Membrane voltage response
![Membrane voltage response](figures/membrane_potential.png)

## References

1. [Hodgkin–Huxley Neuron Model — lecture video](https://youtu.be/uBHW5Rs7qsA), listed on Jeff Orchard's [University of Waterloo Neural Networks lecture page](https://jorchard.github.io/cs479.github.io/lectures.html).
2. [CS 479/679 — Neural Networks course overview](https://jorchard.github.io/cs479.github.io/).
3. Hodgkin, A. L., and Huxley, A. F. (1952). *A quantitative description of membrane current and its application to conduction and excitation in nerve*. The Journal of Physiology, 117(4), 500–544. [DOI](https://doi.org/10.1113/jphysiol.1952.sp004764).
4. Huxley, A. F. (1963). [The quantitative analysis of excitation and conduction in nerve — Nobel lecture](https://www.nobelprize.org/uploads/2018/06/huxley-lecture.pdf).
5. [The Axon-Myelin Unit in Development and Degenerative Disease](https://pmc.ncbi.nlm.nih.gov/articles/PMC6050401/) — context on axonal length in large animals.

The lecture screenshots are used for reference and are not redistributed. The notes are a personal study interpretation; the code is adapted from the lecture example and retains its attribution. Confirm the course code's redistribution terms before making the repository public.
