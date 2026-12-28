## DataFrame

### 常用属性和方法

```python
df = pd.read_csv(r'.\data\a.txt', index_col = 'id')
df.shape
df.size # 表示所有元素个数，行*列
df.values # 去除列名，只显示数据值，返回numpy的ndarray类型
df.ndim # 查看维度数，如正常一张csv表，则是二维，返回2
df.dtypes # 返回列名和对应列数据类型
df.index # 返回索引值，注意这里的索引值，只是索引的数值，不是所有的列名，和Series对象有区别
df.columns # 返回列名
```

```python
df.head()
df.tail(3)
df.describe(exclude=['age','name']) #去除某些列后统计
df.describe(include=['age']) # df.describe(inlcude='all')
df.describe().T # 转置，行列交换
len(df)
df.max() # 查看各列的最大值
df.count() # 查看各列的非空值(非NaN)个数
df.mean()
```

### DataFrame 的布尔索引

```python
df[df['site_no']>df['site_no'].mean()]
df.head()[[True, False, True, False, True]] # bool列表长度需要和DataFrame行数一致
```

### DataFrame的计算

```python
df * 2 # 各元素分别*2
df + df # 对应位置相加
df + df[:4] # 相同index元素相加，没有index的话返回NAN
```

### DataFrame索引操作

```python
# 通过set_index设置行索引名字
movie = pd.read_csv('./data/a.scv')
# 对应DataFrame的操作，都是在副本上进行的，如果要对原对象进行操作，需要设置 inplace=True
movie1 = movie.set_index('movie_title')
movie1 = movie.set_index('movie_title', inplace=True)
# 或者加载数据时，直接指定index列名
pd.read_csv('./codes/a.txt', index_col='movie_title')
# 重置索引
movie.reset_index(inplace=True) # 默认从0开始编号索引
```

### DataFrame修改行列索引

```python
movie.index[:5]
movie.columns[:5]
#使用rename函数
idx_rename = {'avarta':'new_avarta', 'idoits':'new_idoits'}
column_rename = {'author':'new_author', 'age':'new_age'}
movie.rename(index = idx_rename, columns = column_rename).head()
#把index和columns提取出来成列表修改后，再赋值回去
index = movie.index.tolist()
columns = movie.columns.tolist()
index[0] = 'new_avarta'
columns[0] = 'new_author'
movie.index=index
movie.columns=columns
```

### 对列的增删

```python
# 通过df[列名] = 值 新增一列，默认添加在最后
df['hobby'] = 'tennis' # 全部元素值为tennis

# 删除某行或列，通过drop()函数，注意需要指明删除方式是行还是列axis=0(按行删), axis=1(按列删)
df.drop('hobby', axis=1) # == df.drop('hobby', axis='columns')
df.drop([0,1]) # 按行索引删除

# 插入一列
df.insert(loc=1, column='profit', value=df['income']-df['budget']) #loc指定插入列的位置
```

### DataFrame - 保存数据到文件

```python
# df对象.to_数据格式(路径) df.to_csv('./data.new_data.csv')
df.to_csv('./results/a.csv', index=False, sep='\t')
```

### DataFrame-读取数据

```python
# 加载多列数据
df[['name', 'age', 'hobby']] # 注意两个[]
# 加载多行数据
df.loc[[10, 11, 12]]
df.iloc[-1] #加载最后一行数据
# 获取指定行，指定列
df.loc[[1,2,3], ['name', 'age', 'hobby']]
# 对某个具体元素进行修改, iloc只能传数值，loc可以放列名
df.iloc[1, 0] # == df.iloc[1, df.columns.get_loc['site_no']]
df.loc[1, 'site_no'] # df.columns[0]
# 获取某些行，某些列
df.loc[:, ['name', 'age']]
df.iloc[:, [0, 2, -1]]
df.iloc[:, [3:5]]
df.iloc[:, [0:6:2]]
df.iloc[:, range(1,5,1)]
df.iloc[:, list(range(1,5,1))] # 其实本质都一样，传入list筛选列
df.iloc[[0:2], [0:2]]
df.iloc[[0,1,2], [0,1,2]] # iloc需要行列都是数字
df.loc[[0:2], ['name', 'age']] # loc可以接收列名
```

### DataFrame - 分组聚合计算

```python
# df.groupby('nationality')['age'].聚合函数
df.groupby('nationality')['age'].mean()
df.groupby('nationality', 'state')['age', 'grade'].max()
# value_counts() 统计分类之后，每个研究对象数量； count() 统计group之后的分类各有多少研究对象
df.groupby('nationality', 'state')['age', 'grade'].value_counts() # 统计每个分组，每个要研究对象的数量有多少
# nunique() 统计分组之后，每个分组的不同研究对象各有多少
df.groupby('nationality', 'state')['grade', 'age'].nunique() # 每种分组的研究对象唯一值有多少
```

### Pandas-基本绘图

```python
data = data.groupby('nationality')['age'].mean()
data.plot()
```

### Pandas-常用排序方式

```python
# nlargest 最大的前几个
# nsmallest 最小的前几个
df.nlargest(3, 'age')
df.nlargest(10, 'grade').smallest(3, 'age')
# sort_values() 按照年份排序
df.sort_values('age', ascending=False) # 降序
df.sort_values(['age', 'grade'], ascending=False) # 先按age排序，相同时再按grade排序
# drop_duplicates(subset=, keep=) 去重，只保留第一条数据; keep 可以选择 first/last/False 
df.drop_duplicates(subset='title_year', keep='first')
```

