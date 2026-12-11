# Données de Mahel

Enregistrements IMU d'un MPU6050 relié à une XIAO ESP32-S3. Les sources ont été acquises à environ **300 Hz**; les copies de ce dépôt sont rééchantillonnées à **100 Hz**.

| Classe | Répétitions |
|---|---:|
| cercle | 200 |
| eclair | 200 |
| expe | 200 |
| huit | 200 |
| triangle | 200 |

## Organisation

`<classe>/mahel_<classe>_<nnn>_echantillon.csv` contient une répétition, avec 200 lignes réparties sur environ 2 secondes.

Colonnes : `t_ms, ax_g, ay_g, az_g, gx_dps, gy_dps, gz_dps`. `t_ms` est le temps depuis le début de la répétition, par pas de 10 ms.

Repère de la baguette : x vers la gauche, y vers le haut, z vers l'avant.

## Normalisation

Les copies sont normalisées **par enregistrement et par axe** : chaque canal a une moyenne proche de 0 et un écart-type de 1. Les moyennes et écarts-types utilisés avant normalisation sont consignés dans `normalization_stats.csv`.

Ces copies suivent le format historique du dépôt. Elles ne remplacent pas les acquisitions brutes et ne sont pas celles utilisées par le pipeline de classification, qui applique une normalisation globale calculée uniquement sur le train.

## Provenance

`metadata.csv` distingue les acquisitions réelles et synthétiques, indique leur split et conserve les chemins source/parent. Les synthétiques sont réservés au train; validation et test contiennent uniquement des gestes réels.

`sensor_outlier_corrections.csv` indique les valeurs hors plage interpolées en mémoire avant l'export. Les CSV source n'ont pas été modifiés ni inclus dans cette branche.

Récupérer cette branche avec :

```bash
git clone -b data_mahel https://github.com/Pacotiber/Dataset_mpu_movement.git
```
