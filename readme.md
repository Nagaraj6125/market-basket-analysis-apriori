# Market Basket Analysis using Apriori Algorithm

## Project Overview
This project performs Market Basket Analysis on an Online Retail dataset using the Apriori algorithm. The goal is to identify products that are frequently purchased together and discover association rules from customer transactions.

## Dataset
- **Source:** [Online Retail Dataset – Kaggle](https://www.kaggle.com/datasets/vijayuv/onlineretail)
- **Original records:** 541,909
- **Original columns:** 8
- **Transactions after preprocessing:** 19,960
- **Unique products after preprocessing:** 4,026

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- MLxtend
- Jupyter Notebook

## Project Workflow

1. **Data Loading:** Loaded the Online Retail dataset using Pandas.
2. **Data Cleaning:** Removed duplicate records, cancelled invoices, negative quantities, zero or negative prices, and missing product descriptions.
3. **Transaction Preparation:** Grouped products based on invoice numbers.
4. **Transaction Encoding:** Converted transactions into a Boolean basket format using TransactionEncoder.
5. **Apriori Algorithm:** Identified frequent itemsets using a minimum support threshold of 0.02.
6. **Association Rule Mining:** Generated association rules using a minimum confidence threshold of 0.30.
7. **Visualization:** Created a bar chart to compare the strongest product associations based on lift.

## Key Concepts

| Metric | Meaning |
|---|---|
| Support | Frequency of products appearing together |
| Confidence | Likelihood of purchasing B when A is purchased |
| Lift | Strength of association compared with independent purchases |

### Lift Interpretation
- Lift greater than 1: Positive association.
- Lift equal to 1: No association under independence.
- Lift less than 1: Negative association.

## Key Findings

- Identified frequently purchased product combinations.
- Discovered associations between products such as different designs of alarm clocks, lunch bags, and cake cases.
- Found association rules with strong positive lift values.
- Observed that association rules can have different confidence values depending on their direction.

## Conclusion

This project demonstrates how the Apriori algorithm can discover purchasing patterns from retail transaction data.

The identified association rules can help retailers understand customer buying behaviour and support product recommendations, product bundling, and store arrangement strategies.

## How to Run

1. Clone this repository.
2. Install the required libraries:

```bash
pip install pandas numpy matplotlib mlxtend jupyter