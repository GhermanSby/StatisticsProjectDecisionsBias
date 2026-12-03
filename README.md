# Rewards, expectations and decision bias: a Python reproduction

Course project by **Folkert Debonnet** and **Serban Gherman**. We reproduce one result of [Sánchez-Fuenzalida et al. (2023, PNAS)](https://doi.org/10.1073/pnas.2220749120) in Python, re-implementing the authors' R analysis without calling any R code.

**Notebook:** [`python/reproduce_sdt.ipynb`](python/reproduce_sdt.ipynb)

## Result

Rewards (payoff) and expectations (base rate) shift decision bias (SDT *c*), but not perceptual sensitivity (*d′*) or how long the line looks (reproduction error). The Müller-Lyer illusion, the perceptual comparison condition, changes all three. Each cell compares bias-to-long with bias-to-short blocks (paired Cohen's d and BF₁₀):

| Measure | Müller-Lyer (N = 28) | Base rate (N = 62) | Payoff (N = 47) |
|---|---|---|---|
| Decision bias (*c*) | d = 0.67, BF₁₀ = 23 | d = 0.79, BF₁₀ = 2.9 × 10⁵ | d = 1.08, BF₁₀ = 5.4 × 10⁶ |
| Sensitivity (*d′*) | d = −0.54, BF₁₀ = 5.4 | d = −0.17, BF₁₀ = 0.33 | d = −0.20, BF₁₀ = 0.39 |
| Reproduction error | d = 1.29, BF₁₀ = 6.7 × 10⁴ | d = 0.15, BF₁₀ = 0.27 | d = −0.12, BF₁₀ = 0.22 |

BF₁₀ > 3 is evidence for an effect; BF₁₀ < 1/3 is evidence against. These are Fig. 2A–D and SI Fig. S1 of the paper.

![Decision bias, sensitivity and reproduction error by bias direction](python/figures/fig1_bias_sensitivity_reproduction.png)

## Validation

The notebook fails if any of these checks breaks:

- The same participants are excluded as in the paper, leaving N = 28, 62 and 47.
- All 9 effect sizes and Bayes factors match the published values.
- Every participant's *c*, *d′* and reproduction error matches the authors' R output (`data/processed/`) to within 1.3 × 10⁻¹⁵.

## Run it

```bash
python -m venv python/.venv          # Python 3.12
source python/.venv/bin/activate     # Windows: python\.venv\Scripts\activate
pip install -r python/requirements.txt
jupyter notebook python/reproduce_sdt.ipynb
```

## Method

- **SDT:** d′ = Z(HR) − Z(FAR) and c = ½ (Z(HR) + Z(FAR)) per participant and bias direction, so positive *c* means a bias toward "long".
- **Exclusions:** as in the paper, anyone with d′ ≤ 0, or with a staircase threshold, d′, c or reproduction error more than 4 SD from the mean.
- **Statistics:** paired t-test, Cohen's d_z, and the JZS Bayes factor (r = √2/2; Rouder et al., 2009). SciPy has no Bayesian t-test, so we compute it with `scipy.integrate`.
- **Not reproduced:** the ordinal models (Fig. 2E–F) and the drift-diffusion models (Figs. 3–4).

## Repository

- `python/`: our notebook, requirements and figures
- `data/`: the authors' data; `data/processed/` holds their R outputs, used for validation
- `scripts/`, `functions/`, `plots/`: the authors' R analysis and figures
- `pnas.202220749.pdf`: the paper

**Change to the authors' code:** line 37 of [`scripts/rep_04_ordinal_models_bf_plots.R`](scripts/rep_04_ordinal_models_bf_plots.R) compared the reproduction-error ordinal models with the *decision* data's null model. After the fix, the best model's Bayes factor is about 3.2 × 10¹³ instead of the paper's 1.3 × 10³³. The conclusion is unchanged.

## Credits

Sánchez-Fuenzalida, N., van Gaal, S., Fleming, S. M., Haaf, J. M., & Fahrenfort, J. J. (2023). Predictions and rewards affect decision-making but not subjective experience. *PNAS*, 120(44), e2220749120. https://doi.org/10.1073/pnas.2220749120

Data from the authors' [OSF repository](https://osf.io/pfe46/). Authors' code and data: MIT licence ([`LICENSE`](LICENSE)). Paper PDF: [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/).
