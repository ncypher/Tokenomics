# Tokenomics primer

Shared reference so every illustration uses the same numbers.

## Conversions (English, rough ±20%)

- 1 token ≈ 0.75 words (≈ 4 characters)
- 1M tokens ≈ 750,000 words ≈ 1,500 single-spaced pages ≈ 2,500 paperback pages ≈ 7–8 novels
- 1M tokens ≈ 83 hours of speech (150 words/min)
- 1M tokens ≈ 70k–120k lines of code (~8–14 tokens/line)
- Yardsticks: The Hobbit ~127k · Moby-Dick ~280k · Lord of the Rings trilogy ~640k · War and Peace ~780k · King James Bible ~1.04M · all 7 Harry Potter books ~1.45M tokens

Tokenizers differ by model family; non-English text, names, numbers and code usually take more tokens per word.

## The three meters

- **Input:** everything sent to the model on a call: system prompt, files, the full conversation so far.
- **Cached input:** an unchanged prefix the provider kept warm from a recent call. Often ~10% of the input price. Any change early in the context breaks it, and it expires after minutes idle. Some providers also charge to write the cache.
- **Output:** what the model writes. Typically 4–5× the input price.

## Example price set A (Cloudflare listing, Dec 2026)

| Meter | $ per 1M tokens | What $1 buys |
|---|---:|---:|
| Input | 0.15 | ~50 novels read |
| Cached input | 0.015 | ~500 novels re-read |
| Output | 0.60 | ~12.5 novels written |

(Novel = 100,000 words ≈ 133,000 tokens.)

## Key insight for agent work

Agents re-send the whole context every turn, so input dominates the bill.

Example: 30k starting context, +2k per turn, 60 turns, 800 tokens written per turn → ~5.3M input tokens vs 48k output. At price set A: ~$0.83 without caching, ~$0.18 at a 90% cache hit rate.

Context hygiene therefore has two levers: keep the prefix stable (cache hits) and keep the context short (fewer tokens re-sent).

## Physical exchange rates (one token = one item)

Used by illustration 2. Approximate per-item values:
rice grain 25 mg · sugar crystal 0.2 mg · beach-sand grain 0.17 mg (0.5 mm) · Oreo 11.3 g, ~1 cm, 53 kcal · US penny 2.5 g, 1.52 mm · walking step 0.76 m.

At 1M tokens: ~25 kg of rice (about a 50-lb sack) · ~200 g of sugar (48 teaspoons, ~3 colas) · under half a cup of sand · a ~10 km stack of Oreos (taller than Everest) · $10,000 in pennies, 1.5 km tall · 11.6 days of seconds · ~760 km of walking.

## Energy per token (illustration 3)

No provider publishes joules per token, so work back from per-prompt figures:
- Google: median Gemini app text prompt 0.24 Wh (May 2025, includes idle capacity and cooling); 0.10 Wh counting chips only.
- Epoch AI: ~0.3 Wh for a typical GPT-4o ChatGPT query (Feb 2025). OpenAI's CEO later gave 0.34 Wh as the average.
- Lab measurement: ~1.7 J per generated token on GPUs in one 2025 study.

Working range for a written token: lean 0.3 J · typical 1.5 J · heavy 6 J (reasoning, big models, small batches). Reading assumed at a tenth of that.
At 1.5 J: 1M written tokens ≈ 1.5 MJ ≈ 0.42 kWh ≈ 28 phone charges ≈ 4 kettle boils. At $0.10/kWh that's ~4¢ of electricity against a $0.60 listed price (~7%).

## Ideas queue

- **Tom bench:** does a model's hard-task score predict its quality on easy, everyday tasks? Run cheap models against real work.
- **Context hygiene:** what a clear or summarise-and-restart saves over a long session.
- **Price per outcome:** cost of a finished task across models, not cost per token.
