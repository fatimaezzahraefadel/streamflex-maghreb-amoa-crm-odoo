# StreamFlex Maghreb — Mission AMOA CRM (Odoo)

> Mission d'assistance à maîtrise d'ouvrage (AMOA) pour une plateforme de streaming fictive : de l'analyse des données clients au choix de l'outillage CRM, avec des recommandations chiffrées pour un comité de pilotage.

![Odoo](https://img.shields.io/badge/Odoo-19%20Community-714B67)
![Python](https://img.shields.io/badge/Python-analyse%20de%20donn%C3%A9es-3776AB)
![Livrables](https://img.shields.io/badge/Livrables-2%20rapports%20d'%C3%A9tape-informational)
![Langue](https://img.shields.io/badge/Langue-Fran%C3%A7ais-blue)

---

## 1. Contexte

**StreamFlex Maghreb** est une plateforme de streaming (offres Freemium, Basic, Premium, Family) qui prépare une levée de fonds et veut structurer sa relation client. Le rôle tenu ici est celui d'un **AMOA** : traduire des questions métier de la direction (CEO, CMO, responsable support) en analyses de données, en paramétrage Odoo et en décisions arbitrables.

Le projet est organisé en **deux rapports d'étape**, chacun répondant à quatre questions métier, et non à une simple suite de TP.

| Rapport | Périmètre | TP couverts | Destinataires |
|---|---|---|---|
| **n°1** | Contacts et Ventes | TP1 à TP4 | Youssef (CEO), Amina (CMO) |
| **n°2** | Support et Marketing | TP5 à TP8 | CEO, CMO, responsable du support |

---

## 2. Questions métier traitées

### Rapport n°1 — Contacts et Ventes

| # | Question | Appui | Résultat clé |
|---|---|---|---|
| 1 | Qui sont nos clients qui comptent ? | Segmentation RFM | 85,3 % de la base n'a jamais payé ; le revenu de 31 471 DH/mois repose sur 329 clients |
| 2 | Peut-on se fier à notre base clients ? | Qualité des données, déduplication | 190 groupes de doublons ; base ramenée de 2 240 à 2 029 contacts ; segments surestimés de 4 à 15 % |
| 3 | Qui les commerciaux doivent-ils appeler en premier ? | Lead scoring | 68 leads « Hot » annoncés, **43 réellement appelables** après doublons et consentement |
| 4 | Combien le pipeline peut-il rapporter ? | Pipeline et forecasting | 26 771 DH/mois (réaliste), fourchette 19 275 – 40 023 DH |

### Rapport n°2 — Support et Marketing

| # | Question | Appui | Résultat clé |
|---|---|---|---|
| 1 | Qui est en train de partir, et combien cela coûte-t-il ? | Analyse du churn | 16,4 % de churn (54/329), 5 246 DH/mois perdus ; 43 abonnés « dormants » pèsent 4 207 DH/mois |
| 2 | Peut-on garantir un délai de réponse ? | Priorisation et SLA du support | La promesse Family (30 min, 24 h/24) impose un plancher de 5,2 agents |
| 3 | Quelle campagne rapporte vraiment ? | Performance des campagnes | Une seule campagne est rentable (ROI +9,20) ; 28 % des destinataires de deux campagnes n'avaient pas consenti |
| 4 | Faut-il relancer automatiquement ? | Séquences de relance (test A/B) | Oui, **deux étapes, pas trois** : +2,4 points de conversion |

---

## 3. Recommandations au comité de pilotage

**Rapport n°1**

- **P1** : campagne de rétention sur les clients « À risque » consentants (4 502 DH/mois exposés et contactables).
- **P2** : trois règles de gouvernance de la base (email obligatoire, dédoublonnage mensuel, liste fermée de pays).
- **P3** : rendre la prévision auditable (enregistrer chaque opportunité gagnée ou perdue).

**Rapport n°2**

- **P1** : séquence de réactivation des 43 abonnés dormants.
- **P2** : arrêt des envois de masse sans consentement, séquences limitées à deux étapes.
- **P3** : maintien de l'existant jusqu'à la levée, puis **Zoho Desk** (support) et **Brevo Standard** (automatisation marketing).

---

## 4. Méthodologie et rigueur

Ce projet a été construit avec un souci de traçabilité et d'honnêteté sur les limites :

- **Traçabilité totale** : chaque chiffre porte une référence (`C1`, `C2`, …) renvoyant à une annexe qui précise sa valeur, son effectif, son calcul et sa source (fichier ou écran Odoo).
- **Double vérification Python / Odoo** : par exemple, 190 groupes de doublons détectés par l'audit Python, confirmés à l'identique par Odoo.
- **Constats sur l'outil documentés** : comportements inattendus d'Odoo relevés sous forme de fiches (ex. la fusion de doublons conserve la fiche la plus récente dans 187 cas sur 190, contrairement à la documentation).
- **Limites explicites** : données construites signalées, hypothèses nommées, petits effectifs écartés des conclusions, prix à confirmer auprès des éditeurs.
- **Déclaration d'usage de l'IA** incluse dans chaque rapport (outil, usage, sections concernées).

---

## 5. Stack et outils

| Domaine | Outils |
|---|---|
| CRM | Odoo 19 Community (contacts, CRM, Email Marketing, imports/exports) |
| Analyse | Python (pandas) : RFM, qualité des données, scoring, prévision, churn |
| Méthodes | Segmentation RFM, lead scoring, pondération de pipeline, scénarios, test A/B avec intervalle de confiance |
| Livrables | Rapports PDF structurés par question métier |
| Outillage comparé | Odoo Enterprise, Zoho Desk, Freshdesk, Brevo |

---

## 6. Structure du dépôt

```text
.
├── README.md
├── rapports/
│   ├── Rapport_Etape1_Contacts_Ventes.pdf
│   └── Rapport_Etape2_Support_Marketing.pdf
├── scripts/            # scripts Python d'analyse (TP1 à TP8)
├── docs/               # notes méthodologiques, fiches de constat sur l'outil
└── data/               # NON versionné (voir section 7)
```

> Adapte les noms de dossiers à ce que tu publies réellement.

---

## 7. Données et confidentialité

Les jeux de données (contacts, transactions, abonnements, envois) et le dossier de preuves (captures Odoo) **ne sont pas inclus** dans ce dépôt. Les fichiers sources proviennent d'un cadre pédagogique avec un générateur de données (seed fixe) ; les adresses email et téléphones sont fictifs, mais le dépôt reste volontairement limité aux livrables et aux scripts.

---

## 8. Limites connues

- Données arrêtées au 12 décembre 2024, pour une date d'analyse au 1ᵉʳ janvier 2025.
- Probabilités par étape du pipeline (85, 60, 30, 10 %) : **hypothèses de travail**, pas des taux observés.
- 13 opportunités B2B construites pour l'exercice, exclues de toute conclusion.
- Cinq campagnes sur huit comptent moins de 160 envois : leurs ROI ne sont pas exploitables.
- Prix des outils issus de pages de comparaison, à confirmer auprès des éditeurs (taux retenu : 1 USD = 10 DH).

---

## 9. Compétences mobilisées

`AMOA` · `Cadrage de besoin` · `Analyse de données` · `Odoo CRM` · `Qualité des données` · `Segmentation RFM` · `Lead scoring` · `Forecasting` · `Analyse du churn` · `Dimensionnement du support` · `Marketing automation` · `Benchmark d'outils` · `Restitution à un comité de pilotage`

---

## 10. Auteure

**Fatima-ezzaharae Fadel**
Élève ingénieure en 4ᵉ année, INPT Rabat, filière IA et Data Engineering.
Objectif : devenir consultante technique SAP.

📅 Rapports rendus le 29/10/2026 · Version v1.0

---

## 11. Licence

Projet à vocation pédagogique et de portfolio. Contenu © Fatima-ezzaharae Fadel, tous droits réservés, sauf mention contraire.
