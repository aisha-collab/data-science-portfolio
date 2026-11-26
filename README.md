# Aisha Amirkyzy — Data Science & AI Portfolio

Hello! I am a senior Data Science student at SDU University, Founder & Lead of the SDU Data Community (230+ members), and an applied machine learning researcher. I enjoy turning messy real-world data into clear analytical insights, predictive models, and practical tools. My main interests lie in data analytics, statistical modeling, and applied AI for decision-making.

- **GitHub:** [github.com/aisha-collab](https://github.com/aisha-collab)
- **LinkedIn:** [linkedin.com/in/aisha-amirkizy](https://linkedin.com/in/aisha-amirkizy)
- **Email:** amirkyzyaisha@gmail.com

## Core Skills
* **Programming & Tech Stack:** Python (`pandas`, `NumPy`, `scikit-learn`, `statsmodels`, `PyTorch`), SQL, FastAPI, Docker, Git/GitHub.
* **Data Science & AI:** Machine Learning, Logistic Regression, Deep Learning (Recurrent Neural Networks / LSTM), Natural Language Processing (text analysis), Data Collection.
* **Analytics & Visualization:** Streamlit, Google Looker Studio, Exploratory Data Analysis (data exploration), Data Visualization & Storytelling.
* **Project Delivery:** Stakeholder Communication, Requirements Gathering, Task Prioritization.

---

## Projects

### 1. Almaty Parking Monitor (`almaty-parking-monitor`)
* **Question:** How can we systematically track urban parking availability and spatial distribution across Almaty?
* **Data:** Collected from 2GIS location data using a spatial search grid; one row represents a parking location record (212 deduplicated parking locations; source: [2GIS](https://2gis.kz/)).
* **Method:** Built a Python data-collection script, processed geographic coordinates across grid cells, and connected automated alert messages via WhatsApp (Twilio).
* **Main Result:** Created a working monitoring pipeline that gathers spatial parking records and sends automated notifications. A plot of parking counts by district/grid cell with clear titles, axis labels, and location counts summarizes the spatial distribution.
* **What I Learned:** I learned how to collect external location data reliably, clean duplicate records, and connect data scripts to automated alerts.
* **Code & Resources:** [View Project on GitHub](https://github.com/aisha-collab/almaty-parking-monitor)

### 2. Chicago Food Inspections — Predictive Risk Modeling (SDS 307)
* **Question:** Can we predict whether a food establishment will pass or fail a health inspection using violation counts, inspection timing, location, and establishment attributes?
* **Data:** Official *Chicago Food Inspections* dataset from the [Chicago Data Portal](https://data.cityofchicago.org/Health-Human-Services/Food-Inspections/4ijn-s7e5/about_data); one row represents one sanitary inspection event (`16,935` cleaned rows and `13` modeling features after encoding, with `5,081` rows in the test set). Here, **Positive (`y = 1`)** means **Pass** and **Negative (`y = 0`)** means **Fail**.
* **Method:** Trained a binary logistic regression model (a classification model that estimates probability) with L2 regularization (a penalty that keeps model weights stable and reduces overfitting) in `scikit-learn`, using `StandardScaler` to put features on a comparable scale and a stratified 70/30 train-test split.
* **Main Result:** At a `0.5` probability threshold, the full model reaches **81.72%** test accuracy (`C = 1`), with total violation count being the strongest predictor of passing odds. On the test set, the model produces `719` false positives (predicting `Pass` when actual is `Fail`) and `210` false negatives (predicting `Fail` when actual is `Pass`), where false positives carry a higher public-health cost. See the confusion matrix (`confusion_matrix.png`) with title and labeled axes in the project folder.
* **What I Learned:** I saw how class imbalance (`74.60%` pass vs. `25.40%` fail) affects error types and why error costs must be weighed carefully in public-health screening.
* **Code & Resources:** [View Project Folder & Notebook](./projects/chicago_inspections/)

### 3. Emotion Classification — Deep Learning Model (`emotion-classifier-project`)
* **Question:** How can we classify emotions from short text messages using a neural network that reads words in sequence?
* **Data:** Labeled text dataset where each row is a text message/sentence paired with an emotion label and text features (see project repository for dataset details and links).
* **Method:** Built a text classification pipeline in `PyTorch` using tokenization (splitting text into tokens/words), numerical encoding, and a Recurrent Neural Network / Long Short-Term Memory (LSTM) architecture designed for word sequences.
* **Main Result:** Trained and evaluated a sequence neural network that predicts emotion categories from text inputs. A summary chart of model accuracy/loss or emotion class predictions with a title, axis labels, and units illustrates model performance.
* **What I Learned:** I practiced preparing text data for neural networks and training sequence models (`RNN`/`LSTM`) in `PyTorch`.
* **Code & Resources:** [View Project on GitHub](https://github.com/aisha-collab/emotion-classifier-project)

---

## Experience, Certifications & Achievements
* **SDU Data Community (2024 – Present):** Founder & Lead; grew the student community to 230+ members and onboarded 20 mentors.
* **SDU AI Lab (2025 – Present):** AI / ML Researcher; built machine learning pipelines and services using FastAPI and Docker.
* **Freedom Course Scholar (2025 – 2026):** Sponsored by Freedom Holding Corp.; created analytics dashboards and presented at Freedom Demo Day 2026.
* **Certifications:** Completed online courses/specializations in predictive analytics, optimization methods, SQL performance tuning, and programming (listed on CV/LinkedIn).
* **Hackathon Achievement:** 2nd Place, Freedom Ecosystem Challenge Hackathon 2026.
```[cite: 2, 3, 4]
