# Play Store App Insights with PySpark

A PySpark job that profiles a dataset of Android apps from the Google Play Store and counts how many apps fall into each combination of attributes, such as genre, price range, install range, rating band and release-year range.

Built as a take-home data engineering challenge.

---

## 🎯 The task

Given a CSV of Play Store apps (36 columns), write a PySpark job that answers questions like:

- *How many free apps in a given genre were released in a given year range?*
- *How many ad-supported apps fall in a certain price range and rating band and were released in a certain year?*

**Requirements**

| # | Requirement |
|---|---|
| 1 | Use **PySpark** |
| 2 | **Bucket numerical fields** into a reasonable number of bins, e.g. years as `[2000-2005]`. Only fields with at least 20 unique values need binning |
| 3 | Choose **at least 12 columns** and count apps across their combinations |
| 4 | Combinations below **2% of total volume** may be filtered out |
| 5 | Output a **CSV** where one column holds the attribute combination as `name=value` pairs separated by `;` and another holds the count |

**Example output**

```
Price=[4-5]; genre=Art & Design; Installs=[10000-100000], 100
Year=[2005-2010], 1000
```

---

## 🧠 Approach

```
playstore.csv ──► Spark read ──► dynamic binning ──► group-by on 12 attributes ──► format name:value ──► results.csv
```

1. **Ingest.** Read the CSV with Spark, handling multi-line text fields and escaped quotes, with schema inference.
2. **Dynamic binning.** For each numeric field, compute its min and max and derive a bin size that splits the range into *N* equal-width buckets (10 by default, 5 for release year). Each value is replaced with a range label like `[2010-2015]`.
3. **Feature selection.** These 12 columns were chosen:

   | Categorical / flags | Binned numeric |
   |---|---|
   | `sale`, `free`, `genre`, `offersIAP`, `adSupported`, `containsAds` | `minInstalls`, `price`, `ratings`, `reviews`, `score`, `releasedYear` |

4. **Aggregate.** Group by all 12 attributes and count distinct apps (`appId`) in each combination.
5. **Format and export.** Turn each attribute into a `column:value` string, join them with `; ` into one `name` column, and write `name, count` to `results.csv`.

---

## 🛠️ Tech stack

- **PySpark / Spark SQL**: DataFrame transformations, aggregations, CSV I/O
- **Google Colab**: development environment (Java 8 + PySpark installed in the notebook)

---

## ▶️ How to run

**Option A: Google Colab (easiest)**
1. Open `Assignment/Segwise_Assignment.ipynb` in [Google Colab](https://colab.research.google.com/).
2. Upload your data file as `playstore.csv`, or mount Google Drive and update the path in the read cell.
3. Run all cells. The output is written to `results.csv/`.

**Option B: Run locally**
```bash
# Requires Java 8+ and Python 3
pip install pyspark jupyter
# place playstore.csv next to the notebook
jupyter notebook Assignment/Segwise_Assignment.ipynb
```
Skip the first cell (the `pip`/`apt` installs written for Colab) when running locally.

---

## 📄 Input schema (columns used)

| Column | Type | Treatment |
|---|---|---|
| `appId` | string | key for counting |
| `sale`, `free`, `offersIAP`, `adSupported`, `containsAds` | int (0/1) | used as-is |
| `genre` | string | used as-is |
| `minInstalls` | long | binned (10) |
| `price` | double | binned (10) |
| `ratings`, `reviews` | int | binned (10) |
| `score` | double | binned (10) |
| `releasedYear` | int | binned (5) |

<details>
<summary>Full input schema (36 columns)</summary>

`_c0`, `appId`, `developer`, `developerId`, `developerWebsite`, `free`, `genre`, `genreId`, `inAppProductPrice`, `minInstalls`, `offersIAP`, `originalPrice`, `price`, `ratings`, `len screenshots`, `adSupported`, `containsAds`, `reviews`, `releasedDayYear`, `sale`, `score`, `summary`, `title`, `updated`, `histogram1`–`histogram5`, `releasedDay`, `releasedYear`, `releasedMonth`, `dateUpdated`, `minprice`, `maxprice`, `ParseReleasedDayYear`

</details>

---

## 📌 Notes and next steps

- **2% filter:** the filter is in the notebook but commented out, because the unfiltered output was already a manageable size. Uncomment it to apply the threshold.
- **All subsets of the 12 columns:** the current job counts the full 12-column combination. Spark's `cube()` would produce counts for every subset (about 2¹² groupings) in one pass. That's the natural next step.
- **Output format:** pairs are currently written as `column:value`. Switching to `column=value` would match the spec exactly.
- **Productionizing:** convert the notebook to a `spark-submit` script and run it on AWS Glue or EMR, reading from and writing to S3.
