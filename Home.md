**Pandas Tips**

Read Delimited File Into Pandas DataFrame
```
>>> import pandas as pd
>>> values = pd.read_csv('values.csv')
```

List column names of Pandas DataFrame
```
>>> list(values)
['timestamps', 'value', 'anomaly', 'changepoint', 'trend', 'noise', 'seasonality1', 'seasonality2', 'seasonality3']
>>> 
```
Select DataFrame columns
```
>>> values1.head()
     timestamps       value  anomaly
0  1.416722e+09    2.889225        0
1  1.416726e+09  112.492219        0
2  1.416730e+09  131.097056        0
3  1.416733e+09  128.208836        0
4  1.416737e+09  121.639029        0
```

Filter DataFrame rows
```
filtered_values = values1.loc[values['anomaly'] == 1]
```