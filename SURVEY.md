## Taxonomy

```mermaid
flowchart TD
    A["Plant Leaf Disease Detection<br/>26 Papers"]

    A --> B["A. Classification (9)"]
    A --> C["B. Detection YOLO (4)"]
    A --> D["C. Segmentation & Severity (4)"]
    A --> E["D. Too Little Data (5)"]
    A --> F["E. Lab-to-Field Gap (3)"]
    A --> G["F. Survey (1)"]

    B --> B1["CNN / Lightweight<br/>1, 2, 3, 4, 5, 14"]
    B --> B2["CNN + Transformer<br/>8, 9, 10"]

    E --> E1["Synthetic Images<br/>22, 23, 24"]
    E --> E2["Few-Shot / Federated<br/>25, 26"]

    C --> C1["Papers 15, 16, 17, 18"]
    D --> D1["Papers 6, 19, 20, 21"]
    F --> F1["Papers 11, 12, 13"]
    G --> G1["Paper 7"]
```


*Numbers = # in our paper list.*

## Datasets and metrics

| Dataset | What it is | Used by (paper #) |
|---|---|---|
| PlantVillage | Lab-style photos, about 54,000 images, 38 classes | 1, 3–8, 10–14, 20, 23, 25 (15 papers) |
| PlantDoc | Real-world photos, about 2,600 images | 2, 11–15, 18 (7 papers) |
| PlantWild | In-the-wild photos with text descriptions | 26 |

| Metric | Meaning | Used for |
|---|---|---|
| Accuracy | Share of correct predictions | Classification |
| Macro-F1 | Balance of precision and recall, all classes counted equally | Uneven classes |
| mAP | How well boxes are found and labelled | Detection |
| IoU / Dice | Overlap between predicted and true area | Segmentation |

**Takeaway:** field photos are harder than lab photos.

| Paper # | PlantVillage accuracy | Field accuracy |
|---|---|---|
| 8 | 99.54% | 87.50% (Mendeley) |
| 10 | 98.85% | 88.53% (own field set) |
| 12 | 99.85% | 77.82% (PlantDoc) |

## Comparison table

| # | Method | Dataset | Metric | Result |
|---|---|---|---|---|
| 1 | V²PlantNet (small CNN) | PlantVillage | Accuracy | 98% (ours 96.56%) |
| 2 | MobileNetV2 | PlantDoc | Accuracy | 83.81% (ours 69.14%) |
| 2 | MobileNetV3Small | PlantDoc | Accuracy | 89.23% (ours 60.68%) |
| 3 | Mob-Res | PlantVillage | Accuracy | 99.47% |
| 8 | CNN + Transformer | PlantVillage / Mendeley | Accuracy | 99.54% / 87.50% |
| 10 | ConvTransNet-S | PlantVillage / field | Accuracy | 98.85% / 88.53% |
| 12 | Self-supervised | PlantVillage / PlantDoc | Accuracy | 99.85% / 77.82% |
| 13 | MemAgri (domain adaptation) | PlantVillage → PlantDoc | Macro-F1 | 0.59 → 0.67 |
| 18 | IG-YOLO | PlantDoc | AP50 | 64.6% |
| 19 | DinoV3 + Unet | Coffee leaves | IoU | 0.78 |

*For #2, both the paper's numbers and ours are 3-run means. Results on different datasets or metrics are not directly comparable.*

**How methods changed (a direction, not a strict timeline):** small CNNs → CNN + Transformer hybrids → self-supervised and adaptation methods aimed at field photos.

## Research gaps and future directions

### Gap 1: Split and augmentation order is not always reported (our finding)
- **Evidence:** #2 and #24 do not state the order clearly. #22 and #23 show the good practice of adding data only to the training set.
- **Our test:** balancing before splitting on PlantDoc (seed 0) gave 93.16% (MobileNetV2) and 92.07% (MobileNetV3Small), against 66.80% and 64.45% with the correct split. This *could* explain our gap with #2, but it is not proven.
- **Future work:** report the order and release the split files.

### Gap 2: Models trained on lab photos fail in the field
- **Evidence:** accuracy is lower on field data in #8, #10 and #12, and #11 reports a large drop from PlantVillage to PlantDoc.
- **Our test:** our PlantVillage model scored 9.76% on 2,552 PlantDoc images.
- **Future work:** train and test across datasets, with more field images.

### Gap 3: Reported results are sometimes inconsistent (our finding)
- **Evidence:** #1 gives 98% in one place and 99% in others. #24 gives 96.74% and 96.13% in two tables. #19 reports Dice 0.956 with IoU 0.783, which do not match each other.
- **Future work:** state which split and run each number comes from, with mean ± standard deviation.
