# Calculateur de moyenne (AlgoBox)

## Contexte
Projet réalisé dans le cadre du TP « Utiliser GitHub pour gérer et suivre un projet informatique » (2A).
Pendant le semestre, on a souvent besoin de calculer sa moyenne avec des coefficients :
ce projet le fait avec de petits algorithmes AlgoBox.

## Objectifs
- Calculer une moyenne pondérée et afficher la mention.
- Savoir quelle note obtenir au prochain examen pour atteindre un objectif.
- Suivre le développement avec Git et GitHub.

## Fonctionnalités réalisées
- `src/moyenne.algo` : moyenne pondérée, refus des notes hors de 0 à 20, mention.
- `src/note_a_viser.algo` : note minimale à obtenir pour atteindre une moyenne visée.
- `src/stats_notes.algo` : meilleure note, moins bonne note, nombre de notes >= 10.

## Technologies utilisées
AlgoBox, Git, GitHub.

## Comment ouvrir et exécuter
1. Installer AlgoBox : https://www.xm1math.net/algobox/
2. Dans AlgoBox : Fichier > Ouvrir. La fenêtre ne propose que les fichiers `.alg` :
   taper `*.*` dans le champ « Nom du fichier », valider, puis choisir le fichier `.algo`.
3. Cliquer sur « Tester Algorithme », puis « Lancer Algorithme ».

## Exemples de test
| Programme | Saisie | Résultat attendu |
|---|---|---|
| moyenne | 2 notes : 12 (coef 2), 16 (coef 1) | 13,33, Assez bien |
| note_a_viser | 11 ; 6 ; 12 ; 3 | 14 |
| stats_notes | 3 notes : 8, 15, 12 | 15 ; 8 ; 2 |

## Limites
Le nombre de notes et le total des coefficients doivent être supérieurs à 0.
