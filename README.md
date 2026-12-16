# Kickstarter Crowdfunding Recommendation Engine | State Street

**Break Through Tech AI Studio — Fall 2026**

---

## 👥 Team Members

| Name | GitHub Handle | Contribution |
| --- | --- | --- |
| Hazera Sarker | @hazelcodes54 | Data cleaning, data exploration, visualization, feature engineering, model training, model evaluation, project documentation, and final presentation |

The final data analysis, model development, and presentation were completed independently by Hazera Sarker.

---

## 🎯 Project Highlights

- Cleaned and analyzed 38,504 Kickstarter campaigns.
- Built Logistic Regression and Random Forest models to predict campaign success or failure.
- Achieved approximately 71% accuracy using Random Forest.
- Identified patterns between campaign success, funding goals, campaign length, and reward options.
- Used the results to suggest ways campaign creators could improve their campaigns.

---

## 👩🏽‍💻 Setup and Installation

### Required Tools

- Python
- Google Colab or Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

### Step 1: Clone the Repository

```bash
git clone https://github.com/Break-Through-Tech/Global-Financial-Firm-1D-kickstarter-crowdfunding-recommendation-engine.git
```

### Step 2: Install the Required Libraries

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

### Step 3: Download the Dataset

The dataset is available on Kaggle:

