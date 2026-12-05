# Étude de cas : registre du cycle de vie des équipements publics

> Prototype de démonstration à données fictives. Il n'est pas en production.

## Problème
Un équipement public (forage, lampadaire solaire, terrain de sport) tombe en panne. Qui le sait, qui intervient, avec quelle pièce, et comment prouver que le service est rétabli ?

## Utilisateurs
| Rôle | Besoin |
|---|---|
| Habitant | Signaler sans compte, y compris par SMS |
| Commune | Trier, affecter, suivre les indicateurs et les stocks |
| Technicien | Intervenir et saisir même sans réseau |
| Pôle régional | Comparer les communes et anticiper les renouvellements |

## Architecture
```mermaid
flowchart LR
  H[Habitant : QR ou SMS simulé] --> API[Routes API Next.js]
  C[Commune et pôle] --> UI[Interface web] --> API
  T[Technicien] --> Q[(File locale IndexedDB)] --> API
  API --> DB[(SQLite via Prisma)]
```

## Décisions et compromis
| Décision | Apport | Coût | Pour la production |
|---|---|---|---|
| Une application Next.js unique (pages et API) | Simple à lancer et à montrer | Mise à l'échelle d'un seul bloc | Séparer l'API si plusieurs clients |
| SQLite avec Prisma | Aucun serveur à installer | Pas de haute disponibilité | PostgreSQL, sauvegardes |
| QR code et page sans compte | Signalement immédiat | Risque d'abus | Limitation de débit, modération |
| File locale pour le technicien | Saisie sans réseau | Conflits non gérés | Règles de résolution, chiffrement |
| Passerelle SMS simulée | Parcours démontrable sans opérateur | Aucun envoi réel | Passerelle opérateur |
| Indicateurs en fonctions pures | Testables isolément | Calcul à la demande | Pré-calcul au-delà de quelques milliers d'ouvrages |

## Vérification
24 tests unitaires sur les indicateurs et règles ; 28 exécutions de bout en bout (14 scénarios, bureau et mobile).

## Limites connues
Voir la page « Limites » de l'application. Points relevés sur les captures, à corriger :
- la fiche publique affiche le type d'ouvrage dans « Entretenu par » ;
- les indicateurs du tableau de bord ne correspondent pas aux valeurs annoncées dans le mode d'emploi ;
- la carte n'affiche qu'un seul marqueur visible.
