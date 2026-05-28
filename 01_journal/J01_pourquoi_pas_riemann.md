# J1 — Pourquoi pas Riemann ?

> **Date** : 28 mai 2026
> **Durée** : ~1h
> **Tension du jour** : Pourquoi a-t-on besoin d'une nouvelle théorie de l'intégration ?

---

## La question du jour

Riemann fonctionne pour les fonctions "gentilles", mais échoue dès qu'on s'éloigne un peu. Quelles sont précisément ses limites ? Et pourquoi ces limites motivent-elles toute une nouvelle théorie ?

---

## Ce que j'ai compris

### Riemann échoue sur $\mathbb{1}_\mathbb{Q}([0,1])$

Riemann est incapable d'intégrer des fluctuations importantes de la fonction à intégrer.

**Mécanisme précis** : Riemann découpe l'axe des $x$ en intervalles $[x_i, x_{i+1}]$ et choisit une valeur représentative $f(\xi_i)$ par intervalle. La somme de Riemann s'écrit :

$$S_n = \sum_{i=0}^{n-1} f(\xi_i) \cdot (x_{i+1} - x_i)$$

Quand la fonction fluctue trop sur un intervalle (peu importe sa petitesse), le choix de $\xi_i$ détermine arbitrairement la somme. Sur $\mathbb{1}_\mathbb{Q}$, n'importe quel intervalle $[x_i, x_{i+1}]$ contient à la fois :
- des rationnels (où $f = 1$)
- des irrationnels (où $f = 0$)

Donc la somme dépend du choix de $\xi_i$ et **ne converge pas** vers une valeur unique.

### Le pivot conceptuel de Lebesgue

Le pivot conceptuel de Lebesgue permet d'éviter (par définition) les fluctuations sur l'axe de départ de la fonction, en parcourant l'axe des $y$ élément par élément.

Pour chaque valeur $y$, on considère l'ensemble :

$$E_y = \{x : f(x) = y\}$$

Et l'intégrale devient (schématiquement) :

$$\int f \, d\mu = \sum_y y \cdot \mu(E_y)$$

Mais pour calculer cette somme, il faut être capable de **mesurer** l'ensemble $E_y \subset \mathbb{R}$.

### Insight clé — la "taille" d'un ensemble

La "taille" d'un ensemble n'est PAS son nombre d'éléments :

| Ensemble | Cardinal | "Taille" (mesure) |
|----------|----------|-------------------|
| $\{1/2\}$ | 1 | 0 |
| $\mathbb{Q} \cap [0,1]$ | $\aleph_0$ (infini dénombrable) | 0 |
| $[0,1]$ | $\mathfrak{c}$ (continuum) | 1 |

Sur un continuum, l'intégrale n'est pas une somme de valeurs ponctuelles. Cette notion de "taille" est ce qu'on va formaliser sous le nom de **mesure**.

### Pourquoi $\mu(\mathbb{Q} \cap [0,1]) = 0$

Argument du recouvrement : les rationnels sont énumérables $r_1, r_2, r_3, \ldots$

Autour de chaque $r_n$, on prend un intervalle de longueur $\varepsilon / 2^n$ :

$$\mathbb{Q} \cap [0,1] \subset \bigcup_{n \geq 1} \left[ r_n - \frac{\varepsilon}{2^{n+1}}, \; r_n + \frac{\varepsilon}{2^{n+1}} \right]$$

Longueur totale du recouvrement :

$$\sum_{n=1}^{\infty} \frac{\varepsilon}{2^n} = \varepsilon$$

Pour tout $\varepsilon > 0$, donc la mesure des rationnels est inférieure à tout $\varepsilon$, donc **égale à $0$**.

### Calcul correct de l'intégrale de $\mathbb{1}_\mathbb{Q}$ sur $[0,1]$

$$\int_0^1 \mathbb{1}_\mathbb{Q}(x) \, d\mu(x) = 1 \cdot \mu(\mathbb{Q} \cap [0,1]) + 0 \cdot \mu([0,1] \setminus \mathbb{Q}) = 1 \cdot 0 + 0 \cdot 1 = 0$$

### Ce que ça motive pour la suite

La théorie de la mesure devient le **pré-requis** à l'intégration. Avant de définir l'intégrale, on doit construire une notion solide de "mesure" pour des ensembles arbitraires — c'est tout le projet des chapitres 1 et 2.

---

## Pourquoi cet outil et pas un autre ?

D'autres généralisations de Riemann existent (Henstock-Kurzweil, Daniell), mais Lebesgue est celle qui :
- S'étend naturellement aux espaces abstraits (probabilités, espaces mesurables généraux)
- A de bons théorèmes de convergence (Beppo Levi, convergence dominée)
- Unifie sommes de séries et intégrales sous un même formalisme

---

## Lien avec le reste du parcours

J1 motive tout ce qui suit :
- **J2-J7** : construire la machinerie pour mesurer (tribus, etc.)
- **J8-J13** : construire les mesures elles-mêmes
- **J14** : déboucher sur la mesure de Lebesgue, base de l'intégrale du même nom

---

## Lien avec mon projet quant

En finance, on calcule des espérances sous mesure risque-neutre $\mathbb{Q}$ :

$$\text{Prix Call}_t = e^{-r(T-t)} \mathbb{E}^\mathbb{Q}[\max(S_T - K, 0) \mid \mathcal{F}_t]$$

Cette intégrale est une intégrale de Lebesgue par rapport à la mesure de probabilité $\mathbb{Q}$, pas une intégrale de Riemann. Sans la théorie de la mesure, pas de pricing rigoureux par martingales.

**Dans le projet Deribit (RB-MPF-OT)** : les particle filters manipulent des mesures de probabilité empiriques :

$$\hat{\pi}_t^N = \sum_{i=1}^N w_t^{(i)} \, \delta_{x_t^{(i)}}$$

où les $\delta_{x_t^{(i)}}$ sont des mesures de Dirac. L'optimal transport calcule des distances de Wasserstein entre ces mesures :

$$W_2(\mu, \nu) = \left( \inf_{\gamma \in \Pi(\mu, \nu)} \int \|x - y\|^2 \, d\gamma(x,y) \right)^{1/2}$$

Tout vit dans le cadre Lebesgue.

---

## Erreur conceptuelle initiale

J'ai d'abord pensé que $\int \mathbb{1}_\mathbb{Q} = \text{card}(\mathbb{Q} \cap [0,1])$. **C'est faux** : sur un continuum, l'intégrale n'est PAS une somme de valeurs ponctuelles. Sommer ponctuellement n'a pas de sens sur un ensemble non-dénombrable (la constante $1$ donnerait l'infini).

Cette erreur révèle exactement pourquoi la théorie de la mesure est nécessaire : on a besoin d'une notion rigoureuse de "taille" pour les ensembles infinis qui ne se réduit pas à compter les éléments.

---

## Une question ouverte

La formalisation de l'argument du recouvrement (pourquoi $\mu(\mathbb{Q} \cap [0,1]) = 0$) repose intuitivement sur la $\sigma$-additivité de la mesure. Comment cette propriété est-elle construite rigoureusement à partir des axiomes ? Probablement dans le chapitre 2 avec la mesure extérieure de Lebesgue et le théorème de Carathéodory.

---

## À retenir en une phrase

> Riemann découpe l'axe des $x$ et mesure des intervalles (facile, c'est juste une longueur). Lebesgue découpe l'axe des $y$ et mesure des ensembles arbitraires de $x$ — mais pour ça, il faut d'abord construire une théorie qui dit comment "mesurer l'immesurable".