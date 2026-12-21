# Contributing to ARA 3058 · Myth Chronicler · Labyrinths

Thank you for helping keep these annals. ARA 3058 is a single-page, local-first agent: it runs entirely in the browser, stores notes only in `localStorage` under the `ara3058:` prefix, and never sends anything to a server. Contributions should preserve that contract.

## Ground rules

- **Local-first, always.** No analytics, no network calls, no external fonts or scripts. If a feature needs the network, it does not belong in this repository.
- **Trilingual parity (EN / PT / ES).** Every user-facing string must exist in English, Portuguese and Spanish. When you add or change a fact, a quiz question, an oracle line or a UI label, update all three languages in the same commit, and keep `README.md`, `README.pt-BR.md` and `README.es.md` in step.
- **Chronicle honestly.** New myths, variants and scenarios should name their tellers where possible, keep disagreements side by side instead of silently picking a winner, and mark oracle-born material as disputed. Invented lore is welcome; invented provenance is not.
- **Accessible by default.** Keep keyboard navigation working, maintain visible focus states, and never rely on color alone to mark an entry as favored or disputed.

## Making a change

1. Edit `index.html` for the agent itself, `docs/guide.md` for the usage guide, or `examples/scenarios.md` for new chronicle scenarios.
2. Run the test suite before committing:

   ```sh
   node tests/run.mjs
   ```

   The tests check that the page is self-contained, that all three languages are present, and that the `ara3058:` storage prefix is used consistently.
3. Write a commit message that says what entry you added to the annals, e.g. `Add hedge-maze founding variant in EN/PT/ES`.
4. Open a pull request; CI runs `node tests/run.mjs` on every push and pull request.

## Style notes

- Prefer dated, placed, named entries over vague lore: seasons, keepers and epithets make a chronicle feel kept rather than generated.
- Keep facts searchable and sourced in tone: one true thing per fact card, with the mythic resonance left to the session prompts.
- Do not rename existing `localStorage` keys; readers' annals live there.

## Português

Obrigado por ajudar a manter estes anais. O ARA 3058 é um agente de página única e local-first: roda inteiramente no navegador, guarda notas apenas no `localStorage` com o prefixo `ara3058:` e nunca envia nada a um servidor. Toda mudança visível deve existir em EN, PT e ES no mesmo commit (paridade i18n), incluindo os três READMEs. Novos mitos devem nomear quem os conta, manter divergências lado a lado e marcar material vindo do oráculo como disputado. Antes de commitar, rode `node tests/run.mjs`; a CI executa o mesmo comando a cada push e pull request. Não renomeie chaves existentes do `localStorage` — os anais dos leitores moram nelas.

## Español

Gracias por ayudar a mantener estos anales. ARA 3058 es un agente de una sola página y local-first: funciona por completo en el navegador, guarda notas solo en `localStorage` con el prefijo `ara3058:` y nunca envía nada a un servidor. Todo cambio visible debe existir en EN, PT y ES en el mismo commit (paridad i18n), incluidos los tres README. Los mitos nuevos deben nombrar a quien los cuenta, mantener las divergencias lado a lado y marcar el material nacido del oráculo como disputado. Antes de hacer commit, ejecuta `node tests/run.mjs`; la CI corre el mismo comando en cada push y pull request. No renombres las claves existentes de `localStorage`: allí viven los anales de los lectores.
