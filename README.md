# Plant Leaf Disease Detection: A Survey

ML survey project by Nabila Tabassum (2022831036) and Tasnova Tamacchin Nihat (2022831015).

We reviewed 26 papers (2023–2026) and reproduced 2 of them. See [SURVEY.md](SURVEY.md) for the taxonomy, datasets, comparison and research gaps.

## Reproduction results (test accuracy)

| Paper | Model | Dataset | Paper | Ours |
|---|---|---|---|---|
| V²PlantNet (#1) | V²PlantNet | PlantVillage | 98% | 96.56% |
| Duhan et al. (#2) | MobileNetV2 | PlantDoc | 83.81 ± 0.72% | 69.14 ± 2.34% |
| Duhan et al. (#2) | MobileNetV3Small | PlantDoc | 89.23 ± 0.50% | 60.68 ± 3.91% |

For #2, both sides are 3-run means.

## Explaining the gaps

- **#1:** our result is close, with the same 389,286 parameters. We have not isolated the cause of the small difference. The paper reports both 98% and 99%.
- **#2:** the paper does not state whether balancing came before or after the split. In our test (seed 0), balancing first gave 93.16% (V2) and 92.07% (V3Small), against 66.80% and 64.45% with a correct split. 543 of 643 test images had been seen in training. Leakage **could** explain the gap, but this is not proven.

## Extra test: lab to field

Our PlantVillage model scored 9.76% on 2,552 PlantDoc images (mean per-class 8.64%). On PlantVillage, our sanity check gave 97.4%.

## How to run

Open the notebooks in Google Colab and run the cells in order. Training logs and notes are included in this repository.
