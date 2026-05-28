# Concept : Tribu (σ-algèbre)

> **Première rencontre** : J4
> **Dépendances** : algèbre de parties (J2)
> **Concepts dérivés** : tribu engendrée, tribu borélienne, tribu produit, tribu complétée

---

## Définition formelle

Une **tribu** (ou σ-algèbre) sur un ensemble Ω est une famille F ⊂ P(Ω) telle que :

1. **Ω ∈ F**
2. **Stabilité par complémentaire** : A ∈ F ⇒ Aᶜ ∈ F
3. **Stabilité par union dénombrable** : (Aₙ)ₙ≥₁ dans F ⇒ ⋃ Aₙ ∈ F

---

## Intuition structurelle

Une tribu est **la plus petite structure** dans laquelle on peut espérer définir une mesure σ-additive cohérente.

Pourquoi ces 3 axiomes précisément ?

- **Ω ∈ F** : on doit pouvoir mesurer l'ensemble total (sinon notre théorie est vide)
- **Complémentaire** : si on sait mesurer A, on doit pouvoir mesurer "le reste" (sinon paradoxes)
- **Union dénombrable** : pour gérer les limites d'ensembles, qui apparaissent partout en analyse

L'intersection dénombrable se déduit des 3 (par De Morgan).

---

## Différence cruciale : algèbre vs σ-algèbre

| Algèbre | σ-algèbre |
|---------|-----------|
| Union **finie** | Union **dénombrable** |
| Suffit pour des problèmes "finis" | Indispensable pour limites |
| Exemple : ensembles élémentaires E sur Rᵈ | Exemple : tribu borélienne B(Rᵈ) |

**Pourquoi le passage dénombrable est critique** :
- Les ouverts de R s'écrivent comme unions dénombrables d'intervalles ouverts
- Les fermés s'obtiennent comme intersections dénombrables d'ouverts
- Les limites d'ensembles (lim sup, lim inf) s'expriment via opérations dénombrables
- Sans dénombrable, **on ne capture pas la limite**, qui est l'essence de l'analyse

---

## Exemples canoniques

### Triviaux
- **Plus petite tribu** : {∅, Ω}
- **Plus grande tribu** : P(Ω) (toutes les parties)

### Utiles
- **Tribu borélienne** B(R) : engendrée par les ouverts
- **Tribu de Lebesgue** Leb(R) : complétée de B(R) pour la mesure de Lebesgue
- **Tribu produit** F₁ ⊗ F₂ : pour les vecteurs aléatoires

---

## Lien avec mon projet quant

En finance, une **filtration** (Fₜ)ₜ≥₀ est une famille croissante de tribus représentant l'information disponible à l'instant t.

- F₀ : aucune info (ou info initiale)
- Fₜ : tout ce qu'on a observé jusqu'à t
- F∞ : toute l'info passée

Une **martingale** est un processus (Xₜ) adapté à cette filtration : Xₜ est Fₜ-mesurable. Sans cette structure de tribu, on ne pourrait pas définir rigoureusement l'arbitrage, le prix martingale, etc.

---

## Pièges à éviter

- ❌ Confondre "stable par union finie" et "stable par union dénombrable"
- ❌ Croire que P(Ω) est toujours la "bonne" tribu (souvent trop grande pour qu'une mesure cohérente existe)
- ❌ Penser qu'une tribu = juste un ensemble d'ensembles (non, c'est une **structure** avec axiomes)

---

## Pour creuser

- [Lien vers preuve dans 03_preuves/]
- [Lien vers exercices dans 04_exercices/]
