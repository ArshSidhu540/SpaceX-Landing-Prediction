# SpaceX Falcon 9 First Stage Landing Prediction

## 🚀 Project Overview
The goal of this project is to predict whether the Falcon 9 first stage will land successfully. SpaceX significantly reduces launch costs (to approximately $62 million) by reusing the first stage of their rockets. By utilizing machine learning to predict landing outcomes, we can determine the price of a launch and provide valuable insights for potential competitors or stakeholders.

## 📊 Key Research Questions
1. How do variables like payload mass, launch site, and orbit affect the success of a first-stage landing?
2. Can we accurately predict a successful landing based on historical launch data?
3. What is the geographical relationship between launch sites and infrastructure (highways, railways, coastlines)?

## 📁 Project Structure & Data Pipeline
The project is organized into a sequential pipeline representing the full Data Science lifecycle:

### 1. Data Collection & Wrangling
* **API Integration:** Pulled historical data from the SpaceX REST API.
* **Web Scraping:** Scraped Wikipedia to gather Falcon 9 and Falcon Heavy launch records.
* **Wrangling:** Cleaned data, handled missing values, and engineered the target "Class" variable (1 = Success, 0 = Failure).

### 2. Exploratory Data Analysis (EDA)
* **SQL Analysis:** Used SQL to query the dataset for insights on total payload mass and success rates per launch site.
* **Visual Analysis:** Used Seaborn and Matplotlib to identify trends between Flight Number and Launch Site success.

### 3. Geospatial & Visual Analytics
* **Interactive Maps:** Built interactive maps using **Folium** to visualize launch site locations.
* **Proximity Analysis:** Calculated distances to coastlines and cities to understand site selection logic.
* **Dashboard:** Built a **Plotly Dash** application featuring:
    * Dropdown menus for site-specific filtering.
    * Payload range sliders to analyze correlation between weight and landing success.

### 4. Machine Learning Prediction
* Standardized the data and split it into training and testing sets.
* Tuned hyperparameters using `GridSearchCV` for four models:
    * **Logistic Regression**
    * **Support Vector Machine (SVM)**
    * **Decision Tree**
    * **K-Nearest Neighbors (KNN)**
* Evaluated models using Confusion Matrices and Accuracy Scores to identify the best performer.

## 🛠️ Tech Stack
* **Languages:** Python (Pandas, NumPy)
* **Visualization:** Matplotlib, Seaborn, Folium, Plotly Dash
* **Database:** SQL (SQLite)
* **Machine Learning:** Scikit-learn
* **Tools:** Jupyter Notebooks, BeautifulSoup (Web Scraping)

## 📈 Results Summary
* All models performed similarly on the test set, with **Decision Tree** and **KNN** showing high accuracy during training.
* Success rates improved significantly as flight numbers increased, indicating a learning curve in SpaceX's recovery technology.
* Launch sites are strategically placed near coastlines to minimize risk during landing attempts.

## ⚙️ Installation
1. Clone the repository:
   ```bash
   git clone [https://github.com/YOUR_USERNAME/SpaceX-Landing-Prediction.git](https://github.com/YOUR_USERNAME/SpaceX-Landing-Prediction.git)
