# Development-of-energy-aggregation-algorithm
Thesis project · Non-Intrusive Load Monitoring (NILM)

This project identifies appliance events from aggregate household power readings in AMPds2. The [Jupyter notebook](NILM_thesis.ipynb) includes Greek explanations and saved plots. An [HTML export](NILM_thesis.html) is available for offline viewing after download.

The detector groups consecutive changes in active power above 50 W in the same direction. Each event has 18 features derived from whole-house measurements. Submeter readings supply rule-based labels for the refrigerator, dishwasher, heat pump and other loads. The output is an event label, not a continuous power estimate per appliance.

## Saved results

The analysis uses 7–20 January 2013 at one-minute intervals. The exploratory window covers 9–10 January. A stratified random split assigns 4,077 events to training and 1,020 to testing.

| Model | Accuracy | Macro F1 |
| --- | ---: | ---: |
| Decision tree | 0.842 | 0.671 |
| Random forest | 0.886 | 0.750 |
| PCA + random forest | 0.840 | 0.623 |

These scores measure agreement with the event labels within one household. Only 12 dishwasher and 8 heat pump events appear in the test set. Events from the same appliance cycle can occur in both splits.

## Run locally

Install Python 3 and run the following from the repository root.

```bash
python -m pip install -r requirements.txt
python -m jupyter lab NILM_thesis.ipynb
```

To rerun the analysis, place `data_nilm.csv` beside the notebook. The prepared CSV is not included. The [AMPds2 dataset](https://doi.org/10.7910/DVN/FIE0S4) provides the underlying signals. Align the P, Q and S files by Unix timestamp in seconds, select the analysis period and rename each channel using the prefixes below. Keep `UNIX_TS` and 12 measurement columns, for example `house_P`, `house_Q` and `house_S`.

| Meter | Prefix | Load |
| --- | --- | --- |
| WHE | house | Whole house |
| FGE | fridge | Refrigerator |
| DWE | dishwasher | Dishwasher |
| HPE | heatpump | Heat pump |

## Exploratory figures

[Active power P](figures/ElectrP.webp) · [Reactive power Q](figures/ElectrQ.webp) · [Apparent power S](figures/ElectrS.webp)

## References

- G. W. Hart (1992). [Nonintrusive appliance load monitoring](https://doi.org/10.1109/5.192069).
- G.-F. Angelis et al. (2022). [NILM applications: Literature review of learning approaches, recent developments and challenges](https://doi.org/10.1016/j.enbuild.2022.111951).
- S. Makonin, B. Ellert, I. V. Bajić and F. Popowich (2016). [Electricity, water, and natural gas consumption of a residential house in Canada from 2012 to 2014](https://doi.org/10.1038/sdata.2016.37). Scientific Data 3, 160037. [Unmodified PDF](references/Makonin_2016_AMPds2.pdf), distributed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) subject to the article's third-party credit lines.
