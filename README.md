# Dataset MPU6050 : mouvements

Enregistrements IMU (accéléromètre + gyroscope) d'un MPU6050 relié à un ESP32, échantillonnés à **300 Hz**.

Les classes sont : bruit, cercle, eclair, expe, huit et triangle.

Les données sont rangées par personne, une branche chacune :

| Branche | Contenu |
|---|---|
| [`data_paco`](../../tree/data_paco) | enregistrements de Paco : 10 séances, 713 répétitions |
| [`data_romain`](../../tree/data_romain) | données de Romain : 1039 répétitions, réelles et synthétiques |
| [`data_maxime`](../../tree/data_maxime) | données de Maxime : 5 classes x 200 répétitions, à 100 Hz, normalisées |
| [`data_jolann`](../../tree/data_jolann) | données de Jolann : 6 classes x 100 répétitions (dossier `data-jolann/`) |
| [`data_aude`](../../tree/data_aude) | Aude : données à venir |

Les branches `data_paco` et `data_romain` ont le même format :
- `raw/` contient les séances complètes, en CSV avec leur fichier JSON de métadonnées ;
- `classes/<classe>/` contient une répétition par fichier.

Les colonnes sont `session_id, segment_id, label, sample_idx, t, ax, ay, az, gx, gy, gz`. Les accélérations sont en g et les vitesses angulaires en °/s.

Pour récupérer une branche :

```
git clone -b data_paco https://github.com/Pacotiber/Dataset_mpu_movement.git
```

## Dataset combiné et modèles entraînés

`dataset_combined/` contient les copies réunies des sources Mahel, Paco,
Romain, Maxime, Aude, Jolann et Oscar : **6 052 enregistrements**, rééchantillonnés
à 100 Hz et 200 points par fichier. Les six classes sont `bruit`, `cercle`,
`eclair`, `expe`, `huit` et `triangle`.

La provenance et la séparation sont décrites dans `metadata.csv`. Les données
synthétiques et de provenance non vérifiée sont réservées à l'entraînement.
La validation et le test ne contiennent que des données réelles : les gestes
Mahel suivent une séparation 40/5/5 et le bruit Paco est séparé par séance.
Les CSV sources ne sont pas modifiés. Les corrections capteur et horodatages
fusionnés sont signalés dans les métadonnées et `sensor_corrections.csv`.

Les modèles appliquent un z-score par enregistrement en mémoire, puis une
normalisation globale ajustée uniquement sur le train. Les poids, statistiques
de normalisation et cinq checkpoints sont dans `models/combined_six_class/`.
Les courbes d'entraînement, matrices de confusion, comparaisons et métriques
sont dans `results/combined_six_class/`.

Le meilleur modèle selon le macro-F1 de validation est
`CNN1D_BatchNorm_Dropout` (macro-F1 validation **0,856**). Son accuracy test
est **0,624** et son macro-F1 test **0,425**. Le test contient seulement cinq
exemples par geste et 100 exemples réels de bruit ; ces scores sont donc à
interpréter avec prudence.
