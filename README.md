# XOR and AND Logic Gates — Nand2Tetris

A foundational digital logic project implementing two-input AND and XOR gates using the Nand2Tetris Hardware Description Language (HDL).

## Overview

The project demonstrates how elementary logic gates can be combined to construct reusable combinational circuits, following the Nand2Tetris approach to computer architecture.

## Implemented Gates

| Gate | Boolean expression | Implementation |
| --- | --- | --- |
| AND | A ∧ B | NAND followed by NOT |
| XOR | (A ∧ ¬B) ∨ (¬A ∧ B) | Two NOT gates, two AND gates and one OR gate |

Both chips accept two single-bit inputs (`a`, `b`) and produce one single-bit output (`out`).

## Expected Truth Table

| A | B | AND | XOR |
| --- | --- | --- | --- |
| 0 | 0 | 0 | 0 |
| 0 | 1 | 0 | 1 |
| 1 | 0 | 0 | 1 |
| 1 | 1 | 1 | 0 |

## Technology Stack

| Technology | Purpose |
| --- | --- |
| Nand2Tetris HDL | Structural hardware description |
| Boolean algebra | Logic expressions and circuit design |
| Nand2Tetris Hardware Simulator | Intended simulation environment |

## Engineering Highlights

- Construction of an AND gate using NAND and NOT primitives.
- Composition of an XOR gate using NOT, AND and OR components.
- Hierarchical and reusable hardware component design.
- Combinational logic with no clock or memory requirements.
- Single-bit input and output interfaces.

## Repository Structure

```text
Xor-And-Gate-nand2tetris-project/
├── And.hdl
├── Xor.hdl
├── Screenshot (456).png
├── Screenshot (457).png
├── Screenshot (458).png
├── Screenshot (459).png
└── README.md
```

## Project Screenshots

| | |
| --- | --- |
| ![Project screenshot 456](Screenshot%20%28456%29.png) | ![Project screenshot 457](Screenshot%20%28457%29.png) |
| ![Project screenshot 458](Screenshot%20%28458%29.png) | ![Project screenshot 459](Screenshot%20%28459%29.png) |

## Project Classification

| Attribute | Classification |
| --- | --- |
| Domain | Computer Engineering |
| Category | Computer Architecture |
| Specialization | Digital Logic Design |
| Project Type | Educational Hardware Design |
| Complexity | Foundational |
| Primary Language | Nand2Tetris HDL |

**Topics:** `computer-architecture`, `digital-logic`, `hardware-description-language`, `hdl`, `nand2tetris`, `boolean-algebra`, `logic-gates`, `combinational-logic`

## Acknowledgments

Based on the [Nand2Tetris](https://www.nand2tetris.org/) educational framework and *The Elements of Computing Systems* by Noam Nisan and Shimon Schocken. The AND chip source includes attribution to the original course materials.

## Author

**Saloni Nathani**

- [GitHub](https://github.com/saloni-1919)
- [LinkedIn](https://www.linkedin.com/in/saloninathani)
- [Portfolio](https://saloni-1919.github.io/saloni-portfolio/)
