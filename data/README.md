# Data

No raw data is stored in this repository. The notebook expects the following folders under `BASE_DIR` (default `/content/drive/MyDrive/TMG301`).

| Folder | Files | Where to get them |
|---|---|---|
| `cssrs/` | `Redditors_and_posts_batch_1.xlsx` … `batch_5.xlsx` (or `500_anonymized_Reddit_users_posts_labels.csv`) | Gaur et al. (2019), C-SSRS Reddit dataset — <https://zenodo.org/records/4543776> |
| `mentalchat16k/` | `Interview_Data_6K.csv`, `Synthetic_Data_10K.csv` | <https://huggingface.co/datasets/ShenLab/MentalChat16K> (downloaded automatically if the folder is empty) |
| `clinc_plus/` | `train-*.parquet`, `validation-*.parquet`, `test-*.parquet`, `README.md` | <https://huggingface.co/datasets/clinc/clinc_oos> (config `plus`) |

GoEmotions, HWU64, MultiWOZ 2.2 and ESConv are downloaded automatically by the notebook into `BASE_DIR/public_extra/`.

The C-SSRS data contains Reddit posts about suicide risk. Please handle it according to its terms of use and do not re-publish raw posts.
