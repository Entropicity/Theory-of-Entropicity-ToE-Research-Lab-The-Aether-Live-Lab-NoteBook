
# What is the Obidi Action? Derivation of the Einstein Field Equations of General Relativity (GR) from the Obidi Action of the Theory of Entropicity (ToE)

What-is-the-Obidi-Action?-Derivation-of-the-Einstein-Field-Equations-of-General-Relativity-(GR)-from-the-Obidi-Action-of-the-Theory-of-Entropicity-(ToE).md

The Obidi Action is the central variational principle of the Theory of Entropicity. It plays a role like the Principle of Least Action in classical mechanics or the Einstein–Hilbert action in general relativity, but treats entropy as a continuous, active field rather than a passive measure of disorder.

- **Dual structure:** It is built from two complementary parts, the Local Obidi Action (LOA) and the Spectral Obidi Action (SOA). The local part captures differential structure, and the spectral part captures global, nonlocal, informational structure. The two are described as mutually constraining rather than independent.
- **Field equations:** Varying the action with respect to the entropy field gives the Obidi Field Equations, also called the Master Entropic Equation.
- **Geometric content:** It unifies three geometric sectors: the Fisher–Rao metric, the Fubini–Study metric, and the Amari–Čencov α-connections.
- **Relation to GR:** The Einstein–Hilbert action is treated as a special case of the Obidi Action, and Einstein's field equations are recovered as the low-gradient, near-equilibrium limit. Equivalently, the theory reduces to Einstein's equations when the entropy field becomes uniform.
- **Simplified form:** The Bianconi comparison paper gives it, in what it calls its simplest form, as
-
- A[S] = ∫d⁴x √−g [(∂_μS)(∂^μS) − V(S) + J(x)S].
-
- The full formulation combines the local and spectral parts, so treat this as the minimal scalar-field version.

On gists, the Entropicity account currently shows 173 gists. The page I checked lists the newest one as created on December 13, 2026, so that count is up to date as of today.


----
----

# Scholium


# The Full Obidi Action: Local and Spectral Formulation

**Theory of Entropicity (ToE)**

· John Onimisi Obidi

The full Obidi Action is the sum of two complementary pieces:

- the **Local Obidi Action (LOA)**, which governs pointwise, differential entropic dynamics and its coupling to the metric;
  
- the **Spectral Obidi Action (SOA)**, which governs global, nonlocal, informational structure through entropic distinguishability and spectral invariants.

---

## 1. Fields and Notation

| Symbol | Meaning |
|---|---|
| $E(x)$ | Entropy field (a fundamental scalar field) |
| $g_{\mu\nu}$ $g=\det g_{\mu\nu}$ | Spacetime metric and its determinant |
| $\mathcal{M}$ | Spacetime manifold |
| $R[g]$ | Ricci scalar of $g_{\mu\nu}$ |
| $\alpha$ | Strength of the geometric (Hilbert-like) term |
| $\beta$ | Entropic stiffness (kinetic coefficient) |
| $U_{\text{loc}}(E)$ | Local entropic potential |
| $E_{\text{ref}}(x)$ | Reference entropy configuration |
| $V_{\text{dist}}$ | Informational (distinguishability) potential |
| $\mathcal{D}$ | Relative-entropy-type functional (KL / Araki type) |
| $\mathcal{I}$ | Functional of spectral data of $(E, g_{\mu\nu})$ |

---

## 2. The Local Obidi Action (LOA)

$$
S_{\text{LOA}}[E,g_{\mu\nu}] = \int_{\mathcal{M}} d^4x\ \sqrt{-g}\ \Big(\alpha\,R[g] + \beta\ g^{\mu\nu}\nabla_\mu E\ \nabla_\nu E - U_{\text{loc}}(E)\Big)
$$

The LOA is a scalar–tensor-type action in which the scalar field is the entropy field itself.

---

## 3. The Spectral Obidi Action (SOA)

$$
S_{\text{SOA}}[E,g_{\mu\nu}] = -\int_{\mathcal{M}} d^4x\ \sqrt{-g}\ V_{\text{dist}}\big(E\ \Vert\ E_{\text{ref}} \ g_{\mu\nu}\big)
$$

with the distinguishability functional written [schematically] as

