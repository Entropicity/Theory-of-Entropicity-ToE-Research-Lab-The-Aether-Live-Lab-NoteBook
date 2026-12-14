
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

## 6. Master Entropic Equation (variation with respect to $E$)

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

## 7. Obidi Field Equations: Einstein-like Sector (variation with respect to $g^{\mu\nu}$)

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
````

