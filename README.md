# Tokenomics

Shareable illustrations that make LLM token pricing tangible.

**Live site:** https://ncypher.github.io/Tokenomics/ (once GitHub Pages is on)

## Illustrations

| # | Illustration | What it shows |
|---|---|---|
| 1 | [A million tokens](million-tokens/) | 1M tokens as a 1,000-square grid with books for scale, the three price meters (input, cached input, output), and an agent-session calculator showing why re-sent context dominates the bill. |

## Layout

```
index.html              landing page listing every illustration
million-tokens/         illustration 1 (self-contained HTML, no build step)
docs/primer.md          shared numbers: conversions, example prices, key insights
.nojekyll               serve files as-is on GitHub Pages
```

Each illustration is one self-contained `index.html` in its own folder. New ones go in a new folder plus a card on the landing page and a row in the table above.

## Rules of thumb

- 1 token ≈ 0.75 English words ≈ 4 characters
- 1M tokens ≈ 750k words ≈ 1,500 single-spaced pages ≈ 83 hours of speech ≈ 70k–120k lines of code

See [docs/primer.md](docs/primer.md) for the rest. Book lengths are approximate; prices are example listings, not quotes.
