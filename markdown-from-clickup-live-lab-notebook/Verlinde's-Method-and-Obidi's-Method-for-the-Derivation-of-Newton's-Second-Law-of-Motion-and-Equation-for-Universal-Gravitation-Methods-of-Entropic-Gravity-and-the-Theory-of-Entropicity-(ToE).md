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



-----
-----

# Scholium 

## Deeper Elaboration: The Physical Logic Behind Each Step

### 1. Why the Rindler Horizon and Not a Global Screen?

The choice is not arbitrary. It follows from a specific physical argument:

**The problem with Verlinde's global screen:** A spherical holographic screen of radius $R$ enclosing mass $M$ is a *global* object. It requires:

- Choosing where the screen sits (why $R$ and not $R + \epsilon$?)

- Assuming the mass is in thermal equilibrium with the screen

- Counting $N$ degrees of freedom and applying equipartition

None of these are *local* — they depend on the global configuration.

**Obidi's argument for locality:** The Rindler horizon exists at *every point* in spacetime, for *every accelerated observer*. It requires no global structure, no equilibrium assumption, no degree-of-freedom counting. The physics is encoded in:
- The observer's acceleration $a$ (local, measurable)

- The horizon's area (local, geometric)

- The Clausius relation (local, thermodynamic)

This makes the derivation **pointwise**: it works at any spacetime point, in any gravitational field, without reference to a global boundary.

---

### 2. The Precise Rindler Geometry Behind the Area Change

This is the step we glossed over previously. Now we hope to present the full logic from Jacobson (2011, arXiv:1104.2540), which Obidi follows, but with his own specific Entropic Field formulation:

**Setup:** Consider a Rindler horizon at a distance $d = c^2/a$ from the accelerated observer. A mass $m$ sits at some distance from the horizon.

**The key geometric fact:** When a mass $m$ is displaced by $\Delta x$ *toward* the horizon, the horizon area *decreases*. The deficit is:

$$\Delta A \simeq -\frac{8\pi G m}{c}\,\Delta x$$

**Why this form?** The Rindler horizon is a null surface. The mass $m$ gravitationally "bends" the null generators. The area deficit is proportional to:
- $m$ (the gravitational source)
- $\Delta x$ (the displacement)
- $G/c$ (the gravitational coupling in the appropriate units)

The negative sign means: moving the mass *toward* the horizon *shrinks* the horizon. This is the gravitational analogue of a mass reducing the area of a black hole horizon when it falls in.

**Substituting into Bekenstein–Hawking:**

$$\Delta S = \frac{k_B\, c^3}{4\, G\hbar}\,\Delta A = \frac{k_B\, c^3}{4\, G\hbar}\left(-\frac{8\pi G m}{c}\,\Delta x\right)$$

$$= -2\pi\, k_B\,\frac{mc}{\hbar}\,\Delta x$$

The negative sign is absorbed by convention (entropy *decreases* as the mass approaches the horizon, so the entropy *increase* associated with moving it *away* is positive). The magnitude is:

$$\left|\frac{\Delta S}{\Delta x}\right| = 2\pi\, k_B\,\frac{mc}{\hbar}$$

**This is the derivation.** The Compton wavelength $\lambda_C = \hbar/(mc)$ appears naturally as the ratio of the two constants in the area-deficit formula. It is not *assumed* — it *emerges* from the Rindler geometry + the Bekenstein–Hawking coefficient.

---

### 3. The Physical Picture: What Is Actually Happening?

We shall now describe the scenario as follows in words:

1. **An observer accelerates** with proper acceleration $a$ through flat spacetime.
2. **A Rindler horizon appears** behind them, at distance $c^2/a$.
3. **The horizon is hot** at the Unruh temperature $T_U = \hbar a/(2\pi k_B c)$.
4. **The horizon has entropy** proportional to its area.
5. **A mass $m$ exists** somewhere in the observer's frame.
6. **The mass is displaced** by $\Delta x$ (say, by an external agent).
7. **The displacement changes the horizon area** (gravitically — the mass bends the null generators).
8. **The area change changes the horizon entropy** (Bekenstein–Hawking).
9. **The entropy change implies a heat flow** (Clausius: $\delta Q = T\,dS$).
10. **The heat flow is the work done** on the mass by the force ($\delta Q = F\,\Delta x$).
11. **Therefore** $F = T\,\Delta S/\Delta x = ma$.

The "force" $F$ is not a fundamental interaction. It is the **thermodynamic response** of the horizon to a change in the mass distribution. Inertia is the horizon's resistance to entropy change.

---

### 4. The Logical Structure: Is It Circular?

This is the most important question. Let us trace the logical dependencies in the following way:

**What is assumed (inputs):**
- The **Unruh effect** (QFT in curved spacetime — well-established)

- The **Bekenstein–Hawking** entropy-area law (black hole thermodynamics — well-established)

- The **Clausius relation** $\delta Q = T\,dS$ (thermodynamics — definitional)

- The **Rindler geometry** (special relativity — well-established)

- The **equivalence principle** (GR — well-established)

