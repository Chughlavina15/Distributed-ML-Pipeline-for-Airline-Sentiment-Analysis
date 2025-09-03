# Tweet Processing & Classification using Pipelines

This project processes a dataset of Tweets about US airlines and classifies their sentiment as **positive**, **neutral**, or **negative** using a **logistic regression classifier** built with **Spark ML pipelines**.

---

## 📊 Dataset

The dataset used in this project is publicly available on Kaggle:

🔗 [Twitter US Airline Sentiment Dataset](https://www.kaggle.com/crowdflower/twitter-airline-sentiment)

---

## 🎯 Objective

The goal is to build a complete pipeline that:
- Loads and cleans the tweet dataset
- Pre-processes the text
- Trains a logistic regression model with hyperparameter tuning
- Evaluates classification metrics
- Writes the results to an output file

---

## 📁 Program Inputs

The program takes two arguments:

1. **Input Path**: Path to the input dataset (e.g., a public location like AWS S3)
2. **Output Path**: Path to store the output file (e.g., a public location like AWS S3)

---

## 🔄 Pipeline Steps

All steps must be implemented as part of a **Spark ML pipeline**, not individually.

### 1. **Loading**
- Load the dataset from the path specified in argument 1
- Remove rows where the `text` field is null

### 2. **Pre-Processing**
The following stages are applied:

- **Stop Words Removal**  
  Remove common stop words from the tweet text  
  📌 *Use:* `org.apache.spark.ml.feature.StopWordsRemover`

- **Tokenization**  
  Convert each tweet into individual words  
  📌 *Use:* `org.apache.spark.ml.feature.Tokenizer`

- **Term Hashing (TF)**  
  Convert words into term-frequency vectors  
  📌 *Use:* `org.apache.spark.ml.feature.HashingTF`

- **Label Conversion**  
  Convert string labels (e.g., `"Positive"`) into numeric format  
  📌 *Use:* `org.apache.spark.ml.feature.StringIndexer`

> 🛠️ **Note**: These steps must be chained in a `Pipeline` object and applied to the dataset to generate a transformed dataset.

---

### 3. **Model Creation**
- Build a **logistic regression** classifier
- Use `ParamGridBuilder` for tuning hyperparameters
- Use `CrossValidator` to find the best model parameters  
📌 *Reference:* [Spark ML API Docs](https://spark.apache.org/docs/2.2.0/api/scala/index.html)

---

### 4. **Model Testing & Evaluation**
- Train and test the model on the dataset
- Output classification evaluation metrics such as **accuracy**, **precision**, **recall**, etc.  
📌 *Reference:* [Multiclass Evaluation Metrics](https://spark.apache.org/docs/2.2.0/mllib-evaluation-metrics.html)

---

### 5. **Output**
- Write the evaluation metrics to a file at the location specified in argument 2

---

## 🧪 Technologies Used
- Apache Spark (MLlib)
- Scala / PySpark (depending on your implementation)
- Logistic Regression
- Spark ML Pipelines

---

## 📎 Example Usage

```bash
spark-submit tweet_classifier.py s3://my-bucket/input.csv s3://my-bucket/output_metrics.txt
