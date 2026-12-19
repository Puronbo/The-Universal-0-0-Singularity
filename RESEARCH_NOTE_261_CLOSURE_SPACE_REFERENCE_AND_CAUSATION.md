# Research note 261 — Closure, interior, spatial occupation, reference, origin, and causation

**Status:** Conceptual synthesis grounded in standard mathematics and physics; USRT principles are proposals, not established physical laws.  
**Date:** 2026-12-19  
**Coverage:** USRT-REAL-588 through USRT-REAL-594

## Abstract

This note consolidates the progression from relational closure to the question of first cause. It separates graph-theoretic cycles from geometric enclosure; a boundary from its interior and occupants; an object from its occupied region and ambient domain; coordinate position from physical relations; selected origins from absolute beginnings; and initial conditions from causes. These distinctions prevent category errors and provide testable definitions for further USRT formalization.

## 1. Closure: element count is not enough

For a simple graph, a cycle is a closed path with no repeated vertices except the starting/ending vertex. The triangle graph is the cycle (C_3), with three vertices and three edges. The three-vertex path (P_3) is open. Thus, three vertices alone do not guarantee closure: the edge arrangement matters.

For a nondegenerate Euclidean triangle, three distinct non-collinear points are joined by three segments. Its area is
\[
A=\frac12\left|(x_2-x_1)(y_3-y_1)-(x_3-x_1)(y_2-y_1)\right|>0.
\]
If the points are collinear, the area is zero and the triangle is degenerate.

A simple closed curve in the plane separates the plane into a bounded interior and an unbounded exterior (Jordan curve theorem). This statement requires a simple closed curve in a plane; an abstract graph cycle, without a geometric embedding, does not by itself define a planar interior. Three is the minimum number of vertices for a nondegenerate polygon, not the only way to create a closed curve: a circle is continuous and has no polygonal vertices. In multigraphs, two vertices with parallel edges can form a cycle of length two under some graph conventions, so the “minimum three” claim is specifically about simple polygonal boundaries / simple graphs.

## 2. Interior, boundary, and occupancy

For a chosen domain (D\subseteq\mathbb R^n) and region (A\subseteq D), distinguish:
- interior \(\operatorname{int}(A)\);
- boundary \(\partial A\);
- exterior relative to the chosen domain, such as \(D\setminus\overline A\);
- material or fields occupying some or all of the region.

A boundary can define a region that is empty of ordinary matter. Empty region is not absolute nothing: it remains a subset of a specified domain with geometric properties. “Inside” and “outside” are relative to the selected region, domain, and system boundary. For a simple closed planar curve, the Jordan theorem gives a particularly clean inside/outside separation.

A hollow vessel illustrates that material, boundary, interior volume, and contents are distinct. Its contents may change while the vessel remains. Its internal volume can be functionally essential even when empty. For a pressure vessel, pressure-volume relations such as (PV=nRT) apply only under the ideal-gas assumptions and with appropriate thermodynamic state variables; the equation does not define the vessel's identity by itself.

## 3. Object, occupied region, and spatial domain

In a classical spatial model, let (D) be the ambient domain and let \(\Omega_O(t)\subseteq D\) be the region occupied by object (O) at time (t). These are distinct modeling entities:
\[
O\ne\Omega_O(t)\ne D.
\]
Moving or removing an object can change occupancy without implying that the ambient domain disappears. This is a statement within the chosen classical spatial model, not a proof that space is a fixed container in fundamental physics.

In general relativity, spacetime geometry is dynamical and coupled to stress-energy through Einstein's field equations. Matter removal is not simply equivalent to deleting a fixed chunk of a background container; the metric and boundary/initial-value problem must be considered. No claim is made here that spacetime is fundamentally substance, container, or emergent relation.

Different physical fields can coexist in the same region, and waves can superpose. The non-overlap condition for ordinary impenetrable bodies is an idealization, not a universal law for every field or material model.

## 4. Position and reference frames

