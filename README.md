# 🧮 Calcul Mental CM1 — Outil de classe

Un outil clé en main pour faire du **calcul mental chronométré** en classe de CM1, conçu pour être projeté au tableau.

## ✨ Fonctionnalités

- **5 disciplines** : Addition, Soustraction, Multiplication, Division, Mix
- **3 niveaux de difficulté** par discipline : Facile, Standard CM1, Défi
- **10 calculs** par série, **30 secondes** par calcul
- **Génération aléatoire** : chaque série est différente, utilisable toute l'année
- **Minuteur visuel** circulaire avec couleurs progressives (vert → jaune → rouge)
- **Signal sonore** à la fin du temps
- **Bouton "Voir la réponse"** qui apparaît automatiquement après 30s
- **Compteur** de progression (3/10) avec points visuels
- **Pause / Reprise** de la série
- **Navigation** : retour au calcul précédent, passer au suivant
- **Mode plein écran** pour une projection optimale
- **Raccourcis clavier** :
  - `Espace` : Pause / Reprendre
  - `R` : Voir la réponse
  - `→` `←` : Calcul suivant / précédent
  - `F` : Plein écran

## 🚀 Utilisation

Aucune installation nécessaire !

### Option 1 — Ouverture locale
1. Téléchargez le fichier `index.html`
2. Double-cliquez dessus pour l'ouvrir dans votre navigateur
3. Projetez au tableau

### Option 2 — Hébergement GitHub Pages
1. Forkez ce dépôt sur votre compte GitHub
2. Allez dans **Settings → Pages**
3. Sélectionnez la branche `main` comme source
4. Votre outil sera disponible à l'adresse `https://votre-username.github.io/nom-du-repo/`

### Option 3 — Test direct
Ouvrez le fichier `index.html` dans n'importe quel navigateur moderne (Chrome, Firefox, Edge, Safari).

## 📚 Niveaux de difficulté

| Opération       | Facile              | Standard CM1            | Défi                      |
|-----------------|---------------------|-------------------------|---------------------------|
| Addition        | 10 + 10 à 50 + 50   | jusqu'à 1000            | jusqu'à 9999              |
| Soustraction    | jusqu'à 100         | jusqu'à 1000            | jusqu'à 9999              |
| Multiplication  | tables de 2 à 5     | toutes tables jusqu'à 10| 2 chiffres × 1 chiffre    |
| Division        | petites divisions   | tables jusqu'à 10       | quotients à 2 chiffres    |

> 💡 Toutes les divisions sont **exactes** (sans reste) pour la clarté pédagogique.

## 🎨 Design

Interface conçue pour une **lecture à distance** :
- Calculs en très grande taille (jusqu'à 280px)
- Contrastes forts pour une bonne visibilité au vidéoprojecteur
- Couleurs distinctes par opération
- Typographie soignée (Fraunces + Outfit + Space Mono)

## 🛠️ Technique

- **HTML / CSS / JavaScript pur** (aucune dépendance)
- **Un seul fichier** : facile à partager, modifier, déployer
- **Responsive** : s'adapte aux différents formats d'écran
- **Compatible** : tous navigateurs modernes

## 📝 Personnalisation

Pour modifier le nombre de calculs ou la durée par calcul, ouvrez `index.html` et modifiez les constantes en haut du script :

```javascript
const QUESTIONS_PER_SESSION = 10;   // Nombre de calculs par série
const SECONDS_PER_QUESTION = 30;    // Durée en secondes par calcul
```

## 📄 Licence

Libre d'utilisation à des fins pédagogiques.

---

Bon calcul mental à vos élèves ! 🎓
