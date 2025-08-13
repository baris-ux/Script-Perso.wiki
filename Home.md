# Besoin du client
Une entreprise locale gère ses stocks dans plusieurs fichiers CSV, un par catégorie ou département.  
Elle souhaite un outil en ligne de commande permettant de :  

- Consolider automatiquement ces fichiers en une base unique.
- Rechercher rapidement des produits par nom, catégorie ou plage de prix.
- Générer un rapport récapitulatif exportable.

**Objectif :** simplifier la gestion des stocks, réduire les erreurs manuelles et améliorer la rapidité d’accès aux informations.

# Contexte
L’entreprise utilise actuellement plusieurs fichiers CSV pour gérer son inventaire.  
Chaque fichier correspond à une catégorie ou un département. Ce système est fastidieux et source d’erreurs :

- Les données sont dispersées.
- La recherche d’informations est lente.
- Les rapports doivent être faits manuellement.

# Objectifs
Développer une solution en ligne de commande qui :

1. Centralise les données issues de plusieurs CSV dans une base unique.
2. Facilite la recherche d’informations selon plusieurs critères.
3. Automatise la génération de rapports exportables.

# Fonctionnalités attendues (SMART)
- **Consolidation** : importer et fusionner automatiquement tous les fichiers CSV d’un dossier, sans doublons, en moins de 30 secondes pour 100 000 lignes.
- **Recherche** : filtrer les produits par nom, catégorie ou intervalle de prix avec un temps de réponse < 300 ms.
- **Rapport** : générer un fichier exportable (CSV/Markdown) récapitulant :
  - le nombre d’articles,
  - la valeur totale du stock,
  - les produits en rupture.
- **Interface** : utilisation 100% en ligne de commande, compatible Python 3.10+.

# Contraintes
- Fichiers CSV séparés par `;` encodés en UTF-8.
- Aucune interface graphique.
- Traitement rapide et fiable même avec gros volumes de données.

# Critères de succès
- Les fichiers sont consolidés sans perte d’information.
- Les recherches donnent toujours les bons résultats.
- Les rapports sont complets et lisibles.
