DateStarted: 2026-06-30 10:42
Conference: PyCon EU

## Description

We have two large tables and 100 guests coming to our wedding and we'll have to figure out where they'll be seated. Defining the seating chart tends to be the most enjoyable part of wedding planning, or so I was told.

It dawned on me that this is a constraint satisfaction problem (CSP); and modelling CSPs is something I've been practicing in the last two years. I can use Python to solve this problem.

## Who and Why

Python is a flexible language and we can use it to model and solve formal constraint problems. Given that most of our experience with constraint problems come from interview practice not all software engineers will be aware of tools such as z3 and a language like SMT that are used to solve these algorithmic problems in practice. If you are excited by adding new tools to your belt then this talk is for you.

## Inspiration

This talk was inspired by a blog post I wrote on this topic; details of which you can find here: https://s3bw.github.io/writes/seating-charts.html


* Introduction and outline (2mins, 2 total)
- Here I will introduce myself
- Introduce the topic (as covered by the abstract)

* Why? (2min, 4 total)
- My motivation on why I chose to speak on this topic
- It's mainly because I sunk a few hours into development and I'd like to get some value out of it
- Pose the question. Should you be modelling your wedding seating chart?

* Constraint Satisfaction Problems (8mins, 12 total)
- What are CSPs and what problems do they typically solve?
- Intro to SMT and how to model a problem.
- Modelling a knapsack problem.
- Solving a knapsack problem.

* The wedding problem (8mins, 20 total)
- Defining the initial problem constraints and why we wanted these constraints at our wedding
- How we edited and mapped the constraints onto our guests using a graph editor
- How the generalised constraints look like in SMT and Python
- What the algorithm suggested we use as a seating chart and findings.

* Conclusions (5mins, 25 total)
- How useful was using the constraint solver?
- How does the final outcome compare with the actual seating chart?
- What would I do in the future to improve the algorithm (next steps)
