# Spam Classification from First Principles

Multinomial Naive Bayes with custom tokenization, smoothing, log-space inference and ROC threshold analysis.

## Approach
- Extracted repeated word and subword features from Enron messages.
- Split by message ID and estimated training-only conditional probabilities with smoothing.
- Computed posterior scores in log space and compared threshold-dependent TPR and FPR.

## Recorded results
- Recorded at threshold 0.95: TPR 0.984266 and FPR 0.019928 on the notebook test split.
- At threshold 0.99: TPR 0.982517 and FPR 0.016304.

## Limitations
Specific to this corpus and split; no cross-corpus validation. Raw emails and individual message scores are excluded.

## Files and reproduction
- [.gitignore](.gitignore)
- [README.md](README.md)
- [requirements.txt](requirements.txt)
- [spam_classifier.ipynb](spam_classifier.ipynb)

Install dependencies into an isolated Python environment:

    python -m pip install -r requirements.txt
    python -m pip install jupyterlab
    jupyter lab


Public Enron spam ZIP is downloaded by the original notebook. Do not commit the corpus or token outputs.

## Provenance and disclosure
Boston University M.S. Data Science coursework. Portfolio presentation reorganized with AI assistance; original implementation and recorded analysis retained where available. Notebook-specific AI-use acknowledgments are preserved where present. Results checked against saved artifacts; notebooks not rerun end-to-end. Confirm sharing rights for coursework, course starter code, team work, and data before public distribution.

### Original course references

- https://github.com/bu-cds-dx704/dx704-project-09
- https://github.com/bu-cds-omds/dx601-examples
- https://github.com/bu-cds-omds/dx602-examples
- https://github.com/bu-cds-omds/dx603-examples
- https://github.com/bu-cds-omds/dx704-examples
