# Research note 260 — Structural number sequence: zero, geometry, composition, inverse, and opposition

**Status:** Conceptual structural proposal; definitions partly supplied by the researcher, algebraic interpretation not yet fixed.  
**Date:** 2026-12-15

## Abstract

This note records a proposed interpretation of the integers 0 through 9 as structural roles rather than merely numerical magnitudes. The sequence begins with absence and elementary geometry, proceeds through composite structures, and introduces inverse, addition, and opposition. The purpose is to preserve the researcher's definitions while identifying the mathematical data still required before the proposal can be treated as an algebra or a formal theory.

The proposal is not asserted to replace conventional arithmetic. A structural role assigned to a numeral is distinct from the numeral's usual value.

## 1. Researcher's proposed 0–9 assignments

The starting assignments are:

| Numeral | Proposed structural role |
|---:|---|
| 0 | Nothing |
| 1 | A point |
| 2 | A line |
| 3 | A triangle |
| 4 | Two squared |
| 5 | An inverse of six's structure |
| 6 | Three and two |
| 7 | Three and two squared |
| 8 | Adding |
| 9 | Opposite |

These are recorded as primary proposal statements. In particular, the meaning of 5 is not narrowed to additive inverse, multiplicative reciprocal, reflection, or any other conventional operation without further definition. Likewise, 9 is recorded as “opposite,” not automatically identified with unary negation.

## 2. Typed separation of roles

A formal development should distinguish at least three types:

1. **Structural objects:** point, line, triangle, and other geometric or relational configurations.
2. **Structural constructions:** composition or combination of existing objects.
3. **Structural operations:** addition-like combination, inversion, and opposition.

Let \(\mathsf{Obj}\) be a type of structures and \(\mathsf{Op}\) a type of transformations. A numeral's proposed role is then a typed assignment, not necessarily an element of one homogeneous set.

For example, the point, line, and triangle can be represented by typed geometric data:

- Point: \(P=(p)\), where \(p\) is a location in a specified space.
- Line: \(L(P_1,P_2)\), with distinct points \(P_1,P_2\), or a suitable affine line object.
- Triangle: \(\triangle(P_1,P_2,P_3)\), with three non-collinear vertices.

The non-collinearity condition matters: three points do not define a nondegenerate triangle if they lie on one line.

The word “line” also needs a convention: an infinite affine line, a line segment, or an oriented connection are different objects.

## 3. Composite roles 4, 6, and 7

The expressions “two squared,” “three and two,” and “three and two squared” are retained literally at this stage.

For bookkeeping only, introduce an as-yet-undefined structural composition symbol \(\otimes\). Candidate encodings are:

\[
S_4 \overset{?}{=} S_2\otimes S_2,
\]

\[
S_6 \overset{?}{=} S_3\otimes S_2,
\]

\[
S_7 \overset{?}{=} S_3\otimes(S_2\otimes S_2).
\]

The question marks are essential. These are proposed formal translations, not established equalities. Before accepting them, define whether “squared” means Cartesian product, self-composition, dimension, repetition, area-like construction, or another operation. Also define whether “three and two” means ordered pair, product, union, incidence, or a geometric construction.

If \(\otimes\) is noncommutative, the order of composition matters. If it is associative, parentheses can be removed; neither property is assumed.

## 4. Inverse role 5

Let \(\mathcal I\) denote a candidate inverse operation on an appropriate domain. The proposal says that 5 is an inverse of the structure assigned to 6.

A provisional notation is

\[
S_5 \overset{?}{=} \mathcal I(S_6).
\]

The domain and codomain of \(\mathcal I\) must be specified. Possible but distinct meanings include:

- an inverse transformation;
- a reciprocal under a multiplication-like operation;
- an orientation reversal;
- a reflection or dual structure;
- a structural operation that undoes a construction.

An involution would satisfy

\[
\mathcal I(\mathcal I(A))=A.
\]

This is a testable algebraic property, not part of the initial definition. Some inverses are partial, and some transformations are not invertible.

## 5. Addition role 8 and opposite role 9

Let \(\oplus\) be a candidate structural-combination operation associated with 8. Let \(\mathcal O\) be a candidate opposition operation associated with 9.

