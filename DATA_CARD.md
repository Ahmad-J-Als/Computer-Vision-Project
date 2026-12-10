# Data Card: ArSL 8-Sign Video Set v0.3

CpE-433 Computer Vision, Kuwait University. Ahmad Alsamhan, Msaed Alwhaeb. Last updated: December 10, 2026.

## 1. Summary
368 video clips of 8 isolated Arabic Sign Language (ArSL) signs, a subset of the Kaggle Arabic Sign Language Video Dataset (551 clips, 12 classes, 10 signers). It supports isolated sign classification. The count is of files before duplicate removal.

## 2. Motivation and Task
Pipeline for expression and hand gesture detection toward Kuwait Sign Language (KSL). No KSL data has been recorded (0 clips) because of a long delay from the Kuwait Sports Club for the Deaf. This data is ArSL, not KSL.

- **Input:** an RGB video of one sign, converted to a landmark sequence.
- **Output:** one of 8 sign classes.
- **Users:** the project team and course staff.

## 3. Sources and License
| Source | Used part | Link | License |
|---|---|---|---|
| Arabic Sign Language Video Dataset, Mohamed Saeed (Kaggle) | 8 of 12 classes | https://www.kaggle.com/datasets/mohamedsaeed823/arslvideodataset | CC0: Public Domain |

We collected no data of our own.

## 4. Collection Process
Collected by the dataset author, not by us: 10 performers. Device, place, date and recording protocol: not documented.

**Our filtering:** 8 of the 12 classes, with no specific selection criterion.

## 5. Composition and Statistics
| Label | Sign | Train | Val | Total |
|---|---|---|---|---|
| 0 | Alhamdulillah | 40 | 6 | 46 |
| 1 | Good bye | 40 | 6 | 46 |
| 2 | Good morning | 40 | 6 | 46 |
| 3 | How are you | 40 | 6 | 46 |
| 4 | I am pleased to meet you | 40 | 6 | 46 |
| 5 | Salam aleikum | 40 | 6 | 46 |
| 6 | Sorry | 40 | 6 | 46 |
| 7 | Thanks | 40 | 6 | 46 |
| **Total** | **8 signs** | **320** | **48** | **368** |

- **Balance:** balanced by file count (chance level 12.5%).
- **Length in frames:** mean 100.6, min 39, max 203. After trimming: mean 74.4, min 13, max 198.
- **Conditions:** poor lighting and strong motion blur; in some clips the hands are partly out of frame; some clips repeat the sign several times.
- **Resolution, frame rate:** Resolution and frame rate: mixed. Most common: 1920x1080 at 30 fps (23 clips), 848x480 at 30 (10), 1280x720 at 30 (7), 640x480 at 21 (6), 1080x1440 at 29 (5); 21 clips have other formats.

## 6. Labeling
The label is the name of the folder that holds the video, as set by the dataset author. No manual annotation was done and no ArSL signer has verified the labels, so some label noise is possible.

**Quality check:** team members spot-checked clips against their folder names and found no mismatches. The number of clips checked was not recorded.

## 7. Preprocessing and Cleaning
1. MediaPipe Tasks HandLandmarker (up to 2 hands, confidence 0.3) and FaceLandmarker on every frame.
2. 481 features per frame: 2 x 21 x 3 hand coordinates, 52 face blendshapes, 100 face points (lips, eyes, eyebrows, irises) x 3, and 3 detection flags. Missing parts are zero.
3. Coordinates are not yet normalized for signer position or size.
4. Frames with no hand are trimmed from the start and end, keeping a 2-frame margin. Gaps in the middle are kept.
5. Resampling to a fixed length: not done yet.

No video was dropped for having no hands. All feature files have 481 features and at least one frame.

**Duplicates (open issue):** a comment on the dataset page reports duplicate clips. In our copy, at least one file name indicates a copy ("Alhamdulillah 1 - Copy (2).mp4"), and many clips of a class have identical frame counts. All 48 validation clips match the length of some training clip of the same class.

## 8. Splits and Leakage Control
| Split | Source | Clips |
|---|---|---|
| Train | Kaggle train folder, minus the test clips | about 279  |
| Validation | Kaggle test folder (6 per sign) | 48 |
| Test (frozen) | held out from the Kaggle train folder | about 40  |

- **Method:** stratified random selection, seed 0, after duplicate removal.
- **Test file list:** `test_set_files.txt`. 
- SHA-256: `2d4f346b1f793af73a398f9a8a197b174e29fdf8fc1028ec916deaaaf50bf8ef`
- **Use:** model choices use only train and validation; the test set is evaluated once, at the end.
- **Leakage limit:** the split is by clip, not by signer. The same signer may appear in several splits, so results can overstate accuracy on unseen signers.

## 9. Known Gaps and Biases
- Only 8 isolated signs; no continuous signing and no "no sign" class.
- Possible duplicate clips would make the data less varied than the counts suggest and inflate accuracy.
- Poor lighting and motion blur; MediaPipe misses hands or swaps left and right in some frames.
- 10 performers; their age, gender and handedness are not documented, and files are not mapped to performers.


## 10. Privacy, Consent, and Ethics
Videos show identifiable performers and their faces are part of the features. The CC0 license covers reuse rights and we hold no consent records. We do not redistribute clips and do not show faces in the report.

## 11. Intended Use and Limits
**Suitable for:** coursework and pipeline development.

**Not suitable for:** claims about KSL or unseen signers, safety-critical translation, replacing an interpreter, or identifying people.

## 12. Access and Versioning
- **Storage:** team Google Drive: videos in `ArSL_Data/train` and `ArSL_Data/val` (the Kaggle test folder), features in `ComputerVisionProject/features`.
- **How to obtain:** download from the Kaggle link in section 3.
- **Rebuild features:** `CompVisionProject.ipynb`.
- **Version:** v0.3, December 10, 2026.
