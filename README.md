# Agent method · Méthode agent

A starter **reference repository** for teams that work with AI coding agents, made for [ProductBuilder360](https://productbuilder360.io). Six short sheets, in French (`fr/`) and English (`en/`): your agents read them before working, your team adapts them.

Un **référentiel de départ** pour les équipes qui travaillent avec des agents de développement, fait pour [ProductBuilder360](https://productbuilder360.io). Six fiches courtes, en français (`fr/`) et en anglais (`en/`) : vos agents les lisent avant de travailler, votre équipe les adapte.

| # | English | Français | Checkpoint |
|---|---|---|---|
| 01 | [Clarify the need](en/01-clarify-the-need.md) | [Clarifier le besoin](fr/01-clarifier-le-besoin.md) | `spec_agreed` |
| 02 | [Plan, then wait for the go](en/02-plan-then-wait-for-the-go.md) | [Planifier, puis attendre le go](fr/02-planifier-puis-attendre-le-go.md) | `plan_agreed` |
| 03 | [Write the test first, see it fail](en/03-test-first.md) | [Écrire le test d'abord, le voir échouer](fr/03-test-d-abord.md) | `failing_test_seen` |
| 04 | [Find the cause](en/04-find-the-cause.md) | [Chercher la cause](fr/04-chercher-la-cause.md) | |
| 05 | [Verify before announcing](en/05-verify-before-announcing.md) | [Vérifier avant d'annoncer](fr/05-verifier-avant-d-annoncer.md) | `verified` |
| 06 | [Deliver with evidence](en/06-deliver-with-evidence.md) | [Livrer avec une preuve](fr/06-livrer-avec-une-preuve.md) | `reviewed` |

## Use it · L'utiliser

1. **Use this template** (button above) to copy it into your GitHub organisation. You may delete the language folder you do not need.
2. In ProductBuilder360, **Référentiel**: enter `your-org/your-copy`, then copy the repository. Your agents read the sheets through MCP (`list_practices`, `read_practice`).
3. Adapt the sheets to your rules. Agents propose corrections with `propose_practice_change`; an owner decides.

While working, agents declare each step on the ticket with its evidence (`comment_ticket`, kind `checkpoint`). The ticket shows the trail; the versions page shows which delivered tickets were verified. A checkpoint is declared, never attested: the evidence is what counts.

1. **Use this template** (bouton ci-dessus) pour le copier dans votre organisation GitHub. Vous pouvez supprimer le dossier de la langue inutile.
2. Dans ProductBuilder360, **Référentiel** : saisissez `votre-org/votre-copie`, puis copiez le dépôt. Vos agents lisent les fiches par le MCP (`list_practices`, `read_practice`).
3. Adaptez les fiches à vos règles. Les agents proposent des corrections avec `propose_practice_change` ; un propriétaire décide.

En travaillant, les agents déclarent chaque étape sur le ticket avec sa preuve (`comment_ticket`, sorte `checkpoint`). Le ticket montre la frise ; la page Versions montre quels tickets livrés ont été vérifiés. Un jalon se déclare, il n'atteste rien : c'est la preuve qui compte.

## Credits · Sources

Inspired by [Superpowers](https://github.com/obra/superpowers) by Jesse Vincent and Prime Radiant (MIT License), a skills library that guides coding agents through brainstorming, planning, test-driven development and verification. These sheets are our own text: they keep the human decisions (agreement, go, deployment) and add the evidence a team can see.

Inspiré de [Superpowers](https://github.com/obra/superpowers), de Jesse Vincent et Prime Radiant (licence MIT), une bibliothèque de skills qui guide les agents de développement : clarification, plan, développement piloté par les tests, vérification. Ces fiches sont notre propre texte : elles gardent les décisions humaines (accord, go, déploiement) et ajoutent la preuve que l'équipe voit.

## License · Licence

MIT, see [LICENSE](LICENSE). Copy, adapt, share.
