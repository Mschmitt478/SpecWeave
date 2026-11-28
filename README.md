# SpecWeave

SpecWeave is my vision for the next step in how we program. We went from writing instructions as 1s and 0s to expressing them in processor-specific assembly, then to C and higher-level languages. Each step let us express more of the program in terms we cared about and leave more of the implementation to the tools. SpecWeave aims to make that same leap again by letting us write software in terms of what it must do and what it must guarantee.

In SpecWeave, the source program is made of connected contract blocks and test blocks. Contracts define the rules the software must follow. Tests show how those rules play out in concrete cases, including edge cases and failures. The connections describe how the parts work together. A compiler takes that definition and produces runnable code and executable tests for a chosen software stack.

The goal is to make the software’s behavior portable. A contract that says two customers can never reserve the last item at the same time should hold whether the target uses an in-memory store or a database. Each stack can implement that guarantee differently. If a target can’t uphold it, compilation should fail.

What I want is to be able to change a system’s behavior by editing its contracts and tests, or move it to a different stack and recompile the same source. In both cases, the definition of the software lives in the blocks.

## Python prototype

The first prototype compiles the reservation decision in
[examples/reservation.json](examples/reservation.json). It uses only the Python
standard library.

```sh
python3 specweave.py examples/reservation.json -o reservation.py
python3 reservation.py
```

The generated module exports `reserve_last_item(stock=..., request=...)` and
runs the compiled test blocks when executed directly.

A contract defines its inputs and outputs as named fields with finite sets of
allowed string values. Each rule pairs a `when` condition with an `ensures`
outcome. A condition can omit fields to match any value for those fields. Each
outcome must assign every output. Every possible input must match exactly one
rule, so the compiler rejects gaps and overlaps. Test blocks supply concrete
inputs and expected outputs. An expectation that conflicts with the contract
fails when the generated tests run.

The reservation example takes the current stock as input and returns the next
stock state. This first target models a pure state transition. Durable state
and atomic updates for concurrent callers require additional contract semantics.
The compiler currently enumerates input combinations, so keep domains small.
