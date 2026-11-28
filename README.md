# SpecWeave

SpecWeave is my vision for the next step in how we program. We went from writing instructions as 1s and 0s to expressing them in processor-specific assembly, then to C and higher-level languages. Each step let us express more of the program in terms we cared about and leave more of the implementation to the tools. SpecWeave aims to make that same leap again by letting us write software in terms of what it must do and what it must guarantee.

In SpecWeave, the source program is made of connected contract blocks and test blocks. Contracts define the rules the software must follow. Tests show how those rules play out in concrete cases, including edge cases and failures. The connections describe how the parts work together. A compiler takes that definition and produces runnable code and executable tests for a chosen software stack.

The goal is to make the software’s behavior portable. A contract that says two customers can never reserve the last item at the same time should hold whether the target uses an in-memory store or a database. Each stack can implement that guarantee differently. If a target can’t uphold it, compilation should fail.

What I want is to be able to change a system’s behavior by editing its contracts and tests, or move it to a different stack and recompile the same source. In both cases, the definition of the software lives in the blocks.
