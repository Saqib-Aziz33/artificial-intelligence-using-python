# Artificial Intelligence Using Python — DigiSkills

These notes document my learning journey in DigiSkills' **Artificial Intelligence using Python** course. The course introduces AI and machine learning concepts and uses Python for practical work with data, algorithms, and AI models.

The official course outline includes Python fundamentals, data preparation and visualization, supervised and unsupervised learning, neural networks, computer vision, generative AI, model evaluation, and responsible AI. I will add my own explanations, examples, and exercises as I work through the lessons.

## Course overview

DigiSkills offers this course through its online training program. The course is designed to combine conceptual foundations with hands-on Python practice and examples of real-world AI applications.

## Notes

- [Week 1 — Lecture 1: What Is AI, and Why Does It Matter?](Week%201/lecture-1.md)
- [Week 1 — Lecture 2: What Will You Learn in This Course?](Week%201/lecture-2.md)
- [Week 2 — Topic 49: NumPy, Pandas, Matplotlib, and Seaborn](Week%202/topic-49.md)

> These beginner-friendly notes follow the first two DigiSkills video lessons. Check the course platform for the complete lessons and any updates.

## Official course page

[DigiSkills — Artificial Intelligence using Python](https://www.digiskills.pk/CourseDetails.aspx?Id=AIP301)

## Free AI and Python learning resources

The resources below were checked on **December 5, 2026**. They are free to read or study; some interactive platforms may ask you to create a free account or may have usage limits. A sensible beginner path is to start with Python, practise working with data, then move on to machine learning and deeper AI topics.

### Python and data basics

- [The Python Tutorial](https://docs.python.org/3/tutorial/) — official Python guide covering the language basics. It is most useful once you have started writing small programs.
- [GeeksforGeeks: Python Programming Language Tutorial](https://www.geeksforgeeks.org/python/python-programming-language-tutorial/) — a broad tutorial with beginner topics, examples, practice questions, and later sections on data science and machine-learning libraries.
- [Google's Python Class](https://developers.google.com/edu/python) — free notes, videos, and exercises for learning Python.
- [Kaggle Learn: Python](https://www.kaggle.com/learn/python) — short, interactive lessons and exercises; Kaggle lists its Learn courses as no cost.
- [Kaggle Learn: Pandas](https://www.kaggle.com/learn/pandas) — hands-on practice selecting, cleaning, and summarizing tabular data.
- [pandas: Getting started tutorials](https://pandas.pydata.org/docs/getting_started/intro_tutorials/) — official, practical tutorials for reading, filtering, plotting, and combining data.

### Machine learning

- [Kaggle Learn: Intro to Machine Learning](https://www.kaggle.com/learn/intro-to-machine-learning) — beginner-friendly exercises that build and evaluate your first prediction models.
- [Kaggle Learn: Intermediate Machine Learning](https://www.kaggle.com/learn/intermediate-machine-learning) — continue with missing values, categorical data, pipelines, and validation.
- [Google Machine Learning Crash Course](https://developers.google.com/machine-learning/crash-course) — a free, hands-on course with explanations, visualizations, and coding exercises. It is easier after basic Python and data skills.
- [Machine learning in Python with scikit-learn (Inria MOOC)](https://inria.github.io/scikit-learn-mooc/) — a free, self-paced course for learning practical machine learning with scikit-learn.

### Deep learning, computer vision, and language models

- [PyTorch: Learn the Basics](https://docs.pytorch.org/tutorials/beginner/basics/intro.html) — step-by-step introduction to tensors, data, models, training, and saving models. Start this after learning basic Python and machine-learning ideas.
- [TensorFlow tutorials](https://www.tensorflow.org/tutorials/) — free notebook-based lessons, including beginner guides to neural networks and image classification; many can run in Google Colab.
- [Hugging Face LLM Course](https://huggingface.co/learn/llm-course/) — free course on language models and NLP using the Transformers, Datasets, and Tokenizers libraries. It recommends some Python and deep-learning background, so save it for later.

### Suggested order

1. Practise Python with the repository's `python/practice.ipynb` and one of the Python beginner resources.
2. Learn Pandas and practise exploring small datasets.
3. Complete an introductory machine-learning course and build a few small models.
4. Choose PyTorch or TensorFlow to explore neural networks; then try the Hugging Face course for language models.

You do not need to complete every resource. Pick one course or tutorial at a time and write code along with it. The links above point to free learning materials; hosted notebooks, optional certificates, accounts, or computing resources can have separate terms or limits.

## Set up the repository

You will need Python 3 installed. Run the following commands from the repository's root folder.

### Windows PowerShell

```powershell
# 1. Create a virtual environment
python -m venv venv

# 2. Activate it
.\venv\Scripts\Activate.ps1

# 3. Install the project dependencies
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

### macOS or Linux

```bash
# 1. Create a virtual environment
python3 -m venv venv

# 2. Activate it
source venv/bin/activate

# 3. Install the project dependencies
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

After setup, start JupyterLab with `jupyter lab` and open [`python/practice.ipynb`](python/practice.ipynb) to practise Python. The `python/` folder is also where you can add your own Python practice files and notebooks.

When you are finished, leave the virtual environment by running `deactivate` in the terminal.
