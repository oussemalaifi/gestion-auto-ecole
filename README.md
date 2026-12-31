# Gestion des élèves d'une auto-école

Une application web pour suivre les élèves, et un fichier Excel qui se met à jour tout seul à chaque modification.

![Interface de gestion des élèves](docs/apercu.png)

> Les élèves affichés sont fictifs.

## Le problème

Beaucoup de petites structures travaillent dans Excel. L'application garde ce format comme sortie, et remplace la saisie manuelle par une interface avec recherche, filtres et statuts.

## Fonctionnement

```
Navigateur  →  API FastAPI  →  clients.json  →  clients.xlsx
```

| Route | Action |
|---|---|
| `GET /clients` | Lister les élèves |
| `POST /clients` | Ajouter un élève |
| `PUT /clients/{id}` | Modifier un élève |
| `DELETE /clients/{id}` | Supprimer un élève |
| `GET /download-excel` | Télécharger le fichier Excel mis en forme |

## Lancer le projet

```bash
git clone https://github.com/oussemalaifi/gestion-auto-ecole.git
cd gestion-auto-ecole
pip install fastapi uvicorn openpyxl
uvicorn api:app --port 8000
```

Puis ouvrir http://localhost:8000. La documentation de l'API est sur `/docs`.

## Limites

Prototype à usage local : pas d'authentification, et un stockage JSON prévu pour un seul utilisateur.

**Stack** : Python, FastAPI, openpyxl, HTML/CSS/JavaScript
