# Reproduction notes

## Paper A: V2PlantNet

Source: Scientific Reports 2025, DOI 10.1038/s41598-025-27393-z
Dataset: PlantVillage (Kaggle)
| Setting | Paper says | Where (page/table) |
| --- | --- | --- |
| PlantVillage folder (color / grayscale / segmented) | Not stated; local mirror: `color` folder, 38 classes (39 dirs minus `color`), 54,303 images (paper claims 5,431 images across 38 classes) | p. 8 (Data preparation); local mirror |
| Input image size | 224 × 224 RGB (`(None, 224, 224, 3)`) | p. 6, Table 2; p. 7, Fig. 2 |
| Batch size | 40 (note: Algorithm 1 says 32) | p. 8, Algorithm 1; p. 10, Table 3 |
| Optimizer | Adamax (note: text on p. 9–10 also mentions Adam) | p. 10, Table 3 (prose p. 9–10) |
| Learning rate | 0.001 | p. 10, Table 3 |
| Epochs | 40 (best epoch 25; patience 1, stop patience 3, LR reduction factor 0.5, threshold 0.9, ask epoch 5; Algorithm 1 mentions patience 10) | p. 8, Algorithm 1; p. 10–11, Table 3 & prose |
| Loss function | Categorical Crossentropy | p. 10, Table 3 (prose p. 9) |
| FC layer (256 units) regularization & activation | Kernel: `L2(0.016)`, Activity: `L1(0.006)`, Bias: `L1(0.006)`; activation not stated | p. 6, Table 2; p. 10, Table 3 |
| Data augmentation | Dynamic training augmentation via Keras `ImageDataGenerator`: horizontal/vertical flips, random contrast/brightness, rotations, width/height shifts, zoom, shear, rescaling (val/test kept original). Exact parameter values (degrees, shift, zoom, shear ranges) not stated | p. 8–9, Data preparation and processing |
| Split (ratio) | 70% train / 15% validation / 15% test (also 5-fold CV reported) | p. 8 (2. Data Preprocessing); p. 11, 16, Table 5 |
| Split (random or stratified) | Not stated | — |
| Parameter count | 389,286 total (382,246 trainable, 7,040 non-trainable); also 383,375 in Table 6 | Abstract (p. 1); p. 11, 17, Table 6 & Table 8 |
| Reported test accuracy | 98% (Abstract); 0.99 weighted avg / Model Accuracy (Table 4 & Table 6); 98.38% / 98.53% in ablation text | p. 1 (Abstract); p. 11–12, 14, 17, Table 4, Table 6, Table 7 |

Layer table (copied from Table 2):

| Stage | Layer Type | Output Configurations | Repeat |
| --- | --- | --- | --- |
| Initial | Input | `(None, 224, 224, 3)` Input shape | 1 |
| 1 | Conv2D | `(None, 112, 112, 32)` 3×3 conv, stride-2, BN, ReLU | 1 |
| 1 | Max Pooling | `(None, 56, 56, 32)` 3×3 pool, stride-2 | 1 |
| 1 | Depthwise Conv2D | `(None, 56, 56, 32)` 3×3 conv, BN, ReLU | 1 |
| 1 | Conv2D | `(None, 56, 56, 64)` 1×1 conv, BN, ReLU | 1 |
| 2 | Depthwise Conv2D | `(None, 56, 56, 64)` 3×3 conv, BN, ReLU | 2 |
| 2 | Conv2D | `(None, 28, 28, 128)` 1×1 conv, BN, ReLU, stride-2 | 1 |
| 2 | Depthwise Conv2D | `(None, 28, 28, 128)` 3×3 conv, BN, ReLU | 5 |
| 3 | Conv2D | `(None, 14, 14, 256)` 1×1 conv, BN, ReLU, stride-2 | 1 |
| 3 | Depthwise Conv2D | `(None, 14, 14, 256)` 3×3 conv, BN, ReLU | 2 |
| 3 | Conv2D | `(None, 14, 14, 256)` 1×1 conv, BN, ReLU | 1 |
| Final | Global Average Pooling | `(None, 256)` | 1 |
| Final | Fully Connected | `(None, 256)`, L2, L1 regularization | 1 |
| Final | Dropout | `(None, 256)`, rate=0.45 | 1 |
| Final | Fully Connected | `(None, 15)`, Softmax | (blank in PDF) |

## Paper B: Duhan et al.
Source: Discover Internet of Things 2026
Dataset: PlantDoc (Kaggle mirror)

