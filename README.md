# Daily Activities Reflecting Mental Health in Students

This DATA 101 final project explores how undergraduate students' daily activities and academic experiences relate to mental health. The notebook analyzes generative AI use in relation to anxiety, burnout, and GPA; music listening and anxiety; and student behaviors such as studying, commuting, and part-time work.

**Authors:** Collette Hannawi, Bea Calma, Brianna Balsz, and Shaniya Williams

## Project files

- `Final_Project_1_4_1.ipynb` — analysis, visualizations, and discussion.
- `Re_Working_Project.zip` — spreadsheet datasets:
  - `EPAT_mental_health_dataset.xls`
  - `EPAT_mental_health_dataset[1].xls` (possibly a duplicate; compare before keeping both)
  - `mxmh_survey_results (2).xls`
  - `Student_Behaviour.xls`

## Data setup

The notebook currently reads four **CSV** files from its working directory:

```text
ai_student_impact_dataset (1).csv
mxmh_survey_results.csv
EPAT_mental_health_dataset.csv
Student_Behaviour.csv
```

The ZIP archive contains `.xls` spreadsheets rather than those CSV files, and it does not include the AI impact dataset. To run the notebook as written, obtain the AI dataset and convert or export the spreadsheets to CSV using the filenames above. Alternatively, update the notebook to load the Excel files directly and use their actual filenames.

The dataset sources listed in the notebook are:

- [AI Impact on Students](https://www.kaggle.com/datasets/laveshjadon/ai-impact-on-students)
- [Student Behavior](https://www.kaggle.com/datasets/gunapro/student-behavior)
- [Music & Mental Health (MXMH)](https://www.kaggle.com/datasets/catherinerasgaitis/mxmh-survey-results)
- [College Student Mental Health Assessment](https://www.kaggle.com/datasets/zoya77/college-student-mental-health-assessment-dataset)

## Run the notebook

Install the libraries used by the notebook:

```bash
python -m pip install jupyter numpy pandas matplotlib plotly scikit-learn
```

From the project directory, start Jupyter and open the notebook:

```bash
jupyter notebook
```

Run the cells from top to bottom after placing the required data files in the notebook's working directory.

## Ethics and data use

The analysis includes self-reported mental health and student-related information. Check the original dataset licenses and sharing conditions, avoid publishing identifying or sensitive information, and interpret findings with the datasets' sampling limitations in mind.
