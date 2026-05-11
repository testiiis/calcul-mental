# 🧮 Calcul Mental CM1 — Outil de classe

Un outil clé en main pour faire du **calcul mental chronométré** en classe de CM1, conçu pour être projeté au tableau.

## ✨ Fonctionnalités

- **5 disciplines** : Addition, Soustraction, Multiplication, Division, Mix
- **3 niveaux de difficulté** par discipline : Facile, Standard CM1, Défi
- **Durée personnalisable** par calcul : 5s, 10s, 15s, 30s, 60s ou valeur libre (3 à 300s)
- **Enchaînement automatique** : les 10 calculs défilent sans interruption
- **Page récapitulative** : tous les résultats affichés en fin de série
- **Génération aléatoire** : chaque série est différente, utilisable toute l'année
- **Minuteur visuel** circulaire avec couleurs progressives (vert → jaune → rouge)
- **Signal sonore** à la transition entre calculs et en fin de série
- **Compteur** de progression (3/10) avec points visuels
- **Pause / Reprise** de la série
- **Mode plein écran** pour une projection optimale

### Raccourcis clavier
- `Espace` : Pause / Reprendre
- `F` : Plein écran
- `Échap` : Sortir de la pause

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

## 📚 Niveaux de difficulté

| Opération       | Facile              | Standard CM1            | Défi                      |
|-----------------|---------------------|-------------------------|---------------------------|
| Addition        | jusqu'à 60          | **en dessous de 100**   | jusqu'à 999               |
| Soustraction    | jusqu'à 30          | **en dessous de 100**   | jusqu'à 999               |
| Multiplication  | tables de 2 à 5     | toutes tables jusqu'à 10| 2 chiffres × 1 chiffre    |
| Division        | petites divisions   | tables jusqu'à 10       | quotients à 2 chiffres    |

> 💡 Toutes les divisions sont **exactes** (sans reste) pour la clarté pédagogique.
> 💡 Le niveau **Standard CM1** maintient les additions et soustractions sous 100, conformément au programme.

## 🎯 Parcours d'utilisation

1. **Accueil** → choix de l'opération
2. **Niveau** → Facile / Standard CM1 / Défi
3. **Durée** → 5s, 10s, 15s, 30s, 60s ou personnalisée
4. **Série** → 10 calculs s'enchaînent automatiquement
5. **Résultats** → tous les calculs et leurs réponses sur une seule page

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

Pour modifier le nombre de calculs par série, ouvrez `index.html` et modifiez la constante :

```javascript
const QUESTIONS_PER_SESSION = 10;   // Nombre de calculs par série
```

## 📄 Licence

Libre d'utilisation à des fins pédagogiques.

---

Bon calcul mental à vos élèves ! 🎓
