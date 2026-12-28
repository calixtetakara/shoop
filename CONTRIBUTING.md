# Contribuer à Ma boutique

## Règles de branches
- Une branche par tâche : `feature/nom-court`, `fix/description`, `ci/sujet`
- Jamais de commit direct sur `main`

## Messages de commit (Conventional Commits)
Format : `type(scope): description`
Types : feat, fix, docs, style, refactor, ci, chore
Exemples :
- feat(accueil): ajoute la section hero
- fix(contact): corrige l'alignement du formulaire
- ci: ajoute le workflow de linting HTML/CSS

## Pull Requests
- Description obligatoire (quoi, pourquoi, comment tester)
- Review obligatoire par l'autre développeur
- CI verte avant merge
- Squash merge (historique linéaire)