# Structure de BDD
- ScolaritéEtudiant => Gère le bilan annuel d'un étudiant
- ScolaritéEtudiantSemestre => Gère le semestre d'un étudiant (absences, notes, groupes, résultats, ...)

# Gestion

- Par défaut, à la création d'une nouvelle année, un étudiant est ajouté dans les deux semestres de l'année.
- A l'affectation des étudiants dans un groupe, il est automatiquement mis dans un groupe identique dans le semestre n-1 (l'inverse n'est pas vrai, pas de modification des autres semestres précédents).
- A la marge on peut changer le semestre d'un étudiant ou des groupes

