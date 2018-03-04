These are my rough notes on first-order logic. They'll be polished up and published sometime in the near future.

---

Propositional logic dealt with, well, propositions. First-order logic allows us to work with single-variable predicates ("propositions without the subject"), or multi-variable relations (e.g., "`x` is father of `y`", multivariable generalizations of predicates). But there is more, we also bound variables by quantifiers.

The basic game plan is to introduce the syntax and semantics of first-order logic. Then, just as we had normal forms for propositional logic, we will introduce the normal form most relevant for first-order logic: Prenex normal form. This allows us to consider several different approaches to proving the satisfiability of a given formula. Unlike propositional logic, semantics plays a more important role in first-order provers.

# Syntax and Semantics
## Syntax

We have non-logical variables be **"terms"** which are either variables, or a function applied to any number of other "arguments" of terms:

```haskell
data Term = Var string       --- Var variable_name
          | Fn string [Term] --- Fn function_name arguments

instance Show Term where
  show Var x = x
  show Fn f args = f ++ "[" ++ concat (intersperse ", " (map show args)) ++ "]"
```

We also have relations which take in some list of terms and returns some boolean, which we represent as

```haskell
data Fol = R string [Term] --- R relation_name arguments

instance Show Fol where
  show R pred args = if length args == 0 
                     then show pred 
                     else show pred ++ "(" ++ concat (intersperse ", " (map show args)) ++ ")"
```

So we revise our `Formula` datatype, specifically `Atom` from being a `PropVar`:

```haskell
data Formula = F
             | T
             | Atom PropVar
             -- snip
```

to now being a `Fol`

```haskell
data Formula = F
             | T
             | Atom Fol -- diff
             -- snip
```

**Exercise.** Complete the following code implementation for the free variables of a term. We really have a typeclass `Fv` that provides the functionality to get the free variables for...something. We can get the free variables in a formula, in a term, and the basic definition is given an expression `x`, we inductively define it as:

- `fv (Var z) = Set.singleton z`
- `fv (Not fm) = fv fm`
- `fv (Binop fm1 fm2) = union (fv fm1) (fv fm2)` where `Binop` could be `Implies`, `Iff`, `And`, `Or`
- `fv (Exists x fm) = Set.Delete x (fv fm)`
- `fv (Forall x fm) = Set.Delete x (fm fm)`

So we expect to have the typeclass

```haskell
type Var = string

class Fv a where
  fv :: a -> Data.Set Var

instance Fv Term where
  -- fill in blank

instance Fv Formula where
  -- fill in blank

instance Fv a => Fv [a] where
  fv = Set.unions . map fv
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

**Exercise.** It is useful to substitute terms for variables in a formula, a term, etc. So lets create a typeclass doing this

```haskell
class Subst a where
  subst :: Data.Map Var Term -> a -> a
  -- subst env x = ...

instance Subst Term where
  subst env (Var x) = -- fill in blank
  subst env (Fn f args) = Fn f $ map (subst env) args

instance Subst Formula where
  -- fill in blank
```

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

But first, lets write a few helper functions down:

```haskell
hasQuantifier :: Formula -> Bool
hasQuantifier fm = case fm of
  T -> False
  F -> False
  (Atom _) -> False
  (Exists _ _) -> True
  (Forall _ _) -> True
  (And p q) -> (hasQuantifier p) || (hasQuantifier q)
  (Or p q) -> (hasQuantifier p) || (hasQuantifier q)
  (Iff p q) -> (hasQuantifier p) || (hasQuantifier q)
  (Implies p q) -> (hasQuantifier p) || (hasQuantifier q)

isPrenex :: Formula -> Bool
isPrenex (Exists _ p) = isPrenex p
isPrenex (Forall _ p) = isPrenex p
isPrenex fm = not $ hasQuantifier fm

--- get the "body" of a formula in Prenex Normal Form
--- for formulas not in PNF, returns Nothing.
matrix :: Formula -> Maybe Formula
matrix (Forall _ fm) = matrix fm
matrix (Exists _ fm) = matrix fm
matrix fm = if hasQuantifier fm
            then Nothing
            else Just fm