These symbols are placeholders pending definitions.

Questions to resolve include:

- Is \(\oplus\) a binary operation on structures, or an operation that constructs a new structure from a list of components?
- Is it associative?
- Is it commutative?
- Does it have an identity structure?
- Does opposition reverse orientation, order, sign, or a transformation?
- Does combining a structure with its opposite yield an empty structure, an identity transformation, or a balanced but nonempty structure?

Do not identify “nothing,” the empty structure, the zero value, and the identity operation by default.

## 6. Four distinct zero-related notions

The proposal defines 0 as nothing. Formal mathematics distinguishes several nearby concepts:

1. **Absence:** no object is under consideration.
2. **Empty set:** a set with no members, \(\varnothing\). It is itself a mathematical object.
3. **Zero quantity:** a value such as \(0\) in an additive number system.
4. **Identity operation:** a transformation \(\mathrm{id}\) satisfying \(\mathrm{id}(A)=A\).

In an additive group, zero is the identity element of addition. In a category, an identity morphism preserves its object. Neither is the same as absence.

The researcher's “0 = nothing” remains the proposed foundational meaning. The other notions are distinguished so that any later mapping between them must be explicitly justified.

## 7. Candidate algebraic tests

Once the operations are defined, test rather than assume the following:

**Closure:** Does \(A\oplus B\) remain in the chosen class of structures?

**Associativity:**
\[
(A\oplus B)\oplus C=A\oplus(B\oplus C).
\]

**Commutativity:**
\[
A\oplus B=B\oplus A.
\]

**Identity:** Is there a structure \(E\) such that
\[
A\oplus E=E\oplus A=A?
\]

**Inverse:** Is there an operation or structure \(A^{-1}\) such that
\[
A\oplus A^{-1}=E?
\]

**Opposition:** Is \(\mathcal O(\mathcal O(A))=A\)? Does opposition preserve size or incidence? Does it reverse orientation?

The answers may differ across structural domains. For example, rotations compose noncommutatively in three dimensions, while ordinary real-number addition is commutative.

## 8. Geometry does not by itself establish arithmetic

A point has dimension zero, a line has dimension one, and a nondegenerate triangle occupies a two-dimensional affine plane. But the triangle is not simply “the next dimension” after a line: it is a two-dimensional shape defined by vertices and edges.

Similarly, “two squared” conventionally evaluates to four, but a structural interpretation of 4 requires specifying what is being squared and in which algebra or construction.

The proposal may encode dimension, incidence, cardinality, composition, or several of these at once. These interpretations must be separated before proofs are attempted.

## 9. Proposed working principle: typed structural numerals

**Principle 260.1 — Typed Structural Role.** A numeral may be assigned a structural role, but a valid formal system must specify the type of the represented object or operation, its construction rules, and the equality relation used to compare results.

This principle is a methodological proposal. It prevents category errors such as composing an operation with a point as though both were elements of the same set.

## 10. Immediate research program

1. Fix the geometric meaning of 1, 2, and 3, including the ambient space and degeneracy rules.
2. Define exactly what “two squared” means for 4.
3. Define the operation joining “three and two” for 6.
4. Define “three and two squared” for 7 and determine whether it is ordered.
5. Define the inverse relation intended by 5 and test whether it is partial, total, or involutive.
6. Define addition for 8, including its input and output types.
7. Define opposition for 9 and determine whether it reverses orientation, order, sign, or structure.
8. Decide whether 0 denotes absence, an empty object, a zero value, or a foundational pre-structural condition; retain distinctions until a mapping is proved.

## 11. Epistemic status

- Researcher's numeral-role assignments: **DEFINITION / PROPOSAL**.
- Placeholder encodings using \(\otimes\), \(\mathcal I\), \(\oplus\), and \(\mathcal O\): **PROVISIONAL NOTATION**.
- Group, ring, category, or geometric-algebra interpretation: **UNESTABLISHED**.
- Physical interpretation: **UNESTABLISHED**.
- Formal proof or Lean verification: **NOT YET PERFORMED**.

The next useful result is not a claim that the sequence already forms an algebra. It is a precise typed definition of each construction and operation, followed by tests of closure, identity, inverse, opposition, and compositional consistency.
