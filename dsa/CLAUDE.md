# DSA notes: LaTeX workflow

LaTeX notes for data structures and algorithms interview prep. The workflow is: Alex pastes a screenshot of a
diagram or a problem, and says which chapter file it goes in. Write the matching LaTeX or TikZ there, compile,
and check the rendered result.

## Layout

```
preamble.tex      documentclass, packages, macros, TikZ styles (ends with \begin{document})
dsa.tex           \input{preamble}, title, TOC, then one \input per chapter
arrays-hashing.tex, linked-lists.tex, trees.tex, graphs.tex, dp.tex
```

Each chapter file holds one `\section{...}` with one `\subsection` per problem or pattern. Sections and theorems
are numbered automatically.

Every chapter compiles on its own (VS Code LaTeX Workshop's run button works from any chapter) and as part of
`dsa.tex`. Each chapter has this wrapper, which a new chapter must copy, with its own file name in the first line:

```latex
% !TEX root = name.tex
\ifdefined\dsabook\else\input{preamble}\fi

\section{...}
...

\ifdefined\dsabook\else\end{document}\fi
```

`dsa.tex` sets `\def\dsabook{}` first, so the wrapper does nothing there. When a chapter is compiled alone, its
section number restarts at 1. Add a new chapter by creating the file and adding `\input{name}` to `dsa.tex`.

## Standing rules

- Code is Python, in `lstlisting` (language preset in the preamble). Use `\py{...}` for inline code.
- No comments in code where the code already provides enough context. Comment only a non-obvious why.
- Each problem follows: statement, the idea (with a diagram where it helps), code, then `\complexity{time}{space}`.
- Insert at the stated place only. Don't reformat or rewrite surrounding text.
- Don't commit unless asked. Commit messages end with
  `Co-Authored-By: Claude Sonnet 5.5 <noreply@anthropic.com>`. PR descriptions end with
  `🤖 Generated with [Claude Code](https://claude.com/claude-code)`.
- Alex's email is private: never send it to external services.
- The editor can overwrite on-disk edits from a stale buffer. After each insert, re-grep for it about 10 seconds
  later, and if it vanished, re-apply it and tell Alex to reload before saving.

## Compiling

```sh
latexmk -pdf -interaction=nonstopmode -outdir=<scratchpad>/out dsa.tex
```

Run it from this folder. Check for errors and overfull boxes, then render with `pdftoppm -r 60 -png` and view the
pages to check diagrams. `~/.latexmkrc` sets `$clean_ext`, so `latexmk -c` removes aux files.

## Macros

| Macro | Use |
|---|---|
| `\bigO{n \log n}`, `\bigTheta{}`, `\bigOmega{}` | Asymptotic notation (math mode). |
| `\complexity{\bigO{n}}{\bigO{1}}` | "Time ..., space ..." line. |
| `\py{x = 1}` | Inline Python. |
| `\arrayrow{3,1,4,1,5}` | Row of boxes with indices underneath. |
| `\linkedlist{1,2,3}` | Value and next-pointer nodes, ending in `None`. |

## TikZ styles (in `\tikzset`)

- `tn`: circle node for trees and graphs.
- `cell`: square box for array entries. `idx`: small grey index label.
- `hl` and `visited`: fill styles, added to a node, e.g. `\node[tn, visited] {A};`.
- `ll`: linked-list node, two parts. `edge`: arrow style for `\draw[edge]`.
- `binary tree`: level and sibling distances, used as `\begin{tikzpicture}[binary tree]` with `child {node[tn] {..}}`.
  For a missing child, use `child[missing]`.

Libraries loaded: `arrows.meta, calc, chains, positioning, shapes.multipart, fit, backgrounds`.

## Diagrams

- Trees: the `child` syntax with the `binary tree` style. Graphs: nodes at explicit coordinates, then `\draw`.
- Arrays: `\arrayrow` for plain rows. For highlights or pointers (e.g. `left`/`right` arrows), draw with the `cell`,
  `hl` and `idx` styles directly.
- Step-by-step traces (BFS frontier, sort passes): one `tikzpicture` per step, in a row or a column, using
  `visited`/`hl` to show state. Use `\foreach` for repeated structure.
- Add a `\usetikzlibrary{...}` line to the preamble only when a diagram needs it.
