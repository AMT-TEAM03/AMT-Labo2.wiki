La stratégie adoptée dans ce projet est une stratégie se basant sur [gitflow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow).

# Branches principales
- main : Branche principale ou se trouve le livrable -> Aucun push ne peut et ne doit être effectué sur cette branche. Les merge ne doivent se faire que depuis la branche develop, avec un tag et une validation par au moins une personne différente de celle ayant fait la PR.
- develop : Branche de développement, toutes les feature branch doivent utiliser cette branche comme base. -> Aucun push ne peut et ne doit être fait sur cette branche. Tout les merges doivent faire l'objet d'une validation par une personne différente de celle ayant fait la PR.

# Feature branch
- Le nom des features branch doit commencer par l'indication "feat/".
- Les features branch doivent avoir comme parent la branche develop. 
- Il est fortement déconseillé de travaillé à partir d'une branche dont le parent est une feature branch.
- Les feature branch ne doivent jamais avoir pour parent direct la branche main.
- Une fois la branche merge avec develop, la branche doit être supprimée.