```

## Conversion to PNF

The algorithm consists of three steps:

1. Simplify away `T`, `F`, vacuous quantifications, etc.
2. Eliminate Implication and equivalence, push down negations (i.e., transform the formula to negation normal form).
3. Pull out quantifiers.

So the conversion is basically `pnf = prenex . nnf . simplify`, a simple composition of three simple functions.

**Step 1: Simplify.** The simplification algorithm consists of two steps:

```haskell
--- simplify' removes extraneous quantifiers, if here are any
--- otherwise it simply uses the NNF simplify algorithm
simplify' :: Formula -> Formula
simplify' Forall x p = if x `elem` (fv p) then fm else p
simplify' Exists x p = if x `elem` (fv p) then fm else p
simplify' fm = NNF.simplifyProp fm

simplify :: Formula -> Formula
simplify (Not p) = simplify' $ Not $ simplify p
simplify (And p q) = simplify' $ And (simplify p) (simplify q)
simplify (Or p q) = simplify' $ Or (simplify p) (simplify q)
simplify (Implies p q) = simplify' $ Implies (simplify p) (simplify q)
simplify (Iff p q) = simplify' $ Iff (simplify p) (simplify q)
simplify (Forall x p) = simplify' $ Forall x (simplify p)
simplify (Exists x p) = simplify' $ Exists x (simplify p)
simplify fm = fm
```

**Step 2: NNF.** Recall de Morgan's laws, when pushing down negation to the atoms:

```haskell
Not (p_1 && p_2 && ... && p_N) == (Not p_1) || (Not p_2) || ... || (Not p_n)
Not (p_1 || p_2 || ... || p_N) == (Not p_1) && (Not p_2) && ... && (Not p_n)
```

We also have de Morgan's laws for quantifiers

```haskell
Not (Forall x p) == Exists x (Not p)
Not (Exists x p) == Forall x (Not p)
```

Let `Prop.nnf` be the conversion of a formula to NNF as defined for propositional logic, then we have the following:

```haskell
nnf :: Formula -> Formula
nnf fm = case fm of
  -- the cases covered by Prop.nnf omitted
  Forall x p -> Forall x $ nnf p
  Exists x p -> Exists x $ nnf p
  Not (Forall x p) -> Exists x (nnf $ Not p)
  Not (Exists x p) -> Forall x (nnf $ Not p)
  _ -> fm
```

**Step 3: Pull Quantifiers.** At this point, we've transformed our given formula into negation normal form...so the only connectives we have left are `And`, `Or`, and `Not`.

We should really think of `Forall` as a "continuous version" of conjunction. Think about a discrete sequence of terms `t_1`, `t_2,` ..., indexed by natural numbers. Then `p[t_1] && p[t_2] && ...` is a "discrete analog" of the universal quantifier. When we take the "continuum limit" with a "space filling curve" parametrization of terms, we get precisely `Forall t p[t]`.

Similarly, `Exists` is the "continuous version" of disjunction.

This is not mere idle chat, either; we have actual distribution laws of the form `And (Forall x p) (Forall y q) == Forall x (And p q)`, and similarly `Or (Exists x p) (Exists y q) == Exists x (Or p q)`.

```haskell
prenex :: Formula -> Formula
prenex (Forall x p) = Forall x (prenex p)
prenex (Exists x p) = Exists x (prenex p)
prenex (And p q) = pullquants $ And (prenex p) (prenex q)
prenex (Or p q) = pullquants $ Or (prenex p) (prenex q) 
prenex fm = fm

pullquants :: Formula -> Formula
pullquants fm = case fm of
  And (Forall x p) (Forall y q) -> pullq (True,True) fm Forall And x y p q
  Or (Exists x p) (Exists y q)  -> pullq (True,True) fm Exists Or x y p q
  And (Forall x p) q            -> pullq (True,False) fm Forall And x x p q
  And p (Forall y q)            -> pullq (False,True) fm Forall And y y p q
  Or (Forall x p) q             -> pullq (True,False) fm Forall Or x x p q
  Or p (Forall y q)             -> pullq (False,True) fm Forall Or y y p q
  And (Exists x p) q            -> pullq (True,False) fm Exists And x x p q
  And p (Exists y q)            -> pullq (False,True) fm Exists And y y p q
  Or (Exists x p) q             -> pullq (True,False) fm Exists Or x x p q
  Or p (Exists y q)             -> pullq (False,True) fm Exists Or y y p q
  _ -> fm

