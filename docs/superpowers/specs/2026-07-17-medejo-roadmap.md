# Medéjo — Roadmap produit

Statut : validé avec l'utilisateur le 2026-07-17. Ce document est la référence de haut niveau ;
chaque phase a (ou aura) son propre cycle brainstorming → spec → plan → implémentation.

## Vision

Medéjo est un jeu d'association de mots à jouer entre amis (3 joueurs minimum, pas de maximum) :

- Un joueur dit un mot au hasard (ou dans un thème choisi en début de partie).
- Le joueur suivant doit dire un mot en rapport avec le mot précédent (rapport large, accepté
  tant que le groupe comprend le lien — pas besoin de rapport avec tous les mots précédents,
  juste le dernier).
- Les homonymes sont valides pour établir un rapport (ex. "orange" → "violet" via la couleur,
  ou "orange" → "pomme" via le fruit).
- On perd son tour si : le rapport est jugé invalide, hésitation/bégaiement, répétition d'un mot
  déjà dit dans la partie, ou dépassement du chrono de 10 secondes.
- Seuls les mots isolés sont acceptés — pas de phrases, pas de prénoms.
- En cas de désaccord sur la validité d'un rapport, vote collectif oui/non, la majorité tranche.
- Le perdant reçoit un gage (hors-app, IRL), puis relance la partie avec un nouveau mot.
- Deux modes d'interaction : (a) un seul téléphone qui tourne entre les joueurs (texte ou oral),
  (b) mode multijoueur réseau où chacun joue sur son propre téléphone.
- Vision long terme : un moteur ML qui évalue la proximité sémantique entre deux mots avec un
  score, entraîné notamment sur le vocabulaire/les références des jeunes d'aujourd'hui.
- Exigence UX forte : le jeu doit être fluide et rapide, sans temps mort entre les tours.
- Objectif final : tester avec des amis, entraîner l'app, publier sur l'App Store et le Play Store.

## Contraintes globales validées avec l'utilisateur

| Sujet | Décision |
|---|---|
| Connectivité | Toujours en ligne acceptable — pas d'exigence de fonctionnement 100% offline |
| Budget | 0€ récurrent pendant dev/tests — pas d'API cloud payante, auto-hébergement gratuit uniquement |
| Langue | Français uniquement pour l'instant |
| Plateformes | iOS + Android via une seule base de code (React Native + Expo) |
| Qui code | Claude Code fait l'essentiel de l'implémentation, l'utilisateur pilote/valide |
| Arbitrage V1 | Le ML doit être présent dès la V1 (pas juste vote humain) — voir décisions techniques |
| Vocal V1 | La reconnaissance vocale doit être présente dès la V1 (pas repoussée à une phase ultérieure) |

Note sur "100% gratuit" : tenable sans limite pour le développement et les tests entre amis
(hébergement gratuit type Hugging Face Spaces, reco vocale on-device gratuite). Les frais de
plateforme au moment de la publication (Apple Developer Program ~99€/an, Google Play ~25€
one-time) sont incontournables et hors du périmètre "coût récurrent de l'app". Si l'app grandit
fortement après publication, l'hébergement gratuit du service ML aura des limites de débit —
identifié comme risque accepté, pas comme un blocant actuel.

## Découpage en phases

Le projet contient plusieurs sous-systèmes indépendants. Plutôt que de tout spécifier d'un coup,
on les construit dans cet ordre :

1. **Phase 0 — Setup environnement** : scaffold du monorepo (app Expo + ml-service), tooling,
   CI de base. Pas encore de gameplay.
2. **Phase 1 — Jeu local MVP** (texte + vocal, ML dès la V1) : un seul téléphone qui tourne entre
   les joueurs, ML de similarité sémantique auto-hébergé pour accélérer les cas évidents, vote
   humain pour tous les cas litigieux, reco vocale on-device. C'est déjà un produit complet et
   testable entre amis.
   → Spec détaillée : [2026-07-17-medejo-phase1-local-mvp-design.md](2026-07-17-medejo-phase1-local-mvp-design.md)
3. **Phase 2 — Boucle d'apprentissage ML** : exploiter les logs *(mot A, mot B, score ML, verdict
   humain)* accumulés pendant les parties réelles pour calibrer les seuils et/ou fine-tuner une
   tête de classification par-dessus les embeddings, afin de mieux capter l'argot et les
   références des jeunes. Non spécifiée en détail — à faire après un premier round de tests réels.
4. **Phase 3 — Multijoueur réseau** : chaque joueur sur son propre téléphone, synchronisation
   temps réel du tour, du chrono et des votes. Nécessite un backend de synchronisation
   (candidats à évaluer le moment venu : WebSocket sur ml-service existant, ou Supabase/Firebase
   free tier). Non spécifiée en détail.
5. **Phase 4 — Publication stores** : assets, politique de confidentialité (requise à cause du
   micro et du réseau), soumission App Store / Play Store, tests via TestFlight / internal
   testing avec les amis. Non spécifiée en détail.

## Décisions techniques structurantes (et pourquoi)

- **React Native + Expo** plutôt que Flutter ou natif iOS/Android séparés : une seule base de
  code, écosystème bien couvert par les outils IA, build/déploiement store simplifié (EAS Build).
  Le natif séparé a été écarté car intenable pour un développement solo assisté IA (deux bases de
  code à maintenir en parallèle).
- **ML : embeddings pré-entraînés (Sentence-CamemBERT) auto-hébergés**, plutôt qu'un modèle
  entraîné from-scratch dès la V1. Un modèle from-scratch demanderait un dataset de paires de
  mots annotées qu'on n'a pas encore. La Phase 2 construit ce dataset à partir des vraies parties.
- **Le ML n'a le droit d'accélérer que les cas évidents (score haut = validation auto instantanée
  pour rester fluide), jamais de rejeter seul un mot.** Tout ce qui n'est pas un cas évident
  retombe sur le vote humain déjà prévu dans les règles du jeu. Ce choix protège le jeu contre les
  angles morts d'un modèle généraliste qui ne connaît pas encore l'argot/les mèmes du groupe.
- **Reconnaissance vocale on-device** (API natives iOS/Android via `expo-speech-recognition` ou
  équivalent) plutôt qu'une API cloud payante (Google Speech-to-Text, Whisper API) : gratuit,
  rapide, cohérent avec la contrainte budget.

## Risques identifiés

- Un modèle d'embeddings généraliste ne connaîtra pas l'argot/les références jeunes au départ →
  mitigé par le design (jamais de rejet automatique) et par la Phase 2.
- Hébergement gratuit du `ml-service` (ex. Hugging Face Spaces free tier) : cold start possible
  après une période d'inactivité, limites de débit à surveiller si l'app grandit.
- La reconnaissance vocale sur argot/mots inventés peut être imprécise → mitigé par la
  confirmation du texte détecté avant validation et le repli sur saisie clavier.
