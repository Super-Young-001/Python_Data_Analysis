# Pandas

```python
import pandas as pd #导包
df = pd.read_csv(r'\data\a.csv') #打开csv文件
df.head() 
```

## Series

Series是类似一维数组的对象，由两部分组成：

- 一组数据
- 相关的数据行索引标签

```python
import pandas as pd
import numpy as np
#通过列表转换成Seires对象
np = np.array([1,2,3]) #ndarry类型
s1 = pd.Series(data=np) #series类型(1:1, 2:, 3:3),有索引，有value，但是索引不必是number
#直接创建Series对象，注意index可以自定义
pd.Series(['Banana', 10]) # 0:Banana, 1:10
pd.Series(['Banana', 10], index = ['fruit', num]) (fruit:Banana, num:10)

#通过元组和字典创建Series对象
tuple01 = (1, 2, 3)
dict01 = {'name':'Tom', age : 10}
series01 = pd.Series(tuple01)
series02 = pd.Series(dict01)
```

## DataFrame 对象

```python
# DF可以被认为是一个二维数据表，有行有列有索引
# 通过字典创建DataFrame对象
import pandas as pd
dict_student = {
    'name' : 'Tome'
    'age' : 17
    'country' : China
}
df1 = pd.DataFrame(data = dict_student)
# index可以指定所引列，columns可以指定列的排序
pd.DataFrame(data=dict_student, index=['A','B','C'], columns=['age','name','country']) 

# 通过列表+元组方式创建
list_student = [(1, 'Tom', 17), 
                (2, 'Jerry', 20), 
                (3, 'Kim', 35)]
pd.DataFrame(data=list_student, index=['a','b','c'], columns=['id', 'name', 'age'])
```

## Series的常用属性

```python
import pandas as pd
df = pd.open_csv(r'.\data\a.txt', index_col = 'id')
df.head()
first_row = df.loc[941] #根据索引值获取某一行值，返回对象是Series对象
first_row = df.iloc[0] #根据索引位置获取某一行值
#查看对象类型
first_row.dtype # Object对象
first_row['age'].dtype #int64
first_row['name'].dtype #报错，String没有dtype属性
# 查看维度
first_row.shape #注意没有()，只是属性值
first_row.size
# 查看值
first_row.values
#查看索引值
first_row.index #注意对于Series，也就是一维字典，index是获取key值，仍然可以通过
# first_row.iloc[0] / first_row['name'] / first_row.name 进行访问
first_row.keys()
```

## Series常用方法

```python
s1 = pd.DataFrame(data=['1','2','3','4','5'], index=['a','b','c','d','e'])
len(df) #查看对象值数量 df.shape, df.size
s1.head(n=2)
s1.tail()
s1.keys() # == s1.index
# 转化成列表
s1.tolist()
s1.to_list()
#转化成DataFarme格式
s1.to_frame()
s1.describe() # 查看基本信息，min,max,std,mean
s1.max() / s1.min() / s1.mean() / s1.sum()
# 去重
s1.drop_duplicates() # 去重，返回s对象
s1.unique() 去重，返回数组
#排序
s1.sort_values(ascending=True) #默认升序
s1.sort_values(descending=True) #默认降序
# 核查唯一的value值
s1.value_counts() # 查看s对象不同的值
s1.count() # 统计非空值
```

### Series的布尔索引

```python
bool_values = [False, False, True, False, False, True, False]
df[bool_values] # 只显示True的行信息
ages = df['age'] #显示某列的信息，行用 loc['a'] 或者 iloc[1]
ages.mean()
ages[ages > ages.mean()]
#以下两种写法等价
df[df['ages'] > df['ages'].mean()]
df[df.Age > df.Age.mean()]
```

### Series的运算

```python
print(ages *2)
print(ages + 10)
ages + pd.Series([1, 100]) # 索引相同且存在则相加，索引相同，但是有一个Series索引不存在，则输出NaN
```

## 
