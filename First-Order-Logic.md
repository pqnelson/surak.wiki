These are my rough notes on first-order logic. They'll be polished up and published sometime in the near future.

---

Propositional logic dealt with, well, propositions. First-order logic allows us to work with single-variable predicates ("propositions without the subject"), or multi-variable relations (e.g., "`x` is father of `y`", multivariable generalizations of predicates). But there is more, we also bound variables by quantifiers.

The basic game plan is to introduce the syntax and semantics of first-order logic. Then, just as we had normal forms for propositional logic, we will introduce the normal form most relevant for first-order logic: Prenex normal form. This allows us to consider several different approaches to proving the satisfiability of a given formula. Unlike propositional logic, semantics plays a more important role in first-order provers.

# Syntax and Semantics
## Syntax

We have non-logical variables be **"terms"** which are either variables, or a function applied to any number of other "arguments" of terms:

```haskell
data term = Var string       --- Var variable_name
          | Fn string [term] --- Fn function_name arguments
```

We also have relations which take in some list of terms and returns some boolean, which we represent as

```haskell
data fol = R string [term] --- R relation_name arguments
```

## Semantics

We have, syntactically, three nouns: functions, predicates/relations, and variables. We need to specify what these mean, and we use two functions to do so:

1. **Interpretations** specify the meaning of functions and predicates
2. **Valuations** specify the meaning of variables

**Definition.** An **"Interpretation"** _M_ consists of

- a nonempty set _D_ called the "Domain" of the interpretation (all values of the terms live in _D_)

equipped wih

- a mapping of each N-ary function `f` to a function <i>f<sub>M</sub></i>: <i>D<sup>n</sup></i> -> _D_
- a mapping of each N-ary relation `P` to a function <i>P<sub>M</sub></i>: <i>D<sup>n</sup></i> -> `{true, false}`.

(End of Definition)

For us, since we have a `Term` as a single type, we will define a "valuation" slightly more generously.

**Definition.** In a given interpretation _M_ (over domain _D_), a **"Valuation"** is a function on terms defined as follows:

1. On variables, it is simply an assignment of a variable to a value in the domain `v : Var x -> D`
2. On functions, it is inductively defined using the interpretation _M_ to evaluate the functions (and any arguments which are themselves functions), and `v` to evaluate any arguments which are variables.

(End of Definition)

# Prenex Normal Form

The basic idea is to rewrite a first-order formula to schematically look like:

```
Quantifier var-1, ..., Quantifier var-N, quantifier-free-formula
```

This normal form is called **"Prenex Normal Form"**.

The basic algorithm is a three-step algorithm:

```haskell
prenex :: Formula -> Formula
prenex = pull_quantifiers . nnf . simplify
```

# Skolemization

So, converting a generic first-order formula to Prenex normal form will give us something that looks like:

```
PrenexFormula = [Quantifier Variable] NNFFormula
```

Skolemization eliminates existential quantifiers by replacing the (existentially quantified) variables with constants. This process does not produce a logically equivalent formula, but an equisatisfiable one.

The basic algorithm is to replace `Forall \vec{x}, Exists y, P[\vec{x}, y]` (where `Forall \vec{x} = Forall x_1, Forall x_2, ..., Forall x_n`) with the expression `Exists f, Forall \vec{x} P[\vec{x}, f(\vec{x})]` (where `f(\vec{x}) = f(x_1, ..., x_n)`). The predicate `P[\vec{x}, y]` may include more quantifiers, but it is assumed to be in Prenex normal form.

## References
- Chapter 5 of _Handbook of Automated Reasoning_, Volume 1 [eprint](https://www.mpi-inf.mpg.de/~weidenb/publications/handbook99small.ps.gz)
- https://mathoverflow.net/questions/114083/why-skolemization
- http://www.ccs.neu.edu/home/rjw/csg120/programs/logic/skolem.handout
- http://resources.mpi-inf.mpg.de/departments/rg1/teaching/autrea-ss10/script/lecture10.pdf
- http://www.cs.toronto.edu/~sheila/384/w11/Lectures/csc384w11-KR-tutorial.pdf