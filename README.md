🛒 Market Basket Analysis (Instacart Dataset)


Overview

This project applies Association Rule Learning (Apriori algorithm) to discover co-purchase patterns from Instacart’s online grocery dataset.

Key Steps
1. Data sampling and cleaning  
2. Basket creation (one-hot encoding)  
3. Apriori frequent-itemset mining  
4. Association-rule extraction and visualization  


Tools
- Python 
· Pandas 
· MLxtend 
· Seaborn 
· Matplotlib 


Dataset

This project uses the **Instacart Market Basket Analysis dataset**, publicly available on Kaggle:

🔗 [Download from Kaggle](https://www.kaggle.com/competitions/instacart-market-basket-analysis/data)

You only need the following two files:
- `order_products__prior.csv`
- `products.csv`

Place them in a `data/` folder before running the notebook.


Insights
- Frequent baskets mostly contained organic produce (bananas, strawberries, avocados, etc.)
- Customers who buy certain fruits tend to buy others, showing natural product affinities.

Next Steps
- Scale to full dataset (30 M rows)
- Tune `min_support`/`confidence` for more precise patterns
- Deploy simple dashboard with Streamlit


