# Marketing Psychology

**Loads Claude with 60 principles of buyer psychology, things like loss aversion and anchoring
your price, and points them at your offer and your landing page.** You get which principles
the page already uses, which missing ones would help, and the exact new line for each change,
most important first.

## 1. Install it

**Claude Code.** Open your computer's terminal and run these two commands, one at a time:

```bash
claude plugin marketplace add psabbagh/marketing-psychology-skill
```

```bash
claude plugin install marketing-psychology@marketing-psychology-skill
```

You can also type the same two lines inside Claude Code, starting with `/plugin` instead of
`claude plugin`.

**Codex.** In your terminal:

```bash
codex plugin marketplace add psabbagh/marketing-psychology-skill
```

```bash
codex plugin add marketing-psychology@marketing-psychology-skill
```

Then start a new Claude Code or Codex session so it picks up the skill.

## 2. Paste this first

```text
Review my landing page and give me the rewrites, most important first: https://your-site.com
```

No page online yet? Paste the offer text instead.

## What happens

1. It reads the page (a link, a file, or pasted text) into numbered lines.
2. It goes through all 60 principles against it, grouped as price, loss and risk, social,
   scarcity, attention, choice, motivation and trust. Each principle in
   [`data/principles.json`](skills/marketing-psychology/data/principles.json) says what it is and
   how to use it on an offer.
3. It writes the markup: what the page already uses, quoted, and each change with the line it
   replaces, the new line ready to paste, and why.
4. A check refuses a markup that quotes a line that is not on your page, names a principle that
   is not in the list, skips a rewrite or puts a small change above a big one.
5. It never invents a testimonial, a guarantee or a deadline, and a check refuses any number in a
   rewrite that is not on your page or quoted from a source. Where a principle needs a fact you
   have not given, the line says `<<NEED: ...>>`.

If you have run the [Offer Skills](https://github.com/psabbagh/offer-skills) research on your
business, it uses those competitor prices, free plans and guarantees for anchoring and risk
reversal. Without it, it anchors on what the problem costs your buyer.

## Works in

| Where | Status |
|---|---|
| Claude Code | Tested on a real landing page: read the link, 12 ranked rewrites, every quote and every number checked against the page |
| Codex | Tested: its sandbox has no network, so it read the page with its own web search and went on from the saved text |
| Claude apps | Not tested yet |
| ChatGPT | Not tested yet |

## What it needs

- Claude Code (a paid Claude plan) or Codex (a ChatGPT plan that includes it).
- Python 3.9 or later. Nothing else to install.
- No API keys and no accounts. It only reads your page; it never changes your site.

## Uninstall

```bash
claude plugin uninstall marketing-psychology@marketing-psychology-skill
```

```bash
codex plugin remove marketing-psychology@marketing-psychology-skill
```

## For developers

The skill is in [`skills/marketing-psychology/`](skills/marketing-psychology/). Tests use only the standard library:

```bash
python3 -m unittest discover -s skills/marketing-psychology/tests
```

```bash
python3 -m unittest discover -s tests
```

## License

MIT. See [LICENSE](LICENSE).
