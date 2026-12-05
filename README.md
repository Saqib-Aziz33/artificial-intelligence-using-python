# Artificial Intelligence Using Python — DigiSkills

These notes document my learning journey in DigiSkills' **Artificial Intelligence using Python** course. The course introduces AI and machine learning concepts and uses Python for practical work with data, algorithms, and AI models.

The official course outline includes Python fundamentals, data preparation and visualization, supervised and unsupervised learning, neural networks, computer vision, generative AI, model evaluation, and responsible AI. I will add my own explanations, examples, and exercises as I work through the lessons.

## Course overview

DigiSkills offers this course through its online training program. The course is designed to combine conceptual foundations with hands-on Python practice and examples of real-world AI applications.

## Notes

- [Week 1 — Lecture 1: What Is AI, and Why Does It Matter?](Week%201/lecture-1.md)
- [Week 1 — Lecture 2: What Will You Learn in This Course?](Week%201/lecture-2.md)

> These beginner-friendly notes follow the first two DigiSkills video lessons. Check the course platform for the complete lessons and any updates.

## Official course page

[DigiSkills — Artificial Intelligence using Python](https://www.digiskills.pk/CourseDetails.aspx?Id=AIP301)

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
