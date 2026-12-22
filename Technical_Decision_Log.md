# Technical Decision Log

| Area | Decision | Alternative considered | Reason / limitation |
|---|---|---|---|
| Time alignment | UTC backward as-of join, max weather age 5 minutes | Exact join or nearest join | Backward join uses only current/prior weather observations and prevents future-data leakage. |
| Un-timestamped weather | Exclude 868 rows without timestamps from integration | Infer timestamps from row order | No reliable timestamps exist; inventing them could misalign environmental events. |
| Sentinel values | Treat `-100000` as invalid; drop `E_8` and `E4_0` because all timestamped values are sentinel-coded | Keep fill codes as numeric values | Fill codes are not physical measurements and would distort models/correlations. |
| Short weather gaps | Time-interpolate short isolated gaps | Forward-fill all gaps or discard the weather sheet | Three missing 5-minute time slots and a small number of isolated channel fill values can be bridged for exploratory analysis; model join still uses a 5-minute age limit. |
| Target | `Total_Solar_Power_W` | Model one panel only | The target represents combined output, and the raw-to-derived check confirms total power is the sum of both panel powers to numerical precision. |
| Feature design | Cyclical time, elapsed day, past power lags and shifted rolling statistics | Current power or unshifted rolling windows | Using current/future target information would cause leakage; past-only features are deployable in a one-step rolling estimator. |
| Weather feature selection | Test a compact 10-variable physical subset | Include every flux/index channel | Some channels are highly redundant; model ablation showed no validation/test improvement from weather augmentation. |
| Reference model | One-minute persistence | Constant mean forecast | Persistence is a practical short-horizon reference for a continuous monitoring stream. |
| Advanced algorithms | Ridge regression and Histogram Gradient Boosting | Random split or deep neural network | The two methods compare linear and nonlinear approaches; a compact boosted-tree model is practical for this dataset size. |
| Validation strategy | Train 1-9 May; validate 10-17 May; test 18-27 May | Random split | Keeps time order and places the major disturbance in validation; later data remain untouched for final testing. |
| Model choice | Temporal-only Histogram Gradient Boosting | Weather-augmented versions or Ridge | It had the lowest validation and test MAE among compared approaches. Weather features did not improve it. |
| Space-weather conclusion | Report no statistically/practically convincing effect detected | Claim a storm-related power reduction | Day-level tests and lag correlations do not support a measurable relationship in this dataset. |
| Deployment scope | One-minute rolling estimate using prior observed power | Multi-minute open-loop forecast | A different target shift, feature availability plan and horizon-based test would be required for longer forecasts. |

## Model summary
- Validation (10-17 May): HistGradientBoosting temporal MAE = 0.255 W; persistence MAE = 0.270 W.
- Test (18-27 May): HistGradientBoosting temporal MAE = 0.246 W; persistence MAE = 0.272 W.
- Test R²: 0.941 for HistGradientBoosting versus 0.892 for persistence.
- Adding selected space-weather variables did not improve the temporal-only models.

## Statistical space-weather summary
Disturbed days were defined for this study as days with daily minimum SYM-H <= -100 nT. Six days met this analysis rule. After normalizing power by minute-of-day medians, event-minus-other-day daily mean residual differences were:
- Total array: +0.016 W, Mann-Whitney p = 0.376; approximate 95% bootstrap interval [-0.015, +0.044] W.
- Panel 1: +0.017 W, p = 0.175; interval [-0.004, +0.037] W.
- Panel 2: -0.0003 W, p = 0.932; interval [-0.015, +0.014] W.

These data do not establish a statistically or practically meaningful relationship. The result is limited by the 27-day period, six disturbed days and absence of orbit/illumination metadata.
