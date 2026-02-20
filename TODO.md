# TODO

## In Progress

## Goals (in priority order)

- [ ] Define `Expr` (lit, add, mul) and `eval`
- [ ] Define `Instr` (PUSH, ADD, MUL), `Stack`, and `execute`
- [ ] Define `compile : Expr → List Instr`
- [ ] Prove `execute_append` (key helper lemma)
- [ ] Prove `compile_correct` — main correctness theorem
- [ ] Prove `compile_no_underflow` — compiled code never underflows
- [ ] Add `sub` instruction with saturating semantics; extend `compile` and prove correctness
- [ ] Add `Var` to `Expr` with an environment `Env := String → Nat`; prove correctness with environment
- [ ] Add `let`-bindings; extend compiler and prove correctness
