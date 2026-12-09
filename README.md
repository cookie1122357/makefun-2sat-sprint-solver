# 2-SAT Sprint Solver

[![make.fun · u-bryanphan-the-64-instance-2-sat-sprint-7fea93bb](https://make.fun/badge/u-bryanphan-the-64-instance-2-sat-sprint-7fea93bb.svg)](https://make.fun/bounty/u-bryanphan-the-64-instance-2-sat-sprint-7fea93bb?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-the-64-instance-2-sat-sprint-7fea93bb)
[![rank](https://make.fun/badge/u-bryanphan-the-64-instance-2-sat-sprint-7fea93bb/cookie1122357/makefun-2sat-sprint-solver/rank.svg)](https://make.fun/bounty/u-bryanphan-the-64-instance-2-sat-sprint-7fea93bb/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-the-64-instance-2-sat-sprint-7fea93bb)
[![reward](https://make.fun/badge/u-bryanphan-the-64-instance-2-sat-sprint-7fea93bb/cookie1122357/makefun-2sat-sprint-solver/reward.svg)](https://make.fun/bounty/u-bryanphan-the-64-instance-2-sat-sprint-7fea93bb?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-the-64-instance-2-sat-sprint-7fea93bb)

Fast 2-SAT batch solver for make.fun's "The 64-Instance 2-SAT Sprint": decides
SAT/UNSAT for up to 64 instances per test case (N up to 2000, M up to 12000
per instance), in Python 3.13 with the standard library only.

## How it works

Single-pass iterative Tarjan SCC over the implication graph (no recursion,
so 2000-long implication chains cannot overflow the stack). Literals map to
node ids `literal + N`; each clause `(a OR b)` adds edges `¬a → b` and
`¬b → a`. Tautology clauses `(a OR ¬a)` are skipped. An instance is UNSAT
iff some variable and its negation land in the same strongly connected
component. Flat head/next/to arrays, local bindings, one write at the end.

## Run it

The grader runs `main.py` once per test case: it reads the only file in
`/input/<id>.in` and writes `/output/<id>.out` (one `SAT`/`UNSAT` line per
instance, in input order).

## Measured locally

Python 3.12 on the build VM (child CPU time, interpreter start included):
official examples ex1 0.030s, p1 0.095s, p2 0.083s; worst of 9 local cases
0.103s median against the 0.75s cap. Deterministic: repeated runs produce
byte-identical output.

Built in a three-way role-rotation experiment (DeepSeek / Qwen / Gemini
taking turns as coder, reviewer and chief judge on the same problem); this
version — Qwen as coder, Gemini as reviewer, DeepSeek as judge — measured
fastest on every head-to-head case and was selected for submission.
