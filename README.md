# Wrapped pallets: zero-shot open-vocabulary detection

Quick test: does an open-vocabulary detector find pallets, including stretch-wrapped ones, with no training?

- **Model:** Grounding DINO (`IDEA-Research/grounding-dino-base`), zero-shot, 3 text prompts, thresholds 0.2 to 0.4.
- **Data:** Roboflow Universe dataset *Pallet_Wrapping_Quality* (CC BY 4.0), top-down camera at a pallet-wrapping station. 79 unique images, one pallet each: 28 in opaque blue film, 51 bare or with thin clear film.
- **Metric:** IoU >= 0.5 against the labelled pallet; recall and false boxes per image, per group.

## Findings

- At threshold 0.2 the pallet is found in 92 to 100 % of images for every prompt and group.
- Opaque film was the easy case: recall 0.96 to 1.00 at 0.3, with few extra boxes.
- The weak point was box selection on bare or clear-film pallets: the model also boxes the pallet together with the orange conveyor frame, and that box often scores higher. Recall drops to 0.47 to 0.78 at 0.3.
- "a pallet wrapped in plastic film." was the best prompt on that group.

## Limits

One station, 79 images, images stretched to 640x640 by Roboflow, groups tagged by eye. Results are indicative.

## Run it

Open `open_vocab_test.ipynb` in Colab with a GPU, add your Roboflow API key in Colab Secrets as `ROBOFLOW_API_KEY`, and run all cells.
