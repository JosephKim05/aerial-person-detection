# Aerial Person Detection (YOLOv8s on HERIDAL)

Fine-tuned YOLOv8s to find people in top-down drone images of wilderness, for drone search-and-rescue.
People in these images are only ~30–60 px wide in a 4000×3000 photo, so the pipeline cuts each image into overlapping 640 px tiles at full resolution instead of shrinking it.

## Results (held-out HERIDAL test set, never seen in training)

| Precision | Recall | mAP50 | mAP50-95 |
|---|---|---|---|
| 0.919 | 0.863 | 0.926 | 0.606 |

Test set: 101 full images → 892 tiles, 564 labeled people. Scores are measured per tile (tiles overlap by 160 px), not per full image.
Inference: ~12 ms per 640 px tile on a Tesla T4.

## How it works
1. **Data:** [HERIDAL](https://zenodo.org/records/5662351) — 1,647 drone images shot straight down from 40–65 m (Božić-Štulić et al., 2019). Not included in this repo; the notebook downloads it.
2. **Tiling:** VOC XML labels converted to YOLO format; images cut into 640 px tiles with a 480 px stride. 10% of empty tiles are kept so the model learns "no person."
3. **Split:** HERIDAL's own test split is held out. 10% of the training images become a validation set.
4. **Training:** YOLOv8s pretrained on COCO, 40 epochs (early stopping, patience 10), batch 16, 640 px, on a Colab T4.

## Run it
Open `train_heridal (1).ipynb` in Google Colab, set **Runtime → Change runtime type → T4 GPU**, and run the cells in order.
Downloading HERIDAL (~8 GB) takes a while; training takes ~1.5–3 h.

## Next
This detector is the starting point for **ProofFlight**: stress-testing drone vision under blur, low light, fog and altitude changes to find where it fails before flight.

## Author
Joseph Kim · jkkim5@illinois.edu · [LinkedIn](https://www.linkedin.com/in/joseph-k-kim7006256245)
