# March Forth
Copyright (c) 2021

# Introduction

March is a Forth. To be clear, it is **not** a Forth **like** language. Rather it is a language that builds upon and improves upon the core designs of Forth itself. So more specifically March is a superset of Forth that sticks to the core principles that sets Forth apart as a programming language -- small foot-print, clear design, low-level, highly extensible. 

Here is a list of the primary features that March brings to the table that Forth does not support (out of the box at least).

* Gradual Static Typing
* Namespaces / Modules
* Polymorphism via Multiple Dispatch
* Quotations (Lambdas)
* Token Parsing Words
* Simplified Stack Manipulation
* Simplified Control Structures
* Better String Handling
* Parallelism / Concurrency Support

Some features still under consideration:

* Guards on word arguments
* Guards on finite system state
* Mathematic Notation Blocks

Note, originally a great deal of thought was given to making March less a Forth and more an offspring of Joy, along the lines of Factor, Cat and Kitten. But after *far too much* deliberation it was decided to KISS and keep to the original Forth roots. Other ideas for a more "Joyful" language have been moved to a separate project.

# Overview

1. [[Preface|1 Preface]]
2. [[Syntax|2 Syntax]]
3. [[Types]]
3. [[Control]]
4. [[Stack|Stack Gymnastics]]
5. [[Words|Word Definitions]]
6. [[Execution]]

# Tutorials

1. [[Hello World]]
2. [[x^2+y^2-abs(y)]]
3. [[Fibonacci]]
4. [[Pattern Matching]]

# Appendix: Development Notes

i. [[I Speak for the Trees]]
ii. [[Common Operators]]
