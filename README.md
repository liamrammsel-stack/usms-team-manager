# USMS Portal — gestion du personnel et des plannings

Prototype web indépendant, en français, pour illustrer la gestion administrative d'une équipe associée à un univers USMS / roleplay.

## Fonctionnalités
- Tableau de bord des effectifs, services du jour, absences et tâches ouvertes
- Répertoire du personnel : matricule de démonstration, fonction, unité et statut
- Emplois du temps individuels : vue hebdomadaire par agent ou collective
- Ajout et suppression d'horaires : service, repos, congé, formation, administratif
- Gestion des congés et absences avec approbation ou refus
- Affectations et tâches administratives avec échéance, priorité et état
- Export CSV du personnel et sauvegarde JSON

## Publication
Le dépôt dispose d'un workflow GitHub Actions pour publier le site. Dans GitHub, ouvrir **Settings → Pages** et vérifier que la source de publication est configurée sur **GitHub Actions**. Le site sera alors publié à l'adresse GitHub Pages du dépôt.

## Données et limites importantes
Ce projet est un prototype non officiel, sans affiliation ni approbation du U.S. Marshals Service ou du gouvernement américain. Les données saisies sont enregistrées uniquement dans le stockage local du navigateur (localStorage) et ne sont pas synchronisées entre utilisateurs. Il n'y a pas d'authentification, de contrôle d'accès serveur, de chiffrement ni de journal d'audit. Les profils préremplis, lorsqu'ils existent, sont fictifs.

**Ne pas saisir de données personnelles réelles, sensibles, opérationnelles, d'enquête ou classifiées.** Pour un usage réel, il faudrait un backend sécurisé, une gestion des rôles et des accès, une journalisation, une politique de conservation et une validation par les responsables sécurité et conformité compétents.