A coordinate position is assigned relative to a coordinate chart or reference frame. Translating coordinates by a constant changes coordinate values but preserves coordinate differences under the same translation:
\[
x'_i=x_i+c,\qquad x'_A-x'_B=x_A-x_B.
\]
In Newtonian inertial frames, a Galilean transformation has the form (x'=x-vt) (plus possible offsets). In special relativity, inertial-frame transformations are Lorentz transformations, not Galilean transformations. In general relativity, coordinates are chart-dependent and physical comparisons require the metric and an operational measurement protocol.

A point can be defined mathematically without designating it as the origin. Choosing an origin is a representational convention. A coordinate value of zero does not mean nonexistence: it may denote a location, zero velocity in a specified frame, or a zero reading under a defined measurement procedure.

The statement “position is relational” needs qualification. Coordinate position depends on a chosen chart/frame, while physical observables and relations are defined by the relevant physical theory and measurement procedure. A coordinate transformation alone does not establish that all spatial properties are merely subjective.

## 5. Different meanings of origin

At least four meanings must be kept distinct:
1. **Coordinate origin:** a selected reference for coordinates.
2. **Construction starting point:** a chosen element from which a construction is described.
3. **Historical beginning:** an earliest event within a specified history or record.
4. **Causal origin:** a condition or event that contributes causally to another event under a specified causal model.

A circle has no uniquely privileged first point, although a parameterization can choose one. A graph cycle can be traversed from any vertex. The chosen starting vertex is not necessarily an intrinsic feature of the unlabelled cycle.

A system can have a specified initial condition for a model without that condition being the absolute beginning of the physical system. For example, (t=0) in a flywheel experiment can be the time the motor is switched on; the motor, flywheel, and laboratory existed before that experimental origin.

## 6. Initial conditions are not the same as causes

For a deterministic dynamical model,
\[
\dot X=F(X,u,t),\qquad X(t_0)=X_0,
\]
the initial state (X_0), the evolution law (F), and the input (u) jointly determine a solution when suitable existence/uniqueness conditions hold. The initial condition specifies the model's starting state; it is not automatically the cause of the system's existence.

Causal claims require more than temporal precedence or a mathematical initial condition. They require a specified causal structure, mechanism or intervention semantics, and assumptions that distinguish causal influence from correlation. In a structural causal model, interventions can be represented with (do(X=x)); the interpretation depends on the model and its assumptions.

Feedback does not mean a system is an uncaused first cause. A feedback loop is a set of mutually coupled causal influences unfolding over time. It can be represented dynamically without asserting that the loop explains its own ultimate existence.

A causal chain may lack a first identifiable event within a model or dataset. That does not prove an infinite past, nor does it prove that a first cause exists. Questions about an absolute first cause are metaphysical unless connected to a well-defined physical model and testable consequences.

## 7. Relationship to the researcher's 0–9 assignments

The researcher's assignments remain:
- 0: nothing;
- 1: point;
- 2: line;
- 3: triangle;
- 4: two squared;
- 5: inverse of six's structure;
- 6: three and two;
- 7: three and two squared;
- 8: adding;
- 9: opposite.

These are structural-role proposals, not conventional arithmetic identities. In particular:
- The 1→2→3 progression can be used as a proposed construction narrative, but it is not a theorem that reality originates from these numerals.
- Three points produce a nondegenerate triangle only with non-collinearity and the required three-edge incidence.
- The role “two squared” for 4 is retained as supplied; it is not silently equated with a geometric square.
- The operation meanings of 5, 8, and 9 remain underdefined.
- “Nothing,” empty set, zero quantity, empty region, and identity transformation remain distinct unless a formal mapping is provided.

A future formalization should use typed objects and operations rather than placing points, geometric structures, and transformations into one undifferentiated set.

## 8. Proposed USRT principles

The following are proposed organizational principles, not established named laws of mathematics or physics:

**588.1 — Relational Closure Principle.** Closure is determined by the arrangement of relations, not merely the number of elements. For a simple polygonal boundary, the vertices and edges must form a nondegenerate simple cycle.

**589.1 — Boundary-Relative Interior Principle.** Interior and exterior are classifications relative to a selected region, boundary, and ambient domain; occupancy is a separate question.

**590.1 — Interior-Structure Independence Principle.** An object's interior geometry and functional organization can matter independently of the material occupying it.

**591.1 — Object–Occupation Separation Principle.** In a specified spatial model, the object, its occupied region, and the ambient domain are distinct entities.

**592.1 — Reference-Dependent Position Principle.** Coordinate values depend on a chosen reference frame or chart; a coordinate change need not represent a physical change.

**593.1 — Origin–Structure Independence Principle.** A structure may admit multiple valid starting points for description or traversal without possessing a unique intrinsic first element.

**594.1 — Initial-Condition–Cause Distinction Principle.** An initial condition specifies a model's starting state; it is not, by itself, a causal explanation of the system's existence or of the state.

## 9. Verification status and research tests

- The graph distinctions between a path and a cycle, the Euclidean triangle area condition, the Jordan curve theorem (under its stated hypotheses), coordinate transformation examples, and the distinction between initial data and a dynamical law are standard mathematical/modeling facts.
- The USRT principles above are proposed summaries and have not been established as new mathematical theorems.
- No physical experiment, numerical simulation, Lean proof, or empirical cosmological test is claimed in this note.
- No conclusion about an absolute origin, absolute nothing, the ultimate nature of space, or a first cause is established.

Recommended next formal tests:
1. Define typed signatures for points, edges, graph paths, cycles, and geometric embeddings.
2. Prove that a nondegenerate triangle's boundary is a simple closed curve in the Euclidean plane.
3. Specify the ambient domain before defining interior and exterior.
4. Model coordinate changes as transformations and identify which observables remain invariant.
5. Separate initial-value problems from causal models and state the assumptions for each.
6. Define the intended meanings of 5, 8, and 9 before attempting algebraic laws.

## 10. Epistemic classification

| Claim class | Status |
|---|---|
| Standard definitions/theorems explicitly stated with hypotheses | Established mathematics |
| Classical mechanics and relativity examples | Established frameworks, subject to their stated regimes |
| Researcher's 0–9 roles | Researcher-supplied definitions/proposals |
| USRT principles 588.1–594.1 | Proposed framework principles |
| Absolute-origin and first-cause conclusions | Open / not established |
| Lean verification, simulation, and physical validation | Not performed |

The purpose of this note is to make the framework more precise, not to promote an unresolved interpretation into a fact.
