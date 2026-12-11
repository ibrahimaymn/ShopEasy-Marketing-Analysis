# ShopEasy Marketing Analysis

 ShopEasy is an online store suffering from **low engagement and low conversion rates**  , our goal was to identify the root causes and provide **data-driven recommendations** to improve performance.

## Dashboard Preview
![Overview Dashboard](http://github.com/ibrahimaymn/ShopEasy-Marketing-Analysis/blob/main/Dashboard%20Screenshots/Overview.jpg?raw=True)
![Engagement Dashboard](http://github.com/ibrahimaymn/ShopEasy-Marketing-Analysis/blob/main/Dashboard%20Screenshots/Engagement.jpg?raw=True)
![Conversion Dashboard](http://github.com/ibrahimaymn/ShopEasy-Marketing-Analysis/blob/main/Dashboard%20Screenshots/Conversion.jpg?raw=True)
![Data Model](http://github.com/ibrahimaymn/ShopEasy-Marketing-Analysis/blob/main/Dashboard%20Screenshots/Data%20Model.jpg?raw=True)

## Key Insights

### Conversion is not the problem. It sits above the market average, and the loss is concentrated in two places: before the checkout and inside it.

- *Customer Satisfaction:* Average rating is 3.69 with 71.31% positive sentiment. Negative reviews are driven mainly by logistics (delivery delays, damaged products), not by marketing or product quality.
- *Conversion:* Overall conversion is 9.57%, above the 2-3% e-commerce average. Of 1.42K product page visits, 0.77K reach checkout, which is 42% of the total drop; and 74% of those who reach checkout do not complete the order.
- *Engagement:* Content types perform almost the same. Blog, social media and video get 142K, 139K and 134K likes, and blog and social media each get 611K clicks, so content format is not the lever.
- *Growth:* Germany (11.82%) and the Netherlands (11.48%) convert above the 9.57% average, which makes them the clearest markets for growth.

## Recommendations

- *Customer Satisfaction:* Review the logistics process, focusing on shipping carriers and packaging, to reduce delays and damage.
- *Conversion, before checkout:* Put shipping cost, delivery time and return policy on the product page itself, since 42% of the loss happens there.
- *Conversion, inside checkout:* Reduce the steps, allow guest checkout, and show the full total before the last step; 74% of the people who get there do not finish.
- *Engagement:* Content performance is flat, so run an A/B test on new formats rather than adding more of the same.
- *Growth:* Move budget to Germany and the Netherlands, after checking delivery times in those markets, since logistics is what the reviews complain about.

## Limitations

- The dataset is generated, not real store data.
- There is no marketing cost column, so ROI and CPA cannot be calculated.

## Workflow SQL -> Python -> Power BI

### SQL – Data Cleaning
- Handled missing and null values  
- Removed unnecessary columns  
- Standardized text formats  
- Split columns where needed  
- Created new calculated fields (e.g., customer **age groups**)

### Python – Sentiment Analysis
- Used text analysis libraries to classify reviews as **Positive**, **Negative**, or **Neutral**


### Power BI – Modeling, Analysis & Visualization
- Built relationships between tables (Customers, Products, Customer_Journey, Reviews, Engagement,Geography).  
- Created **calculated measures (DAX)** for KPIs.  
- Designed a **Snowflake Schema** model for performance and clean reporting.  
- Built an **interactive dashboard** with filters and dynamic visuals.  

---

## Tools Used
- **SQL Server** for data extraction and cleaning  
- **Python (Pandas, TextBlob)** for sentiment analysis  
- **Power BI** for data modeling and visualization  
