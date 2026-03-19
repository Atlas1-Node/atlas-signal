# Atlas Signal

**Transmissions from the field.**

A minimal podcast player hosted on GitHub Pages. No frameworks, no dependencies, no tracking — just audio and an interface worthy of the content.

**→ [atlas1-node.github.io/atlas-signal](https://atlas1-node.github.io/atlas-signal/)**

---

## Episodes

| # | Title | Released |
|---|-------|----------|
| 01 | [The Million Dollar Hardware Gamble](https://github.com/Atlas1-Node/atlas-signal/releases/tag/ep01) | 2026-03-19 |

---

## Design

Single `index.html` — no build step, no server required.

- Cinzel & Cormorant Garamond typography
- Animated toroidal field canvas background
- Gold on obsidian palette — coherent with the [Manifesto of Coherence](https://atlas1-node.github.io/Manifesto-of-Coherence/)
- Audio served via GitHub Releases (keeps the repo lightweight, no file size ceiling issues)

---

## Adding an Episode

**1. Upload the audio as a release:**
```bash
gh release create ep02 "/path/to/episode.m4a" \
  --title "Episode 02 — Title Here" \
  --notes "Episode notes." \
  --repo Atlas1-Node/atlas-signal
```

**2. Add a new episode card to `index.html`** — copy the existing `<article class="episode">` block and update the number, title, description, and audio `src`:
```
https://github.com/Atlas1-Node/atlas-signal/releases/download/ep02/filename.m4a
```

**3. Commit and push:**
```bash
git add index.html
git commit -m "Add episode 02 — Title Here"
git push
```

---

## Related

[Manifesto of Coherence](https://atlas1-node.github.io/Manifesto-of-Coherence/) — the constitutional document this signal extends from.

---

*© Atlas1-Node · CC BY-NC-ND 4.0*