| Setting | Paper says | Where (page/table) |
| --- | --- | --- |
| Pretrained ImageNet weights or scratch | Pretrained ImageNet weights for CNNs (MobileNetV2, MobileNetV3, ShuffleNetV2); YOLO models use COCO-pretrained backbones | p. 7–8, Section 4 (Materials and methods) |
| Frozen layers & new classifier head | Exact frozen layer indices/names not stated — text only says "earlier layers are frozen" (CNNs) / "only the classification head and a top few backbone layers are fine-tuned" (YOLO). New head: "last fully connected layers" adjusted to target classes (CNNs); GAP + FC layer (YOLO) | p. 7–8, Section 4 (Materials and methods); p. 10, Fig. 2 |
| Input image size | 224 × 224 | p. 13, Section 5.1 |
| Batch size | 32 | p. 15, Table 4 |
| Optimizer | Adam | p. 10, Fig. 2; p. 15, Table 4 |
| Learning rate | 0.001 | p. 10, Fig. 2; p. 15, Table 4 |
| LR scheduler | `StepLR` (step size = 5 epochs, gamma = 0.1) | p. 15, Table 4 |
| Loss function | `CrossEntropyLoss` | p. 15, Table 4 |
| Early stopping | Not applied | p. 15, Table 4 |
| Epochs | 30 | p. 10, Fig. 2; p. 15, Table 4 |
| Augmentations | Albumentations (p=0.5 each): horizontal/vertical flip, ±30° rotation, random affine (rotation, shifting, scaling), brightness/contrast adjustments; balanced up to 238 images/class | p. 13–14, Section 5.1 & Table 3 |
| Order of split vs. augmentation | Not stated (text describes 80:10:10 split and balancing up to 238 images/class without specifying whether augmentation happened before or after splitting) | p. 13–14, Section 5.1 & Table 3 |
| Split | Stratified 80:10:10 (paper: 28 classes, 2,569 images). Local mirror: 27 classes, 2,552 images (2,316 train + 236 test), shipped with its own train/test split; smallest class has 54 images (~5 test images in 80:10:10) | p. 13, Section 5.1; local mirror |
| MobileNetV2 with augmentation | 89.86% (single run, Tables 6 & 11); 83.81% ± 0.72% (3-run mean, Table 9) | p. 16, 24, 31, Tables 6, 9, 11 |
| MobileNetV3Small with augmentation | 89.29% (single run, Tables 6 & 11); 89.23% ± 0.50% (3-run mean, Table 9) | p. 16, 24, 31, Tables 6, 9, 11 |

## My implementation choices
- **PlantVillage folder (Paper A):** Use the `color` folder (documented as my own choice; not stated in the paper).
- **Output classes (Paper A):** 38 classes (matches the PlantVillage dataset; the `15` in Table 2 is treated as an error).
- **FC layer activation (Paper A):** Not stated in the paper; use ReLU (documented as my own choice).
- **Training config (Paper A):** Follow Table 3 (`batch_size=40`, `Adamax`, `lr=0.001`), because it is the final config; Algorithm 1's conflict is logged in the inconsistencies list.
- **Data split (Paper A):** Stratified 70/15/15 (documented as my own choice; the paper states 70/15/15 but does not state random vs. stratified).
- **Framework:** Paper A uses Keras; my reproduction uses PyTorch (`ImageDataGenerator` → `torchvision.transforms`; `Adamax` is available in `torch.optim`).
- **Split vs. augmentation (Paper B):** Split first, then augment only the training set. This is the correct practice and protects against data leakage; if my accuracy comes out lower than the paper's, this is the first suspect.
- **Frozen layers (Paper B):** Not stated precisely in the paper. Document exactly what is frozen when coding (e.g., "freeze all of `features` except the last block").
- **Paper B target & seeding:** Treat MobileNetV2's target as a range (83.81% 3-run mean vs. 89.86% single run) and run 3 seeds on PlantDoc to match the paper's 3-run protocol.
- **Paper A verification check:** After building the model, run `sum(p.numel() for p in model.parameters())` and verify that the parameter count lands near **383k–389k** to confirm my reading of Table 2's `Repeat` column.
- **PlantVillage counts (Paper A):** Verified `color` folder with 38 classes and 54,303 images (39 directories minus the `color` folder itself).
- **PlantDoc split & counts (Paper B):** Local mirror ships with 2,316 train + 236 test = 2,552 images across 27 classes (smallest class: 54 images, so a stratified 80:10:10 split is viable with ~5 test images in the smallest class).