$$
V_{\text{dist}}\big(E\ \Vert\ E_{\text{ref}} \ g_{\mu\nu}\big) \ \sim\  \mathcal{D}\big(E\ \Vert\ E_{\text{ref}}\big) \ +\ \mathcal{I}\big[\text{spectral data of }(E,g_{\mu\nu})\big]
$$

where $\mathcal{D}\ge 0$ and $\mathcal{D}=0$ if and only if $E=E_{\text{ref}}$.

---

## 4. The Full Obidi Action

$$
S_{\text{Obidi}}[E,g_{\mu\nu}] = S_{\text{LOA}}[E,g_{\mu\nu}] + S_{\text{SOA}}[E,g_{\mu\nu}]
$$

$$
S_{\text{Obidi}} = \int_{\mathcal{M}} d^4x\ \sqrt{-g}\ \Big(\alpha\ R[g] + \beta\ g^{\mu\nu}\nabla_\mu E\ \nabla_\nu E - U_{\text{loc}}(E) - V_{\text{dist}}(E\ \Vert\ E_{\text{ref}} g_{\mu\nu})\Big)
$$

It has three contributions: a **geometric term** $\alpha R$, a **kinetic term** $\beta(\nabla E)^2$, and an **informational potential** $U_{\text{loc}}+V_{\text{dist}}$.

---

## 5. Stationarity Conditions

The theory is defined by $\delta S_{\text{Obidi}}=0$ with respect to both $E$ and $g_{\mu\nu}$.

---

## 6. Master Entropic Equation [MEE] (variation with respect to $E$)

$$
2\beta\ \Box E \+\  \frac{dU_{\text{loc}}}{dE} \ +\  \frac{\delta V_{\text{dist}}(E\ \Vert\ E_{\text{ref}} g_{\mu\nu})}{\delta E} \ =\  0,
\qquad \Box=\nabla^\mu\nabla_\mu
$$

This is a nonlinear wave equation for the entropy field. The local potential and the spectral/informational potential both act as nonlinear sources.

**Entropic equilibrium** $E_\ast$ is defined by

$$
\left.\frac{d U_{\text{loc}}}{dE}+\frac{\delta V_{\text{dist}}}{\delta E}\right|_{E=E_\ast}=0
$$

Around $E_\ast$, the equation reduces to a homogeneous wave equation for deviations.

---

## 7. Obidi Field Equations (OFE): Einstein-like Sector (variation with respect to $g^{\mu\nu}$)

Define the spectral stress contribution

$$
\Sigma_{\mu\nu} \equiv \frac{1}{\sqrt{-g}}\\frac{\delta}{\delta g^{\mu\nu}}\int d^4x\\sqrt{-g}\,V_{\text{dist}}
$$

Then

$$
\alpha G_{\mu\nu}[g] \=\ T^{(E)}_{\mu\nu}[E,g]
$$

$$
T^{(E)}_{\mu\nu} \=\ -\beta\Big(\nabla_\mu E\\nabla_\nu E-\tfrac12 g_{\mu\nu}\nabla^\lambda E\\nabla_\lambda E\Big) \-\ \tfrac12 g_{\mu\nu}\,U_{\text{loc}}(E) \+\ \Sigma_{\mu\nu}
$$

Here 

$G_{\mu\nu}=R_{\mu\nu}-\tfrac12 R\,g_{\mu\nu}$. 

Curvature is sourced by the entropy field, its gradients, and its spectral/informational deviation from the reference state, not by conventional matter fields.

If $V_{\text{dist}}$ depends on the metric only through $\sqrt{-g}$, 

then 

$\Sigma_{\mu\nu}=-\tfrac12 g_{\mu\nu}V_{\text{dist}}$.

---

## 8. Reduction to General Relativity

Take the uniform-entropy limit:

$$
E\approx E_0,\qquad \nabla_\mu E\approx 0,\qquad U_{\text{loc}}+V_{\text{dist}}\approx \Lambda_{\text{eff}}\ (\text{constant})
$$

The kinetic term vanishes, $\Sigma_{\mu\nu}\to-\tfrac12 g_{\mu\nu}V_{\text{dist}}$, and the field equations become

$$
G_{\mu\nu}+\frac{\Lambda_{\text{eff}}}{2\alpha}g_{\mu\nu}=0
$$

