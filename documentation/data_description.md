# Detailed Data Description & Relationships

The `input` directory mainly consists of **3 key components** that are interconnected. Here is how they relate to each other and exactly what data they contain.

## The 3 Key Components

### 1. `train/` Folder (The Learning Set)
*   **What is it?**: Contains the MEG recordings for the **15 subjects** used for training.
*   **Structure**: Inside, you will find subject folders (e.g., `sub-02/`, `sub-05/`).
*   **Data Files**:
    *   `*_localizer-epo.fif`: **Visual Data**. The participant is **seeing** the image. Used to learn what the brain looks like when perceiving the object.
    *   `*_imagine-epo.fif`: **Imagery Data**. The participant is **imagining** the object. This is what you want to be able to decode.

### 2. `test/` Folder (The Challenge Set)
*   **What is it?**: Contains the MEG recordings for the **14 subjects** you need to generate predictions for.
*   **Structure**: Same as the train folder (`sub-01/`, `sub-03/`, etc.).
*   **Data Files**:
    *   `*_localizer-epo.fif`: You **CAN** use this. It helps you calibrate your model to this specific user's brain activity when they see objects.
    *   `*_imagine-epo.fif`: You **MUST** predict the contents of these trials. You have the brain data, but you don't know which object they used.

### 3. `labels_imagine-train.csv` (The Answer Key)
*   **What is it?**: A table containing the correct answers (labels) for the **imagine** trials in the `train/` folder.
*   **Critical Link**: This file connects the `train/` data to their actual meaning (e.g., "This brain wave pattern = Apple").

---

## How They Are Connected

1.  **Training Phase**:
    *   You take `train/sub-XX/*_localizer-epo.fif` to learn "Visual Patterns".
    *   You take `train/sub-XX/*_imagine-epo.fif` AND look up their answers in `labels_imagine-train.csv`.
    *   **Goal**: Train your model to recognize these "Imagery Patterns" using the labels as ground truth.

2.  **Testing Phase**:
    *   You take `test/sub-YY/*_localizer-epo.fif` to calibrate your model for the new subject.
    *   You take `test/sub-YY/*_imagine-epo.fif` (which has NO labels).
    *   **Goal**: Use your trained model to guess the missing labels for these files.

---

## Detailed Data Type: What is inside the `.fif` files?

The data is **Magnetoencephalography (MEG)** recordings.

*   **Format**: `.fif` (Functional Imaging File). This is a standard biomedical format, best read using the **Python `mne` library** (`import mne`).
*   **"Epoched" Data**: The data is not a long continuous recording. It has already been **sliced** into specific time windows (epochs) corresponding to specific events.
    *   **Localizer Epochs**: Slices of time when the image was on screen.
    *   **Imagine Epochs**: Slices of time when the participant was imagining the object.
*   **Content**:
    *   **Sensors**: Hundreds of channels (magnetic sensors) recording brain activity over time.
    *   **Time Series**: Millisecond-by-millisecond fluctuation of magnetic fields found in the brain.

## Summary Visualization

```mermaid
graph TD
    A[input/train/ Folder] -->|Contains| B(MEG Data: Visual & Imagine)
    C[input/labels_imagine-train.csv] -->|Provides Truth for| B
    B -->|Used to Train| D[Your Decoder Model]
    
    E[input/test/ Folder] -->|Contains| F(MEG Data: Visual & Imagine)
    F -->|Feeds into| D
    D -->|Predicts| G[Final Predictions for Test Set]
```
