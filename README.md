# Can Teruaki Sato Replicate Seiya Suzuki's MLB Success?

**Research and Analysis: Jonah Glazov**

## Project Overview

This project examines how Teruaki Sato's NPB offensive production could translate to MLB, using Seiya Suzuki's transition as a reference.

The objective is to determine whether Sato could become a comparable offensive replacement for Suzuki over a hypothetical five-year contract from 2027–2031.

## Methodology

- Three-year weighted NPB baselines (20%, 30%, 50%).
- NPB-to-MLB statistical translation.
- MLB offensive aging analysis from 2000–2026.
- League-wide and power-hitter aging adjustments.
- Retrospective validation using Yoshida, Akiyama and Tsutsugo.
- Five adaptation scenarios ranging from 0% to 100%.
- 500,000 Monte Carlo simulations.

## Five-Year MLB Projection

| Adaptation | Median OPS | 80% Simulation Interval | Chance of One .800 Season |
|---|---|---|---|
| 0% | .639 | .567–.710 | 23.5% |
| 25% | .660 | .588–.731 | 30.8% |
| 50% | .680 | .609–.752 | 40.3% |
| 75% | .701 | .629–.772 | 52.3% |
| 100% | .721 | .650–.793 | 65.0% |

## Key Findings

- Sato's projected rookie-season OPS is .676.
- Age 29 is the most probable peak age within the five-year period in four of five scenarios.
- Strikeout and walk rates limit Sato's projected offensive production.
- Removing Suzuki-like adaptation reduced retrospective MAE by 46.2%.
- Under full adaptation, Sato has a simulated 7.9% probability of averaging an .800 OPS over five seasons.

## Visualizations

### Five-Year Offensive Projection

![Projection](graphs/sato_final_suzuki_comparison.png)

### Model Validation

![Validation](graphs/adaptation_model_validation.png)

### Peak Age Probability

![Peak Age](graphs/sato_final_peak_age_heatmap.png)

## Limitations

- Small validation sample of three players and nine MLB player-seasons.
- Assumes 600 plate appearances annually.
- Does not explicitly account for injuries, defense or ballpark effects.
- Simplified batting statistics and BABIP calculations.
- Adaptation weights and simulation uncertainty are modeling assumptions.
- Retrospective validation does not establish future forecasting accuracy.
- Simulation probabilities are conditional on each adaptation scenario.

## Conclusion

Although Sato possesses comparable power potential, his projected plate discipline could prevent him from replicating Suzuki's overall offensive production.

The findings demonstrate the importance of accounting for aging, individual adaptation and uncertainty when projecting international players.

## Data Sources

- FanGraphs
- Yakyuu.jp
- Chadwick Bureau Register

## Tools Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SQLite
- Jupyter Notebook
- Visual Studio Code