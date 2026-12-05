---
name: decomposing-systems
description: Use when deciding how to split a software system into modules or reviewing an existing split. Give each module a difficult or likely-to-change design decision to hide.
---

# Decomposing systems

## Decide what each module hides

Start by listing the design decisions that are hard to make or likely to change. Give each module one such decision to hide from the rest of the system. A flowchart shows the order in which work happens. Its processing steps are almost always the wrong starting point for deciding where to split the system.

Ask what you would have to edit to change the storage format, the way characters are packed, or the choice of sorting algorithm. Each change should stay inside one module. If the input, shifting, sorting, and output steps all know how lines are stored, changing the format can mean editing all four. A line-storage module can keep the format private and serve all four steps.

## Say only what callers need

Keep interfaces simple. Start with function names and parameter types, and specify the behavior callers need. Once teams agree on the interface, each can start work before the others settle how their modules work inside.

In a text indexer, a circular shift moves the first word of a line to the end. Have the module provide each required shift once and let callers find the original line for any shift. Promising to list shifts in source-line order is a design error if callers just need the shifts and their source lines. Leaving the order open lets the module produce the shifts in alphabetical order under the same interface.

- Put a data structure and the functions that read or change it in the same module. Keep its layout and internal links private.
- Keep a routine and the machine instructions for calling it in the same module.
- Keep control-block formats in a dedicated module. Give other modules functions to read or update control blocks.
- Keep character codes and alphabetic ordering rules inside a module.
- Where practical, let one module decide the order in which items are processed.

## Modules and procedure calls

A module can span several routines, and one routine can contain code from several modules. If every module function becomes an ordinary procedure call, frequent calls between modules can slow the program down. Use tools that let you write calls as usual while the compiler or assembler inlines them or combines code from several modules.

## Check what depends on what

Good module boundaries and a hierarchy of dependencies are separate goals. In a hierarchy, higher levels use lower levels. If you remove the upper levels, the lower levels should still form a usable product.

## What Parnas found

Parnas found flowcharts useful for systems of around 5,000–10,000 instructions and judged them insufficient on their own for larger systems. In his text indexer, understanding the output step in the flowchart-based design meant understanding how the rest of the system worked. In his judgment, the information-hiding design could be understood one module at a time.

In another project, the same module design worked for a compiler and several interpreters. The same modules handled register representation, search, and rule interpretation. Many routines carried over with small changes.

[D. L. Parnas, _On the Criteria To Be Used in Decomposing Systems into Modules_ (1972)](https://dl.acm.org/doi/pdf/10.1145/361598.361623)
