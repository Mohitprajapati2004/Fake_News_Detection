# 📰 Fake News Detection using Python

A machine learning project designed to detect **fake news articles** using **Natural Language Processing (NLP)** and **supervised learning models**.
This project aims to automatically classify news as *real* or *fake* based on its textual content.

---

## 🚀 Features

* Detects fake and real news articles using machine learning models
* Preprocessing pipeline for text cleaning, tokenization, and stop-word removal
* Feature extraction using **TF–IDF Vectorization**
* Multiple ML models trained and evaluated (Logistic Regression, Naive Bayes, Random Forest, etc.)
* Achieved high accuracy with optimized hyperparameters
* Optionally includes a simple **Flask** or **Streamlit web app** for live testing
* Well-documented code with step-by-step comments

---

## 🧠 Tech Stack

* **Language:** Python 🐍
* **Libraries:**

  * `pandas`, `numpy` – Data handling and analysis
  * `scikit-learn` – Model training and evaluation
  * `nltk` / `spaCy` – Natural Language Processing
  * `matplotlib`, `seaborn` – Data visualization
  * `Flask` or `Streamlit` – Web deployment

---

## 📊 Project Workflow

1. **Data Collection:**
   Used open-source datasets like the *Fake and Real News Dataset* (Kaggle) containing labeled news headlines and text.

2. **Data Preprocessing:**

   * Removed punctuations, HTML tags, and stopwords
   * Performed tokenization and lemmatization
   * Converted text into numerical features using **TF–IDF**

3. **Model Building:**

   * Trained multiple models (Logistic Regression, Naive Bayes, Random Forest)
   * Evaluated using accuracy, precision, recall, and F1-score
   * Selected the best-performing model for deployment

4. **Model Evaluation:**

   * Confusion matrix for visual performance
   * Compared multiple models side by side

5. **Web Application (Optional):**

   * Integrated a user-friendly interface using **Flask** or **Streamlit**
   * Users can input a news headline or paragraph and get instant classification results

---

## 📈 Model Performance

| Model               | Accuracy | Precision | Recall | F1-Score |
| ------------------- | -------- | --------- | ------ | -------- |
| Logistic Regression | 0.95     | 0.94      | 0.96   | 0.95     |
| Naive Bayes         | 0.93     | 0.92      | 0.94   | 0.93     |
| Random Forest       | 0.94     | 0.93      | 0.95   | 0.94     |

*(These scores may vary depending on the dataset and preprocessing steps.)*

---

## ⚙️ Installation & Setup

Clone the repository

```bash
git clone https://github.com/Mohitprajapati2004/Fake_News_Detection.git
cd fake-news-detector
```

Create and activate a virtual environment (optional)

```bash
python -m venv venv
venv\Scripts\activate    # Windows
source venv/bin/activate # macOS/Linux
```

Install dependencies

```bash
pip install -r requirements.txt
```

Run the model script

```bash
python main.py
```

Or launch the web app (if included):

```bash
streamlit run app.py
```

## 🔍 Future Enhancements

* Integrate **Transformer-based models** (BERT, DistilBERT) for improved accuracy
* Add **real-time web scraping** to analyze live news sources
* Build **API endpoints** for external integration
* Implement **explainable AI (XAI)** to visualize model reasoning

---

## 🤝 Contributing

Contributions are always welcome!

1. Fork this repository
2. Create a new branch (`feature/new-feature`)
3. Commit your changes
4. Push to your branch and submit a Pull Request

---

## 🧾 License

This project is licensed under the [MIT License](LICENSE).

---

## 🔗 Connect

👤 **Your Name**
📧 Email: stu.mohit11@gmail.com
💼 LinkedIn: www.linkedin.com/in/mohit-prajapati03
💻 GitHub: https://github.com/Mohitprajapati2004

---

Would you like me to include a **requirements.txt** file content (listing all Python libraries) to go with this README too?

