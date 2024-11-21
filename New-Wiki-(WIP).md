# CorC Ecosystem: What it is and Why it matters
Functional correctness is a central aspect for any software system. Software development approaches that are based on test case generation are a fast and reliable way to partially guarantee functional correctness of a software system. However, the main advantage, partial guarantees, of test case generation is also it's biggest drawback. Comprehensive functional correctness guarantees are needed in many software systems. Verification along with test case generation is used to ensure just that.

CorC is a Java development environment that enables Correctness-By-Construction (CbC) engineering introduced by [Kourie](#references) and [Watson](#references). CbC is based on [Design-by-Contract](), which connects contracts with programs. A program's contract specifies formally what it expects as input, the pre condition, and which outputs it produces, the post condition, using logical formulas. Once a program is implemented and specified, tradionally, it is verified afterward whether the program fulfills it's obligations according to it's contract. This approach is called [post-hoc]() verification. The main idea behind CbC is to guide developers to stepwise specify and implement a program. Stepwise specification and implementation enables the creation of programs that are correct by construction since each specification and implementation step can be verified, through deductive verifiers. This is the _KeY_ advantage of CbC compared to post-hoc verification. Implementing a program using CbC starts of with an abstract hoare triple `{P}S{Q}`, where symbols `P` and `Q` are the pre- and post condition of the program respectively, and symbol `S` represents the implementation abstractly. Given a set of *refinement rules*, we can *refine* symbol `S` iteratively to concrete code. Each refinement rule has side conditions that we must specify.

CorC currently contains a plethora of [extensions](#extensions). We call CorC, including all of it's extensions, the CorC ecosystem.

## CbC Example
We want to create a program that returns `TRUE`, iff some natural number `n` is even, else it returns `FALSE`. 
Given the abstract hoare triple:

`{P} S {Q}`

we define pre condition `P := n > 0`. That is, we require numer `n` to be bigger than `0`, which must be ensured
by the callee. 
Consequently, the program must ensure the following post condition `Q := (n % 2 == 0 -> TRUE) & (n % 2 != 0 -> FALSE)`
after execution. We now decide to use the *selection refinement rule*, which is similar to branching in Java to refine
the abstract hoare triple into a new refinement:

```
{P} S {Q} 
⊑ {P} if G1 -> S1 elseif G2 -> S2 {Q}
```

As we can see, there are some new conditions `G1, G2`, called guards, and abstract statements `S1, S2`. 
Guards `G1` and `G2` are the required side conditions of the selection refinement for our example. 
Statements `S1` and `S2` can be further refined separately, as we will see shortly. 
Since we want to differentiate between number `n` being even `n % 2 == 0` and uneven `n % 2 != 0`, we use
these as guards `G1 := n % 2 == 0` and `G2 := n % 2 != 0`.

Lastly, we need to refine statements `S1` and `S2`. We use the *statement refinement rule* for both:

```
{P} S {Q} 
⊑ {P} if G1 -> S1 elseif G2 -> S2 {Q}
⊑ {P} if G1 -> TRUE elseif G2 -> S2 {Q}
⊑ {P} if G1 -> TRUE elseif G2 -> FALSE {Q}
```
with
```
P := n > 0
Q := (n % 2 == 0 -> TRUE) & (n % 2 != 0 -> FALSE)
G1 := n % 2 == 0
G2 := n % 2 != 0
```

We have now created a fully specified CbC program, that can be verified with a dedutive verifier like [KeY](https://github.com/KeYProject/key).
Note that we can also verify every refinement step on its own, which is not possible with post-hoc verification.

## CbC Refinement Rules
Following is a list of all existing CbC refinement rules:
- **Skip** | **{P} skip {Q}** iff *P* implies *Q*
- **Assignment** | **{P} x := E {Q}** iff *P* implies *Q[x\E]*
- **Composition** | **{P} S1 ; S2 {Q}** iff there is an intermediate condition *M* such that *{P} S1 {M} and {M} S2 {Q}*
- **Selection** | **{P} if G1 → S1 elseif . . . Gn → Sn fi {Q}** iff *(P implies G1 ∨ G2 ∨ . . . ∨ Gn)* and *{P ∧ Gi} Si {Q}* holds for all *i*.
- **Repetition** | **{P} do [I, V] G → S od {Q}** iff *(P implies I)* and *(I ∧ ¬G implies Q)* and *{I ∧ G ∧ V=V<sub>0</sub>} S {I ∧ 0≤V ∧ V < V<sub>0</sub>}* and *{I ∧ G} S {I}*
- **Method Call** | **{P} b := m(a1, ..., an) {Q}** with method *{P′} return r m(param p<sub>1</sub>, ..., p<sub>n</sub>) {Q′}* iff *P implies P′[p<sub>i</sub>\a<sub>i</sub>]* and *Q′[p<sub>old</sub><sup>i</sup> \ a<sub>old</sub><sup>i</sup> , r\b]* implies *Q*

## CorC Example
Let us consider the program from the [CbC Example](#cbc-example) section. We want to implement that program in CorC.
(TODO: Stepwise creation of the program in CorC with pictures and descriptions.)

## CorC Refinement Rules
CorC's refinement rules build a superset of CbC's refinement rules. Additional refinement rules are:
- **Original Call**


# Project Types
CorC currently supports three different project types: *Non-object oriented projects*, *object oriented projects* and *software product lines*.

## Non-object Oriented Projects
A non-object oriented project does not contain any classes but a finite amount of CbC methods. This project type is useful for the creation of small scale programs.
1. Create a new Java project.
2. Create a folder named `src`.
3. Handle any CbC program inside the `src` folder.
(TODO: Picture of project structure here.)

## Object Oriented Projects
Object oriented projects are based on CbC classes and CbC methods. We may create a CbC class diagram via the file wizard. Upon creation we'll find a new `.cbcclass` file in the project. CbC class diagrams essentially depict a high level view on the class, it's fields and methods. CbC class diagrams are internally linked to their respective CbC method diagrams, identified through the `.cbcdiagram` file type, so that any variable changes are automatically adjusted in the cbc classes and cbc methods. CbC classes must reside in a folder with the same name. CbC methods reside in the same folder as their respective class.
1. Create a new Java project.
2. Create a folder named `src`.
3. Create a folder with the name of some class `A` inside `src`.
4. Create a CbC class named `A` inside folder `A`.
5. Insert CbC methods belonging to class `A` in folder `A`.
(TODO: Picture of project structure here.)

## Software Product Lines
We may create [software product lines (SPL)]() in CorC. The project struture for SPLs requires some additional information about it's *features* and the underlying feature model given through a *model description file*.
1. Create a new Java project.
2. Create a folder named `src`.
3. Define a model description file `model.xml` and place it inside the java project.
4. Create one folder for every feature in the model and place them inside folder `src`.
5. Place any CbC classes and methods inside their respective feature folder according to the principles of [object oriented projects](#object-oriented-projects).

# Extensions
The CorC ecosystem provides a plethora of extensions. We now list the extensions that are most commonly used. Most extensions that are not listed here, are accessible through the context menu in CorC.

## Graphical Editor
The graphical editor represents a 

## Textual Editor

## Verification Integration

## Verification Statistics

## Counter Example Generation

## Test Case Generation
The CorC ecosystem includes a test generation extension that generates test cases for single refinements of CbC programs. Depending on the complexity of the program, we may provide custom input values for the supported data types through the `Testing` tab in the eclipse property view. The extension also supports automatic input generation, either by use of default values for data types, or through SMT solving with the [Z3]() SMT-solver. After the generation of test cases, the extension uses [TestNG]() to execute those test cases. Succesfully tested refinements will be highlighted in orange in the graphical editor. Furthermore, the console outputs testing status information. If a test case fails, the console will provide the user with detailed error information and the corresponding refinement will be changed to red in the graphical editor. This extension is also available in the LOST-Editor.
Test one or more refinements in the graphical editor by:
1. Configure the test case generation extension through the `Properties -> Testing` tab.
2. Right click a refinement or anywhere else in a CbC method diagram.
3. Select `Test` and a suitable testing option.
4. *(Optional)* Navigate to the `Console` tab to view any status information during and after testing.

<img src="WiKi_Figures/testing-window.png" style="width : 70%; display:block; margin: auto;"/>

## Mutation Generation
The mutation feature allows mutation of refinements that contain Java code with [MuJava](#references). Furthermore, it is possible to mutate conditions via a separate mutation module that does not use MuJava.
Every mutant is generated as a new CbC program and can be found inside the `mutations` folder inside of the project.
Resulting CbC programs are not guaranteed to be correct according to their specification.
### Code Mutation
To mutate any applicable refinement rule inside CorC proceed as follows:
1. Select the refinement rule.
2. Navigate to the 'Mutations' in the properties window.
3. Select the desired mutation operators and press the mutate button.

**Code Mutation Example**

Suppose the statement `i = i + 1;` is part of a CbC program in CorC. Some possible mutations for this statement are:
- `i = i - 1;`
- `i = i * 1;`
- `i = i / 1;`
- `i = i % 1;`

### Condition Mutation
To mutate conditions follow:
1. Select a condition.
2. Navigate to the 'Mutations' in the properties window.
3. Select the desired mutation operators and press the mutate button.

**Condition Mutation Example**

Given the condition `i > 0 -> TRUE`, some possible mutations are the following
- `i >= 0 -> TRUE`
- `i < 0 -> TRUE`
- `i == 0 -> TRUE`
- `i != 0 -> TRUE`

## Code to CbC
Use the Code to CbC extension to generate a CbC program from plain Java code. The extension generates the corresponding diagram in the graphical editor. Following the creation of the diagram, provide missing conditions for the refinement rules.
Use the extension by:
1. Select the Java source file.
2. Press the context menu option 'Generate Diagrams from Class'.

## Information Flow
The CorC ecosystem supports the definition of information flow policies and provides an extension to create programs that comply to these policies by construction.

To use the information flow functionaly, you can create new secure variables by adding Variables and Variable from the palette, and using these variables in the program. For example, a private variables x can be introduced by writing private in the Confidentiality column.

## ArchiCorC
[ArchiCorC](https://github.com/KIT-TVA/CorC/wiki/CorC-for-Information-Flow) is a separate software system that interfaces with CorC for Component-based software engineering with CbC. 

# CbC/CorC-related Papers
- M. Kodetzki, T. Bordis, T. Runge, and I. Schaefer. Partial Proofs to Optimize Deductive Verification of Feature-Oriented Software Product Lines. In 18th International Working Conference on Variability Modelling of Software-Intensive Systems (VaMoS'24), 2024.ications
- T. Runge, T. Bordis, A. Potanin, T. Thüm, and I. Schaefer. Flexible Correct-by-Construction Programming. In Logical Methods in Computer Science, Volume 19, 2023.
- T. Runge.orrectness-by-Construction for Correct nd Secure Software Sytms. Dissertation, 2023.
- T. Runge, M.erveto, A. Potanin, and I. Schaefer. Immtability an Encapsulaton for Sound OO Information Flow Control. In ACM Transactions on Programming Languag and Systems, Volume 45, 2023.
- T. Runge, A. Potanin, T. Thüm, and I. Schaefer. Traits for Correct-by-Construction Programming. In CoRR 2022.
- T. Bordis, T. Runge, D. Schultz, and I.Schaefer. Family-Based and Product-Based Development of Correct-by-Construction Software Product Lines. In Journal of Computer Languages #COLA), 2022.
- T. Bordis, L. Cleophas, A. Kittelmann, T. Runge, I. Schaefer, and B. W. Watson. Re-CorC-ing KeY: Correct-by-Construction Software Development Based on KeY. In The Logic of Software. A Tasting Menu of Formal Methods, 2022.
- T. Runge, A. Potanin, T. Thüm, and I. Schaefer. Traits: Correctness-by-Construction for Free. In FCRTE 2022.
- A. Kittelmann, T. Runge, T. Bordis, and I. Schaefer. Runtime Verification of Correct-by-Construction ariving Maneuvers. ISoLA 2022.
- T. Bordis, M. Kodetzki, T. Runge, and I. Schaefer. VarCorC: Developing sbject-Oriented Software Product Lines Using Correctness-by-Construction. In SEFM Workshops, 2022.
- T. Runge, A. Kittelmann, M. Servetto, A. Potanin, and I. Schaefer. Information Flow Control-by-Construction for an Object-Oriented Language. SEFM 2022.
- I. Schaefer, T. Runge, L. Cleophas, and B. W. Watson. Tutorial: The Correctness-by-Construction Approach to Programming Using CorC. SecDev, 2021.
- T. Runge, T. Bordis, T. Thüm, and I. Schaefer. Teaching Correctness-by-Construction and Post-hoc Verification - The Online Experience. FMTea, 2021.
- T. Bordis, T. Runge, and I. Schaefer. Correctness-by-Construction for Feature-Oriented Software Product Lines. In GPCE, 2020.
- T. Runge, A. Knüppel, T. Thüm, and I. Schaefer. Lattice-Based Information Flow Control-by-Construction for Security-by-Design. In FormaliSE, 2020.
- A. Knüppel, T. Runge, and I. Schaefer. Scaling Correctness-by-Construction. ISoLA, 2020.
- T. Bordis, T. Runge, A. Knüppel, T. Thüm, and I. Schaefer. Variational Correctness-by-Construction. In 14th International Working Conference on Variability Modelling of Software-Intensive Systems (VaMoS'20e, 2020.
- T. Runge, T. Thüm, L. Cleophas, I. Schaefer, and B. W. Watson: Comparing Correctness-by-Construction with Post-Hoc Verification - A Qualitative User Study. In REFINE, 2019.
- T. Runge, I. Schaefer, L. Cleophas, T. Thüm, D. G. Kourie, and B. W. Watson: Tool Support for Correctness-by-Construction, Proc. of the International Conference on Fundamental Approaches to Software Engineering (FASE), Springer, 2019.
- T. Runge, I. Schaefer, A. Knüppel, L. Cleophas, D. G. Kourie, and B. W. Watson: Tool support for Confidentiality by Construction. In HILT 2018 Workshop on Languages and Tools for Ensuring Cyber-Resilience in Critical Software-Intensive Systems (HILT'18), 2018.
- I. Schaefer, T. Runge, A. Knüppel, L. Cleophas, D. G. Kourie, and B. W. Watson: Towards Confidentiality-by-Construction. In International Symposium on Leveraging Applications of Formal Methods, Springer, 2018.

# References
