# MAGIC Gamma Telescope · AI SCI 210

**Project recording:** [Download the final walkthrough (MOV, 109 MB)](https://github.com/Erenaz/magic-gamma-telescope/releases/download/final-recording/210.Final.mov)

How many simulated gamma showers can we keep, and how many hadrons slip through? Open the [executed notebook](magic_classification.ipynb) to see the code, results, and plots.

On the held-out test set, logistic regression kept **2,225 of 2,466 gamma showers** and mistakenly accepted **539 of 1,315 hadrons**. The depth-3 tree kept 136 more gammas but accepted 108 more hadrons. Hadrons are underrepresented in this simulation, so the gamma fraction among selected events may be lower in real observations.

To rerun from the project folder with Python 3.14 and the included `data/` folder:

```bash
python3.14 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python -m nbconvert --to notebook --execute --inplace magic_classification.ipynb
```

**Data:** R. Bock (2004), *MAGIC Gamma Telescope*, UCI Machine Learning Repository. [Dataset](https://doi.org/10.24432/C52C8B) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

**AI use:** ChatGPT helped plan the project. Codex checked notebook and drafted the README and requirements.
