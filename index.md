# OWL 2 Poker Benchmark (OWL2PB)

*Can owls play poker?*

The **OWL 2 Poker Benchmark (OWL2PB)** aims to provide a challenging, parameterisable and comprehensible benchmark for OWL 2 DL reasoners based on the domain of poker.

## Motivation

Many existing benchmarks for OWL reasoners focus on scaling the number of instances (A-Box), while considering a relatively lightweight and fixed ontology (T-Box). Real-world ontologies, on the other hand, can offer challenging benchmarks, but are often difficult to understand without background knowledge and do not readily lend themselves to parameterisation.

We propose that poker offers an interesting domain in which to develop an OWL 2 DL benchmark that addresses these limitations.

## The benchmark

The core task of the benchmark is to classify hands of five cards drawn from a deck. Starting from a classic deck of 52 cards (13 ranks and 4 suits), we define the ten familiar types of poker hands, from high card to royal flush, as classes in OWL 2 DL. We also offer ontology generators to represent custom decks that vary the number of ranks and suits.

The benchmark is designed with three main goals in mind:

- **Challenging:** The definitions of poker hands involve a diversity of features of OWL 2 DL, including qualified cardinality restrictions, nominals, conjunctions and disjunctions.
- **Parameterisable:** By varying the number of ranks and suits in the deck, as well as the number of hands to classify, we can vary the complexity of the ontology and the size of the instance data.
- **Comprehensible:** The ontology is based on a familiar domain, facilitating an understanding of the axioms involved and the inferences expected of a reasoner.

## Resources

The benchmark resources are available in our [GitHub repository](https://github.com/aidhog/owl-2-poker-benchmark), including (in Turtle format):

- Ontologies and example instances for a classic 52-card deck.
- A generator for ontologies with a parameterisable number of ranks and suits for the deck.
- A generator for instances of different types of poker hands that fit a given ontology / deck.

## Paper

Further details on the motivation, modelling decisions, OWL 2 DL axioms and initial experimental results can be found in our paper:

> Guillermo Garda, Aidan Hogan. **Can Owls Play Poker? (An OWL 2 DL Benchmark)** Proceedings of the 17th Alberto Mendelzon International Workshop on Foundations of Data Management, AMW 2026.

If you find the benchmark useful in your research, a citation to our paper is always appreciated.

## Future plans

We welcome feedback, suggestions and contributions through our [GitHub repository](https://github.com/aidhog/owl-2-poker-benchmark). We're also happy to hear about uses of the benchmark. The more it is used, the more motivated we will be to extend the resource. One of the next steps for us would be to model the hands of poker in a disjoint way. Currently for example two pair is a subclass of pair (because every two pair contains a pair). We would like to work on an OWL 2 DL ontology that rather defines hand types to be pairwise disjoint. This would add an increased level of challenge.