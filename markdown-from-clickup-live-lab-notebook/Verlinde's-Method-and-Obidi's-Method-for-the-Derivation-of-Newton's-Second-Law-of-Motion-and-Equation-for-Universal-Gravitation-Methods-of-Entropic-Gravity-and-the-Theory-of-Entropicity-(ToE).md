# Verlinde's Method and Obidi's Method for the Derivation of Newton's Second Law of Motion and Equation for Universal Gravitation: Methods of Entropic Gravity and the Theory of Entropicity (ToE)


Verlinde's-Method-and-Obidi's-Method-for-the-Derivation-of-Newton's-Second-Law-of-Motion-and-Equation-for-Universal-Gravitation-Methods-of-Entropic-Gravity-and-the-Theory-of-Entropicity-(ToE).md


The methodological difference is fundamental: **Verlinde works from a holographic screen + equipartition + Unruh temperature** (statistical/holographic), while **Obidi works from a variational principle** — the Obidi Action — and takes the Newtonian limit of the resulting field equations (dynamical/field-theoretic).

We present the surface, elementary methodological chain as follows:

**Step 1 — The Obidi Action**

The starting point is an action functional for the entropic field $S(x)$:

$$\mathcal{S}_{\text{Obidi}}[S] = \int d^4x\,\sqrt{-g}\left[\frac{\chi}{2}e^{S/k_B} g^{\mu\nu}\partial_\mu S\,\partial_\nu S - V(S)\right]$$

This is a scalar-tensor action coupling the entropy field to gravity.

**Step 2 — Variation yields two equations**

Varying with respect to $S$ gives the **Master Entropic Equation (MEE)**:

$$\nabla_\mu\!\left(e^{S/k_B}\nabla^\mu S\right) - \frac{1}{2k_B}e^{S/k_B}(\nabla S)^2 + \frac{1}{\chi}V'(S) = 0$$

Varying with respect to $g_{\mu\nu}$ gives the **Entropic Einstein Equations (EEE)**:

$$G_{\mu\nu}[g] = \kappa\, T_{\mu\nu}^{(S)}$$

where $T_{\mu\nu}^{(S)}$ is the stress-energy tensor of the entropy field.

> # Together, the above two equations [Master Entropic Equation (MEE) and the Entropic Einstein Equation (EEE)] are generally referred to as the Obidi Field Equations (OFE) of the Theory of Entropicity (ToE).


**Step 3 — Take the Newtonian limit**

In the weak-field, low-velocity limit (slow motion, small potentials), the Entropic Einstein Equations reduce to:

$$\nabla^2 \Phi = 4\pi G \rho$$

which is the Poisson equation for the gravitational potential. The force on a test mass follows as:

$$F = -m\nabla\Phi = \frac{GMm}{R^2}$$

**Step 4 — Newton's second law**

The MEE, in the appropriate non-relativistic limit, gives the equation of motion for a test particle in the entropic potential:

$$F_{\text{entropy}} = T\frac{dS}{dr} = ma$$

where the entropic force $F = T\,dS/dr$ is identified with $ma$ in the weak-field regime.

---

**The key contrast of Obidi's Theory of Entropicity (ToE) with Erik Verlinde's Entropic Gravity (EG):**

| | Verlinde's Entropic Gravity| Obidi's Theory of Entropicity (ToE)|
|---|---|---|
| Starting point | Holographic screen + equipartition | Obidi Action (variational) |
| Temperature | Unruh $T = \hbar a/2\pi c k_B$ | Emerges from field dynamics |
| $G$ | Input parameter | Emerges as curvature-response coefficient |
| Nature of derivation | Heuristic (no action) | Dynamical (action → EOM → limit) |
| $G$'s origin | Assumed | **Ratio of field stiffness to curvature cost** |

## The critical distinction between Erik Verlinde and John Onimisi Obidi: 
Verlinde *assumes* $G$ and the holographic screen, then shows the force formula follows. Obidi *derives* $G$ from the entropic field's curvature-response properties and obtains both laws as **limits of a dynamical field equation**, not as consequences of a thermodynamic identity on a screen.



-----
-----

# Scholium 

This section of our work demonstrates the step-by-step reconstruction of the methodological difference between Verlinde and Obidi at two specific points: **how T is obtained** and **how the entropy gradient is justified**.

---

## Part A: Deriving F = ma

**Step 1 — Unruh temperature**

