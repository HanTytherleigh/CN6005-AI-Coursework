CN6005 Artificial Intelligence Coursework
Lab group 5, coursework group 5

This repository contains the materials for the CN6005 Artificial Intelligence coursework
for coursework group 5 of lab group 5. The names and details of the group members can be
found in the technical report.


CONTENTS

Task1_ImageClassification.ipynb, Task2_TextMining.ipynb and Task3_AIAgent.ipynb
    Three notebooks containing the Python code for the design and development of the
    three tasks from the coursework brief, with their outputs.
datasets/links.txt
    The Kaggle links to the datasets used.
screenshots/
    Screenshots of the code and outputs for each task (Task1, Task2, Task3).
    screenshots/Task2/rejected_dataset shows the outputs of a dataset that was tried and
    rejected (Meta Smart Glasses Reviews). These were recreated from the saved outputs,
    as the original cells were removed from the final notebook.
requirements.txt
    A list of all the libraries used.


HOW TO RUN THE CODE

1. Open each notebook in Google Colab, or in any other IDE of your choice.
2. Ideally, use a GPU runtime for Task 1 and Task 3, so they run faster.
3. Download the dataset from its link in datasets/links.txt, or upload it where the
   notebook asks for it.
4. Run all the cells in order.


DATASETS

Task 1 uses the Skin Cancer ISIC dataset from Kaggle, with 2,357 images of 9 different
types of skin lesions. It was not downloaded to a computer, as it contains a large number
of images. Instead, the notebook accesses it directly from Kaggle using kagglehub.

Task 2 uses the Consumer Reviews of Amazon Products dataset by Datafiniti from Kaggle.
The file 1429_1.csv must be uploaded to the Colab session before running the notebook.

Task 3 does not use an external dataset, as the knowledge base of 23 books is written
inside the notebook. It downloads the Qwen2.5-1.5B-Instruct model from Hugging Face the
first time it runs.
