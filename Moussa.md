# GENERAL CONSIDERATIONS

**General Questions**

- What do we consider heterogeneous? Typically, reconciling models from the same _semantic_ space should not be considered as model management; but rather models with different semantic spaces (or, to use MPM parlance, different _formalisms_).

**Models**

- What **kind** of models/formalisms are managed?
- What **type** of models in the OMG pyramid (MMM, MM ou M)
- What is the **nature** of the models, i.e. are they _prescriptive_ (defining a _desired_ behaviour/situation), or _descriptive_ (defining current ones)?
- What kind of **application domain**?



**Relations**
- What **kinds of relations** exist between elements of the mM?
- Are relations **composite**, meaning they allow to define subrelations?

**Computations**

- What kinds of computations/analysis/processing are possible on the models stored?



# READINGS


## Bilic, D. and Brosse, E. and Sadovykh, A. and Truscan, D. et al. An Integrated Model-based Tool Chain for Managing Variability in Complex System Design (ME 2019)

3-phase approach: 
1. Problem Domain, which includes the variability model based on FMs;
2. 150% Solution Domain, which describes all possibles products at the level of SYS
3. Derived variant (100% Model) 

- Context: Automotive construction (Volvo CE, with various models of machinery vehicles based on SYS specifications that include variability)
- Multiple sources of MoM: variability; SWLC models (requirements, SYS architecture, V&V); SW vs HW
- Tools: Pure::Variants for FM, Modelio for SysML, based on Variability Exchange Language (VEL) (which requires an extension for Modelio)

Clever toolchain to sync, and coordinate, the various models involved

***Do we consider all the literature on SPLs/SysPLs as part of MoM?***

## Blouin, Dominique and Eustache, Yvan  and Diguet, Jean-Philippe. Extensible Global Model Management with Metamodel Subsets and Model Synchronization (GeMoC 2014)

A Global Model Management (GMM) language allows three things: 

1. Define _metamodel subsets_, specified as a set of constraints that restricts the use of certain constructions in an original metamodel, thus ensuring that specific activities may be performed by using a predefined subset

2. Synchronise automatically (what?)

Very similar to FTG+PM, with three additional features:

1. Metamodels, which play the role of Formalisms in FTG, may be connected to each others through _relations_;

2. It is possible to constrain a metamodel into a _metamodel subset_, and treat models as usual, but against the subset instead of the complete metamodel. 

3. The activities (aka. Transformations in FTG) are explicitly represented as relations between (meta-?)models, but in a very specific way: it only _creates_ models (instead of being able to be in-place, or update existing models), which ultimately requires _model synchronisation_ to keep track of changes

This is Workshop paper, maybe a more elaborated description in another paper would provide more details on the kind of relations that may be useful, how it is interesting in practice and which actual work relies on language designers and meta-/modellers. Also a more elaborated description of the example could help better grasp the added value (specifically, the "sync" part is difficult to assess on this example alone).

## &#x2611; Hebig, Regina and Seibel, Andreas and Giese, Holger. On The Unification of Megamodels (MPM 2010) **[!MUST READ!]**

## Boronat, Artur and Knapp, Alexander and Meseguer, Jose and Wirsing, Martin. What Is A Multi-Modeling Language (WADT 2008)

***This paper should be rejected***

A semantic theory (MEL, the usual with Boronat/Meseguer) for capturing transformations between meta-/models, but without a proper combination of languages themselves.

## Braun, German and Fillottrani, Pablo R. and Keet, CM. A Framework For Interoperability Between Models With Hybrid Tools (IIS 2023)

**REJECTED!**

This is a typical example of what **interoperability** among _languages_ belonging to the same _formalism_ (in MPM, we talk about _paradigm_): the paper describes how to reconciles models written in UML CDs/ODs, E/R and ORM2 (each basically describing sets and their elements).





# CONCEPTS

## Metamodel Subset

- [Blouin, Eustage and Diguet, 2014] cite this paper as a reference: V. Gaudel, A. Plantec, F. Singhoff, J. Hugues, P. Dissaux, J. Legrand, Enforcing Software Engineering Tools Interoperability: An Example with AADL Subsets, IEEE International Symposium on Rapid System Prototyping (RSP), pp. 59-65, 2013.[Link](https://ieeexplore.ieee.org/document/6683959)

## Megamodel

- The usual reference citation is the following: Hebig, Regina and Seibel, Andreas and Giese, Holger. On the Unification of Megamodels. MPM 2011. [Link](https://journal.ub.tu-berlin.de/eceasst/article/view/704)
A previous attempt at traceability for megamodels seems to be available as an earlier Journal paper: Seibel, Andreas and Neumann, Stefan and Giese, Holger. Dynamic hierarchical mega models: comprehensive traceability and its efficient maintenance. SoSyM 9:49+3--528, 2010. [Link](https://link.springer.com/article/10.1007/s10270-009-0146-z)

- Another historical source is found in the two following sources from [Bezivin, Gerard et al, 2003] [Link]() and [Favre 2004] and [Salay 2004] (which ultimately turned into the concept of ***Macro-Model***

Jean Bézivin, Sébastien Gérard, Pierre-Alain Muller, Laurent Rioux. MDA components: Challenges and Opportunities. Workshop on Metamodelling for MDA, 2003.
J.-M. Favre. Foundations of Model (Driven) (Reverse) Engineering – Episode I: Story of The Fidus Papyrus and the Solarus. In Proc. of Dagstuhl Seminar on Model Driven Reverse Engineering. 2004.
R. Salay. Towards a Formal Framework for Multimodeling in Software Engineering. 

## Macromodel

R. Salay, J. Mylopoulos, S. Easterbrook. Using Macromodels to Manage Collections of Related Models. In Proc. of 21st International Conference on Advanced Information Systems Engineering (CAiSE’09). LNCS 5565/2009, pp. 141–155. Springer, Amsterdam, The Netherlands, 8-12 June 2009.


 
# Snowballing

- [ ] &#9745; Jouault, Frédéric and Vanhooff, Bert and Bruneliere, Hugo et al. Inter-DSL coordination support by combining megamodeling and model weaving. pp. 2011–2018, SAC 2010
- [ ] dezadez