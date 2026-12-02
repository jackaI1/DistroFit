# DistroFit

DistroFit fits probability distributions to a dataset, picks the best one using data
it hasn't seen, and exports a report that shows exactly how. I built it because I
wanted to check which curve still fit when I tried it on measurements it hadn't been
fitted to.

https://github.com/user-attachments/assets/22ecb55e-d376-41b3-9a65-00a335085e1f

## What it does

A histogram groups measurements into bars so I can see their spread. Several curves
can look right against those bars, so I wanted a fairer check. DistroFit fits each of
up to 14 candidate distributions to part of the data, then scores them on the part it
set aside. I can inspect the tails, try a new sample against the same fitted curves,
adjust a curve by hand, and save everything as a PDF that includes the data and
settings used.

It runs locally and needs no account. It accepts a numeric CSV column, pasted
numbers or a generated sample.

## Run it

Use Python 3.12. From the repository root:

```sh
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m streamlit run DistroFit.py --server.address=127.0.0.1 --server.port=8501 --server.headless=true --browser.gatherUsageStats=false
```

Open <http://127.0.0.1:8501>. Choose Sample Data or upload a CSV, then use Auto-Fit to
compare curves. **Tail & Q-Q** checks the extremes, **Scenario** tries new numbers
against the same fitted curves, and **Manual** lets me adjust a curve myself.
**Download reproducible report** saves the analysis and its data as a PDF. Stop the
app with Ctrl-C. Reports contain the input values, so keep private exports private.

### From the command line

I can run the same fit and save it without opening the app:

```sh
python compare_distributions.py fit --sample --out /tmp/distrofit-comparison
python compare_distributions.py verify /tmp/distrofit-comparison
```

This saves a PDF, the full calculation as JSON and a CSV of scores. `verify` checks the
files and recalculates the saved scores without refitting. Each run needs a new
output folder. [The comparison guide](docs/saved-comparisons.md) covers using my own
CSV files.

For a file too large to load at once, add `--sample-size`. DistroFit then reads the
file 100,000 rows at a time and keeps a random sample of that many rows, where every
row has the same chance of being picked. Memory use stays about the same whether the
file has thousands of rows or millions. The report records how many rows were read
and skipped, and the seed, so the sample can be explained later.

```sh
python tools/make_large_csv.py --rows 2000000 --out /tmp/distrofit-large/measurements.csv
python compare_distributions.py fit --input /tmp/distrofit-large/measurements.csv \
  --column Gamma_Measurement --sample-size 5000 --out /tmp/distrofit-large-fit
```

The fit then uses the sample, not every row, so the winner can differ from a full fit.

## How it works

1. **Split the data.** A seeded random split sets aside 25% of the measurements by
   default.
2. **Fit each candidate.** SciPy fits each selected distribution by maximum
   likelihood, using the training part only.
3. **Rank on the held-out part.** With the fitted parameters frozen, each curve is
   scored by its average negative log-likelihood on the set-aside data. Lowest wins.
   AIC, BIC and histogram error are shown alongside for comparison.
4. **Check the tails.** It compares how many held-out values fall above the
   training 95th percentile with how many each curve predicts, and draws Q-Q and
   residual plots.
5. **Export.** The PDF records the method, package versions, every observation, the
   split, the parameters, scores and plots.

[How the analysis works](docs/analysis.md) explains each step in more detail. One
random split can change the winner, and a good score doesn't prove a curve describes
the real process.

## Tests

```sh
python -m pip install -r requirements.txt -r requirements-dev.txt
python -m pytest -q
```

The tests use generated samples. They cover the fitting and scoring calculations, the
app controls, the PDF export, the command-line save and verify steps, and the
large-file sampler. GitHub Actions runs them on each pull request, along with the
command-line examples above.

## License

MIT; see [LICENSE](LICENSE). Dependency terms, including native libraries and fonts,
are in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
