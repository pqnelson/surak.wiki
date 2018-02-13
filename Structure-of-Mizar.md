
Chapter 3 of [Mizar in a Nutshell](https://jfr.unibo.it/article/viewFile/1980/1356) gives an overview of the Mizar system, which I found to be interesting.

> # 3. SYSTEM 
> 
> The Mizar verifier consists of several modules responsible for checking various aspects of correctness of Mizar articles. They are: Scanner, Parser, Analyzer, Reasoner, Checker, Schematizer. 
> 
> ## 3.1 Scanner – tokenizer 
> 
> The Scanner reads the source file and slices it into tokens. As the first step, all comments (parts of lines that start with the double colon `::`) are pruned. Next the module analyzes segments of the text delimited by whitespaces and cuts them into tokens – the longest possible strings that can be classified into one of the categories: 
> 
> - _reserved words_ – the full list is provided in Section 2. 
> - _symbols_ – introduced in users’ vocabulary files to denote defined notions; a symbol may contain any characters of the 7-bit ASCII code with codes above 32. 
> - _numerals_ – sequences of digits starting with a non-zero digit (hence `0` is not treated as a numeral); the numeric value of a numeral cannot exceed `32767` (maximal signed 16-bit integer). 
> - _identifiers_ – strings of letters or digits that are neither reserved words, symbols, nor numerals; identifiers are used to name variables, schemes and labels; according to that rule, the text `01` is a valid identifier. 
> _filenames_ – uppercase strings of up to eight characters (alphanumeric and underscores); used in environment directives to import items from selected articles, and in library references within the main part of an article. Let us finally recall here that the case of letters is significant for Mizar. 
> 
> ## 3.2 Parser 
> 
> The main role of the Mizar Parser is checking the syntactic correctness with respect to the grammar (see Appendix B) of the stream of tokens produced by the Scanner and producing the abstract representation of the article in the form of stacked blocks and items, to be used by the Analyzer. 
> 
> It must be noted that the representation is generated taking into account some features of the language that are not regulated by the rules of grammar: the priority and arity of imported operations, and a dedicated algorithm for long term analysis (see [19] for a detailed description). To reduce the number of parentheses, additional rules specify that the associative notation can be used for conjunctive and disjunctive formulas, but not for implications and equivalences. Moreover, the binding force of logical connectives is stronger than that of quantifiers. 
> 
> ## 3.3 Analyzer 
> 
> The main role of the Analyzer is identification (disambiguation) of used constructors and notations on the basis of the type information imported from the environment and available registrations. 
> 
> If more than one way of identification is possible (as a result of symbol overloading), the one that is last in the `notations` directive is effective. Let us assume, for example, that we have two addition operations denoted with the same `+` symbol, one for complex numbers and the other for extended real numbers (with `±∞`). Then the expression `1+2` could be understood in two ways, provided the system is able to infer that the numbers `1` and `2` have both types. The Analyzer would then choose the operation which comes last in the list of available notations. 
> 
> There is, however, a mechanism available in Mizar that can be used to force using a selected identification. With the above example, the phrase `1 qua complex number + 2` forces the Analyzer to treat `1` as a complex number, and as a consequence the variant for extended reals cannot be used. 
> 
> ## 3.4 Reasoner 
> 
> The Reasoner module is responsible for checking if a proof tactic used by the author corresponds to the formula being proved. The checking is based on the internal representation of formulas in a simplified “canonical” form - their semantic correlates using only `VERUM`, `not`, `&` and `for _ holds _` together with atomic formulas. Other formulas are encoded using the following set of rules: 
> 
> - `VERUM` is the neutral element of the conjunction; 
> - double negation rule is used; 
> - de Morgan’s laws are used for disjunction and existential quantifiers; 
> - `α implies β` is changed into `not (α & not β);` 
> - `α iff β` is changed into `α implies β & β implies α`, i.e. `not(α & not β) & not (β & not α);` 
> - conjunction is associative but not commutative. 
> 
> Thanks to that simplification, a skeleton of a proof is considered valid as far as the semantic correlate it generates is the same as that of the statement being proved.

**Note** (On "Semantic Correlate"). Urban and Bancerek note in their paper "Presenting and Explaining Mizar" that "The term “semantic correlate” introduced by Roman Suszko is usually used in the Mizar world for MNF [Mizar Normal Form]." The Mizar normal form is this "canonical" form in question. Urban and Bancerek explain "Formulas are transformed to the Mizar normal form (MNF), which uses only certain logical connectives (∧, ¬, ⊤, and ∀)". (End of note)

The checker takes an inference of the form `α_1, α_2, ..., α_k ⊢ β`, transforms it
to `α_1, α_2, ..., α_k, ¬β ⊢ ⊥`. Mizar then transforms the premises into disjunctive
normal form with `n` clauses (each clause being the conjunction of literals), where each literal is atomic or a universal sentence. This amounts to checking each clause entails a contradiction, so `n` inferences are checked (one for each clause).

> In the refutation process, the Checker uses numerous heuristics that combine into its notion of obvious inference. The processing concerns the type information associated with all terms, the properties of used constructors, the equality calculus, equals expansion and term identifications (`identify` registrations). The Checker also uses special built-in automation procedures for processing selected, very frequently used objects like e.g. complex numbers (direct computation) or boolean operations on sets. These internal routines turned on using the `requirements` directive are described in detail in [13]
> 
> ...
> 
> [13]  A. Naumowicz and C. Bylinski.  "Improving Mizar texts with properties and requirements".   In  A.  Asperti,  editor, MKM-2004,  LNCS  3119,  pp.  290–301, 2004
> 
> [19]  A. Trybulec. "Some Features of the Mizar Language". In Proceedings of ESPRIT Workshop, Torino 1993.

# CHECKER

The checker module appears to be remarkably similar to "merely" a tableaux prover. As John Harrison remarked in his [A Mizar Mode for HOL](http://www.cl.cam.ac.uk/~jrh13/papers/mizar_cm.pdf):

> Indeed, the equality-free part of Mizar is not unlike  a  tableau  prover:  it  reduces  the  problem  to  disjunctive  normal  form  (like the splitting of a tableau into separate branches) and then successively instantiates universal formulas until a refutation can be reached by unification with the negation of another formula [36].
> 
> [36] A. Trybulec and H. A. Blair. "Computer aided reasoning". In R. Parikh, editor, _Logics of Programs_, volume 193 of Lecture Notes in Computer Science, pages 406–412, Brooklyn, 1985. Springer-Verlag.

For situations involving equality, it is a bit more involved and complicated. Wiedijk summarizes the structure of the checker in greatest detail, as far as I have scoured the internet.

- Freek Wiedijk's [Notes on CHECKER](http://www.cs.ru.nl/F.Wiedijk/mizar/by.pdf)
- Piotr Rudnicki and Andrzej Trybulec's "Mathematical Knowledge Management in MIZAR" ([pdf](https://www.emis.de/proceedings/MKM2001/rudnicki.pdf), [ps](https://www.emis.de/proceedings/MKM2001/rudnicki.ps)), specifically section 3 discusses what each step of the checker _does_.