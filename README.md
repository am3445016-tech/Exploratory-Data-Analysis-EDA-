import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns

df = pd.read_excel("Cleaned_Sales_Data.xlsx")
df.shape
df.info()
df.describe()
plt.hist(df['Unit_Price'], bins=30)
plt.title("Distribution of Unit Price")
plt.xlabel("Unit Price")
plt.ylabel("Frequency")
plt.show()

plt.hist(df['Final_Amount'], bins=30)
plt.title("Distribution of Final Order Value")
plt.show()
plt.hist(df['Bounce_Rate'], bins=20)
plt.title("Bounce Rate Distribution")
plt.show()
df['Product_Category'].value_counts()
df['Product_Category'].value_counts().plot(kind='bar')
plt.title("Product Category Distribution")
plt.show()
df['Delivery_Status'].value_counts()
plt.hist(df['Customer_Age'], bins=20)
plt.title("Customer Age Distribution")
plt.show()
total_revenue = df['Final_Amount'].sum()
avg_order_value = df['Final_Amount'].mean()
total_orders = len(df)
unique_customers = df['Customer_ID'].nunique()

print("Total Revenue:", total_revenue)
print("Average Order Value:", avg_order_value)
print("Total Orders:", total_orders)
print("Unique Customers:", unique_customers)
mport seaborn as sns

corr = df[['Final_Amount', 'Quantity', 'Unit_Price',
           'Website_Visits', 'Session_Duration_Minutes']].corr()

sns.heatmap(corr, annot=True)
plt.title("Correlation Matrix")
plt.show()
import seaborn as sns

corr = df[['Final_Amount', 'Quantity', 'Unit_Price',
           'Website_Visits', 'Session_Duration_Minutes']].corr()

sns.heatmap(corr, annot=True)
plt.title("Correlation Matrix")
plt.show()
df.groupby('Discount_Percent')['Final_Amount'].mean().plot()
plt.title("Discount vs Revenue")
plt.show()
