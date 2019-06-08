> Very broadly, there are two domains in FM: formal specification is the study of how we write precise, unambiguous specifications, and formal verification is the study of how we prove things are correct.

Hillel Wayne in WDPUFM

In this session we ran through some examples in Coq, TLA+ and Alloy and interesting questions arose about how you can connect your verified model to your code

* [Thinking for Programmers](http://channel9.msdn.com/Events/Build/2014/3-642) Talk by L. Lamport on _why_ formal methods/specification (of any kind) can help you write better code
* [Coq](https://coq.inria.fr/tutorial/) The Coq proof assistant (you should also install CoqIDE)
* [RustBelt](https://plv.mpi-sws.org/rustbelt/popl18/) Formal proof of the soundness of the type system of Rust
* [Recommendations for secure applications development with Rust The National Cybersecurity Agency of France](https://github.com/ANSSI-FR/rust-guide) Replacing C/C++ with Rust for safety
* [Slides for TLA+/Pluscal](https://github.com/rberenguel/tla_lightning) (there are additional TLA+ links in the PDF therein) Slides (Ruben) showed with a bit of TLA+ motivation
* [Why don’t people use formal methods? (Post by Hillel Wayne)](https://www.hillelwayne.com/post/why-dont-people-use-formal-methods/) A vision of the formal methods landscape, what lies where and what you can do with each tool
* [Solving Knights and Knaves with Alloy (Post by Hillel Wayne)](https://www.hillelwayne.com/post/knights-knaves/) A set of easy but non-trivial examples in Alloy to show its deductive abilities
* [The Alloy Analyzer](http://alloytools.org/) You need this to run Alloy. The “Alloy Book” (Software Abstractions by Daniel Jackson linked from there) is a very accessible read
* [Java goes TLA+](https://ieeexplore.ieee.org/document/6042069) Formally verifying Java code, completely
* [Specifying and Verifying Concurrent C Programs with TLA+](https://link.springer.com/chapter/10.1007/978-3-319-17581-2_14) Likewise for C
* [PGo: A Pluscal to Go transpiler](https://github.com/UBC-NSS/pgo) Converting Pluscal procedure code into Go code