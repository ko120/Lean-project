# Certified Stack Machine Compiler

This project formalizes a certified compiler from a simple arithmetic expression language to a stack machine in Lean 4. The core result is a machine checked proof that the compiler is correct: for any expression `e` and any initial stack `s`, executing the compiled bytecode always places exactly `eval e` on top of `s` — no matter how complex the expression. The project demonstrates program verification as a form of formal proof: rather than testing specific inputs, we prove the compiler works for *all* possible inputs simultaneously.
