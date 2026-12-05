# Un cerveau, deux langues

Atlas pédagogique en français consacré aux réseaux du langage bilingue, aux représentations distribuées et aux usages industriels des embeddings.

## Développement local

Prérequis : Node.js 22 et npm.

```sh
npm ci
npm run dev
```

Vite affiche l’adresse locale à ouvrir. Pour produire et prévisualiser le site de production :

```sh
npm run build
npm run preview
```

La compilation génère le site statique dans `dist/`. Three.js est inclus dans le bundle ; le maillage volumineux du cerveau reste un asset séparé.

## Déploiement Netlify

Le dépôt inclut `netlify.toml` : Netlify lance `npm run build` avec Node.js 22 et publie `dist/`. Connecter le dépôt GitHub au site Netlify, puis sélectionner la branche de production. Les commits suivants déclenchent les nouveaux déploiements.

## Contenu

- **01 · Réseau du langage** : maillage cérébral 3D interactif, régions sélectionnables et fiches pédagogiques.
- **02 · Sens distribué** : projection illustrative des voisinages conceptuels, explications des vecteurs et distinction entre représentations neuronales et calculées.
- **03 · IA en production** : embeddings, recherche vectorielle, RAG, reranking, multilinguisme, multimodalité et critères d’évaluation.
- **04 · Mémoire** : explication interactive du modèle Go-CLS et de ses limites biologiques.
- **05 · Mémoire & molécules** : parcours visuel de la consolidation hippocampo-corticale aux engrammes, à la plasticité synaptique et aux protéines, avec niveau de preuve et sources.
- **Sources** : études de neurosciences, publications de recherche et documentation officielle des fournisseurs.

## Notes scientifiques et attribution

Les régions colorées sont des repères pédagogiques, pas des mesures fonctionnelles individuelles ni une parcellisation anatomique précise. Le maillage représente le cerveau fourni et ses limites sont décrites dans `public/ATTRIBUTION.txt`.

Le maillage MRI de `public/brain-highres.glb` est distribué sous licence CC BY-NC-SA 4.0 ; conserver `public/ATTRIBUTION.txt` lors de toute redistribution. Cette licence limite l’usage commercial du maillage. Vérifier la compatibilité de l’usage prévu et de l’hébergement avec cette licence avant d’utiliser le site à des fins commerciales.

Le schéma des représentations bilingues est une projection illustrative et ne montre pas de données neuronales ni les coordonnées réelles d’un modèle. Les études récentes citées ont des échantillons limités et des méthodes différentes. Les capacités des modèles et benchmarks sont documentées par leurs sources, et ne garantissent pas la performance sur un corpus particulier.

Les documents de recherche et de cours présents dans le dossier source ne sont pas nécessaires à la compilation ; ils ne sont pas inclus dans le déploiement.