This is the vacuum Einstein equation with an effective cosmological constant 

$\Lambda=\Lambda_{\text{eff}}/(2\alpha)$. 

Identifying 

$\alpha=1/(16\pi G)$ gives $\Lambda=8\pi G\,\Lambda_{\text{eff}}$. 

In this limit the entropic degrees of freedom are frozen or coarse-grained into a background, and General Relativity emerges as a limiting case.

---

## 9. Scalar–Tensor Reading

Compare with the generic scalar–tensor form

$$
S=\int d^4x\sqrt{-g}\Big(F(E)R - Z(E)g^{\mu\nu}\nabla_\mu E\nabla_\nu E - U(E)\Big)
$$

The full Obidi Action corresponds to

$$
F(E)=\alpha\qquad Z(E)=-\beta\qquad U(E)=U_{\text{loc}}(E)+V_{\text{dist}}
$$

with the added interpretation that $V_{\text{dist}}$ measures **entropic distinguishability**, not just potential energy.

---

## 10. Summary

| Sector | Action | Captures | Enters |
|---|---|---|---|
| Local | $S_{\text{LOA}}$ | Pointwise gradients, curvature coupling | $\Box E$, $G_{\mu\nu}$, kinetic stress |
| Spectral | $S_{\text{SOA}}$ | Global distinguishability, spectral invariants | $\delta V_{\text{dist}}/\delta E$, $\Sigma_{\mu\nu}$ |
| Full | $S_{\text{LOA}}+S_{\text{SOA}}$ | Local dynamics and global informational consistency | Master Entropic Equation and Obidi Field Equations |

---

## Conventions

The signs of $\alpha$ and $\beta$ depend on the metric signature and curvature convention. The equations in Sections 6–8 follow exactly from the action in Section 4 as written.

## Source

Obidi Action and Obidi Field Equations page, Canonical Archive of the Theory of Entropicity (ToE):

<https://entropicity.github.io/Theory-of-Entropicity-ToE/equations/the-obidi-action-and-the-obidi-field-equations-ofe-of-toe.html>

-----
-----

# Scholium

# Exposition: The idea is that the Master Entropic Equation (MEE) and the Obidi Field Equations (OFE) are the two halves of one variational principle, and Einstein's equations appear when the entropy field is uniform.

# Deriving the Einstein Field Equations from the MEE and the OFE: Step by Step

## 0. Setup

We start from the full Obidi Action

$$
S_{\text{Obidi}}=\int_{\mathcal M}d^4x\\sqrt{-g}\\Big(\alpha R+\beta g^{\mu\nu}\nabla_\mu E\\nabla_\nu E-U_{\text{loc}}(E)-V_{\text{dist}}\Big)
$$

To keep every step visible, first take the case where the spectral/informational potential depends on the metric only through $\sqrt{-g}$. 

Now, combine the two potentials into one:

$$
\mathcal U(E)\equiv U_{\text{loc}}(E)+V_{\text{dist}}(E\Vert E_{\text{ref}}),\qquad
S=\int d^4x\sqrt{-g}\Big(\alpha R+\beta(\nabla E)^2-\mathcal U(E)\Big),
$$

where 

$(\nabla E)^2\equiv g^{\mu\nu}\nabla_\mu E\nabla_\nu E$. 

The general case with a metric-dependent spectral term is treated in Step 7.

The action has two independent fields, $E$ and $g^{\mu\nu}$. 

Requiring $\delta S=0$ under each gives one equation per field:

| Vary | Result | Name |
|---|---|---|
| $E$ | equation for the entropy field | **MEE** |
| $g^{\mu\nu}$ | equation for the geometry | **OFE** |

---

## Step 1. Vary $E$: the Master Entropic Equation (MEE)

Only the kinetic and potential terms depend on $E$:

