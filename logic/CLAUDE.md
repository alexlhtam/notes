# Logic notes: LaTeX workflow

This folder holds LaTeX lecture notes (`type-theory.tex`, `automated-reasoning.tex`). The workflow is:
Alex pastes a screenshot of the target typeset maths and says where it goes (a line number, or "above line N").
Insert the matching LaTeX there, compile, and check the result.

## Standing rules

- Insert at the stated line only. Don't reformat or rewrite surrounding text.
- Leave definitions that are written as theorems alone (they match the course notes).
- Only fix mathematical formatting and spelling errors; don't rephrase prose.
- Notes are meant to match the lecturer's numbering, so use the manual environments below with the number from the screenshot.
- Don't commit unless asked. Commit messages end with
  `Co-Authored-By: Claude Sonnet 5.5 <noreply@anthropic.com>`. PR descriptions end with
  `🤖 Generated with [Claude Code](https://claude.com/claude-code)`.
- Alex's email is private: never send it to external services.
- The editor can overwrite on-disk edits from a stale buffer. After each insert, re-grep for it about 10 seconds
  later, and if it vanished, re-apply it and tell Alex to reload before saving.

## Compiling

```sh
latexmk -pdf -interaction=nonstopmode -outdir=<scratchpad>/out automated-reasoning.tex
```

Check for errors and overfull boxes, and render or `pdftotext` the page to verify. `latexindent` is broken
(missing Perl module), so format by hand. `~/.latexmkrc` sets `$clean_ext`, so `latexmk -c` removes aux files.

## Preamble macros (identical in both documents)

Packages: `geometry` (3cm), `amsthm amsmath amssymb mathtools`, `array`, `bussproofs`, `booktabs`, `tikz`
(libraries `decorations.pathmorphing`, `arrows.meta`, `shapes.geometric`).

| Macro | Use |
|---|---|
| `\begin{definition}{4.31}[title]` | Manually numbered. Likewise `example`, `theorem`, `lemma`, `prop`, `corollary`. The `[title]` is optional. `\label` works, and `\ref` prints the typed number. |
| `\msection{n}{title}`, `\msubsection{n.m}{title}` | Manually numbered headings, unstarred in the TOC. Put `\label` right after. |
| `\dtri{$\mathcal{D}$}` | Shaded inverted triangle for an arbitrary derivation, used as a premise in a proof tree. |
| `\begin{deduction}[hyps]` with `\dl{formula}{reason}` | Numbered line-by-line proof, with a hypothesis header. |
| `itemize`/`enumerate` | Redefined to have zero item spacing. |

`type-theory.tex` also defines `\cK` and `\cS` (`\mathsf{K}`, `\mathsf{S}`). `automated-reasoning.tex` does not.
Other commands used there: `\coloneqq`, `\Coloneqq` (mathtools; put `{}` after `\Coloneqq` in `align*` for
spacing), `\leadsto` (amssymb).

## Proof trees (bussproofs)

- Use `prooftree` with `\AxiomC`, `\UnaryInfC`, `\BinaryInfC`, `\TrinaryInfC`, `\RightLabel{\scriptsize ...}`,
  `\noLine`, and `\DisplayProof`.
- `prooftree` is a display environment, so trees stack vertically by default. To put trees side by side, wrap
  each in `\begin{minipage}[b]{...}`. To put text beside a tree (e.g. "is a derivation."), end the tree with
  `\DisplayProof` instead of using `prooftree`.
- Use `\dtri{$\mathcal{D}_1$}` as an `\AxiomC` for an abstract subderivation. In multi-premise rules, add
  `\vphantom{\psi}` (or similar) so the triangles sit at the same height.
- Rules with no premises: `\AxiomC{}` then `\RightLabel{...}` then `\UnaryInfC{...}`.
- Cases: `\left\{ \begin{array}{@{}l@{\qquad}l@{}} ... \end{array} \right.`.
- Rule tables: `booktabs` `tabular` inside a `figure`, with `\renewcommand{\thefigure}{4.1}` for manual numbering.
- Upright (non-italic) rule names are preferred, e.g. `\scriptsize $\text{app}_1$` or `\mathsf{OH}`.

## Diagrams

Any diagram beyond proof trees (graphs, DAGs, state diagrams) should use TikZ with the loaded libraries.
Make it compile with the preamble above, and add `\usetikzlibrary{...}` lines to the preamble only when needed.