## Inconsistencies found in the papers
- Paper A (V2PlantNet) parameter count conflicts: 389,286 in Abstract/Table 8 vs. 383,375 in Table 6/prose (p. 1, 11, 15, 17).
- Paper A (V2PlantNet) output layer size conflicts: Table 2 shows `Fully Connected (None, 15), Softmax`, whereas the text/dataset states 38 classes (p. 1–2, 6, 8).
- Paper A (V2PlantNet) Table 2 `Repeat` column ambiguity: e.g., `Repeat = 5` on a Depthwise Conv2D row does not clearly state whether it repeats only that depthwise layer or the depthwise + pointwise pair (p. 6, Table 2).
- Paper A (V2PlantNet) training config conflicts: Table 3 lists batch size 40 and optimizer Adamax, while Algorithm 1 uses batch size 32 and prose on p. 9–10 refers to Adam (p. 8–10).
- Paper A (V2PlantNet) early-stopping/LR patience conflicts: Table 3 lists patience 1 and stop patience 3, whereas Algorithm 1 says patience 10 epochs (p. 8, 10).
- Paper A (V2PlantNet) dataset size wording: p. 8 states PlantVillage contains "5,431 leaf images across 38 labelled classes," which is much smaller than the standard PlantVillage count (p. 8).
- Paper B (Duhan et al.) MobileNetV3Small PlantDoc without augmentation conflicts: 0.7786 (77.86%) in Table 6 vs. 0.6568 ± 0.0193 (65.68%) in Table 9 and prose on p. 21 (p. 16, 21, 24).
- Paper B (Duhan et al.) MobileNetV2 PlantDoc augmented accuracy conflicts: 0.8986 (89.86%) in Table 6/Table 11 standard vs. 0.9000 (90.00%) quantized in Table 11/p. 25, and Table 9 reports 0.8381 ± 0.0072 (83.81%) over 3 runs (p. 16, 24–25, 31).
- Paper B (Duhan et al.) model-count wording: p. 23 says "six lightweight CNN models" while listing five models (p. 23).
- Paper B (Duhan et al.) parameter counts change across tables: MobileNetV2 is 2,234,120 (Table 10), 2,259,740 (Table 11), and 2,227,715 (Table 12); MobileNetV3Small is 1,526,056 (Table 10), 1,546,556 (Table 11), and 1,520,931 (Table 12); ShuffleNetV2x0_5 is 349,992 (Table 10), 370,492 (Table 11), and 344,867 (Table 12) (p. 29, 31, 33).
- Paper A (V2PlantNet) PlantVillage image count discrepancy: p. 8 reports 5,431 images (38 classes) vs. 54,303 images in the local `color` mirror (likely typo for a ~54k count).
- Paper B (Duhan et al.) PlantDoc class/image count discrepancy: paper reports 28 classes and 2,569 images vs. 27 classes and 2,552 images (2,316 train + 236 test) in the local mirror.


## Dataset counts (my downloads)
- PlantDoc (Kaggle mirror): 27 classes, 2,552 images (paper: 28 classes, 2,569). Split 80:10:10 stratified, seed 42: 2,041 / 255 / 256.
- PlantVillage color: 38 classes, 54,305 images (paper text: "5,431", likely a typo). Split 70:15:15 stratified, seed 42: 38,013 / 8,146 / 8,146.
## Model A: architecture check
- Built with 3 / 7 / 3 blocks (64 / 128 / 256 filters), following the text.
- Stride 2 is on the 1x1 conv, following Table 2's output shapes.
- Table 2's "Repeat" column is unclear and differs from the text.
- Parameters: 382,246 trainable + 7,040 BN = 389,286, same as the paper.
## Model A: results
| | Test accuracy |
|---|---|
| Paper (abstract) | 98% |
| Mine | 96.56% (loss 0.1268) |

Stopped early at epoch 35, best epoch 32. Training resumed once after a disconnect at epoch 12.

Likely reasons for the gap (not tested):
- Augmentation values are not given in the paper, so I chose them.
- The data split is probably different.
- The paper used TensorFlow/Keras; I used PyTorch.

My choices: ReLU on the dense layer; LR schedule and early stopping watch validation loss.

Paper inconsistency: test accuracy is 98% in the abstract but 99% elsewhere.
## Cross-dataset test: model A on PlantDoc
| Test set | Accuracy |
|---|---|
| PlantVillage test | 96.56% |
| PlantDoc, 2,552 images, 27 classes | 9.76% (mean per-class 8.64%) |

Sanity check: 97.4% on 500 PlantVillage test images with the same code.
Model still predicts among all 38 classes.
My name matching: plain "leaf" = healthy; "Corn leaf blight" = Northern Leaf Blight.

Likely reasons (not tested): field photos have cluttered backgrounds, varied lighting, and several leaves per image.
## Leakage test (seed 0)
| Model | All | Seen (543) | Unseen (100) | Correct split |
|---|---|---|---|---|
| MobileNetV2 | 93.16% | 98.53% | 64.00% | 66.80% |
| MobileNetV3Small | 92.07% | 98.16% | 59.00% | 64.45% |

Balanced the whole dataset, then split 80:10:10. This simulates one possible order; the paper does not state its order.