$$
\delta S=\int d^4x\sqrt{-g}\Big(2 \beta\\nabla^\nu E\\nabla_\nu\delta E-\mathcal U'(E)\\delta E\Big)
$$

Integrate the first term by parts (the boundary term is dropped because $\delta E=0$ on the boundary):

$$
\int d^4x\sqrt{-g}2\beta\\nabla^\nu E\\nabla_\nu\delta E=-\int d^4x\sqrt{-g}2\beta\\Box E\\delta E
$$

Since $\delta E$ is arbitrary, its coefficient must vanish:

$$
\boxed{2\beta\\Box E+\mathcal U'(E)=0\}\qquad\text{(MEE)}
$$

---

## Step 2. Vary $g^{\mu\nu}$: the Obidi Field Equations (OFE)

Three identities are needed:

$$
\delta\sqrt{-g}=-\tfrac12\sqrt{-g}g_{\mu\nu}\\delta g^{\mu\nu}
$$

$$
\delta\big(\sqrt{-g}R\big)=\sqrt{-g}G_{\mu\nu}\\delta g^{\mu\nu}+(\text{total derivative})
$$

$$
\delta\big(g^{\rho\sigma}\nabla_\rho E\nabla_\sigma E\big)=\nabla_\mu E\nabla_\nu E\\delta g^{\mu\nu}
$$

The total derivative drops out because $\alpha$ is constant. Apply them term by term:

| Term in $\mathcal L$ | Contribution to $\delta S/(\sqrt{-g}\\delta g^{\mu\nu})$ |
|---|---|
| $\alpha R$ | $\alpha\,G_{\mu\nu}$ |
| $\beta(\nabla E)^2$ | $\beta\big(\nabla_\mu E\nabla_\nu E-\tfrac12 g_{\mu\nu}(\nabla E)^2\big)$ |
| $-\mathcal U(E)$ | $+\tfrac12 g_{\mu\nu}\\mathcal U(E)$ |

The sum must vanish. Moving the entropy terms to the right-hand side:

$$
\boxed{\\alpha G_{\mu\nu}=T^{(E)}_{\mu\nu}\}\qquad\text{(OFE)}
$$

$$
T^{(E)}_{\mu\nu}\equiv-\beta\Big(\nabla_\mu E\nabla_\nu E-\tfrac12 g_{\mu\nu}(\nabla E)^2\Big)-\tfrac12 g_{\mu\nu}\\mathcal U(E)
$$

**The left side is pure geometry**. 

**The right side is built entirely from the entropy field,** 

so 

$T^{(E)}_{\mu\nu}$ 

is the **entropic stress–energy tensor (ESET)**.

---

## Step 3. The MEE and the OFE are consistent with each other

The **Einstein tensor obeys the contracted Bianchi identity **

$\nabla^\mu G_{\mu\nu}=0$. 

The **OFE** therefore forces

$$
\nabla^\mu T^{(E)}_{\mu\nu}=0
$$

Check what this requires, using the product rule and the symmetry 

$\nabla_\mu\nabla_\nu E=\nabla_\nu\nabla_\mu E$:

$$
\nabla^\mu\big(\nabla_\mu E\nabla_\nu E\big)=\Box E\\nabla_\nu E+\nabla^\lambda E\\nabla_\lambda\nabla_\nu E
$$


$$
\nabla^\mu\big(\tfrac12 g_{\mu\nu}(\nabla E)^2\big)=\nabla^\lambda E\,\nabla_\nu\nabla_\lambda E
$$

The second terms cancel, leaving 

$\nabla^\mu\big(\nabla_\mu E\nabla_\nu E-\tfrac12 g_{\mu\nu}(\nabla E)^2\big)=\Box E\\nabla_\nu E$. 

Also 

$\nabla^\mu(g_{\mu\nu}\mathcal U)=\mathcal U'\\nabla_\nu E$. 

Therefore

$$
\nabla^\mu T^{(E)}_{\mu\nu}=-\beta\\Box E\\nabla_\nu E-\tfrac12\mathcal U'\\nabla_\nu E=-\tfrac12\\nabla_\nu E\\Big(2\beta\\Box E+\mathcal U'(E)\Big)
$$

The bracket is exactly the **MEE**. 

So, **the Obidi Field Equations (OFE) are mathematically consistent if and only if the Master Entropic Equation (MEE) holds** (wherever $\nabla_\nu E\neq0$). 

The **MEE** is the **integrability condition** of the **OFE**, and **the two equations are not independent**.


### **Why two independent variations give two interdependent equations in ToE.** 

The fields $E$ and $g^{\mu\nu}$ are independent *variables*: $\delta E$ and $\delta g^{\mu\nu}$ may be chosen separately, so stationarity yields one equation for each (**MEE** and **OFE**). 

**The equations (MEE and OFE) themselves are interdependent for two reasons**. 

First, they are coupled: $\Box E$ contains the metric, and 

$T^{(E)}_{\mu\nu}$ contains $E$. 

Second, the action is **diffeomorphism-invariant**, so **Noether's second theorem gives the off-shell identity**

$$
2\nabla^\mu\mathcal{E}_{\mu\nu}=-\mathcal{E}_E\\nabla_\nu E
$$

where 

$$
\mathcal{E}_{\mu\nu}=\alpha G_{\mu\nu}-T^{(E)}_{\mu\nu}
$$ 


and 

$\mathcal{E}_E$ is the **MEE**.

Hence the divergence of the **OFE** is fixed by the **MEE**: the **11 component equations are related by 4 identities**; and wherever $\nabla E\neq 0$, the OFE imply the MEE. 

Where $\nabla E=0$, the identity is empty, and hence the **MEE** must be imposed separately.

---

## Step 4. The uniform-entropy limit gives the vacuum Einstein field equation

Impose the regime in which the entropy field has relaxed to a uniform equilibrium value:

$$
E=E_0,\qquad \nabla_\mu E=0,\qquad \Box E=0
$$

**MEE in this limit.** 

Both derivative terms vanish, leaving

$$
\mathcal U'(E_0)=0
$$

Hence, $E_0$ must be an equilibrium of the total potential. This is the condition $E_0=E_\ast$ from the equilibrium definition, and it ensures the limit is self-consistent.

**OFE in this limit.** 
The kinetic part of 

$T^{(E)}_{\mu\nu}$ 

vanishes and only the potential remains. 

Define $\Lambda_{\text{eff}}\equiv\mathcal U(E_0)$, 

a constant:

$$
\alpha\,G_{\mu\nu}=-\tfrac12\\Lambda_{\text{eff}}g_{\mu\nu}
\\\Longrightarrow\\
\boxed{G_{\mu\nu}+\Lambda g_{\mu\nu}=0,\qquad \Lambda=\frac{\Lambda_{\text{eff}}}{2\alpha}}
$$

**This is Einstein's vacuum field equation with a cosmological constant.**
---

## Step 5. Adding matter gives the full Einstein equations

The action above contains no matter **[The reader should note that our derivation here is an elementary one, particularly as we have delibrately avoided invoking mass derivation and inclusion via the fiber bundle integral formalism employed in the rigorous derivations of the LHS and RHS of the Einstein Field Equations (EFE), where Obidi shows how both the geometric LHS and the stress energy-matter RHS of the Einstein Field Equations can be derived rigorously purely from the entropic principles of the Theory of Entropicity (ToE)].** 

Thus, with the above highlighted note in mind, we now add a standard matter action $S_{\text{m}}$ that does not couple directly to $E$, and define

$$
T^{(\text{m})}_{\mu\nu}\equiv-\frac{2}{\sqrt{-g}}\frac{\delta S_{\text{m}}}{\delta g^{\mu\nu}}
$$

The metric variation then gives

$$
\alpha G_{\mu\nu}=T^{(E)}_{\mu\nu}+\tfrac12 T^{(\text{m})}_{\mu\nu}
$$

In the uniform limit of Step 4, and with the standard normalization $\alpha=\dfrac{1}{16\pi G}$:

$$
\boxed{G_{\mu\nu}+\Lambda g_{\mu\nu}=8\pi G T^{(\text{m})}_{\mu\nu},\qquad \Lambda=8\pi G\Lambda_{\text{eff}}\,}
$$

These are the famous **Einstein's field equations of General Relativity (GR)**, with the **cosmological constant (CC)** identified as **the equilibrium value of the entropic potential in the Theory of Entropicity (ToE).**

---

## Step 6. Beyond the limit: what the entropic gradients add

If $E$ is not uniform, the OFE keep the extra source $T^{(E)}_{\mu\nu}$:

$$
G_{\mu\nu}+\Lambda g_{\mu\nu}=8\pi G T^{(\text{m})}_{\mu\nu}+16\pi G\delta T^{(E)}_{\mu\nu}
$$

where 

$\delta T^{(E)}_{\mu\nu}$ 

collects the gradient terms and the deviation of 

$\mathcal U$ from $\Lambda_{\text{eff}}$. 

Einstein's equations are the **leading-order**, **near-equilibrium description**. 

**The entropic corrections to Einstein's General Relativity (GR) are therefore what constitute the new physics introduced by Obidi's Theory of Entropicity (ToE), and they vanish as $\nabla E\to0$.**

---

## Step 7. Including the spectral (metric-dependent) part

For a general $V_{\text{dist}}(E\Vert E_{\text{ref}} g_{\mu\nu})$, 

define

$$
\Sigma_{\mu\nu}\equiv\frac{1}{\sqrt{-g}}\frac{\delta}{\delta g^{\mu\nu}}\int d^4x\sqrt{-g}V_{\text{dist}}
$$

The **OFE** keep the same form with

$$
T^{(E)}_{\mu\nu}=-\beta\Big(\nabla_\mu E\nabla_\nu E-\tfrac12 g_{\mu\nu}(\nabla E)^2\Big)-\tfrac12 g_{\mu\nu}U_{\text{loc}}+\Sigma_{\mu\nu}
$$

and the **MEE** becomes 

$2\beta\Box E+U_{\text{loc}}'+\delta V_{\text{dist}}/\delta E=0$.

Step 3 generalizes by a symmetry argument. If $S_{\text{Obidi}}$ is **diffeomorphism-invariant** (every term built covariantly from $E$ and $g_{\mu\nu}$), then **Noether's second theorem** gives the identity

$$
\nabla^\mu\!\left(\frac{1}{\sqrt{-g}}\frac{\delta S}{\delta g^{\mu\nu}}\right)\\propto\\frac{1}{\sqrt{-g}}\frac{\delta S}{\delta E}\\nabla_\nu E
$$

So, the same statement holds: the **OFE** are consistent exactly when the **MEE** holds. In the uniform limit, then, we must have:

$\Sigma_{\mu\nu}\to-\tfrac12 g_{\mu\nu}V_{\text{dist}}$ 

and Step 4 goes through unchanged.

----

## Logical Summary of the derivation of Einstein field equations from the Obidi Action Principle (OAP) of ToE

1. Vary $E$ to get the **MEE**, the entropy-field equation.

2. Vary $g^{\mu\nu}$ to get the **OFE**, in which curvature equals an entropic stress–energy tensor.

3. The Bianchi identity shows the **MEE is the integrability condition of the OFE**.

4. In the uniform-equilibrium limit, the MEE reduces to $\mathcal U'(E_0)=0$ and the OFE reduce to $G_{\mu\nu}+\Lambda g_{\mu\nu}=0$.

5. Adding matter gives $G_{\mu\nu}+\Lambda g_{\mu\nu}=8\pi G T^{(\text{m})}_{\mu\nu}$, so **Einstein's field equations are the equilibrium limit of the OFE**.


### Notes: We would like to add the following few points about what we have done in the above derivation:

- **The Einstein tensor comes from the $\alpha R$ term in the action.** As written, Step 2 produces $G_{\mu\nu}$ because the Local Obidi Action includes a **Hilbert-type term by construction**. Thus, this derivation shows that **General Relativity (GR)** is recovered in the **uniform-entropy limit**, and that the **MEE** and **OFE** are mutually consistent. It does not show that $R$ itself emerges from entropy. That stronger claim is what the **Obidi–Einstein Correspondence** (**OEC**) derivations in the **ToE Letters III and IIIA** aim at **(and of course the formidable fiber bundle integral formalism and the information geometry methodology utilized by Obidi to generate mass and [physical] spacetime geometry).
**
- **Step 5 is a direct addition without invoking the rigorous fiber bundle integral formulations of Obidi in the derivation and inclusion of mass terms in the Obidi's ToE methodology.** In other writings, Obidi treats the reduction to GR for the gravitational sector, with an effective cosmological term, and does not explicitly include a matter action. Adding minimally coupled matter is the standard route to the full Einstein equations, and it is a modeling choice one may wish to state explicitly.

- **Steps 1 to 4 include sign(s) with some freedom**, so the equations [may] differ from what the reader may be accustomed to in the literature. 
