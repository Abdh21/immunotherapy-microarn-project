# Projet Immunothérapie - Analyse des microARN 

**Master 1 Informatique - Université de Bourgogne**  
Année 2024-2025

## Rôle : Chef de Projet

Gestion d'une équipe de 9 personnes sur un projet de recherche biomédicale visant à caractériser les patients susceptibles de répondre aux traitements d'immunothérapie.

## Objectif du Projet

Développer une plateforme d'analyse de données biomédicales permettant d'identifier les biomarqueurs prédictifs (microARNs) de réponse à l'immunothérapie pour ~500 patients atteints de cancer du poumon ou mélanome.

## Stack Technique

**Architecture 3-tiers avec module ETL**

- **Frontend** : Angular 17+, TypeScript
- **Backend** : Java 17, Spring Boot 3.x
- **Base de données** : PostgreSQL 15+
- **ETL & Analyses** : Python 3.11+ (pandas, scipy, numpy)
- **Sécurité** : Spring Security, JWT, HTTPS/TLS
- **DevOps** : GitLab CI/CD, Proxmox, OpenProject

## Fonctionnalités Principales

### Phase 1 (1er semestre)
- Base de données relationnelle avec historique complet
- Système d'import automatisé des fichiers CSV/Excel
- Gestion des rôles utilisateurs (Stagiaire, Biologiste, Admin)
- Analyses statistiques descriptives
- Interface web intuitive pour biologistes

### Phase 2 (2ème semestre)
- Machine Learning pour prédiction de réponse
- Visualisations avancées
- Export de rapports PDF

## Organisation de l'Équipe

En tant que **Chef de Projet**, j'ai coordonné 4 pôles :

- **Pôle Données** (3 pers.) : Base de données, ETL, validation
- **Pôle DevOps** (2 pers.) : Infrastructure, CI/CD, monitoring
- **Pôle Développemen**(3 pers.) : Frontend Angular, Backend Java
- **Pôle Qualité** (1 pers.) : Tests, validation fonctionnelle

## Sécurité & Conformité

- Authentification JWT avec BCrypt
- Chiffrement des données sensibles
- Conformité RGPD
- Historique complet des modifications

## Enjeux

Médicaux: Identifier précocement les patients répondeurs à l'immunothérapie

Techniques: 
- Migration depuis phpMyAdmin vers solution robuste
- Automatisation de l'import et validation des données biologiques
- Préparation pour intégration future de ML

## Documentation

Le rapport complet des spécifications techniques et fonctionnelles est disponible avec le README.

## Encadrants

- Nadine CULLOT
- Lylia ABROUK


Note : Ce projet contient des données médicales sensibles. Le code source n'est pas publié pour des raisons de confidentialité.