An observer with proper acceleration $a$ perceives the vacuum as a thermal bath at:

$$T_U = \frac{\hbar\, a}{2\pi\, k_B\, c}$$

This is taken as a *given* — no equipartition, no screen, no degree-of-freedom counting.

**Step 2 — Bekenstein–Hawking entropy of the local Rindler horizon**

The local Rindler horizon associated with this observer carries entropy:

$$S = \frac{k_B\, c^3\, A}{4\, G\hbar}$$

where $A$ is the horizon area. This is the Bekenstein–Hawking formula applied *locally*, not to a black hole.

**Step 3 — Entropy gradient from horizon geometry**

When the mass $m$ is displaced by $\Delta x$, the local horizon area changes. The quantum length scale of the particle is its **Compton wavelength**:

$$\lambda_C = \frac{\hbar}{m\, c}$$

The area change of the local Rindler horizon for a displacement $\Delta x$ is set by this scale. Applying the Bekenstein–Hawking relation to the area change gives:

$$\Delta S = \frac{k_B\, c^3}{4\, G\hbar}\,\Delta A = 2\pi\, k_B\,\frac{m\,c}{\hbar}\,\Delta x$$

This is the critical step. **Verlinde postulates** this result as an assumption "motivated by Bekenstein's thought experiments." **Obidi derives it** from the Bekenstein–Hawking formula + the Compton wavelength as the quantum area scale of the local horizon.

**Step 4 — Clausius relation**

The fundamental thermodynamic identity for the local horizon:

$$\delta Q = T\, dS$$

**Step 5 — Identify heat with work**

The energy flux across the horizon is the work done by the force over the displacement:

$$\delta Q = F\,\Delta x$$

**Step 6 — Combine**

$$F\,\Delta x = T_U\,\Delta S$$

$$F = T_U\,\frac{\Delta S}{\Delta x} = \left(\frac{\hbar\, a}{2\pi\, k_B\, c}\right)\left(2\pi\, k_B\,\frac{m\,c}{\hbar}\right)$$

$$\boxed{F = ma}$$

---

## Part B: Deriving F = GMm/R²

**Step 1 — Identify acceleration with gravitational field**

By the equivalence principle, a stationary observer at radius $R$ from mass $M$ has proper acceleration:

$$a = g = \frac{GM}{R^2}$$

**Step 2 — Unruh temperature (no equipartition)**

$$T_U = \frac{\hbar\, g}{2\pi\, k_B\, c} = \frac{\hbar\, GM}{2\pi\, k_B\, c\, R^2}$$

This is where the method diverges from Verlinde. **Verlinde** determines $T$ via:
- A global holographic screen of area $A = 4\pi R^2$
- Degree-of-freedom count $N = Ac^3/G\hbar$
- Equipartition $E = Mc^2 = \tfrac{1}{2}Nk_B T$

Both give the same $T$, but by different logic. Obidi's route is **local and dynamical**; Verlinde's is **global and statistical**.

**Step 3 — Entropy gradient (same as Part A)**

$$\frac{\Delta S}{\Delta x} = 2\pi\, k_B\,\frac{m\,c}{\hbar}$$

**Step 4 — Clausius + work**

$$F = T_U\,\frac{\Delta S}{\Delta x} = \left(\frac{\hbar\, GM}{2\pi\, k_B\, c\, R^2}\right)\left(2\pi\, k_B\,\frac{m\,c}{\hbar}\right)$$

$$\boxed{F = \frac{GMm}{R^2}}$$

---

## The Methodological Contrast

| Step | Verlinde | Obidi |
|------|----------|-------|
| Horizon | Global screen | Local Rindler |
| $T$ from | Equipartition | Unruh + $a = g$ |
| $\Delta S$ from | Postulated | Bekenstein–Hawking + $\lambda_C$ |
| Clausius | $F\Delta x = T\Delta S$ | $\delta Q = T\,dS$ (same) |
| $G$ status | Input | Input (not yet derived) |

The shared skeleton is the **Jacobson (1995) logic**: local horizon + $S \propto A$ + Unruh $T$ + Clausius → gravitational dynamics. Verlinde and Obidi both instantiate this skeleton at the Newtonian level. The difference is in the *justification* of the entropy gradient and the *route to temperature* — Obidi's is more local and avoids the global equipartition assumption, at the cost of relying on the Compton wavelength as the quantum area scale of the local horizon.


