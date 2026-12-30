# Kasa · Catalogue de logements

[Voir le projet](https://kasaproject.vercel.app/) · [Étude de cas](https://fatydm.github.io/fatydm.portfolio/projets/kasa/)

**React · React Router · Vite**

J’ai utilisé une seule route dynamique, `/logement/:id`, pour afficher les logements du catalogue JSON. Si l’identifiant ne correspond à aucune annonce, l’application affiche la page d’erreur.

## Deux cas à tester

- Une seule photo dans l’annonce ? Les flèches du carrousel disparaissent.
- Plusieurs photos ? Depuis la première, le bouton « précédent » affiche la dernière.

[Lire le composant Carousel](./src/components/Carousel.jsx)

## Lancer le projet en local

```sh
npm install
npm run dev
```
