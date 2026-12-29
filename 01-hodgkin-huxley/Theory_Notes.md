# Hodgkin–Huxley Neuron Model — Theory Notes

**Lecture:** [Hodgkin–Huxley Neuron Model](https://youtu.be/uBHW5Rs7qsA) — Jeff Orchard, University of Waterloo

## Neurons

A neuron is a specialized cell that receives and transmits signals.

- **Dendrites:** receive incoming signals.
- **Soma (cell body):** integrates incoming signals.
- **Axon:** carries the electrical signal toward synapses, where it can be transmitted to other neurons.

Neurons vary in length; axons can carry signals over substantial distances.

## Neuron membrane potential

Ions are atoms or molecules whose number of electrons differs from their number of protons, giving them a net electrical charge.

The cell membrane is a lipid bilayer that prevents most ions from crossing freely. Ion channels embedded in the membrane provide selective pathways for ions.

Two important ions in this model are sodium ($\mathrm{Na}^+$) and potassium ($\mathrm{K}^+$).

### Sodium–potassium pump

The sodium–potassium pump moves three sodium ions out of the cell and two potassium ions into the cell per cycle.

- The sodium concentration is higher outside the cell.
- The potassium concentration is higher inside the cell.
- The pump contributes to the charge separation, along with selective membrane permeability.

The voltage difference across the membrane is called the **membrane potential**:

$$
V = V_{\mathrm{inside}} - V_{\mathrm{outside}}.
$$

A typical neuronal resting membrane potential is approximately $-70\,\mathrm{mV}$.

## Action potential

Neurons can produce a short spike in electrical activity called an **action potential**. The electrical signal travels along the axon toward the synapses, where signals are passed to other neurons.

## Hodgkin–Huxley model

Alan Lloyd Hodgkin and Andrew Fielding Huxley developed a mathematical model of the action potential. Their work on nerve excitation was recognized with the 1963 Nobel Prize in Physiology or Medicine, shared with John Eccles.

The model is based on the nonlinear interaction between the membrane potential and the opening and closing of sodium and potassium ion channels. Both kinds of channels are voltage-dependent: the opening and closing of their gates changes with $V$.

### Potassium gates

The fraction of open potassium channels is $n(t)^4$, where $n(t)$ is the probability that an individual activation gate is open.

$$
\frac{dn}{dt}=\frac{1}{\tau_n(V)}\left(n_\infty(V)-n\right).
$$

- $n_\infty(V)$ is the steady-state value of $n$ at a fixed membrane voltage.
- $\tau_n(V)$ is the time constant describing how quickly $n$ approaches that steady state.

If $V$ is held fixed and $n(0)<n_\infty(V)$, then $n(t)$ increases toward $n_\infty(V)$ and gradually levels off. If it starts above the steady state, it decreases toward it.

### Sodium gates

The fraction of open sodium channels is $m(t)^3h(t)$, where $m$ describes activation and $h$ describes availability (inactivation).

$$
\frac{dm}{dt}=\frac{1}{\tau_m(V)}\left(m_\infty(V)-m\right).
$$

$$
\frac{dh}{dt}=\frac{1}{\tau_h(V)}\left(h_\infty(V)-h\right).
$$

### Voltage-dependent gating

The lecture graph shows the steady-state subgate probabilities as functions of membrane voltage:

- $n_\infty(V)$ increases as voltage increases.
- $m_\infty(V)$ increases as voltage increases.
- $h_\infty(V)$ decreases as voltage increases.

For example, $m_\infty(-40\,\mathrm{mV})\approx 0.5$.

These quantities represent individual gate probabilities; channel opening fractions are $n^4$ and $m^3h$.

## Membrane voltage dynamics

Ion channels permit charged ions to flow into or out of the cell. This creates electrical currents that change the membrane potential $V$.

The membrane voltage equation is

$$
C\frac{dV}{dt}=J_{\mathrm{in}}-g_L(V-V_L)-g_{\mathrm{Na}}m^3h(V-V_{\mathrm{Na}})-g_Kn^4(V-V_K).
$$

The three ionic current terms are

$$
I_L=g_L(V-V_L),
$$

$$
I_{\mathrm{Na}}=g_{\mathrm{Na}}m^3h(V-V_{\mathrm{Na}}),
$$

$$
I_K=g_Kn^4(V-V_K).
$$

| Symbol | Meaning |
|---|---|
| $C$ | Membrane capacitance |
| $J_{\mathrm{in}}$ | Input current, for example from other neurons |
| $g_L$ | Leak conductance |
| $g_{\mathrm{Na}},g_K$ | Maximum sodium and potassium conductances |
| $m^3h,n^4$ | Open-channel fractions |
| $V_L,V_{\mathrm{Na}},V_K$ | Zero-current (reversal) potentials |

The direction of an ionic current depends on the difference between the membrane voltage and its reversal potential.

The voltage equation and the three gate equations form a coupled system of four differential equations, governing the dynamics of $V$, $m$, $h$, and $n$.

## Input current

The lecture demonstration examines the response of the model when the input current is:

- Negative
- Zero
- Slightly positive
- Strongly positive

The numerical simulation and its plots are in [Hodgkin_Huxley.ipynb](Hodgkin_Huxley.ipynb).

---
Source: personal notes based on the lecture and its diagrams. The accompanying implementation is adapted from the lecture example.
