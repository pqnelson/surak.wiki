# Foundations

Automated theorem provers are built atop certain foundations of mathematics, either type theory or set theory. Most use type theory, as it is more computationally friendly. The only one (that I know of) which uses set theory is Mizar.

# LCF Family

The LCF family of automated theorem provers is built atop type theory. In a sense, it is the "Unix" of automated theorem provers: one of the earliest "modern" ones, gave rise to a clan of descendents, etc. Early LCF was implemented in the ML programming language (ML for "metalanguage", which evolved into StandardML and OCaml). A small kernel is a signature of the LCF prover.

The "trusted" kernel is a module consisting of:

- Inference rules: functions taking several `thm` terms and returning a `thm`.
- Axioms: ML terms of type `thm`.
- Axiom schema: functions returning a `thm`.

The kernel is as small as possible (to minimize the possibility of bugs, inconsistency, etc.). From this, we construct a number of "helper functions" (derived inference rules, axiom schemas, etc.) which completes the proof calculus.

The LCF prover begins proving a theorem by constructing a "goal" (a formula which is to be proven), and a "tactic" transforms the goal using already proven statements. In this sense, we keep transforming ("refining") the goal until we get a tautology or something trivially true. This is what I think is meant by "backwards proof", this iteratively transforming the goal until we're done with the proof. (Really, this is what mathematicians do, when trying to prove `p and q`, we need to prove `p` and then we need to prove `q` (or swap the order), which is the ∧-introduction rule in natural deduction "backwards".)

So in short, the LCF paradigm consists of (i) a minimal trusted kernel based on some proof calculus, (ii) a library of derived rules and axioms, (iii) refinement rules to transform goals using the library and kernel.

**References**

