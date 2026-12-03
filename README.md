# Coachy : modèle

Modèle de dépôt pour utiliser Coachy (https://coach-3qq.pages.dev) avec ses propres données Garmin.

- `Use this template` → `Create a new repository` → nom `Coach`, **Private**.
- Secret `GARMIN_CLE_API` : clé Personal API de Garmin Connect.
- `.github/workflows/synchro.yml` : synchro Garmin chaque matin et à la demande ; les scripts viennent de
  https://github.com/sharko43/Coachy-moteur (toujours à jour).
- `base/` : vos données (créées par la synchro et par vos saisies dans la page). Elles restent dans votre dépôt privé.

Installation pas à pas : guide PDF « Coachy : installation ».
