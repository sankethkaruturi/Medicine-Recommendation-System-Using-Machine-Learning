# 🏥 Personalized Medical Recommendation System  

[![](https://img.shields.io/badge/Python-FFD43B?style=for-the-badge&logo=python&logoColor=darkgreen)](https://www.python.org)  [![](https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white)](https://flask.palletsprojects.com)  [![](https://img.shields.io/badge/scikit_learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)](https://scikit-learn.org/stable/)  [![](https://img.shields.io/badge/Pandas-2C2D72?style=for-the-badge&logo=pandas&logoColor=white)](https://pandas.pydata.org)  [![](https://img.shields.io/badge/Numpy-777BB4?style=for-the-badge&logo=numpy&logoColor=white)](https://numpy.org)  [![](https://img.shields.io/badge/conda-342B029.svg?&style=for-the-badge&logo=anaconda&logoColor=white)](https://www.anaconda.com)  

---

## 🩺 Introduction  

Healthcare is a vital part of human well-being, but quick and reliable **medical guidance** is often limited by access and resources. This project builds a **Personalized Medical Recommendation System** powered by **machine learning** that:  

- Predicts potential **diseases** based on user-input symptoms.  
- Suggests **top medicines, precautionary measures, and diet plans**.  
- Recommends **workout routines** for better recovery and lifestyle management.  
- Provides results through a **Flask web app**, ensuring accessibility from anywhere.  

<img src="https://github.com/sankethkaruturi/Images/blob/d4e3b842bc2137d905c7b097d1514579b809eeda/Project%20Thumbnails/medical_recommendation.jpg" width="900"/>  

---

## 🔍 Problem Statement  

Early diagnosis and preventive measures are crucial to avoid severe health risks. However, challenges arise due to:  

1. **Symptom overlap** between multiple diseases.  
2. Lack of immediate access to doctors for preliminary guidance.  
3. Need for **personalized recommendations** beyond just predicting diseases.  
4. Maintaining **data security and patient privacy**.  

This system addresses these challenges using an **end-to-end ML pipeline** integrated with structured datasets.  

---

## 📊 Datasets  

The system leverages multiple curated datasets:  

- `Training.csv` → Symptom-to-disease mapping for supervised learning.  
- `symptoms_df.csv` → List of symptoms used for prediction.  
- `medications.csv` → Recommended medicines for each disease.  
- `precautions_df.csv` → Preventive measures for predicted diseases.  
- `diets.csv` → Suggested dietary routines.  
- `description.csv` → Textual disease descriptions for context.  
- `Symptom-severity.csv` → Severity scores of symptoms (weighted in predictions).  

---

## ⚙️ Machine Learning & Approach  

1. **Symptom Encoding** → Symptom severities converted to vector representations.  
2. **ML Algorithms** → Supervised learning models trained on disease classification.  
3. **Prediction Engine** → Predicts the most probable disease based on input symptoms.  
4. **Recommendation Layer** → Fetches:  
   - Top 5 **medications**  
   - **Precautionary measures**  
   - **Diet plans**  
   - **Workout routines**  

---

## 📈 Evaluation  

Since this is a **multi-class classification problem**, we use:  

- [Accuracy](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.accuracy_score.html)  
- [Precision](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.precision_score.html)  
- [Recall](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.recall_score.html)  
- [F1 Score](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.f1_score.html)  
- [Classification Report](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.classification_report.html)  

---

## 🚀 Flask App Integration  

The **Flask-based web app** allows users to:  

- Input symptoms in a simple UI.  
- View disease predictions instantly.  
- Get **personalized recommendations** in a structured output format.  

---

## 🛠 Future Scope  

- Deploy model as a **cloud-based API** for real-time healthcare apps.  
- Integrate with **wearables (Fitbit, Apple Health, etc.)** for continuous monitoring.  
- Explore **LLM-powered medical chatbots** for interactive guidance.  
- Expand dataset with **real hospital/clinical records** for improved generalization.  

---

## 💻 Directions to Download & Run  

1. You'll have to download and install Git which could be used for cloning the repositories that are present. The link to download Git is https://git-scm.com/downloads.
 
&emsp;&emsp; <img src = "https://github.com/Sankethprasad09/Images/blob/68ec804a501be2c8861643e707166d33a5d0ccd2/washington_bike_prediction_images/Screenshot%20(14).png" width = "600"/>
 
2. Once "Git" is downloaded and installed, you'll have to right-click on the location where you would like to download this repository. I would like to store it in the "Git Folder" location. 

&emsp;&emsp; <img src = "https://github.com/Sankethprasad09/Images/blob/68ec804a501be2c8861643e707166d33a5d0ccd2/washington_bike_prediction_images/Screenshot%20(15).png" width = "600" />

3. If you have successfully installed Git, you'll get an option called "Gitbash Here" when you right-click on a particular location. 

&emsp;&emsp; <img src = "https://github.com/Sankethprasad09/Images/blob/68ec804a501be2c8861643e707166d33a5d0ccd2/washington_bike_prediction_images/Screenshot%20(16).png" width = "600" />


4. Once the Gitbash terminal opens, you'll need to write "Git clone" and then paste the link to the repository.

5. The link to the repository can be found when you click on "Code" (Green button) and then, there would be an HTML link just below. Therefore, the command to download a particular repository should be "Git clone HTML" where the HTML is replaced by the link to this repository. 

&emsp;&emsp; <img src = "https://github.com/Sankethprasad09/Images/blob/68ec804a501be2c8861643e707166d33a5d0ccd2/washington_bike_prediction_images/Screenshot(17).png" width = "600" />

6. After successfully downloading the repository, there should be a folder with the name of the repository as can be seen below.

&emsp;&emsp; <img src = "https://github.com/Sankethprasad09/Images/blob/60b3eb7b600fef4bc619331ba5caf21e93b149ef/washington_bike_prediction_images/Screenshot%20(19).png" width = "600" />

7. Once the repository is downloaded, go to the start button and search for "Anaconda Prompt" if you have anaconda installed. 

&emsp;&emsp; <img src = "https://github.com/Sankethprasad09/Images/blob/60b3eb7b600fef4bc619331ba5caf21e93b149ef/washington_bike_prediction_images/Screenshot%20(20).png" width = "600" />

8. Later, open the Jupyter notebook by writing "Jupyter notebook" in the Anaconda prompt. 

&emsp;&emsp; <img src = "https://github.com/Sankethprasad09/Images/blob/60b3eb7b600fef4bc619331ba5caf21e93b149ef/washington_bike_prediction_images/Screenshot(21).png" width = "600" />

9. Now the following would open with a list of directories. 

&emsp;&emsp; <img src = "https://github.com/Sankethprasad09/Images/blob/60b3eb7b600fef4bc619331ba5caf21e93b149ef/washington_bike_prediction_images/Screenshot(22).png" width = "600" />

10. Search for the location where you have downloaded the repository. Be sure to open that folder. 

&emsp;&emsp; <img src = "https://github.com/Sankethprasad09/Images/blob/60b3eb7b600fef4bc619331ba5caf21e93b149ef/washington_bike_prediction_images/Screenshot%20(12).png" width = "600" />

11. You might now run the .ipynb files present in the repository to open the notebook and the python code present in it. 

&emsp;&emsp; <img src = "https://github.com/Sankethprasad09/Images/blob/60b3eb7b600fef4bc619331ba5caf21e93b149ef/washington_bike_prediction_images/Screenshot(13).png" width = "600" />

That's it, you should be able to read the code now. Thanks. 
