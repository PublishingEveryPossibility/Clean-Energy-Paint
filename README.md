# Clean Energy Paint

**Could solar-generating paint help meet community electricity demand in Ethiopia?** This ten-year simulation compares coatings on buildings and other surfaces with conventional rooftop photovoltaics (PV). It focuses on Ethiopian grid cells with low estimated electricity access in 2020.

[Read the paper](Solar_Paint_Research_Paper.pdf) · [Explore the notebook](Clean_Energy_Paint.ipynb) · [Open in Colab](https://colab.research.google.com/github/PublishingEveryPossibility/Clean-Energy-Paint/blob/main/Clean_Energy_Paint.ipynb) · [Download the data](https://github.com/PublishingEveryPossibility/Clean-Energy-Paint/raw/main/Whole_Building_Solar_Data_and_Code.zip)

## What changes when more surfaces generate power?

In year ten, the expanded coating scenario served **87.71%** of modeled community demand. That was **7.16 percentage points** above building coatings alone and just **0.35 points** above conventional rooftop PV. The assumed amount of available pavement had a much larger effect. Changing that assumption moved coverage from 82.29% to 92.12% across two sensitivity cases.

| Scenario | Year 1 | Year 10 |
| --- | ---: | ---: |
| Building coatings | 74.09% | 80.55% |
| Add vehicles | 74.13% | 80.60% |
| Add streets | 79.47% | 85.54% |
| Add sidewalks | 81.67% | 87.68% |
| Add pool bottoms | 81.69% | 87.71% |
| Conventional rooftop PV benchmark | 87.10% | 87.36% |

The coating rows are cumulative. The benchmark uses the same community demand. Commissioning affects the first year, and the endpoint comparison hides changes during the intervening years.

![Year-ten demand coverage and collected energy by surface. Streets and sidewalks account for most of the additional energy.](community_comparison.png)

## How the model works

1. **Screen locations.** Join rooftop, population and access data. Use a 100,000-cell sample for geographic comparisons and select low-access Ethiopian cells for the deployment study. The separate 679,045-cell summary covers the broader model.
2. **Compare supply and demand.** Hold locations fixed and vary wall yield, building geometry, demand growth and degradation. Cap useful energy at demand.
3. **Model daily operations.** Track commissioning, outages, storage and refrigeration loads. Add commercial and public demand before comparing community scenarios in section 7.

The percentages measure energy demand served. They cannot establish how many households would gain connections or whether power would be available every hour. Coating performance and surface inventories are assumptions. A field pilot would need measured yields, usable area, metered loads and local installation costs.

## Reproduce the analysis

Open the notebook in Colab, choose **Runtime → Run all**, and upload the linked ZIP when prompted. For local Jupyter, put the ZIP beside the notebook and run from that directory. Use Python 3 with curl on the system path.

```sh
python -m pip install jupyter pandas numpy matplotlib geopandas rasterio openpyxl
jupyter notebook Clean_Energy_Paint.ipynb
```

The ZIP contains the sampled CSV, the original full-run summary and data credits. The notebook downloads additional public inputs, including the access raster and the 2024 Annual Technology Baseline. Network access and disk space are required. The optional Trondheim comparison is disabled by default. Saved charts and tables are available without rerunning the analysis.

## Data credits

The sample combines 2020 rooftop area and capacity factors from [Joshi et al. (2024)](https://doi.org/10.5281/zenodo.11085013) under CC BY 4.0 with population estimates from [Schiavina et al. (2023), European Commission JRC](https://doi.org/10.2905/2FF68A52-5B5B-4A22-8F40-C41DA8332CFE). Transformations include area conversion, population aggregation and spatial matching. The paper and notebook document the remaining sources and assumptions.
