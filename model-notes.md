# Leafyx model notes

**Project:** Leafyx (codename Project Espresso)
**What it is:** a personal learning project. An Android app that guesses whether a bell pepper leaf is healthy or shows bacterial spot, running fully offline on the phone.
**Last updated:** 2026-12-27

This is a learning project, not a diagnosis tool. Its answers are guesses and should not replace advice from an agriculture expert.

## Data

- **Source:** PlantVillage dataset, bell pepper classes only.
- **Classes (2):** `Pepper,_bell___Bacterial_spot` and `Pepper,_bell___healthy`.
- **Training images:** 400 (200 per class).
- **Validation images:** 100 (50 per class), kept separate from training.
- **Note:** PlantVillage photos are clean, mostly plain-background images, so results on real field photos are expected to be lower.

## Model

- **Method:** transfer learning with MobileNetV2 (pretrained on ImageNet), base layers frozen.
- **Layers added on top:** global average pooling, dropout 0.2, and a 2-class softmax layer.
- **Training settings:** Adam optimizer, sparse categorical crossentropy loss, batch size 32, 10 epochs.
- **Input:** 224 x 224 color image, raw pixel values 0 to 255 (the rescaling is built into the model, so the app does not divide by 255).
- **Output:** 2 probabilities, in the order of `labels.txt`.
- **Label order:** line 1 is `Bacterial_spot`, line 2 is `healthy`.

## Training results

| Run | Epochs | Dropout | accuracy | val_accuracy | val_loss |
|---|---|---|---|---|---|
| 1 | 5 | 0.2 | 94.8% | 97% | 0.135 |
| 2 | 10 | 0.2 | 98.3% | 98% | 0.092 |
| 3 | 10 | 0.5 | 94.0% | 96% | 0.115 |
| 4 (exported) | 10 | 0.2 | 96.75% | 96% | 0.121 |

What I learned from the runs:

- More epochs helped up to a point. val_accuracy stopped improving after about epoch 6.
- Dropout 0.5 slowed learning on this easy dataset, so 0.2 was the better setting here.
- Results vary a little between runs of the same settings (98% in run 2, 96% in run 4). With only 100 validation images, one photo is worth 1%, so differences of 1 or 2 points are not meaningful.
- accuracy and val_accuracy stayed close, so there was no sign of overfitting.

## Export

- **Format:** TensorFlow Lite.
- **Files:** `leafyx_model.tflite` and `labels.txt` (in the `project-espresso-ml` repo and in the app's `assets` folder).
- **Size:** 8.91 MB (shows as 8.49 MB in Windows Explorer, same file).
- **Check:** on a validation image, the `.tflite` file and the original Keras model gave the same prediction.

## App

- **Platform:** Android, Kotlin, Views layout, minimum SDK 24.
- **Library:** TensorFlow Lite 2.16.1.
- **Flow:** pick a photo from the gallery, resize it to 224 x 224, run the model, show the best guess with its confidence.
- **Not sure message:** if the top confidence is below 65%, the app shows "Not sure" with its best guess and asks for a clearer photo.
- **Tested on:** Infinix X6840.

## Phone testing (informal, small sample)

| Real class | Correct | Total |
|---|---|---|
| bacterial spot | 5 | 5 |
| healthy | 4 | 5 |

- The one mistake was a healthy leaf predicted as bacterial spot at 64% confidence. After adding the 65% "not sure" rule, the app shows it as "not sure" instead of a wrong answer.
- The sample is only 10 photos, so these numbers are rough.
- A photo of something that is not a leaf was classified as bacterial spot.

## Limitations

- Only 2 classes. Any other leaf problem is still labeled healthy or bacterial spot.
- The model assumes every photo is a pepper leaf. Non-leaf photos still get an answer.
- Trained on clean PlantVillage photos only, so accuracy on real field photos (messy backgrounds, different light) is likely lower.
- Phone photo testing is a small sample (10 photos).
- Photos taken sideways may be read in the wrong orientation, which has not been tested.
- Not a diagnosis. Use it as a first check only.

## Ideas for improving it

- Add a third class, "not a leaf," using photos of random objects.
- Add more pepper diseases or other local crops, such as eggplant.
- Test on more phone photos in different light and backgrounds.
- Add a camera button, orientation fix and tips screen.
