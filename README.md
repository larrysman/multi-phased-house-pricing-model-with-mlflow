## HOUSE PRICING PREDICTION USING MULTI-PHASED MODELS AND MLFLOW EXPERIMENTATION

The work is essentially to set up a simple end-to-end machine learning prediction workflow and complete ML project lifecycle.
A simple house pricing dataset was downloaded from kaggle for the purpose of this project.
The scope covers the following:
  1. Data Collection
  2. Data Pipeline
  3. Model Training
  4. Model Evaluation
  5. Model Deployment
  6. Model in Production

#### PIP INSTALL REQUIREMENTS.TXT
```bash
pip install -r requirements.txt
```

##### MLFLOW EXPERIMENTATION

###### Experimentation:
![alt text](image.png)

###### Models Comparison:
![alt text](image-2.png)

###### Metrics Evaluations:
![alt text](image-3.png)

###### `Gradient Boosting Regressor Best Model`
![alt text](image-4.png)

###### Registered Models:

![alt text](image-5.png)

This allows the user to input the best model run id in order to be able to register the model.

![alt text](image-1.png)

```bash
# Loading the registered model for onward prediction
model_latest_version = model_registered.version
print(f"Latest Model Version: {model_latest_version}")
model_uri = f"models:/{model_name}/{model_latest_version}"
loaded_latest_model = mlflow.sklearn.load_model(model_uri)


Y_PRED = loaded_latest_model.predict(X_test)
Y_PRED[:5]


# Loading model using aliases as indicated after model is registered

model_uri = f"models:/{model_name}@new_student"
loaded_latest_model = mlflow.sklearn.load_model(model_uri)


Y_PRED = loaded_latest_model.predict(X_test)
Y_PRED[:5]
```

###### PUSH TO PRODUCTION
![alt text](image-6.png)


###### DOWNLOAD AND USE THE MODEL IN PRODUCTION TO MAKE PREDICTION

![alt text](image-7.png)


Please note that, the piece of work is a simple end-to-end ML project lifecycle with MLflow integration.

Would you like me to design, and develop end-to-end Machine Learning solutions that drive the decison-making process in your next project, reach out now:

Email: `larrysman2004@yahoo.com`

Phone: `+33745659524`

Thank you!!!

©️O L A L Y T I C S








