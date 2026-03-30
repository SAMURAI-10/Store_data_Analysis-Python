# Store_data_Analysis-Python
In this project, I used Python to clean and manipulate data to analyze the impact of an online sotre's shift from conventional to sustainable packaging. By processing the raw data, I analyzed the impact on sales performance across various platforms, regions , and customer segments to recommend strategies for minimizing future sales disruptions.


## Objective
The key business question client wanted me to help him answer were:

- What was the quantifiable impact of the changes introduced in June 2020?
- Which platform, region, segment and customer types were the most impacted by this change?
- What can we do about future introduction of similar sustainability updates to the business to minimise impact on sales?

### Schema
For this case study there is only a single table: **data_mart.weekly_sales**.

<img width="711" height="717" alt="Screenshot 2026-03-30 at 11 54 20 PM" src="https://github.com/user-attachments/assets/1e5f8530-89e0-409c-bd50-e32cbe1c2d3e" />


- Data Mart has international operations using a multi-_region_ strategy.
- Data Mart has both, a _retail_ and online platform in the form of a _Shopify_ store front to serve their customers.
- Customer segment and _customer_type_ data relates to personal age and _demographics_ information that is shared with Data Mart.
- _Transactions_ is the count of unique purchases made through Data Mart and _sales_ is the actual dollar amount of purchases.
- Each record in the dataset is related to a specific aggregated slice of the underlying sales data rolled up into a _week_date_ value which represents the start of the sales week.

## Case Study Questions
We need to clean this data before we can start answering important business questions.

### Data Cleaning
```python
import numpy as np

df['week_number']=df['week_date'].dt.isocalendar().week
df['month_number']=df['week_date'].dt.month
df['calendar_year']=df['week_date'].dt.year
pd.set_option('display.expand_frame_repr',False)

df['age_band']=np.where(df['segment'].str.contains('1'),'Young Adults',
               np.where(df['segment'].str.contains('2'),'Middle Aged',
                np.where(df['segment'].str.contains('3|4'),'Retirees','UNKNOWN')))

df['demographic']=np.where(df['segment'].str.contains('C'),'Couples',
                           np.where(df['segment'].str.contains('F'),'Families','UNKNOWN'))
df['avg_trasaction']=round(df['sales']/df['transactions'],2)

```
<img width="1231" height="227" alt="Screenshot 2026-03-31 at 12 09 15 AM" src="https://github.com/user-attachments/assets/c6ac4689-fb1e-47d1-88cb-c2efb0674f0d" />

## Data Exploration
### How many total transactions were there for each year in the dataset?
<img width="639" height="185" alt="Screenshot 2026-03-31 at 12 11 51 AM" src="https://github.com/user-attachments/assets/2dc4d8b7-b871-42fe-bcea-1b70c91f4093" />

### What is the total sales for each region for each month?
```python
import matplotlib.pyplot as plt
clrs=['black','red','blue','green','orange','violet','yellow']
plot_data=df.groupby(['region','month_number'])['sales'].sum().unstack()
plot_data.plot(kind='bar',color=clrs)
df.groupby(['region','month_number'])['sales'].sum()
```
<img width="645" height="587" alt="Screenshot 2026-03-31 at 12 19 26 AM" src="https://github.com/user-attachments/assets/d71d3ac1-b221-4a2b-a615-eb8536c47f36" />

### What is the total count of transactions for each platform
<img width="397" height="127" alt="Screenshot 2026-03-31 at 12 22 34 AM" src="https://github.com/user-attachments/assets/70a03b98-f0ff-4a91-aa01-ca6c4c5d4328" />

### What is the percentage of sales for Retail vs Shopify for each month?
```python
month_sales=df.groupby('month_number')['sales'].sum()
percent=df.groupby(['month_number','platform'])['sales'].sum()

print(percent*100/month_sales)
```
<img width="321" height="301" alt="Screenshot 2026-03-31 at 12 25 14 AM" src="https://github.com/user-attachments/assets/b606bae2-a9f7-46a2-8960-90760b512514" />

###  What is the percentage of sales by demographic for each year in the dataset?
```python
yearly_sales=df.groupby('calendar_year')['sales'].sum()
yearly_demo=df.groupby(['calendar_year','demographic'])['sales'].sum()
(yearly_demo*100/yearly_sales).plot(kind='bar',color=['red','blue','yellow'])
```
<img width="571" height="573" alt="Screenshot 2026-03-31 at 12 27 30 AM" src="https://github.com/user-attachments/assets/a4824a41-ca7c-4f7d-aff1-036f6c6b6490" />
