# Customer Purchase Prediction

## 1. Data Background
This project looks at customer data to predict if someone will actually buy a product
Knowing who is likely to buy helps businesses focus their marketing budget on the right people
The dataset includes customer details like demographics and past interactions with the store
The main target we are trying to predict is a simple yes or no for the final purchase

## 2. Analysis Method
First I cleaned the data to fix any missing values and format issues
Then I turned text categories into numbers so the machine learning models could understand them
I split the data into training and test sets so I could verify the model on unseen data
After that I trained a few classification models to see which one predicted purchases the best
I also checked feature importance to see what specific factors drove the buying decision

## 3. Libraries Used
I used pandas to load and clean all the data
Scikit learn was my main tool for building and testing the classification models
I used matplotlib and seaborn to create a few charts to visualize the customer habits
Everything runs in a standard Jupyter notebook environment

## 4. Results & Conclusion
The classification model did a solid job predicting which users would convert into paying customers
We found that a few specific behaviors were heavy indicators of a final purchase
The marketing team can use this model to score new leads and only target people with a high probability to buy
This saves money on ads and improves the overall conversion rate
Down the line we could improve this by tracking more detailed website click data
