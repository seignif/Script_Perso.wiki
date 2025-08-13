# Home

## Fonctionnalités SMART du programme

Les différentes fonctionnalités de ce programme de gestion d’inventaire en ligne de commande ont été définies selon les critères **SMART** (Spécifiques, Mesurables, Atteignables, Réalistes, Temporelles).

---

### **Importation et consolidation des fichiers CSV**
- **Spécifique** : Permettre l’importation de plusieurs fichiers CSV depuis un dossier `data/` et les fusionner en une base de données unique grâce à DuckDB.  
- **Mesurable** : Valider que tous les fichiers sont importés correctement et afficher le nombre total de produits consolidés.  
- **Atteignable** : Supporter uniquement des fichiers ayant la même structure (noms et ordre des colonnes identiques).  
- **Réaliste** : Les fichiers sont lus et fusionnés automatiquement, sans intervention manuelle.  
- **Temporellement défini** : La consolidation doit s’effectuer en moins de **5 secondes** pour 10 fichiers CSV standards.

---

### **Recherche rapide dans les données**
- **Spécifique** : Offrir la recherche par nom de produit, catégorie, prix unitaire ou quantité via un filtre rapide.  
- **Mesurable** : Les résultats doivent s’afficher en moins de **1 seconde** pour une base de 10 000 lignes.  
- **Atteignable** : Utiliser des requêtes SQL optimisées via DuckDB sur la base consolidée.  
- **Réaliste** : Les requêtes restent simples et intuitives pour l’utilisateur.  
- **Temporellement défini** : Fonction disponible dès la **première version** du programme.

---

### **Génération d’un rapport récapitulatif**
- **Spécifique** : Générer un rapport récapitulatif exportable au format CSV ou TXT contenant toutes les données ou un filtrage par catégorie.  
- **Mesurable** : Le rapport est généré en moins de **2 secondes**.  
- **Atteignable** : Inclure un tri par nom, prix, quantité et fournir des statistiques globales.  
- **Réaliste** : Rapport structuré et lisible, prêt à être partagé.  
- **Temporellement défini** : Fonction ajoutée dans la **deuxième version** après la consolidation des fichiers.

---

## Rapport sur l’utilisation des outils IA

### **Outils utilisés**
- **GitHub Copilot** : Utilisé pour compléter rapidement des blocs de code répétitifs et suggérer des optimisations.  
- **ChatGPT** : optimiser les requêtes DuckDB, rédiger la documentation et déboguer.  

### **Utilisation et expériences**
- **Ce qui a bien fonctionné** :  
  - Génération de fonctions robustes pour manipuler les CSV  
  - Conseils clairs pour structurer le projet  
  - Optimisations de requêtes DuckDB pour de meilleures performances  
- **Difficultés rencontrées** :  
  - Adaptation du code pour supporter Windows et Mac  
  - Gestion des chemins relatifs lors de l’importation des données  

---

## 🎥 Vidéo de démonstration
📌 [*Lien vers la vidéo de présentation*](https://ephec-my.sharepoint.com/:v:/g/personal/he202449_students_ephec_be/EVtj54Vb6HxOsZRXB3f7Dg4B-UePhM4qkHzaAGVmyCzhxQ?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&email=x.dubruille%40ephec.be&e=5bmR5K)

[courte vidéo des tests unitaire](https://ephec-my.sharepoint.com/:v:/g/personal/he202449_students_ephec_be/Eeh0_PpgjBxFkQADYeEc-9EBgJOjw4BBNpSRZanE4N_sNw?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&email=x.dubruille%40ephec.be&e=IizPwt)