type Var = string
-- Foldable Var generalizes collections of Var, e.g., [Var], Data.Set Var, etc., are all acceptable (I hope)
variant :: Var -> Foldable Var -> Var
variant x env = if x `elem` env
                then variant (x ++ "'") env
                else x

(⟾) :: Ord a => a -> b -> Map a b
(⟾) = Map.singleton 

pullq :: (Bool, Bool) -> Formula 
      -> (Var -> Formula -> Formula) 
      -> (Formula -> Formula -> Formula) -> Var -> Var
      -> Formula -> Formula -> Formula
pullq (l,r) fm quant op x y p q =
  let z = variant x (fv fm) 
      p' = if l then subst (x ⟾ Var z) p else p
      q' = if r then subst (y ⟾ Var z) q else q in
  quant z (pullquants(op p' q'))
```

**Ta-Duh:**

```haskell
pnf :: Formula -> Formula
pnf = prenex . nnf . simplify
```

# Skolemization

So, converting a generic first-order formula to Prenex normal form will give us something that looks like:

```
PrenexFormula = [Quantifier Variable] NNFFormula
```

Skolemization eliminates existential quantifiers by replacing the (existentially quantified) variables with constants. This process does not produce a logically equivalent formula, but an equisatisfiable one.

The basic idea is to replace 

`Forall \vec{x}, Exists y, P[\vec{x}, y]` 

(where `Forall \vec{x} = Forall x_1, Forall x_2, ..., Forall x_n`) with the expression 

`Exists f, Forall \vec{x} P[\vec{x}, f(\vec{x})]` 

(where `f(\vec{x}) = f(x_1, ..., x_n)`). The predicate `P[\vec{x}, y]` may include more quantifiers, but it is assumed to be in Prenex normal form.



## References

- Reihnhold Letz, 
  "First-Order Calculi and Proof Procedures for Automated Deduction".
  [Thesis](http://www2.tcs.ifi.lmu.de/~letz/diss.pdf)

### Skolemization

- Chapter 5 of _Handbook of Automated Reasoning_, Volume 1 [eprint](https://www.mpi-inf.mpg.de/~weidenb/publications/handbook99small.ps.gz)
- https://mathoverflow.net/questions/114083/why-skolemization
- http://www.ccs.neu.edu/home/rjw/csg120/programs/logic/skolem.handout
- http://resources.mpi-inf.mpg.de/departments/rg1/teaching/autrea-ss10/script/lecture10.pdf
- http://www.cs.toronto.edu/~sheila/384/w11/Lectures/csc384w11-KR-tutorial.pdf

### Herbrand's Theorem

- Andrés R. Raggio,
  "A simple proof of Herbrand's theorem".
  _Notre Dame J. Formal Logic_ **15** 3 (1974) 487-488, [eprint](https://projecteuclid.org/euclid.ndjfl/1093891413).
- Claus-Peter Wirth,
  "Herbrand's Fundamental Theorem - an encyclopedia article".
  Eprint [arXiv:1503.01412](https://arxiv.org/abs/1503.01412)

### Analytic Tableaux
- [From Analytic Tableaux to Gentzen Systems](https://www.cs.cornell.edu/home/kreitz/Teaching/CS486/notes-09.pdf) (pdf) discusses explicitly the duality between the method of Analytic Tableaux and Sequent Calculus
- Michael Peter Lettmann, Nicolas Peltier,
  "A Tableaux Calculus for Reducing Proof Size".
  [arXiv:1801.04163](https://arxiv.org/abs/1801.04163), apparently resolution methods produce more compact proofs than tableaux methods