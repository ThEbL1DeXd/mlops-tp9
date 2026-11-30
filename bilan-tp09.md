# TP09 - Bilan

## Mesures (etapes 6 et 7)
| Mesure | req/s | mediane | p95 |
|---|---:|---:|---:|
| Modele charge une seule fois | 22 req/s | 44.6 ms | 71.4 ms |
| Modele recharge a chaque appel | 7 req/s | 116.2 ms | 226.1 ms |
| 1 processus, 20 clients | 45 req/s | 430.0 ms | 546.4 ms |
| 2 processus, 20 clients | 84 req/s | 219.0 ms | 378.8 ms |

## Securite (etapes 9 a 16)
| Pratique | Attaque | Brouillon | Version securisee |
|---|---|---|---|
| 1 HTTPS | espion | Cle et donnees en clair | Octets chiffres |
| 2 Cle d'API | dictionnaire | Cle 'admin' trouvee (11 essais) | Echec (14 essais -> 401) |
| 3 Secrets | docker history | Cle visible (ENV API_KEY) | Aucune cle dans l'image |
| 4 Validation | entrees piegees | 200 absurdes ou 500 | Tout refuse en 422 |
| 5 Limite de debit | 100 requetes | 100 x 200 OK | 60 x 200 puis 429 |
| 6 Erreurs discretes | montant = abc | 500 + traceback complet | 422 JSON propre |
| 7 Sans privileges | touch dans models/ | root : fichier cree | app : Permission denied |
| 8 Journal | lecture des logs | Cle et donnees client loggees | ID/proba/duree + 401/422/429 |
