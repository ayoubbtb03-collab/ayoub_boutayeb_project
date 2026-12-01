# Analyse des salaires en Data Science — Dashboard Power BI

Projet réalisé dans le cadre du Master Contrôle de gestion, ENCG Casablanca.
Auteur : **Ayoub Boutayeb** — [LinkedIn](https://www.linkedin.com/in/ayoub-boutayeb-b09507263)

## Contexte
Analyse des salaires dans les métiers de la data (606 postes) selon :
- le niveau d'expérience,
- le type de contrat (CDI, freelance, temps partiel, contrat),
- le mode de travail (télétravail complet / hybride / sur site),
- la taille de l'entreprise (S, M, L),
- le pays de l'entreprise.

Les salaires sont convertis en USD et en MAD.

## Contenu du dashboard

### Page 1 — Vue d'ensemble
![Page 1 - Vue d'ensemble](page1_dashboard.png)

- Nombre total d'employés (606)
- Répartition des employés par mode de travail (graphique en secteurs)
- Somme des salaires en USD par mode de travail
- Coût horaire moyen estimé par pays et par mode de travail
- Tableau : nombre d'employés et salaires cumulés par mode de travail
- Filtre par taille d'entreprise et type d'emploi

### Page 2 — Carte des entreprises
![Page 2 - Carte](page2_dashboard.png)

Localisation des entreprises dans le monde, avec une couleur par mode de travail.

## Résultats clés

| Mode de travail     | Employés | Part   | Salaires cumulés (USD) |
|---------------------|---------:|-------:|-----------------------:|
| Télétravail complet | 381      | 62,9 % | 46 656 290             |
| Sur site            | 126      | 20,8 % | 13 427 204             |
| Hybride             | 99       | 16,3 % | 8 001 480              |
| **Total**           | **606**  | 100 %  | **68 084 974**         |

- Le télétravail complet est largement majoritaire (près de 2 postes sur 3).
- Il concentre aussi environ 69 % de la masse salariale totale (~68 M USD).
- Les entreprises sont surtout situées en Amérique du Nord et en Europe.

## Contenu du repo
- `projet_power_bi.pbix` : dashboard Power BI complet (modèle de données inclus)
- `page1_dashboard.png`, `page2_dashboard.png` : aperçus des deux pages

## Ouvrir le projet
1. Télécharger le fichier `projet_power_bi.pbix`.
2. L'ouvrir avec [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (gratuit).

## Outils
Power BI Desktop · Power Query · DAX
