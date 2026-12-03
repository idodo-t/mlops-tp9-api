# TP09 - Bilan

## Mesures (etapes 6 et 7) - machine a 8 coeurs
| Mesure                          | req/s | mediane    | p95        |
|---------------------------------|-------|------------|------------|
| Modele charge une seule fois    |  21   |   47.2 ms  |   70.4 ms  |
| Modele recharge a chaque appel  |  15   |   58.6 ms  |  118.5 ms  |
| 1 processus, 20 clients         |  16   | 1142.9 ms  | 2277.0 ms  |
| 2 processus, 20 clients         |  23   |  791.2 ms  | 1766.8 ms  |

## Securite (etapes 9 a 16)
| Pratique             | Attaque            | Brouillon                          | Version securisee                  |
|----------------------|--------------------|------------------------------------|------------------------------------|
| 1 HTTPS              | espion             | cle admin et dossier lus en clair  | octets chiffres illisibles         |
| 2 Cle d'API          | dictionnaire       | cle trouvee en 11 essais           | echec apres 14 essais (401)        |
| 3 Secrets            | docker history     | k3y-ex3mple-2026 visible           | aucune cle dans l'image            |
| 4 Validation         | entrees piegees    | 200 absurdes et 500                | 6 x 422                            |
| 5 Limite de debit    | 100 requetes       | 100 x 200                          | <= 60 x 200 puis 429               |
| 6 Erreurs discretes  | montant = abc      | 500 avec trace complete            | 422 court et propre                |
| 7 Sans privileges    | touch dans models/ | root : fichier pirate cree         | app : Permission denied            |
| 8 Journal            | lecture des logs   | cle et donnees client journalisees | id, version, proba, duree ; 401/422/429 visibles |
