Auto MPG Prediction with Random Forest Regressor
This project focuses on predicting the fuel efficiency (miles per gallon - MPG) of cars based on various car features using a Random Forest Regressor model. It utilizes data from the Auto MPG dataset and demonstrates how to preprocess the data, train a model, and make predictions.
Features
Cylinders
Displacement
Horsepower
Weight
Acceleration
Model Year
Origin (Categorized into 3 origins: 1, 2, and 3)
Libraries Used
pandas: Data manipulation and analysis
numpy: Handling arrays and mathematical operations
sklearn: 
RandomForestRegressor: For building the regression model
train_test_split: For splitting data into training and testing sets
StandardScaler: For scaling data
mean_squared_error: For evaluating the model
joblib: For saving and loading the model and scaler
tkinter: For building a simple graphical user interface (GUI) to predict MPG based on user input
Dataset
This project uses the Auto MPG dataset, which contains information about various car attributes such as engine specifications, weight, acceleration, and more. The target variable is the MPG (miles per gallon) of the car.
Workflow
1. Data Preprocessing
Load the Auto MPG dataset.
Handle missing data (e.g., horsepower column is converted to numeric and missing values are handled).
Identify and remove outliers using the Interquartile Range (IQR) method.
Convert categorical variables (e.g., the origin column) into dummy variables.
2. Feature Engineering
Split the data into features (x) and target (y).
Standardize the data using StandardScaler to improve the performance of the model.
3. Model Training
Train a Random Forest Regressor model to predict MPG.
Save the trained model and scaler using joblib for later use.
4. Model Evaluation
Use Mean Squared Error (MSE) to evaluate the model's performance on the test data.
Root Mean Squared Error (RMSE) is also calculated for more interpretable results.
5. GUI for Predictions
A Tkinter GUI is created to allow users to input car features and receive an MPG prediction.
How to Use
Run the code:
Install the required libraries by running: pip install -r requirements.txt 
Make Predictions:
The program will ask for the following inputs: 
Cylinders
Displacement
Horsepower
Weight
Acceleration
Model Year
Country of origin
Once all inputs are provided, the program will predict the MPG of the car using the trained Random Forest model.
GUI:
A GUI (built with Tkinter) is provided to make predictions without needing to run the code directly in a terminal. Simply run the script to open the GUI window.
Example Prediction
Input:
Cylinders: 4
Displacement: 160
Horsepower: 110
Weight: 2700
Acceleration: 15
Model Year: 82
Origin: 1 (USA)
Output:
Predicted MPG: 22.45
Model Evaluation
The model's performance is evaluated using:
Mean Squared Error (MSE): Indicates how well the model's predictions match the actual values.
Root Mean Squared Error (RMSE): The square root of MSE, providing a more interpretable result in the same units as the target variable (MPG).
Files Included
auto-mpg.csv: The original dataset.
random_forest_model.auto-mpg.joblib: The trained Random Forest Regressor model.
scaler.auto-mpg.joblib: The saved scaler used for standardizing input features.
auto_mpg_prediction.py: The Python script to load the model, make predictions, and create the GUI.
Future Improvements
Try using other regression algorithms (e.g., Linear Regression, Gradient Boosting).
Add more features to improve prediction accuracy.
Optimize the Random Forest model using hyperparameter tuning (e.g., GridSearchCV).
How to Run
Clone the repository:
git clone https://github.com/YourUsername/auto-mpg-prediction.git cd auto-mpg-prediction
Install dependencies:
pip install -r requirements.txt 
Run the GUI:
python auto_mpg_prediction.py 
License
This project is licensed under the MIT License - see the LICENSE file for details.
