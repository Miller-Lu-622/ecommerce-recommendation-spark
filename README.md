# E-commerce Product Recommendation with Spark

Group project for COMPSCI 752 (Big Data Management) at the University of Auckland, 2025. The team built and compared collaborative filtering recommenders for e-commerce products on Spark, using Amazon product ratings stored in HDFS.

Originally developed in [susie682/Recommendation_Algorithm](https://github.com/susie682/Recommendation_Algorithm). This copy keeps the full commit history, so each team member's work is attributed to them.

## My part

I wrote the Spark pipeline in `src/`:

- **Data preparation** (`data_cleaning.py`, `check_cleaning_data.py`): cuts smaller working datasets from the cleaned ratings in HDFS and maps user and product IDs to integer indexes for Spark ML.
- **ALS recommender** (`als.py`, `test.py`): trains Spark ML's ALS model on the cleaned data, evaluates it with RMSE, and produces top N recommendations per user.
- **Matrix factorisation baseline** (`run_svd_from_cleaned_data.py`, `test_svd.py`): trains the RDD-based MLlib factorisation model on the same data so the two approaches can be compared on RMSE and run time.

The demo scripts in the repository root, the sample CSVs, and the slides and topic document were made by other team members.

## Running it

You need Spark 3 with PySpark and an HDFS instance at `hdfs://localhost:8020` holding the cleaned data. Change the paths at the top of each script if your setup differs.

```bash
spark-submit src/data_cleaning.py
spark-submit src/als.py
spark-submit src/run_svd_from_cleaned_data.py
```

## Tech stack

Python, Apache Spark (Spark ML and MLlib), HDFS
