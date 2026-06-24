<div align="center">

# 墨 Manga Studio

### Générateur de manga, anime & illustrations par IA — propulsé par Google Gemini

*Choisis un style, décris une scène, et regarde-la prendre vie. Pas de build, pas de backend, pas de framework — un seul fichier HTML.*

<br>

[![Made with Vanilla JS](https://img.shields.io/badge/Vanilla_JS-z%C3%A9ro_d%C3%A9pendance-f7df1e?style=flat-square&logo=javascript&logoColor=black)](#-stack-technique)
[![Gemini API](https://img.shields.io/badge/Google-Gemini_API-8b7cf6?style=flat-square&logo=google&logoColor=white)](https://ai.google.dev/)
[![Single File](https://img.shields.io/badge/Architecture-fichier_unique-ff6b9d?style=flat-square)](#-comment-%C3%A7a-marche)
[![License: MIT](https://img.shields.io/badge/Licence-MIT-34d399?style=flat-square)](#-licence)

[« English version](./README.md) · **Français**

</div>

> 🌍 La langue de référence du projet est l'**[anglais](./README.md)**. Cette page en est la traduction.

---

## ✨ Présentation

**Manga Studio** est une application web autonome qui transforme des prompts texte en illustrations manga, anime et autres, à l'aide des modèles d'image de Google Gemini. Tout — interface, état, appels API, galerie, retouche d'image — tient dans **un seul fichier `index.html`** que tu ouvres directement dans un navigateur. Tu utilises ta propre clé Gemini ; rien n'est stocké sur un serveur.

> 📖 **L'histoire derrière le projet.** Tout est parti d'une expérience d'un week-end. Je suivais la démo *30 fps 3D whiteboard* de Shubham Saboo et je voulais voir jusqu'où on pouvait pousser une appli en fichier unique, avec sa propre clé. Quand Google a sorti **Nano Banana Pro** (le modèle d'image de Gemini), je me suis lancé dès la semaine de sa sortie et j'ai construit ça autour. C'est typiquement un projet « livrer quelque chose le jour où l'outil existe » — défauts compris, et documentés honnêtement plus bas.

---

## 🎬 Démo

![Capture Manga Studio](docs/screenshot.png)

Ouvre `index.html`, colle ta clé, écris un prompt, clique sur **Generate**. C'est toute la boucle.

---

## 🚀 Fonctionnalités

| | Fonction | Ce que ça fait |
|---|---|---|
| 🎨 | **8 styles artistiques** | Shōnen, Shōjo, Seinen, Chibi, Anime, Comic, Cartoon, Webtoon — chacun avec un prompt soigneusement réglé |
| 📐 | **Vrais ratios d'image** | 1:1, 3:4, 4:3, 9:16 envoyés via `imageConfig` de l'API, pas juste en indice texte |
| 🔗 | **Story Mode** | Réinjecte des images de référence pour garder les personnages reconnaissables |
| 📎 | **Multi-références** | Jusqu'à 4 images de référence, ou promeut n'importe quelle image générée en référence en un clic |
| 🔧 | **Rectification** | Décris ce qui ne va pas et demande au modèle de corriger uniquement ça |
| 🖼️ | **Galerie + lightbox** | Parcours, zoome et télécharge chaque génération en local |
| ⚡ | **Sélecteur de modèle** | Bascule entre plusieurs modèles d'image Gemini depuis la barre du haut |
| ⌨️ | **Finitions UX** | Chips de prompts rapides, compteur, toasts, états de chargement, `Ctrl/Cmd+Entrée` pour générer |

---

## 🏃 Démarrage

Aucune installation, pas de `npm`, pas de serveur requis.

```bash
# 1. Cloner
git clone https://github.com/Zlarien/manga-studio.git
cd manga-studio

# 2. Ouvrir
#    - double-clic sur index.html, ou
#    - servir en local (recommandé) :
python -m http.server 8000
#    puis ouvrir http://localhost:8000
```

Ensuite :

1. Récupère une **clé Gemini gratuite** sur [Google AI Studio](https://aistudio.google.com/apikey).
2. Colle-la dans le champ clé de la barre du haut.
3. Choisis un style, écris un prompt, clique sur **✦ Generate Artwork**.

> La clé reste uniquement dans ton onglet et est envoyée directement à l'API de Google. Elle n'est transmise nulle part ailleurs et n'est jamais committée dans ce dépôt.

---

## 🧠 Comment ça marche

```
┌─────────────────────────────────────────────────────────┐
│  index.html  (UI + CSS + JS, ~2 000 lignes, sans deps)   │
│                                                           │
│  prompt + modèle de style + ratio + références            │
│                       │                                   │
│                       ▼                                   │
│        buildFullPrompt()  ──►  fetch()  ──►  API Gemini   │
│                       │                                   │
│                       ▼                                   │
│        image base64  ──►  galerie  ──►  download / réf    │
└─────────────────────────────────────────────────────────┘
```

- Chaque **style** est un fragment de prompt détaillé (épaisseur du trait, ombrage, références comme *Berserk* ou *Sailor Moon*) fusionné avec le texte de l'utilisateur.
- Le **ratio** est passé via `generationConfig.imageConfig.aspectRatio` pour que le modèle respecte vraiment le format.
- Le **Story Mode** attache les références en `inlineData` et baisse la température pour stabiliser les personnages.

---

## ⚖️ Notes honnêtes — le bon et le moins bon

Je préfère être transparent que survendre. C'est un projet démo, pas un produit fini.

### 👍 Ce qui marche bien
- **Vraiment zéro friction** : un fichier, pas de build, fonctionne hors-ligne hormis l'appel API.
- **Interface réellement soignée** pour une appli en fichier unique — animations, gestion d'erreurs, galerie, lightbox.
- **Bon prompt engineering** : les modèles par style produisent des résultats cohérents et dans le ton.
- **Petits plus** que la plupart des démos zappent : flux de rectification, promotion en référence, raccourcis clavier.

### 👎 Limites connues
- **Le style graphique dérive d'une image à l'autre.** C'est *le* point faible. Même avec le Story Mode, le même « style graphique » n'est pas tenu parfaitement d'une génération à la suivante — c'est en grande partie une limite du fonctionnement des modèles d'image (chaque appel est indépendant). Le Story Mode aide surtout pour les *personnages* plus que pour le *rendu*, et il s'ancre sur la *dernière* image plutôt que sur une référence fixe, donc le style peut dériver lentement. Un mode « épingler comme style + seed fixe » est le correctif prévu.
- **Clé API dans le hash de l'URL.** Pour le confort, l'appli peut lire la clé depuis `location.hash`. Pratique pour partager un lien pré-rempli, mais une clé dans une URL peut fuiter (historique/logs) — à utiliser à tes risques, et ne jamais coller une clé partagée sur une page non fiable.
- **Identifiants de modèles très récents.** Construit autour de modèles preview la semaine de leur sortie ; certains IDs du sélecteur sont des previews susceptibles de changer ou d'être retirés par Google. Une entrée est un modèle texte/raisonnement qui ne renvoie pas d'image — choisis un modèle d'image si tu vois l'erreur « returned text, not image ».
- **Pas de persistance.** La galerie vit en mémoire ; un rafraîchissement la vide.

---

## 🗺️ Feuille de route

- [ ] **Style Anchor** — épingler une image comme référence de style fixe + verrouiller le seed pour une vraie cohérence inter-images
- [ ] Persister la galerie dans `localStorage`
- [ ] Proxy léger optionnel pour que la clé ne touche jamais l'URL du navigateur
- [ ] Génération par lots / par cases pour des pages de manga complètes
- [ ] Export d'une mise en page multi-cases

---

## 🛠️ Stack technique

- **HTML / CSS / JavaScript natif** — sans framework, sans bundler, sans dépendance
- **API Google Gemini** (`generativelanguage.googleapis.com`) pour la génération d'images
- **Variables CSS** pour le thème, avec des animations écrites à la main
- Conçu entièrement côté client (clé fournie par l'utilisateur)

> **Pourquoi pas de framework ?** L'objectif était de prouver tout ce qu'on peut livrer dans un seul fichier portable. Ça charge instantanément, se déploie sur n'importe quel hébergement statique, et se lit de bout en bout sans effort.

---

## 📁 Dépôt

```
.
├── index.html      # l'appli (version actuelle)
├── indexV1.html    # itération précédente, conservée pour référence
├── README.md       # version anglaise (référence)
└── README.fr.md    # vous êtes ici
```

---

## 🤝 Contribuer

Issues et PR bienvenues — surtout autour du problème de cohérence de style. Si tu as une approche propre pour verrouiller le style entre les générations, je suis preneur.

## 📄 Licence

MIT — fais-en ce que tu veux, sans garantie. Voir `LICENSE`.

---

<div align="center">

Construit en un week-end, la semaine de la sortie du modèle. 🍌

</div>
