# AI-101 Machine Learning Assignment: Three Data Modalities

The University of Lahore | Department of Intelligent Systems
Course: Introduction to Artificial Intelligence (AI-101), Fall 2026
Instructor: Dr. Muhammad Awais

## Student details

| Name | Roll No. | Section | GitHub username |
|------|----------|---------|-----------------|
| Fatima Muzamil | 70175721 | B | shahfatima |

## Tasks attempted

| Pool | Task ID | Task | Notebook | Report |
|------|---------|------|----------|--------|
| A (Numerical) | A2 | Concrete compressive strength (regression) | [A2_notebook.ipynb](A2_Concrete_Strength/A2_notebook.ipynb) | [70175721_A2_Report.pdf](A2_Concrete_Strength/report/70175721_A2_Report.pdf) |
| B (Numerical + Text) | B3 | Clothing review star rating (5-class classification) | [B3_notebook.ipynb](B3_Clothing_Reviews/B3_notebook.ipynb) | [70175721_B3_Report.pdf](B3_Clothing_Reviews/report/70175721_B3_Report.pdf) |
| C (Sequence-to-sequence) | C3 | Image captioning (CNN encoder + LSTM decoder) | [C3_notebook.ipynb](C3_Image_Captioning/C3_notebook.ipynb) | [70175721_C3_Report.pdf](C3_Image_Captioning/report/70175721_C3_Report.pdf) |

Bonus (all 9 tasks): No

## Repository structure

```
AI101-ML-Assignment-70175721/
├── README.md
├── AI_DISCLOSURE.md
├── requirements.txt
├── .gitignore
├── A2_Concrete_Strength/
├── B3_Clothing_Reviews/
└── C3_Image_Captioning/
    ├── C3_notebook.ipynb
    ├── data/README.md
    ├── figures/
    └── report/  (PDF and source/ with the .docx)
```

## How to run

1. Open a task notebook in Kaggle or Google Colab (a GPU is recommended for C3).
2. Install the packages: `pip install -r requirements.txt`
3. Download the dataset using the instructions in that task's `data/README.md`. The datasets are not stored in this repository.
4. Run all cells from top to bottom (Run All). A fixed random seed is used.

## Datasets

- A2: Concrete Compressive Strength, UCI ML Repository (id 165)
- B3: Women's E-Commerce Clothing Reviews, Kaggle (nicapotato/womens-ecommerce-clothing-reviews)
- C3: Flickr8k, Kaggle (adityajn105/flickr8k)

## AI use

AI tool use is disclosed for every task in [AI_DISCLOSURE.md](AI_DISCLOSURE.md).
