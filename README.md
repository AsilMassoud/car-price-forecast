# Will your car hold its value? (سيارتك: بتثبت ولا بتنزل؟)

Final project for the **Data Science with AI** program at CODED, presented live at the UNICODE Closing Ceremony 2026 at Boursa Kuwait.

When people buy a car they look at today's price, not at how much value the car will lose. This project predicts whether a used car's price will **drop by more than 5%** over about 3 years and 8 months, or **hold** its value. It also includes a small web app that forecasts the price itself at a date you pick.

**Live demo:** https://asilmassoud.github.io/car-price-forecast/

## Results

| | Accuracy |
|---|---|
| Always answer "drops" (baseline) | 52.6% |
| Random Forest, tested on car families it never saw | **74.4%** |

- Data: 26,098 cars after cleaning, from more than 1.5 million monthly prices.
- Price forecast (Random Forest regressor): average error of about **8%** when tested on past prices.
- Findings: newer cars lose value faster (91% of cars 5 years old or less dropped), and the brand matters (Honda held best, Land Rover worst).

## How it works

1. **Collect**: prices from the Brazilian FIPE table, downloaded from Kaggle with `kagglehub`.
2. **Clean**: one row per car, comparing its price in February 2023 with October 2026.
3. **Explore**: age, brand, engine size and gearbox against price change.
4. **Model**: decision trees, KNN and Random Forest compared with `GroupKFold`, so the same car family never appears in both training and testing.
5. **Deliver**: notebook, a mobile web app opened by QR code, a presentation and a video.

## Files

| Path | What it is |
|---|---|
| `car_price_forecast.ipynb` | Full notebook: data, cleaning, charts, models, evaluation |
| `data/cars_ready.csv` | The cleaned dataset used by the models |
| `docs/` | The web app (static HTML + the exported model), served by GitHub Pages |

## Run it

Open the notebook in Google Colab or Jupyter and choose **Run all**. It downloads the data from Kaggle by itself.

```sh
pip install pandas pyarrow kagglehub scikit-learn matplotlib seaborn gradio
```

## Data

[FIPE vehicle prices on Kaggle](https://www.kaggle.com/datasets/caiquedourado/fipe-ficha-tecnica-veiculos). Prices are in Brazilian reais and not adjusted for inflation.

*For learning purposes only. Not buying advice.*

## Tools

Python · Pandas · scikit-learn · Matplotlib · Seaborn · Gradio · HTML/JavaScript
