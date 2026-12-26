# KeyGuard — Simulateur d'audit de mots de passe

> **Projet NSI** · Comprendre la robustesse des mots de passe, de la force brute à l'entropie.

![Écran d'accueil de KeyGuard](assets/kg_home.png)

KeyGuard est un **simulateur d'audit de mots de passe** jouable dans le navigateur, accompagné d'un
**tutoriel interactif**. On y observe une attaque par force brute simulée, on lit un rapport d'audit
(score /100, anomalies, correctifs), on comprend les formules `B^L` et `log₂(N) = L × log₂(B)`,
puis on corrige les failles — correction vérifiée par le même moteur que l'attaque.

Tout tient dans **une seule page** (`index.html`), sans installation ni serveur : le tutoriel interactif
s'affiche en premier, et le jeu s'ouvre **dans la même page** dès que l'on clique sur
**⏭ Passer le tutoriel · Jouer** (ou sur **▶ Jouer**). Un bouton **← Revoir le tutoriel** permet de
revenir à tout moment à la partie explicative, sans perdre sa progression.

| Fichier | Rôle |
|---|---|
| **`index.html`** | **Point d'entrée unique** : tutoriel interactif (parcours guidé, interface annotée, onglets des modes, banc d'essai, principes de sécurité) + le jeu intégré dans la même page. |
| **`keyguard.html`** | Le simulateur jouable lui-même (3 modes, 5 contrats d'audit, 9 objectifs, guide intégré), chargé dans la page unique ; il reste ouvrable seul. |
| `assets/` | Captures d'écran utilisées par le tutoriel et ce README. |

---

## Démarrage rapide

1. **Ouvrir KeyGuard** : double-cliquez sur `index.html` (ou glissez-le dans un navigateur récent :
   Edge, Chrome, Firefox, Safari). Le tutoriel interactif s'affiche en premier.
2. **Passer le tutoriel** (facultatif) : cliquez sur **⏭ Passer le tutoriel · Jouer** (bandeau en haut
   du tutoriel) ou sur **▶ Jouer** (en-tête). Le jeu s'ouvre dans la même page et l'adresse devient
   `index.html#jeu` — un lien terminé par `#jeu` ouvre donc le jeu directement.
3. **Revenir au tutoriel** : bouton **← Revoir le tutoriel** dans la barre au-dessus du jeu ; le
   tutoriel reprend à l'endroit où vous le lisiez. Le bouton Précédent du navigateur fonctionne aussi.
4. Sur l'écran d'accueil du jeu, choisissez un **mode**, un **modèle d'attaque**, un **niveau**, puis
   cliquez sur **▶ Commencer**.
5. Besoin d'aide en jeu ? Le bouton **📖 COMMENT JOUER** (accueil) ou **📖 AIDE** (en partie) ouvre
   le guide complet. Il ne s'ouvre plus automatiquement à la première visite.

> Aucune donnée ne quitte le navigateur : tout est calculé localement (HTML, CSS, JavaScript).
> La progression est enregistrée dans le stockage local (`localStorage`, clé `kg_save`).

---

## Le parcours en quatre étapes

| Étape | Ce que vous faites | Ce que le jeu affiche |
|---|---|---|
| **1 · Choisir** | Mode, modèle d'attaque, niveau. | Écran d'accueil et zone de lancement. |
| **2 · Lancer** | Vous observez l'attaque (ou, au laboratoire, vous essayez de casser le code). | Simulation de force brute : débit, essais, temps écoulé, progression, issue. |
| **3 · Lire** | Vous lisez le rapport d'audit. | Score /100, verdict, grade, anomalies par sévérité et un correctif par faille ; les formules à gauche. |
| **4 · Corriger** | Vous proposez un mot de passe plus solide, puis vous l'auditez. | Nouveau rapport ; la cible du contrat est atteinte ou non. |

---

## L'interface en un coup d'œil

- **En-tête (écran d'accueil)** : logo, **SCORE TOTAL**, **AUDITS**, **GRADE** (sauvegardés), bouton
  **📖 AIDE**, **ACCUEIL**.
- **Écran d'accueil** : les **trois modes** (Laboratoire, Prédiction, Contrats d'audit), le
  **fil conducteur** en quatre étapes, les **objectifs** et la **zone de lancement**
  (modèle d'attaque, niveau, **▶ COMMENCER**).
- **Écran d'audit**, en trois colonnes :
  - **Cible auditée + maths** : mot de passe masqué ou révélé, `L`, `B`, catégories utilisées,
    espace de recherche `B^L`, entropie `log₂(N)`, temps de craquage estimé.
  - **Simulation d'attaque** : console de l'attaque, débit, essais, temps écoulé, issue
    (**💀 CRACKÉ** ou **🛡 RÉSISTE**) et, en bas, le champ d'action propre au mode.
  - **Rapport d'audit** : jauge de score, verdict, grade, liste des anomalies triées par sévérité
    avec correctifs ; en mode Laboratoire, la liste des indices dévoilés.
- **Journal de session** : historique des audits, conservé pendant la partie.

Le **guide intégré** (« Comment jouer ») rouvre les règles à tout moment :

![Guide Comment jouer dans KeyGuard](assets/kg_guide.png)

---

## Les trois modes de jeu

### 🧪 Laboratoire — vous êtes l'attaquant

Le jeu génère un **code secret masqué**. À vous de le retrouver en tapant vos essais dans le champ
**🧪 VOTRE ESSAI** puis **ESSAYER**.

- **Cinq niveaux** :
  - *Novice* : 8 caractères, minuscules + chiffres ;
  - *Intermédiaire* : 10 caractères, minuscules + majuscules + chiffres ;
  - *Avancé* : 13 caractères, minuscules + majuscules + chiffres + symboles ;
  - *Expert* : 18 caractères, les quatre catégories ;
  - *Chaos* : longueur et catégories tirées au hasard.
- **À chaque essai raté** : le jeu indique combien de caractères sont **bien placés**, révèle
  progressivement le début du code et dévoile un **nouvel indice** (5 ou 6 indices : composition
  chiffres/symboles, première et dernière lettre, année éventuelle, majuscules, lettre du milieu,
  puis un dernier conseil de méthode). Le code complet n'est **jamais donné en clair** : il faut le trouver soi-même.
- **Victoire** : `30 pts` + bonus de `20`, `12`, `6` ou `3 pts` selon le nombre d'essais
  (≤ 3, ≤ 6, ≤ 10, au-delà). Le bouton devient **NOUVEAU CODE →** pour rejouer.

![Mode Laboratoire après une victoire](assets/kg_labwin_clean.png)

### 🔮 Prédiction — vous êtes l'auditeur

Un mot de passe est affiché **en clair**, mais son **temps de craquage est masqué** (`???`).

1. Choisissez **💀 CRACKÉ** ou **🛡 RÉSISTE**.
2. Estimez le score attendu avec le curseur (0 à 100).
3. Cliquez sur **▶ LANCER L'ATTAQUE** : le temps réel est révélé, l'attaque se déroule, votre
   prédiction est comparée au rapport.

- Verdict juste : **+30 pts**.
- Score estimé à ±10 points du score réel : **+20 pts** ; à ±25 points : **+10 pts**.
- Chaque nouveau meilleur score ajoute sa progression au total.
- Le champ **AUDITER** permet de tester votre propre mot de passe et de relancer une prédiction.

Un mot de passe est considéré comme **CRACKÉ** si son temps estimé est inférieur à **un an**
(31 557 600 s) ; sinon il **RÉSISTE**.

![Mode Prédiction](assets/kg_pred.png)

### 📜 Contrats d'audit — corriger sous contrainte

Cinq scénarios réalistes, cinq mots de passe fautifs à corriger. L'attaque se lance automatiquement
et le rapport s'affiche : lisez les correctifs, proposez votre propre mot de passe dans le champ
**🔧 CORRECTION**, puis cliquez sur **AUDITER LA CORRECTION**.

| Contrat | Contexte | Score cible |
|---|---|---|
| 01 — Le stagiaire | Mot de passe intercepté en clair dans un fichier de configuration. | 70/100 |
| 02 — Le WiFi de l'entreprise | Mot de passe du réseau WiFi fuité sur un forum. | 70/100 |
| 03 — Le compte administrateur | Hash MD5 non salé retrouvé dans un dump de base de données. | 70/100 |
| 04 — Le mot de passe du dirigeant | Même mot de passe « personnel » utilisé depuis 8 ans. | 70/100 |
| 05 — Le serveur de production | Compte de service à certifier face à une attaque GPU. | 85/100 |

Chaque contrat validé rapporte **+50 pts** et débloque le suivant (bouton **Contrat suivant →**).
La cible est fixe : le bouton de cible affiche « CIBLE FIXE ».

![Mode Contrats d'audit](assets/kg_contract.png)

---

## Les mathématiques du jeu

### 1. Taille de l'espace : `B^L`

- **`B`** = nombre de caractères distincts que le mot de passe peut utiliser. On additionne les
  tailles des catégories **effectivement présentes** :
  - minuscules : 26 ;
  - majuscules : 26 ;
  - chiffres : 10 ;
  - symboles : 32 ;
  - soit **94** si les quatre catégories sont présentes.
- **`L`** = longueur du mot de passe.
- Nombre de combinaisons possibles : **`N = B^L`**.

Exemple : `soleil2024` → `L = 10`, `B = 26 + 10 = 36`, donc `36^10 ≈ 3,66 × 10^15` combinaisons.

### 2. Entropie : `log₂(N) = L × log₂(B)`

L'entropie mesure l'incertitude de l'attaquant, en **bits**. Comme `N = B^L` :

```
log₂(N) = log₂(B^L) = L × log₂(B)
```

Chaque bit supplémentaire double le nombre de possibilités.

Exemple : `10 × log₂(36) ≈ 10 × 5,170 ≈ 51,7 bits`.
Le score vise **128 bits** pour 100/100. Repères : 60 bits minimum pour un compte personnel,
80 bits et plus pour un usage sensible.

### 3. Temps de craquage : `t ≈ B^L / (2 × débit)`

En moyenne, la force brute trouve la bonne combinaison après avoir exploré la moitié de l'espace.
Le débit est le nombre d'essais par seconde du modèle d'attaque choisi.

```
t ≈ B^L / (2 × débit)
log₁₀(t) ≈ L × log₁₀(B) − log₁₀(débit) − log₁₀(2)
```

Exemple pour `soleil2024` sur un GPU (`10¹² h/s`) :

```
log₁₀(t) ≈ 15,563 − 12 − 0,301 ≈ 3,262
t ≈ 10^3,262 s ≈ 30,5 minutes
```

Seuil du jeu : **1 an = 31 557 600 s** (`log₁₀ ≈ 7,499`).

- `log₁₀(t) < 7,499` → **💀 CRACKÉ** ;
- sinon → **🛡 RÉSISTE**.

### Les trois modèles d'attaque

| Modèle | Débit simulé | Contexte pédagogique |
|---|---|---|
| **En ligne (login)** | `10² h/s` | Formulaire HTTPS/POST avec limitation des tentatives. |
| **Hors ligne GPU** | `10¹² h/s` | Hash MD5 non salé + rainbow tables : le cas le plus favorable à l'attaquant. |
| **Hors ligne robuste** | `10⁴ h/s` | bcrypt (coût 12) + sel : fonction de hachage lente et salée. |

Le verdict dépend donc du modèle sélectionné : un même mot de passe peut être **RÉSISTE** en ligne
et **CRACKÉ** ou **RÉSISTE** hors ligne selon le modèle.

### Du score au verdict

1. Score de base : `min(100, arrondi(bits / 128 × 100))`.
2. On retire les pénalités des anomalies détectées (dictionnaire, mot courant, suite, clavier,
   année, date, longueur, alphabet, entropie…).
3. Un mot de passe de dictionnaire exact est plafonné à **8/100**.
4. Verdicts :

| Score | Verdict | Grade |
|---|---|---|
| ≥ 85 | **SÉCURISÉ** | EXCELLENT |
| 70 – 84 | **SOLIDE** | BON |
| 50 – 69 | **MOYEN** | MOYEN |
| 30 – 49 | **FAIBLE** | CRITIQUE |
| < 30 | **FAILLE CRITIQUE** | DANGEREUX |

> **Nuance importante** : la formule `B^L / (2 × débit)` suppose un tirage uniformément aléatoire.
> `MotDePasse2024!` obtient un temps énorme sur GPU (6 milliards d'années) mais seulement **37/100
> (FAIBLE)** : le dictionnaire (`motdepasse`), l'année et la longueur sont des failles que la force
> brute « aveugle » ne voit pas. Le temps de craquage est une borne haute ; le score d'audit corrige
> cette borne par les motifs prévisibles. Lisez toujours les deux ensemble.

### Banc d'essai

Le tutoriel `index.html` contient un **banc d'essai interactif** qui reprend exactement ce moteur
(sans rien envoyer sur le réseau) : tapez un mot de passe ou choisissez un exemple, changez de
modèle d'attaque, et observez le score, la jauge, les statistiques et les correctifs.

---

## Points, grades et objectifs

### Grades

| Grade | Points requis |
|---|---|
| Recrue | 0 – 299 |
| Analyste | 300 – 699 |
| Pentester | 700 – 1199 |
| Expert Sécurité | 1200 – 1999 |
| KeyGuard Master | 2000 et plus |

### Barème des points

| Action | Points |
|---|---|
| Améliorer son meilleur score d'audit | gain du score (0 à 100) |
| Laboratoire : code trouvé en 3 / 6 / 10 essais ou plus | 30 + 20 / 12 / 6 / 3 |
| Prédiction : verdict CRACKÉ / RÉSISTE juste | +30 |
| Prédiction : score estimé à ±10 (ou ±25) | +20 (+10) |
| Prédiction : nouveau meilleur score | + écart |
| Contrat d'audit validé | +50 |
| Objectif débloqué (une seule fois) | +10 à +60 |

### Les neuf objectifs

| Objectif | Condition | Points |
|---|---|---|
| 🎯 Premier audit | Lancer un premier audit | +10 |
| 💀 Victime de force brute | Faire craquer un mot de passe | +20 |
| 🛡 Mur de sécurité | Faire résister un mot de passe | +20 |
| 💯 Sans faille | Atteindre 100/100 | +30 |
| 🔧 Réparateur | Passer de < 30 à ≥ 70 en une seule correction | +30 |
| 🧪 Casseur de codes | Retrouver un code caché du laboratoire | +30 |
| ⚡ Triple résistance | Faire résister un mot de passe aux 3 modèles d'attaque | +40 |
| 🔮 Voyant | Réussir 3 bonnes prédictions d'attaque | +40 |
| 📜 Auditeur certifié | Terminer les 5 contrats d'audit | +60 |

---

## Les principes de sécurité illustrés

1. **La longueur d'abord.** Chaque caractère ajouté multiplie l'espace par `B` ; allonger est le
   levier le plus puissant. Visez 12 caractères minimum, idéalement 16 ou plus.
2. **Diversifier l'alphabet réellement utilisé.** `B` ne compte que les catégories présentes.
   Un seul jeu de caractères est une faille critique dans l'audit ; deux jeux, une anomalie modérée.
   Mélangez au moins trois catégories, idéalement quatre (ou utilisez une phrase de passe de
   4 mots ou plus).
3. **Bannir les motifs prévisibles.** Mots de passe connus, radicaux courants, suites (`abc`, `123`),
   répétitions, promenades sur le clavier (`azerty`, `qsdf`), années, dates : les attaquants les
   testent en priorité. Le « leetspeak » (`P@ssw0rd`) ne protège pas : les règles de substitution
   sont connues des outils.
4. **Le modèle d'attaque change tout.** Un mot de passe n'est pas robuste « dans l'absolu ».
   Côté serveur : jamais de MD5 ou SHA-1 nu ; utiliser une fonction de hachage lente et salée
   (bcrypt, Argon2, scrypt…) et limiter le débit des tentatives.
5. **Le score d'audit ne remplace pas le temps de craquage** — et réciproquement. L'un mesure
   l'ordre de grandeur face à la force brute, l'autre sanctionne la prévisibilité réelle.
6. **Ne pas réutiliser ses mots de passe.** Une fuite sur un site expose tous les comptes où le
   même mot de passe est réutilisé. Un gestionnaire de mots de passe permet des mots de passe
   uniques et aléatoires ; la double authentification (2FA) ajoute une barrière même en cas de fuite.
7. **Le feedback est une information.** Au laboratoire, chaque essai raté révèle des caractères
   bien placés et des indices : en conditions réelles, des messages d'erreur ou des journaux trop
   bavards constituent déjà une fuite d'information.

### Note d'éthique

KeyGuard est un outil **pédagogique** : n'auditez que des mots de passe dont vous avez le droit de
tester la robustesse. Le but est de **corriger** les failles, pas de les exploiter. Les vitesses et
les modèles sont des ordres de grandeur simplifiés pour comprendre, pas un outil d'évaluation réel.

---

## Le tutoriel interactif et le jeu dans une seule page (`index.html`)

`index.html` est le **seul lien à partager**. Il affiche d'abord le tutoriel interactif, qui reprend le
thème « cyber » du jeu (fond matrix animé, panneaux sombres, accents vert néon et cyan, police à
chasse fixe) et propose :

- **Un accueil centré sur l'essentiel** : le titre, la promesse du tutoriel et un comparatif
  **« même moteur, deux destins »** qui met face à face `soleil2024` (0/100, faille critique, ≈ 30,5 min)
  et `Cheval-Volant-42!` (87/100, sécurisé, 111,4 bits) sous le même modèle GPU. Pas de bouton dans
  cette partie : la lecture reste le fil conducteur.
- **Le parcours** en quatre gestes (choisir, lancer, lire, corriger).
- **L'interface annotée** : six repères cliquables sur la capture d'écran d'accueil.
- **Les trois modes** en onglets, chacun avec sa capture d'écran et son explication.
- **Le guide intégré** expliqué.
- **Les formules** `B^L`, `log₂(N) = L × log₂(B)` et le temps de craquage, puis le **banc d'essai**.
- **Six principes de sécurité** et un comparatif **avant / après** chiffré.
- **La progression** : grades, barème et neuf objectifs.
- **Le jeu, intégré à la même page** : les boutons **⏭ Passer le tutoriel · Jouer** (bandeau en haut),
  **▶ Jouer** (en-tête) et **▶ Jouer maintenant** (fin du tutoriel) ouvrent le simulateur
  `keyguard.html` dans la page. Le tutoriel est donc **facultatif** : on peut le lire en entier, en
  partie, ou le sauter complètement. Un bouton **← Revoir le tutoriel** dans la barre du jeu ramène au
  tutoriel, à la position de lecture, sans recharger la partie.

En résumé : **un lien, deux usages** — le tutoriel pour comprendre, le jeu pour s'entraîner, sans jamais
changer de page ni perdre sa progression.

Le tutoriel fonctionne aussi sur mobile (mise en page adaptative). Le fond matrix respecte
`prefers-reduced-motion`.

---

## Détails techniques

- **Aucune dépendance** : pas de bibliothèque, pas de police distante, pas de requête réseau.
- **Persistance** : `localStorage`, clé `kg_save` (score total, audits, drapeaux, objectifs, contrats).
  Pour **réinitialiser la progression** : ouvrez la console du navigateur (F12) puis exécutez
  `localStorage.removeItem("kg_save")`, avant de recharger la page.
- **Son** : aucun fichier audio et aucun bouton de volume — KeyGuard se joue sans son.
- **Accessibilité** : contrastes élevés, focus visible, onglets et contrôles utilisables au clavier,
  libellés `aria` sur les boutons et les zones clés, animations réduites si demandé par le système.
- **Sécurité** : tous les textes insérés dans le DOM du jeu et du tutoriel sont échappés
  (`esc()`), y compris les indices du laboratoire et les rapports d'audit.
- **Compatibilité** : navigateurs récents (Edge, Chrome, Firefox, Safari). Tout fonctionne en ouvrant
  `index.html` en `file://` (tutoriel + jeu intégré) ; `keyguard.html` reste ouvrable seul. Un petit
  serveur local (`python -m http.server`) reste possible.
- **Langue** : français (interface, rapports, tutoriel, ce README).

### Structure du dossier

```
Projet par défaut/
├── index.html                  # Point d'entrée unique : tutoriel interactif + jeu intégré
├── keyguard.html               # Le simulateur jouable (chargé dans index.html ; ouvrable seul)
├── README.md                   # Ce guide
└── assets/
    ├── kg_home.png             # Accueil du jeu
    ├── kg_lab.png              # Laboratoire au démarrage
    ├── kg_labwin.png           # Laboratoire après victoire (capture brute)
    ├── kg_labwin_clean.png     # Laboratoire après victoire (recadrée)
    ├── kg_pred.png             # Prédiction
    ├── kg_contract.png         # Contrats d'audit
    └── kg_guide.png            # Guide intégré
```

---

## Pour aller plus loin

- Testez d'abord `soleil2024` dans le banc d'essai, puis `MotDePasse2024!`, puis
  `Cheval-Volant-42!` : observez comment le score, les anomalies et le verdict évoluent.
- Dans le jeu, corrigez chaque contrat avec un mot de passe long, sans mot courant, sans date,
  sans suite ni promenade clavier, et contenant les quatre catégories de caractères.
- Réflexe à garder : **long, unique, aléatoire — stocké dans un gestionnaire de mots de passe,
  protégé par la double authentification.**
