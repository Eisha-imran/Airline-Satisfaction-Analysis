# Airline Passenger Satisfaction Prediction

**What drives passenger satisfaction — and can we predict it? On 129,880 passenger records, a neural network reached 94.18% accuracy and Random Forest 93.52%, with online boarding experience (r = 0.508) the single strongest satisfaction driver — ahead of seat comfort and in-flight service.**

## Key findings
- **Digital experience wins:** Online Boarding correlates most with satisfaction (r = 0.508), followed by On-board Service (0.307), Cleanliness (0.297), In-flight Wi-Fi (0.278).
- **Model comparison (test accuracy):** Neural Network **94.18%** · Random Forest **93.52%** · Decision Tree 91.94% · KNN 85.52% · Logistic Regression 82.92%.
- **Business read:** Random Forest is the practical choice — near-best accuracy with interpretability operations teams can act on; invest first in digital check-in/boarding, then cleanliness and connectivity. Personal/leisure travellers are notably less satisfied — targeted offers are an opportunity.

## Data & method
- Kaggle airline passenger satisfaction dataset: 129,880 records, 24 columns (demographics, flight details, service ratings); target Satisfied vs Neutral/Dissatisfied.
- Cleaning: mean imputation for Arrival Delay (only column with missing values, 129,487 non-null), outlier handling.
- Feature selection: ANOVA filter → top 10 (Online Boarding, Type of Travel, Class, In-flight Entertainment, Seat Comfort, Leg Room, On-board Service, Flight Distance, Cleanliness, Wi-Fi).
- Evaluation: accuracy, precision/recall/F1, confusion matrices, ROC curves per model.

## Skills demonstrated
Python · pandas · scikit-learn · classification · feature selection · model evaluation · customer analytics · translating model results into operational recommendations

## Repo guide
`Airline Satisfaction Project.ipynb` — full analysis.
