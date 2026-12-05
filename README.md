# Registre des équipements publics · Public equipment register

Prototype de suivi du cycle de vie des équipements publics : QR code, signalement, intervention terrain, pilotage. **Toutes les données sont fictives.**
*Prototype tracking the life cycle of public equipment: QR code, fault report, field work, oversight. **All data is fictitious.***

📘 [Étude de cas (FR)](docs/ETUDE-DE-CAS.fr.md) · 📗 [Case study (EN)](docs/CASE-STUDY.en.md) · 🧭 [Mode d'emploi (FR)](GUIDE.md)

## Démo illustrée · Illustrated demo (no install needed)

### 1. Habitant · Resident
| Fiche publique · Public page | Signalement · Report | Suivi · Tracking | SMS (simulé · simulated) |
|---|---|---|---|
| ![Fiche publique](docs/captures/02-fiche-publique.png) | ![Signalement](docs/captures/03-signalement.png) | ![Suivi](docs/captures/04-suivi.png) | ![SMS](docs/captures/05-sms.png) |

### 2. Commune
![Tableau de bord · Dashboard](docs/captures/06-commune.png)
![Carte · Map](docs/captures/07-carte.png)
![Registre · Register](docs/captures/08-ouvrages.png)
![Stocks · Spare parts](docs/captures/09-stocks.png)

### 3. Technicien · Field technician
| Affectations · Assignments | File hors ligne · Offline queue |
|---|---|
| ![Technicien](docs/captures/10-technicien.png) | ![Hors ligne](docs/captures/11-hors-ligne.png) |

### 4. Pôle régional · Regional agency
![Comparatif · Comparison](docs/captures/12-pole.png)
![Renouvellements · Renewals](docs/captures/13-renouvellements.png)
![Limites du prototype · Prototype limits](docs/captures/14-limites.png)

## Lancer · Run

Node.js 22.

```bash
cd app
npm install
cp .env.example .env
npx prisma db push
npm run seed
npm run dev        # http://localhost:3000
```

Comptes de démonstration · Demo accounts: voir / see [GUIDE.md](GUIDE.md).

## Tests

```bash
cd app
npm test                              # 24 tests unitaires · unit tests
PW_CHANNEL=chrome npm run test:e2e    # 28 tests de bout en bout (bureau + mobile) · end-to-end
```

Les tests de bout en bout vérifient surtout que les pages et les connexions fonctionnent. *The end-to-end tests mainly check that pages and sign-in work.*

## Stack

Next.js 14 · TypeScript · Prisma · SQLite · Tailwind CSS · Dexie (IndexedDB) · Leaflet · model-viewer · Vitest · Playwright
