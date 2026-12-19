## day 1
groupby in pandas splits the DataFrame into internal groups based on your categories. You only get a Series (or a DataFrame) after you select a column and apply an aggregation function (max, min, mean, count, etc.).

1 df.groupby('col') returns a grouped object, not a table. Nothing shows until you pick an aggregation, for example,
review.groupby('country').country.count()

2 df.groupby('col')['other'].mean() pulls out one column per group.

3 sort_values on a grouped result sorts, and ascending=False, generates a series or dataframe in descending order

if aggregated result is a series then, sort_values() 'by' is not reqd
if aggregated result is a dataframe then, sort_values() 'by' is reqd

## day 2
summary functions and maps

describe(): Summarizes distribution stats (count, mean, min/max, etc.).
Series / Column: Stats for that single column.
DataFrame: Stats for every numeric column at once.

value_counts(): Counts how often each unique value appears (sorted highest to lowest).
Series / Column: Frequency of each unique value in that column.
DataFrame: Frequency of each unique combination of values across rows.

map(): Transforms each individual element one by one (using a function or dictionary).
Series / Column: Works element-by-element (df.col.map(func)).
DataFrame: Not used on a whole DataFrame in standard workflows (applies element-wise in pandas 2.1+, replacing applymap()).

apply(): Runs a custom function across elements, rows, or columns.
Series / Column: Works element-by-element, just like map() (df.col.apply(func)).
DataFrame: Runs across an entire row (axis='columns' / 1) or entire column (axis='index' / 0) at a time (df.apply(func, axis='columns')).

## day 3
kaggle pandas lesson 6, renaming and combining
completed the exercises.
downloaded another dataset rudolph programs, ran eda on it

## day 4
kaggle lesson 5: datatypes and missing values is covered alongwith exercises
in day4.ipynb
applied the functions and methods from this lesson on rudolph program dataset
chaining of functions and problems is still a weakspot have to work on that
* **`dtypes`:** Checks the data type of each column in a DataFrame (or `.dtype` for a single Series) so you can spot mismatched types (like numbers stored as `object`/strings).
* **`astype()` / `pd.to_numeric()`:** Converts a column's data type—use `.astype('float')` for clean, strict casting, or `pd.to_numeric(col, errors='coerce')` when messy strings need to safely turn into `NaN`.
* **`isna()` / `fillna()`:** `isna()` (alias `isnull()`) flags missing values (`NaN`/`None`) as a boolean mask, while `fillna(value)` replaces those missing entries with a constant, summary stat, or adjacent value.


## day 5
groupby after .str.strip(): the strip check returned 0, and the handle totals matched once the 31,213 missing rows were excluded.

Bucketing with pd.cut: the right edge is included, so 99 falls in "under 100" and 199 in "100 to 199".

A wrong prediction: the 120 for characters per instruction was a unit mix-up, since the ratio is about 14.

## day 6
# AI & Technology – Batch Reading Notes

## 1. TRACE Act (U.S.)

- **Purpose:** Proposed U.S. bill (H.R. 11301) to track users downloading or uploading AI models linked to foreign adversaries.
- **Requirements:** Government ID for uploaders, identity verification for downloaders, and fines up to $50,000 per violation.
- **Concern:** Easy for cybercriminals to bypass, while restricting legitimate users and slowing open-source AI development.
- **Status:** Pending proposal facing opposition from AI researchers.

## 2. GPT-6.3 Astra Model

- **Launch:** December 11, 2026; first Astra model with direct audio and video processing.
- **Context Window:** 1.05 million tokens (up to 922K input and 128K output).

### Key Features

- **Persistent Mode:** Can work continuously on tasks for hours or even over a day.
- **Sound Tokens:** Processes audio directly as tokens rather than relying on transcripts.
- **Efficient Video Processing:** Encodes consecutive frames together to reduce token usage.

- **Limitation:** Performs worse on the *Respecting Warnings* test, which checks whether AI agents obey blocked actions.
- **Significance:** Moves towards always-on AI agents capable of processing screens, video, audio and real-world inputs.

## 3. Open Qwen Model – Qwen4-35B-A3B

- Uses a **Vision Transformer (ViT)** to process images.
- Divides images into 16×16 patches and merges every 2×2 group into one token.
- Processes videos at **2 frames per second**, handling frames in pairs.
- **Significance:** Enables efficient multimodal processing of images and videos.

## 4. Recursive Self-Improvement – MLExpert

- Developed by researchers at East China Normal University and Shanghai Artificial Intelligence Laboratory.
- **MLExpert:** An AI model that autonomously builds and improves machine learning models.
- Released under the **Apache 2.0 licence**, allowing commercial and non-commercial use.

### How It Works

1. Researchers collect ML problems and successful problem-solving traces.
2. Train the AI using Supervised Fine-Tuning (SFT) and Reinforcement Learning (RL).
3. AI builds models, evaluates their performance and experiments with improvements.
4. It uses intermediate results as feedback to decide its next experiment.

**Key Innovation:** The AI independently decides what to learn and how to improve its models through experimentation.

---

## Quick Revision – Key Takeaways

| Topic | Main Takeaway |
|---|---|
| TRACE Act | AI model access tracking and identity verification |
| GPT-6.3 Astra | Persistent tasks + direct audio/video processing |
| Qwen4-35B-A3B | Efficient vision and video processing |
| MLExpert | AI autonomously builds and improves ML models |

went through kaggle learn python lesson 5: looping and list comprehensions