**What is derived (outputs):**
- $F = ma$ (Newton's second law)

- $F = GMm/R^2$ (Newton's law of gravitation)

**Where $G$ appears:**
- In the Bekenstein–Hawking formula: $S = k_B c^3 A/(4G\hbar)$

- In the Rindler area deficit: $\Delta A =

- -8\pi Gm\,\Delta x/c$

- In the equivalence principle: $a = g = GM/R^2$

**The circularity question:** $G$ appears on *both* sides. It is an *input* (in the Bekenstein–Hawking formula and the area deficit) and it is also *encoded in the output* (the gravitational force law). So the derivation does **not** derive $G$ from scratch. It shows that *if* $G$ exists as the gravitational coupling in the entropy-area law, *then* the Newtonian force law follows.

**Obidi's response (implicit in the EFFH framing):** The goal is not to derive $G$ from nothing. The goal is to show that $G$ is not an *independent* constant but a *coefficient* in the entropic field equation — a measure of how strongly the entropy field responds to curvature. In the full ToE framework (with the Obidi Action), $G$ emerges as a parameter of the entropic potential $V(S)$. In the thermodynamic derivation, it is a *given* parameter of the horizon physics.

---

### 5. The Deeper Difference of Obidi from Verlinde: Not Just "Local vs. Global"

The difference is not merely one of scope. It is a difference in **what is doing the work**:

**Verlinde's logic:**
> "A screen stores information. The information is in thermal equilibrium. The equilibrium temperature, combined with the entropy gradient, gives the force."

The *screen* is the thermodynamic system. The mass is a *perturbation* on the screen. The force is a *screen property*.

**Obidi's logic:**
> "A horizon exists at every point. The horizon has a temperature and an entropy. The mass changes the horizon geometry. The geometry change changes the entropy. The entropy change implies a force."

The *horizon* is the thermodynamic system. The mass changes the *horizon itself* (not a screen that happens to be nearby). The force is a *horizon property*.

This is a subtle but important distinction:

- In Verlinde, the screen is a *separate object* from the mass. The mass moves *relative to* the screen.

- In Obidi, the horizon is a *property of the observer's frame*. The mass changes the *observer's own horizon*. There is no separate screen.

The second picture is more parsimonious and austere: it uses fewer objects (one horizon, one mass, one observer) and fewer assumptions (no equipartition, no degree-of-freedom counting, no global equilibrium).

---

### 6. The Role of the Equivalence Principle in Part B

The equivalence principle does specific, non-trivial work in the derivation of $F = GMm/R^2$:

**It converts a local statement into a global one.**

Part A says: "For any accelerated observer, $F = ma$." This is a *local* statement about a single observer.

The equivalence principle says: "A stationary observer in a gravitational field is *locally equivalent* to an accelerated observer in flat spacetime."

Therefore: "For a stationary observer at radius $R$ from mass $M$, $F = ma$ where $a = g = GM/R^2$."

This is not a trivial substitution. It requires the *physical content* of the equivalence principle: that gravitational and inertial effects are locally indistinguishable. Without it, you cannot connect the Rindler derivation (flat spacetime, accelerated observer) to the gravitational case (curved spacetime, stationary observer).

**The deeper point:** The equivalence principle is what makes the derivation *general*. It says the same thermodynamic logic that gives $F = ma$ in flat spacetime gives $F = GMm/R^2$ in a gravitational field. There is no separate "law of gravitation" — it is the *same* law, evaluated in a different frame.

---

### 7. What the Derivation Does NOT Do

To be precise about the limits of this derivation:

| Does it...? | Yes/No | Why |
|---|---|---|
| Derive $G$ from scratch | No | $G$ is an input parameter |
| Derive the equivalence principle | No | It is assumed |
| Derive the Unruh effect | No | It is assumed (QFT) |
| Derive Bekenstein–Hawking | No | It is assumed (BH thermodynamics) |
| Derive the Rindler geometry | No | It is assumed (SR) |
| Derive $F = ma$ | Yes | From the above inputs |
| Derive $F = GMm/R^2$ | Yes | From the above inputs + EP |
| Predict new physics | No | It reproduces known results |
| Distinguish from GR | No | No new prediction yet |

The derivation is a **re-derivation** of known results from a different set of premises. Its value is not predictive but *explanatory*: it shows that Newton's laws are *thermodynamic equations of state* of local causal horizons, not fundamental dynamical laws.

---

### 8. The Philosophical Payoff

The deepest implication is not mathematical but *ontological*:

> If $F = ma$ and $F = GMm/R^2$ are both consequences of the Clausius relation applied to a local Rindler horizon, then **inertia and gravity are not independent phenomena**. They are two facets of the same thermodynamic structure.

> # This is stronger than "gravity is emergent" (which is what Verlinde says). It says: **inertia is also emergent**. The mass $m$ in $F = ma$ is not a fundamental property of matter — it is the coefficient that relates the entropic gradient to the force. In the full ToE framework, $m$ is a property of the entropic field's local configuration, not a primitive.

> # This is the "blitzkrieg" in miniature: a derivation that was supposed to recover one force law ends up reinterpreting *two* fundamental concepts (inertia and gravity) as thermodynamic phenomena. The firecracker pops once. The blitzkrieg hits two fronts at once.


