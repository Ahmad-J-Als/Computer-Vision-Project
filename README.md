# Isolated Arabic Sign Language Recognition from Hand and Face Landmarks

Course project for CpE-433 (Computer Vision and Image Processing), Kuwait University, 2026–2027.

The system takes a short video of one person signing one phrase and predicts one of eight Arabic Sign Language (ArSL) phrases: Alhamdulillah, Good bye, Good morning, How are you, I am pleased to meet you, Salam aleikum, Sorry, Thanks.

> **Research prototype only.** It is not an interpreter and must not be used for medical, police or other high-stakes situations. It always outputs one of the eight phrases, even for unrelated movements.

## Pipeline

1. MediaPipe Hand and Face Landmarkers extract 481 values per frame.
2. Frames without hands are trimmed from the start and end (2-frame margin).
3. Each clip is resampled to 70 frames.
4. Landmarks are normalized relative to the face, then standardized.
5. An LSTM (64 units, dropout 0.65) with a softmax layer classifies the clip.

## Results

Test set: 9 clips, mean (std.) over three seeds.

| Model | Accuracy | Macro F1 |
|---|---|---|
| Majority class | 0.222 | 0.045 |
| Landmark LSTM | 0.630 (0.139) | 0.526 (0.165) |

The split is by clip, not by signer, so these scores do not measure performance on new people. The target of 0.85 accuracy and 0.75 F1 was not met.

## Repository contents

| Path | Description |
|---|---|
| `CompVisionProject.ipynb` | Colab notebook: preprocessing, training, evaluation and `predict_video` |
| `Processed_Data/` | Processed data (TODO: list the files) |
| `lstm_final.keras` | Trained model (seed 0, used for the demo) |
| `DATA_CARD.md` | Dataset description, rights and limitations |

## How to run

1. Open `CompVisionProject.ipynb` in Google Colab.
2. Download the [Arabic Sign Language Video Dataset](https://www.kaggle.com/datasets/mohamedsaeed823/arslvideodataset) from Kaggle. TODO: say where the notebook expects it.
3. TODO: list the install cell, the MediaPipe model files and the cells to run.
4. To classify a new video, call `predict_video` with its path. It prints the three most probable phrases. TODO: confirm the exact call and which files it needs.

Seed 0 had the lowest test score of the three seeds. It was kept so that the test set was not used to choose a model.

## Data and privacy

The videos are not redistributed here. No license statement was found on the dataset page and no consent records are held, so use is limited to course research. Landmark sequences should be treated as personal data.

## Authors

- Ahmad Alsamhan
- Msaed Alwhaeb

Instructor: Dr. Ahmad Nasrallah. Teaching assistant: Eng. Anwar Al Ebraheem.

## AI use

Claude (Anthropic) helped with parts of the notebook code (dataset loading and labels, plus templates for preprocessing) and with drafting this README.
