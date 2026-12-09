# Collecte Terrain

## **Contexte** 
Des enquêteurs recensent les exploitations agricoles sur tablettes, souvent sans réseau. Deux enquêteurs peuvent modifier la même fiche hors ligne ; la synchronisation doit détecter les conflits au lieu d’écraser une version.

## **Fonctionnalités**
- F1 Simulateur de 20 tablettes travaillant hors ligne puis se synchronisant.
- F2 File de synchronisation dans Redis Streams.
- F3 Horloge vectorielle stockée dans chaque fiche : versions successives ou concurrentes.
- F4 Résolution des conflits : fusion champ par champ, ou conservation des versions sœurs pour arbitrage.
- F5 Compteur de têtes de bétail en CRDT (compteur PN).

## **Requêtes minimales** 
- Q1 fiche d’une exploitation ;
- Q2 fiches en conflit ;
- Q3 fiches d’un enquêteur ;
- Q4 exploitations d’un village ;
- Q5 historique des versions d’une fiche.

## **Distribution et cohérence** 
- Jeu de répliques à 3 nœuds ; 
- Cohérence à terme entre tablettes et serveur ;
- Mesurer le délai de convergence.

## **Concurrence** 
**Cœur du sujet** : montrer qu’un horodatage seul (dernier écrivain gagnant) perd des données et que l’horloge vectorielle les préserve.

## **Analytique** 
Production estimée par département, taux de conflits par enquêteur, temps moyen de synchronisation.

## **Volume** 
- 30 000 exploitations,
- 200 000 versions
