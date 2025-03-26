# 🧩 SAE S2 Labyrinthes 🧩
## Groupe : Nathan Duport et c'est tout


## 📌 ~ Points importants

- Vous pourrez constater des commits réguliers, entre chaque question si possible, sauf oubli de ma part
- Le projet est à ouvrir sur un notebook jupyter, son nom est `SAE-S2-Laby`, sur lequel je vais travailler la lisibilité avec le markdown
- Lien du git : [SAE-S2-Labyrinthes](https://iut-info.univ-reims.fr/gitlab/dupo0111/sae-s2-labyrinthes)



## 4️⃣ ~ Manipulation de labyrinthes

### Les fonctions seront écrites et testées dans la classe Maze et seront réécrites selon la suite logique de la SAE


- Fonction `remove_wall` rédigée et fonctionnelle.
- Fonction `get_all_walls` rédigée  et fonctionnelle.
- Fonction `get_contiguous_cells` rédigée  et fonctionnelle, ajout également de get_walls_valid qui permet d'avoir toutes les cases valides dans un plateau (plus de détails dans le ipnyb)
- Fonction `get_reachable_cells` rédigée et fonctionnelle, ajout également de is_wall qui permet de savoir s'il y a un mur entre 2 sommets (plus de détails dans le ipnyb)

## 5️⃣ ~ Génération

- Fonction `gen_btree` rédigée et fonctionnelle, ajout également de cell_nord / sud / est / ouest qui permettent d'avoir la cellule à la direction souhaité par rapport à la cellule passée en paramètre.
- Fonction `gen_sidewinder` rédigée et fonctionnelle.
- Fonction `gen_fusion` rédigée et fonctionnelle.
- Fonction `gen_exhaustive` rédigée et fonctionnelle
- Fonction `gen_wilson` pas loin de réussir mais ne marche pas vraiment


## 6️⃣ ~ Résolution
- Fonction `solve_dfs` rédigée et fonctionnelle
- Fonction `solve_bfs` rédigée et fonctionnelle
- Fonction `main droite` pas trop loin mais ca boucle à l'infini


## 7️⃣ ~ Evaluation
- Fonction `distance_geo` rédigée et fonctionnelle
- Fonction `distance_man` rédigée et fonctionnelle
- Fonction `worst_path_len()` rédigée et fonctionnelle
- Fonction `dead_end_number()` rédigée et fonctionnelle