- Lawrence Paulson, [Computational Logic: Its Origins and Applications](https://arxiv.org/abs/1712.04375).
- Jon Sterling's [Implementing Inference Rules in Standard ML](https://github.com/jonsterling/lcf-sequent-calculus-example) for an example of an LCF prover using sequent calculus for its proof theoretic underpinnings.
- John Harrison's _Handbook of Practical Logic and Automated Reasoning_, chapter 6, for an LCF based on Hilbert systems

## HOL Family

Gordon, who invented the LCF prover, refined the foundations to higher order logic (a.k.a., [simple type theory](https://plato.stanford.edu/entries/type-theory-church/) with polymorphic type variables). In some sense, the HOL family is a genetic descendent of the LCF prover (just as BSD is a genetic descendent of Unix).

There are three basic datatypes of HOL: `Term`, `Type`, and `Theorem`. The rules allowed are basically what one would expect from a generic typed lambda calculus with equality.

**References**

- M. J. C. Gordon and T. F. Melham.
  _Introduction to HOL: A Theorem Proving Environment for Higher Order Logic_.
  Cambridge University Press, 1993.
- Michael Gordon,
  "From LCF to HOL: a short history".
  In _Proof, Language, and Interaction_ (eds. G. Plotkin, Colin P. Stirling, Mads Tofte). MIT Press, 2000
  [Eprint](http://www.cl.cam.ac.uk/archive/mjcg/papers/HolHistory.html)
- John Harrison,
  [HOL Light: An Overview](http://www.cl.cam.ac.uk/~jrh13/papers/hollight.html).
  Proceedings of TPHOLs 2009, the 22nd International Conference on Theorem Proving in Higher Order Logics. Springer LNCS 5674, pp. 60-66. 
- Freek Wiedijk,
  [Stateless HOL](https://arxiv.org/abs/1103.3322)

**Higher Order Logic References**

- P.B. Andrews,
  _An Introduction to Mathematical Logic and Type Theory: To Truth Through Proof_. 
  Academic Press, 1986.
- A. Church,
  "A formulation of the Simple Theory of Types.
  _Journal of Symbolic Logic_ **5** (1940) 56–68.

**Implementations**

- [HOL4](https://hol-theorem-prover.org/)
- [HOL Light](http://www.cl.cam.ac.uk/~jrh13/hol-light/), possibly the smallest HOL kernel imaginable
- [HOL Zero](http://www.proof-technologies.com/holzero/)
- [Mosquito](https://bitbucket.org/MosquitoProofAssistant/mosquito/overview)

## Isabelle

Originally conceived as an LCF-style logical framework. (Remember, a "logical framework" is a dependent type theory which can encode a given logical system.) As I understand it, this works by adding a "metalogic" layer (whereas LCF-inspired provers just have an "object language" and a "metalanguage").

## Coq

Perhaps the most popular theorem prover today, Coq began around 1984 in the style of LCF (so, to carry on the Unix analogy, if HOL is BSD, then Coq is Linux: a "clone" without genetic relation to the original, which has been extended quite beyond the original).

The foundations of Coq, however, is some stronger flavor of [dependent type](https://en.wikipedia.org/wiki/Dependent_type) theory (specifically a predicative version of the [Calculus of Inductive Constructions](https://en.wikipedia.org/wiki/Calculus_of_inductive_constructions)), and works in the tradition of the [Curry-Howard isomorphism](https://en.wikipedia.org/wiki/Curry%E2%80%93Howard_correspondence). So the "engine" is _entirely different_ than HOL, very much as Linux is _entirely different_ "under the hood" than BSD.

The type theory is not quite predicative ("objects are not allowed to be defined using quantification over the domain to which the object belongs") but it is intentional ("equality between functions is not just determined by whether the values of the functions coincide").

# Mizar

Mizar most closely resembles how mathematicians write proofs (i.e., it has a "declarative style"). It is one of the few proof assistants with such a style. The foundations are also familiar to mathematicians, for the most part, it's a [flavor of set theory](https://en.wikipedia.org/wiki/Tarski%E2%80%93Grothendieck_set_theory) with an additional exotic axiom: for every set _X_, there is another set _Y_ which is a [universe](https://en.wikipedia.org/wiki/Grothendieck_universe) for _X_.

Although the "library" of proven theorems is freely available as the MML (Mizar Mathematical Library), the source code for the Mizar prover is not. (If one becomes a member of the Mizar society, after publishing several contributions to the MML, then one has access to the source code for the prover; becoming a member is not free, but it is cheap (10PLN, approximately $5 per month, if memory serves).)

The foundations for Mizar is strictly set theoretic, but also has "soft types" to speed up verification. Mizar was, if not the first, one of the earliest proof assistants to implement this feature (see Wiedijk's paper on this).



**Mizar Code**

- [Mizar Mathematical Library (MML)](http://mizar.uwb.edu.pl/version/current/mml/)
- [Mizar Homepage](http://mizar.uwb.edu.pl/)

**References**

- Ingo Dahn. 
  "Interpretation of a Mizar-like Logic in First Order Logic". 
  Proceedings of FTP 1998. [Eprint](https://www.logic.at/ftp98/papers/dahn.ps.gz) (ps.gz)
- Josef Urban,
  "Translating Mizar for first order theorem provers".
  In A. Asperti, B. Buchberger, J.H. Davenport (Eds.): _MKM 2003_, Lecture Notes in Computer Science series (vol. 2594), pp. 203–215, 2003.
- Josef Urban,
  "Exploring and Combining Deductive and Inductive Reasoning in Large Libraries of Formalized Mathematics".
  Doctoral thesis, 2004 (has more information than "Translating Mizar").
- F. Wiedijk, "Mizar's Soft Type System." In: K. Schneider & J. Brandt (eds.), Theorem Proving in Higher Order Logics 2007, LNCS 4732, 383-399, 2007. [PDF](http://www.cs.ru.nl/~freek/mizar/miztype.pdf)

# References

- John Harrison, Josef Urban and Freek Wiedijk,
  "History of Interactive Theorem Proving".
  In Jörg Siekmann (ed), _Handbook of the History of Logic, vol. 9: Computational Logic_, Elsevier, pp. 135-214 (2014). 
  [Eprint](http://www.cl.cam.ac.uk/~jrh13/papers/joerg.html)
- Wiedijk's preprint on the [Mathematical Vernacular](http://www.cs.ru.nl/~freek/notes/mv.pdf) [pdf]
- Carnegie Mellon's Course "15-815 Automated Theorem Provers" [Lecture Notes](http://www.cs.cmu.edu/~fp/courses/atp/handouts.html)
- [Introduction to Automated Theorem Proving with Logtk](http://cedeela.fr/introduction-to-automated-theorem-proving-with-logtk.html)
- Jean Gallier's book [Logic for Computer Science: Foundations of Automatic Theorem Proving](http://www.cis.upenn.edu/~jean/gbooks/logic.html)
- [Metatheorem Blog](http://blog.metatheorem.org/)