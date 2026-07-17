## Medéjo — projet

Jeu mobile d'association de mots à jouer entre amis (3+ joueurs) : chacun dit un mot en rapport
avec le précédent (rapport large, homonymes acceptés), chrono de 10s, perte sur mot invalide/
répété/hésitation, gage au perdant. Règles complètes, périmètre et décisions validées avec
l'utilisateur : [docs/superpowers/specs/2026-07-17-medejo-roadmap.md](docs/superpowers/specs/2026-07-17-medejo-roadmap.md).

Statut : phase de conception uniquement, aucun code écrit. Spec de la première phase (jeu local,
texte + vocal, ML dès la V1) prête à être planifiée puis implémentée :
[docs/superpowers/specs/2026-07-17-medejo-phase1-local-mvp-design.md](docs/superpowers/specs/2026-07-17-medejo-phase1-local-mvp-design.md).

Contraintes non négociables à respecter dans toute implémentation future (voir roadmap pour le
détail et le "pourquoi") :
- **0€ récurrent** : pas d'API cloud payante (ni ML ni vocal) — auto-hébergement/on-device
  uniquement. Les frais one-time de plateforme (Apple/Google au moment de la publication) sont
  hors périmètre de cette contrainte.
- **Français uniquement** pour l'instant.
- **React Native + Expo**, une seule base de code iOS + Android.
- **Le ML ne rejette jamais un mot seul** — il n'accélère que les validations évidentes (score
  haut), tout le reste retombe sur le vote humain déjà prévu dans les règles du jeu.
- Toujours en ligne acceptable (pas d'exigence offline), mais tout appel réseau doit avoir un
  repli gracieux (ex. `ml-service` injoignable → vote humain direct, jamais de tour bloqué).

## graphify

This project has a knowledge graph at graphify-out/ with god nodes, community structure, and cross-file relationships.

Rules:
- For codebase questions, first run `graphify query "<question>"` when graphify-out/graph.json exists. Use `graphify path "<A>" "<B>"` for relationships and `graphify explain "<concept>"` for focused concepts. These return a scoped subgraph, usually much smaller than GRAPH_REPORT.md or raw grep output.
- If graphify-out/wiki/index.md exists, use it for broad navigation instead of raw source browsing.
- Read graphify-out/GRAPH_REPORT.md only for broad architecture review or when query/path/explain do not surface enough context.
- After modifying code, run `graphify update .` to keep the graph current (AST-only, no API cost).
