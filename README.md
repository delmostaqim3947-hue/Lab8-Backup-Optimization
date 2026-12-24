# Lab 8 : Backup and Optimization

## Présentation

Ce laboratoire porte sur les sauvegardes, la restauration et l'optimisation des performances avec MySQL.

## Objectifs

- Effectuer des sauvegardes avec mysqldump.
- Restaurer une base de données.
- Analyser les requêtes avec EXPLAIN.
- Créer et utiliser des index.
- Identifier les requêtes lentes.
- Comprendre la normalisation et la dénormalisation.

## Environnement de travail

- MySQL Server 8.0.46
- MySQL Command Line Client
- Windows CMD
- Base de données : shop_db

## Travail réalisé

### 1. Préparation de la base de données
- Création de la base shop_db.
- Création des tables customers et orders.
- Insertion de données de test.
- Vérification des données.

### 2. Sauvegardes
- Sauvegarde complète avec mysqldump.
- Sauvegarde optimisée avec les options single-transaction, routines, triggers et add-drop-table.
- Sauvegarde de la table customers.
- Exclusion de la table temp_logs.

### 3. Restauration
- Restauration depuis backup_shop_db_optimized.sql.
- Vérification des données restaurées.

### 4. Analyse des requêtes
- Utilisation de EXPLAIN.
- Analyse du type d'accès, des index et du nombre de lignes examinées.
- Analyse de Using temporary et Using filesort.

### 5. Création des index
- Vérification des index existants.
- Création d'index composites.
- Utilisation des index pour optimiser les requêtes GROUP BY et WHERE.

### 6. Slow Query Log
- Activation du Slow Query Log.
- Définition du seuil de temps à une seconde.
- Vérification du fichier de journalisation.
- Analyse des requêtes avec EXPLAIN.

### 7. Optimisation du schéma
- Ajout de la colonne customer_name à orders.
- Mise à jour des valeurs avec JOIN.
- Étude des formes normales 1FN, 2FN et 3FN.

## Fichiers

- `Lab8_Backup_Optimization.sql` : commandes SQL et compte rendu des manipulations.
- `backup_shop_db.sql` : sauvegarde complète.
- `backup_shop_db_optimized.sql` : sauvegarde optimisée.
- `backup_customers_only.sql` : sauvegarde de la table customers.
- `backup_no_logs.sql` : sauvegarde avec option d'exclusion.

## Remarques

La sauvegarde multiple, la compression gzip et l'automatisation avec Cron n'ont pas été réalisées dans l'environnement Windows utilisé pour ce laboratoire.

Le Slow Query Log a été activé avec un seuil d'une seconde.

## Conclusion

Ce laboratoire a permis de comprendre les mécanismes de sauvegarde et de restauration ainsi que les techniques d'optimisation des performances des bases de données MySQL.

La sauvegarde protège les données contre les pertes, tandis que l'optimisation améliore l'efficacité des requêtes.
