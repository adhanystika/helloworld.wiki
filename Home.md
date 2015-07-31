Welcome to the helloworld wiki!

**MAKE OWN FUNCTION**



_CHANGE DATE FORMAT_

I have a table with a column named 'stay_date' which is contain date with format that i want change from dd-mm-yyyy format to yyyy-mm-dd format.

> data=pd.read_csv(D:/2015-07-30_desktop.csv)

so start define the object I want to change:
> x = '30-07-2015'

define function :
> def update (x):
>        return x[6:10]+'-'+x[3:5]+'-'+x[0:2]

apply the 'update' function to the specfic stay_date column:
> data['stay_date'] = data.stay_date.apply(update)
> data.head()

DONE. the whole row in 'stay_date' columns had been updated with 
yyyy-mm-dd  format




_COMPARE TWO COLUMNS CONTAINED IN A TABLE_

I have table contain two columns named  pegipegi_price and traveloka_price 
> data= read_csv(D:/2015-07-30_desktop.csv)

define object I want to compare:
I want to compare every row in pegipegi_price and traveloka_price column so let the object be 'row'

define function :
> def compare_price(row):
>       if row['pegipegi_price'] > row['traveloka_price']
>          return lose_price
>       if row['pegipegi_price'] < row['traveloka_price']
>          return win_price
>       else
>            return even_price

apply function to data in new column (new column named 'result'):
>data['result']=data.apply(compare_price,axis=1)

DONE. the result lose_price, win_price, or even_price will be displayed in new column result based on the comparison

note: axis = 1 is use to separate columns from table because apply() need to take single things.





_RENAME COLUMNS_

I have data contained columns named 'Price' 'Hotel' 'Room type'. I want to change it with name 'Room Price', 'Four Season Hotel', and  Room Hotel Type'. So all i need is type this.

> data= pd.read_csv('D:/hotel.csv)

> data.rename(columns={'Price':'Room Price','Hotel':'Four Season Hotel',Room type:'Room Type Hotel'})

DONE. The specific columns have changed




_DISPLAY ONLY SPECIFIC COLUMN_

I have a table with 25 columns.
> data= pd.read_csv('D:/2015-07-30_desktop.csv')

I want to display only 3 columns. So i type:
> data1=data.ix[0:,['hotel','price','stay_date']]

DONE. The table only display hotel, price, and stay_date columns.


MERGE TWO TABLES

I have two datas
> data1=pd.read_csv('D:/data1.csv')
> data2=pd.read_csv('D:/data2.csv')

I want to merge these two datas

> data3=pd.merge(data1,data2,left_on=['hotel id'],right_on=['traveloka id'],how=left)

DONE. The two table will be merge 

note :  'hotel id' is column from data 1 and 'traveloka id' is column from data2