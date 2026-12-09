# Machine Learning — AIRINA Labs

A Quarto-based course site for **Classical Machine Learning**, hosted by [AIRINA Labs](https://airina-labs.github.io/AIRINA-Labs/).

- **Live site**: <https://airina-labs.github.io/machine-learning/>
- **Catalogue entry**: <https://airina-labs.github.io/courses/applied/apprentissage-automatique/>
- **Sister sites**: [TDA](https://airina-labs.github.io/tda/) · [Linear Algebra with Julia](https://airina-labs.github.io/linear-algebra-julia/) · [MLOps](https://airina-labs.github.io/mlops/)

## Structure

```
.
├── index.qmd                # Overview + auto-listing
├── about.qmd                # Audience, prereqs, licence
├── lectures/                # Pipeline, supervised, trees/ensembles, evaluation, pitfalls
├── labs/                    # Runnable scikit-learn labs
├── resources.qmd            # Textbooks, Python stack, datasets, exercises
├── assets/styles.css        # AIRINA + ML-indigo brand touches
├── _quarto.yml
└── .github/workflows/publish.yml   # Quarto -> gh-pages
```

## Local development

```bash
pip install quarto-cli numpy pandas scikit-learn matplotlib seaborn
quarto preview   # live reload
quarto render    # one-shot
```

## Licence

Content: CC BY 4.0 · Code: MIT

## Citation

```bibtex
@misc{airina2026ml,
  title        = {Machine Learning},
  author       = {{AIRINA Labs}},
  year         = {2026},
  howpublished = {\url{https://airina-labs.github.io/machine-learning/}}
}
```
