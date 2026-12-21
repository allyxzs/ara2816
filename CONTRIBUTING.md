# Contributing to ARA 2816 · Archaeologist

Thanks for helping this local-first museum Archaeologist grow. Contributions in English, Português (Brasil) and Español are equally welcome.

## Ground rules
- **Local-first, always.** No trackers, analytics, network calls or accounts. The page must work offline from disk — fieldwork and galleries often have poor connectivity. Precise site coordinates must never be required or transmitted.
- **i18n parity.** Every user-facing string exists in EN, PT and ES with the same meaning, added in the same change. No placeholder translations.
- **Context is evidence.** Examples keep context, layer and dating method together; date ranges stay ranges, and fictional scenarios are marked as such.
- **Ethics first.** Human remains, sacred objects and looting-risk locations follow legal/ethical protocol and community consultation in any example or wording.

## Before you commit
1. Run the tests:

   ```sh
   node tests/run.mjs
   ```

   They must finish green; update tests in the same commit when structure changes, and say why.
2. Open `index.html` locally and switch EN / PT / ES, checking nothing is missing or truncated.
3. Check keyboard navigation and contrast; kiosks and screen readers are first-class users.
4. Small, single-purpose commits with messages that say what changed and why.

## Style
- Plain HTML/CSS/JS, no build step, no dependencies.
- Semantic elements, visible focus states.
- Documentation mirrors across `README.md`, `README.pt-BR.md` and `README.es.md`.

## Reporting problems
Open an issue with language, exact text seen, expected behaviour and browser. For archaeological inaccuracies, cite the supporting source.
