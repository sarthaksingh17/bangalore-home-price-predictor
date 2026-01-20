\# Bangalore Home Price Predictor

This is a Machine Learning + Flask web application that predicts house prices in Bangalore based on user inputs like \*\*square feet, BHK, bathrooms, and location\*\*.



---



\##  Project Workflow



\###  1. Data Cleaning \& Preprocessing

\- Removed unnecessary columns and handled missing values

\- Cleaned and formatted location names

\- Removed outliers (like extremely high/low price per sqft)

\- Performed feature engineering (BHK, sqft, bath, location one-hot encoding)



\###  2. Model Building

\- Used \*\*Linear Regression\*\* for house price prediction

\- Trained the model on the cleaned dataset

\- Saved the trained model and columns using:

&nbsp; - `pickle` (model)

&nbsp; - `columns.json` (feature columns)



\###  3. Web App Development (Flask)

\- Built a Flask server to load the model and serve predictions

\- Created API endpoints:

&nbsp; - `/get\_location\_names` → returns all locations

&nbsp; - `/predict\_home\_price` → returns estimated price



\###  4. Frontend (HTML, CSS, JavaScript)

\- Created a basic UI form where the user can enter inputs

\- Used JavaScript + jQuery (`$.get` \& `$.post`) to connect frontend with Flask backend

\- Displayed predicted price dynamically on the webpage



---



\## 🛠️ Tech Stack Used

\- \*\*Python\*\*

\- \*\*Pandas, NumPy\*\* (data cleaning \& preprocessing)

\- \*\*Scikit-learn\*\* (Linear Regression model)

\- \*\*Flask\*\* (backend server)

\- \*\*HTML, CSS, JavaScript\*\* (frontend)

\- \*\*Git \& GitHub\*\* (version control)



---





