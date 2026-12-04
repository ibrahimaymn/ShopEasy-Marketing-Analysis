# ShopEasy Marketing Analysis

 ShopEasy is an online store suffering from **low engagement and low conversion rates**  , our goal was to identify the root causes and provide **data-driven recommendations** to improve performance.

## Dashboard Preview
![Overview Dashboard](http://github.com/ibrahimaymn/ShopEasy-Marketing-Analysis/blob/main/Dashboard%20Screenshots/Overview.jpg?raw=True)
![Engagement Dashboard](http://github.com/ibrahimaymn/ShopEasy-Marketing-Analysis/blob/main/Dashboard%20Screenshots/Engagement.jpg?raw=True)
![Conversion Dashboard](http://github.com/ibrahimaymn/ShopEasy-Marketing-Analysis/blob/main/Dashboard%20Screenshots/Conversion.jpg?raw=True)
![Data Model](http://github.com/ibrahimaymn/ShopEasy-Marketing-Analysis/blob/main/Dashboard%20Screenshots/Data%20Model.jpg?raw=True)

## Key Insights
- *Customer Satisfaction Issue:* Average rating is 3.69, with 71.31% positive sentiment. Negative reviews are driven mainly by logistics (delivery delays, damaged products), not marketing.
- *Engagement Opportunity:* Content types perform almost the same. Blog, social media and video get 142K, 139K and 134K likes, and blog and social media each get 611K clicks.
- *Conversion Bottleneck:* The biggest drop-off happens right before checkout. Of 1.42K product page visits, only 0.77K reach checkout. Overall conversion rate is 9.57%.
- *Growth Opportunity:* Germany (11.82%) and the Netherlands (11.48%) have the highest conversion rates, above the overall 9.57%, which makes them a clear opportunity for rapid growth.

## Recommendations
- *For the Customer Satisfaction Issue:* Review and improve the entire logistics process, focusing on shipping carriers and product packaging to reduce delays and prevent damage.
- *For the Engagement Opportunity:* Since content performance is flat, launch an A/B testing initiative to experiment with new content formats and find what resonates with the audience.
- *For the Conversion Bottleneck:* Simplify the checkout process by reducing steps and showing all costs, like shipping and taxes, upfront to reduce last-minute drop-offs.
- *For the Growth Opportunity:* Reallocate marketing budget and increase targeted campaigns in Germany and the Netherlands to accelerate growth and maximize return on investment.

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
