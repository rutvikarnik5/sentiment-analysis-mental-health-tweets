#
sentiment-analysis-mental-health-tweets
Analyzing Public Perception and Sentiment Towards Mental Health on Social Media

## Sentiment Analysis Setup

### Required Libraries

Install the required Python libraries:

```bash
pip install pandas numpy matplotlib seaborn nltk textblob scikit-learn tqdm scipy statsmodels
```

### Dataset

Download the [Mental Health Awareness Campaign Twitter Dataset](https://www.kaggle.com/datasets/zoegreenslade/twittermhcampaignsentmentanalysis).

If the above link does not work, download the four datasets from here: [Mental Health Datasets on Google Drive](https://drive.google.com/drive/folders/1GD3OIsYUXQOo9zUdTz4FU5fXo-wlWPrV?usp=sharing)

Create a `data` folder in the repository root and place the following files inside:

- EDAW.csv
- MHAW.csv
- OCD.csv
- UMHD.csv

### Running the Analysis

1. Open `notebooks/sentiment_analysis.ipynb`.
2. Ensure the notebook's working directory is `notebooks`.
3. Run the cells sequentially.
4. Allow sufficient time for VADER and TextBlob to process all 725,914 tweets.

The `sentiment_evaluation_labels.csv` file contains the reference sentiment labels for the 80-tweet evaluation sample. Reproducing the evaluation requires the original dataset ordering and random seed of 42.

### Outputs

- Overall sentiment distributions
- Campaign-level sentiment comparisons
- Model performance metrics
- Confusion matrices
- Error analysis
- Threshold sensitivity analysis

Generated CSV files are saved in the data directory. Saved visualizations are available in the notebooks directory.
