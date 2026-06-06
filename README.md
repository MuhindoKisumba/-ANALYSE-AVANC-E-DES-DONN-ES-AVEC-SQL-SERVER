# README – Analyse Avancée des Données avec SQL Server

## Présentation

Ce projet fournit une collection de requêtes SQL avancées destinées à l'analyse décisionnelle, statistique et commerciale sous Microsoft SQL Server.

Le script est compatible avec :

- SQL Server 2017
- SQL Server 2019
- SQL Server 2022
- SQL Server Express
- Azure SQL Database
- Azure SQL Managed Instance

L'objectif est de transformer une base transactionnelle en un véritable outil d'aide à la décision capable de produire des indicateurs de performance (KPI), des analyses statistiques, des prévisions et des rapports exploitables dans Power BI.

---

# Fonctionnalités

## 1. Statistiques Descriptives

Calcul automatique de :

- Nombre d'observations
- Somme des montants
- Moyenne
- Minimum
- Maximum
- Étendue
- Écart-type
- Variance

Utilisation :

- Analyse financière
- Contrôle qualité
- Études de marché
- Surveillance des indicateurs métiers

---

## 2. Médiane

Calcul de la valeur centrale des ventes grâce à :

```sql
PERCENTILE_CONT(0.5)
```

Permet de :

- Réduire l'influence des valeurs extrêmes
- Obtenir une mesure plus robuste que la moyenne

---

## 3. Quartiles

Calcul automatique de :

- Q1 (25%)
- Q2 (50%)
- Q3 (75%)

Applications :

- Analyse de dispersion
- Détection d'anomalies
- Études statistiques

---

## 4. Percentiles

Calcul des :

- P90
- P95
- P99

Utilisé pour :

- Analyse de performance
- Temps de réponse
- Détection des valeurs exceptionnelles

---

## 5. Classement des Ventes

Utilisation des fonctions analytiques :

```sql
RANK()
```

Permet :

- Classement des meilleures ventes
- Classement des clients
- Classement des produits

---

## 6. Top 10 des Ventes

Identification des transactions les plus importantes.

Cas d'usage :

- Audit financier
- Contrôle interne
- Analyse de rentabilité

---

## 7. Top 10 Clients

Identification des clients générant le plus de chiffre d'affaires.

Indicateurs :

- Chiffre d'affaires par client
- Fidélité client
- Segmentation

---

## 8. Top 10 Produits

Analyse des produits les plus vendus.

Objectifs :

- Gestion des stocks
- Prévision des achats
- Analyse de rentabilité

---

## 9. Chiffre d'Affaires Cumulé

Calcul du chiffre d'affaires progressif.

Utilisation :

- Suivi des objectifs
- Analyse de croissance
- Reporting exécutif

---

## 10. Moyenne Mobile

Calcul automatique sur 7 jours :

```sql
AVG() OVER(...)
```

Applications :

- Lissage des tendances
- Prévisions
- Analyse temporelle

---

## 11. Évolution Mensuelle

Analyse :

- Mensuelle
- Annuelle

Permet :

- Suivi de performance
- Analyse des saisons
- Prévisions budgétaires

---

## 12. Taux de Croissance

Calcul du pourcentage de croissance entre périodes.

Formule :

```text
(Courant - Précédent) / Précédent × 100
```

Applications :

- Business Intelligence
- Contrôle de gestion
- Direction financière

---

## 13. Score Z

Standardisation des données.

Permet :

- Comparaison de variables
- Détection d'anomalies
- Analyse statistique avancée

---

## 14. Détection des Valeurs Aberrantes

Identification automatique des observations atypiques :

```text
|Z| > 3
```

Utilisation :

- Détection de fraude
- Contrôle qualité
- Analyse des erreurs

---

## 15. Histogramme

Construction de classes statistiques.

Permet :

- Visualisation des distributions
- Études descriptives
- Analyse de fréquence

---

## 16. Analyse par Jour de la Semaine

Mesure :

- Nombre de ventes
- Chiffre d'affaires

Pour :

- Identifier les jours les plus rentables
- Optimiser les ressources

---

## 17. Analyse Saisonnière

Analyse de la performance par mois.

Applications :

- Prévision des ventes
- Gestion des campagnes marketing
- Gestion des stocks

---

## 18. Corrélation

Mesure de la relation entre :

- Quantité
- Montant

Interprétation :

| Valeur | Interprétation |
|---------|---------------|
| 1 | Corrélation positive parfaite |
| 0 | Aucune relation |
| -1 | Corrélation négative parfaite |

---

## 19. Analyse ABC

Classification automatique :

### Classe A

- 80 % du chiffre d'affaires
- Produits stratégiques

### Classe B

- 15 % du chiffre d'affaires

### Classe C

- 5 % du chiffre d'affaires

Utilisée pour :

- Gestion de stock
- Priorisation
- Logistique

---

## 20. KPI Globaux

Production automatique des principaux indicateurs :

- Nombre de ventes
- Nombre de clients
- Nombre de produits
- Chiffre d'affaires
- Panier moyen
- Vente maximale
- Vente minimale
- Écart-type

---

## 21. Vue Analytique

Création automatique :

```sql
vw_AnalyseVentes
```

Avantages :

- Réutilisation simplifiée
- Intégration BI
- Optimisation des rapports

---

## 22. Intégration Power BI

Fonctionnalités :

- Dashboard temps réel
- KPI exécutifs
- Rapports interactifs
- Analyse multidimensionnelle

---

# Cas d'Utilisation

### Commerce

- Analyse des ventes
- Gestion des stocks
- Fidélisation client

### Banque

- Analyse financière
- Détection de fraude

### Santé

- Analyse épidémiologique
- Suivi hospitalier

### Gouvernement

- Tableaux de bord décisionnels
- Analyse budgétaire

### ONG

- Suivi des projets
- Analyse des financements

### Télécommunications

- Analyse du trafic
- Détection d'anomalies

---

# Technologies Compatibles

- Microsoft SQL Server
- SQL Server Management Studio (SSMS)
- Azure SQL Database
- Power BI
- Microsoft Excel
- SQL Server Integration Services (SSIS)
- SQL Server Analysis Services (SSAS)
- SQL Server Reporting Services (SSRS)

---

# Perspectives d'Évolution

Le script peut être étendu avec :

- Data Warehouse
- Modèle en étoile
- Modèle en flocon
- Cubes OLAP
- Prévisions statistiques
- Intelligence artificielle
- Machine Learning SQL Server
- Analyse géospatiale
- Détection de fraude
- Analyse temps réel
- Streaming de données
- Dashboards exécutifs avancés

---

# Auteur

**Muhindo Kisumba**

Projet destiné à l'analyse décisionnelle avancée, à la Business Intelligence et à la valorisation des données avec Microsoft SQL Server.