[Kickstarter Projects Dataset](https://www.kaggle.com/parienza/kickstarter)

Download the dataset and update the file path in the notebook if needed.

### Step 4: Open the Notebook

Open the project notebook using Google Colab or Jupyter Notebook.

### Step 5: Run the Code

Run each code cell in order to clean the data, create graphs, train the models, and view the results.

### Repository Files

| File or Folder | Description |
| --- | --- |
| `README.md` | Explains the project and its results. |
| `data/` | Contains project data files. |
| `notebooks/` | Contains the project code, data analysis, and machine learning models. |
| `images/` | Contains graphs used in the README. |
| `teamwork/` | Contains project planning and team documents. |
| `requirements.txt` | Lists the Python libraries needed to run the project. |
| `Challenge-Project-Overview.md` | Contains the original project challenge. |
| `Getting-Started-for-Fellows.md` | Provides instructions for getting started with the project. |

---

## 🏗️ Project Overview

This project was completed as part of the Break Through Tech AI Studio Fall 2026 program in partnership with State Street.

State Street is a financial services company that uses data and technology to support financial decisions. This project does not use any State Street data.

### Objective

The goal of this project was to build a machine learning model that predicts whether a Kickstarter campaign will succeed or fail.

The project also focused on understanding which campaign features may be related to success, such as funding goals, campaign length, location, category, and reward options.

### Real-World Significance

Many people use Kickstarter to raise money for their projects. However, not every campaign reaches its funding goal.

A machine learning model could help campaign creators understand possible risks before launching their campaigns. The findings could help creators make better decisions about their funding goals, campaign length, and reward options.

### Business Impact

This project shows how machine learning can be used to study financial risks and support better decisions. A similar approach could be used in financial services to study patterns, predict outcomes, and identify possible risks.

### Target Users

The main users of this project are people who want to create Kickstarter campaigns and understand how different choices may affect their chances of success.

### Market

This project focuses on crowdfunding, specifically Kickstarter campaigns located in the United States.

### Stakeholders

- Break Through Tech
- State Street
- AI Studio Coach
- Challenge Advisor
- Project team members
- Kickstarter campaign creators

### Success Metrics

The original goal was to reach approximately 80% accuracy. Although the models did not reach this goal, Random Forest achieved approximately 71% accuracy and performed better than Logistic Regression.

The models were evaluated using accuracy, precision, recall, and F1-score.

### Ethical Considerations

The dataset only includes historical campaigns. Some categories and locations may have more data than others.

The models use information that can be available when a campaign launches. Information such as final pledged amounts and final backer counts was not used to predict success.

The predictions should not be treated as guarantees because many other factors can affect campaign success.

### Additional Project Information

- [Challenge Project Overview](Challenge-Project-Overview.md)
- [Project Brief and Workplan](Project-Brief-and-Workplan.md)

---

## 📊 Data Exploration

### Dataset Overview

The dataset used in this project was collected from Kickstarter and is available on Kaggle.

[Kickstarter Projects Dataset](https://www.kaggle.com/parienza/kickstarter)

| Dataset Information | Amount |
| --- | ---: |
| Original campaigns | 45,957 |
| Cleaned campaigns | 38,504 |
| Successful campaigns | 21,075 |
| Failed campaigns | 17,429 |
| Training campaigns | 30,803 |
| Testing campaigns | 7,701 |

### Data Cleaning

Before training the models, the following steps were completed:

- Kept only successful and failed campaigns.
- Kept only campaigns located in the United States.
- Removed columns that were not needed.
- Handled missing reward values.
- Fixed inconsistent category names.
- Changed successful campaigns to 1 and failed campaigns to 0.

After cleaning, the dataset contained 38,504 campaigns with no missing values in the selected columns.

### Features Used

| Feature | Description |
| --- | --- |
| Category | Main campaign category. |
| Subcategory | Smaller category within the main category. |
| Goal | Amount of money the campaign wants to raise. |
| Duration | Number of days the campaign runs. |
| Levels | Number of reward options. |
| City | City where the campaign is located. |
| State | State where the campaign is located. |
| Minimum Reward | Lowest reward price. |
| Maximum Reward | Highest reward price. |

### Feature Engineering

Two new features were created to provide more information about campaign rewards.

| New Feature | Description |
| --- | --- |
| Average Reward | The average of the minimum and maximum reward prices. |
| Reward Range | The difference between the maximum and minimum reward prices. |

### Exploratory Data Analysis (EDA)

Graphs and summary tables were created to understand the differences between successful and failed campaigns.

#### Visualization 1: Kickstarter Success Rate by Category

![Kickstarter Success Rate by Category](images/category_success.png)

Dance, Theater, and Music had some of the highest success rates. Fashion and Technology had some of the lowest success rates.

| Category | Success Rate |
| --- | ---: |
| Dance | 76.15% |
| Theater | 70.47% |
| Music | 67.80% |
| Technology | 38.26% |
| Fashion | 32.51% |

This shows that campaign success rates differ depending on the category.

#### Visualization 2: Correlation Heatmap

![Correlation Heatmap](images/correlation_heatmap.png)

The heatmap shows the relationships between different campaign features.

Reward levels had the strongest positive relationship with success among the numerical features studied. Campaign length had the strongest negative relationship with success.

However, these relationships were weak, meaning that no single feature could fully explain whether a campaign would succeed.

### Key Data Findings

- Successful campaigns had lower funding goals on average.
- Successful campaigns had shorter campaign lengths on average.
- Successful campaigns offered more reward options on average.
- Successful campaigns had lower estimated average reward prices.

---

## 🧠 Model Development

### Models Used

Two machine learning models were trained and compared.

#### Logistic Regression

Logistic Regression was used as the starting model because it is simple and useful for predicting two possible outcomes.

In this project, the two outcomes were successful and failed campaigns.

#### Random Forest

Random Forest was selected because it uses multiple decision trees to find patterns in the data.

The goal was to see whether Random Forest could make better predictions than Logistic Regression.

### Training Process

The dataset was divided into two groups:

- 80% training data
- 20% testing data

The training data contained 30,803 campaigns, and the testing data contained 7,701 campaigns.

The data was prepared by changing category information into numbers and scaling numerical values.

Both models were trained using the training data and evaluated using the testing data.

The Random Forest model used 100 decision trees.

### Evaluation Metrics

| Measurement | Description |
| --- | --- |
| Accuracy | How many predictions were correct overall. |
| Precision | How often predictions for a class were correct. |
| Recall | How many actual cases of a class the model correctly found. |
| F1-Score | A balance between precision and recall. |

---

## 💻 Code Highlights

The project notebook contains the following main sections:

| Code Section | Purpose |
| --- | --- |
| Data Loading | Loads the Kickstarter dataset. |
| Data Cleaning | Removes unwanted information and handles missing values. |
| Feature Engineering | Creates new reward features. |
| Data Exploration | Creates graphs and studies patterns in the data. |
| Data Splitting | Separates the data into training and testing groups. |
| Data Preprocessing | Prepares the data for machine learning. |
| Logistic Regression | Trains the starting model. |
| Random Forest | Trains the second model. |
| Model Evaluation | Compares model performance. |
| Feature Importance | Shows which features were most useful to Random Forest. |

---

## 📈 Results & Key Findings

### Model Performance

| Model | Approximate Accuracy |
| --- | ---: |
| Logistic Regression | 69.5% |
| Random Forest | 70.7% |

Random Forest performed slightly better than Logistic Regression and was selected as the preferred model based on accuracy.

Although the original goal was approximately 80% accuracy, both models performed better than simply predicting the most common campaign outcome every time.

### Successful vs. Failed Campaigns

| Feature | Successful Campaigns | Failed Campaigns |
| --- | ---: | ---: |
| Average Funding Goal | $5,431.76 | $16,565.29 |
| Average Duration | 37.55 days | 42.55 days |
| Average Reward Levels | 8.55 | 7.31 |
| Average Estimated Reward Price | $880.18 | $1,086.87 |

The results show that successful campaigns generally had smaller funding goals, shorter campaign lengths, and more reward options.

### Feature Importance

The Random Forest model showed that funding goals, subcategories, locations, campaign length, and reward levels were useful when making predictions.

These findings helped explain which campaign information the model used most.

### Recommendations

Based on the findings, campaign creators could consider:

- Setting a realistic funding goal.
- Choosing a reasonable campaign length.
- Offering different reward options.
- Reviewing past campaigns in their category.
- Setting reward prices that make sense for their project.

These are suggestions based on historical data. They do not guarantee campaign success.

---

## 💭 Discussion and Reflection

Throughout this project, I learned how to work with a large dataset, clean data, create graphs, train machine learning models, and compare results.

One thing that worked well was comparing Logistic Regression and Random Forest. This helped me understand how different models can perform differently using the same data.

One challenge was improving model accuracy. The original goal was approximately 80%, but the best model reached approximately 71%.

Creating new reward features did not greatly improve Logistic Regression. This showed me that adding more features does not always lead to better results.

Another limitation was that the dataset did not include all the information that could affect campaign success, such as the quality of campaign descriptions, images, videos, and marketing.

Working independently on this project helped me improve my Python, machine learning, problem-solving, and time management skills.

---

## 🚀 Next Steps

If this project continues in the future, possible improvements include:

- Collecting more recent Kickstarter campaign data.
- Testing additional models such as XGBoost and K-Nearest Neighbors.
- Adjusting model settings to improve accuracy.
- Studying campaign descriptions, images, and videos.
- Checking model performance across different categories and locations.
- Testing the model on new campaigns.
- Building a recommendation tool that allows users to enter their campaign information and receive suggestions.

---

## 📝 License

This project was completed for educational purposes as part of the Break Through Tech AI Studio program in partnership with State Street.

Permission to reuse or share the project code and data is subject to the rules of the program and the original data owner.

---

## 📄 References

- [Kickstarter Projects Dataset — Kaggle](https://www.kaggle.com/parienza/kickstarter)
- [Scikit-learn Documentation](https://scikit-learn.org/stable/)
- [Pandas Documentation](https://pandas.pydata.org/docs/)
- [Matplotlib Documentation](https://matplotlib.org/stable/)
- [Google Colab](https://colab.research.google.com/)

---

## 🙏 Acknowledgements

Thank you to Break Through Tech and State Street for providing this opportunity to gain experience in machine learning and data science.

I would also like to thank my AI Studio Coach, Darshan Ugale, and my Challenge Advisor, Parth Rana, for their guidance and support throughout the project.
