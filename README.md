# Théorie de la mesure — parcours d'apprentissage structurel

> *"Comprendre architecturalement, pas seulement techniquement."*

## À propos

Ce repo est mon journal d'auto-apprentissage de la théorie de la mesure (chapitres 1 et 2 d'un cours de niveau L3/M1), conduit sur **14 jours** entre [DATE_DEBUT] et [DATE_FIN].

L'objectif n'est pas seulement de maîtriser les démonstrations, mais de **comprendre pourquoi la théorie est construite ainsi** : quelles tensions chaque concept résout, comment les outils s'articulent, et pourquoi ce cadre est devenu le langage universel des probabilités modernes.

## Motivation

J'aborde ce sujet pour deux raisons :

1. **Beauté intellectuelle** — la théorie de la mesure est l'un des plus beaux édifices des mathématiques du XXe siècle. Comprendre comment Lebesgue, Carathéodory, Borel et d'autres ont résolu le problème de "mesurer l'immesurable" est une expérience marquante.

2. **Application directe** — je travaille sur un projet de market-making sur options BTC (Deribit) qui utilise des particle filters avec optimal transport, des processus de Hawkes, et des modèles bayésiens. Tous ces objets vivent dans le cadre de la théorie de la mesure.

## Structure du repo

| Dossier | Contenu |
|---------|---------|
| `00_plan_du_parcours.md` | Programme jour par jour |
| `01_journal/` | Journal quotidien : ce que j'ai compris, mes blocages, mes questions |
| `02_concepts/` | Fiches de référence sur les concepts clés (tribu, mesure, etc.) |
| `03_preuves/` | Preuves refaites au propre, avec mes propres mots |
| `04_exercices/` | Exercices et résolutions |
| `05_visualisations/` | Schémas, métaphores, représentations mentales |
| `06_liens_quant/` | Ponts entre la théorie pure et la finance quantitative |
| `07_questions_ouvertes.md` | Ce que je n'ai pas encore compris, à creuser plus tard |

## Méthode

Le parcours suit une logique de **tensions et résolutions** : à chaque étape, on identifie un problème que les outils précédents ne savent pas résoudre, et on construit l'outil qui le résout.

Les 6 grandes tensions :

1. **Pourquoi pas Riemann ?** — limites de l'intégrale classique
2. **Quels ensembles peut-on mesurer ?** — au-delà des pavés
3. **Pourquoi dénombrable, pas plus ?** — le sweet spot de la σ-additivité
4. **Comment construire des tribus utiles ?** — tribus engendrées et Dynkin
5. **Où sont les mesures ?** — Carathéodory et le prolongement
6. **À quoi ça sert vraiment ?** — probabilités, processus, applications

## Source

Cours suivi : *Mesure et Probabilités*, chapitres 1 et 2 (notes de cours universitaires).

## Licence

MIT — réutilisez librement, idéalement en mentionnant la source si ces notes vous ont aidé.
