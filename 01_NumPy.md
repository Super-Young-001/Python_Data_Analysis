# NumPy

## 基础函数

### 创建Numpy数组

```python
# Numpy是高性能科学计算和数据分析的基础包
# 1. 导入包
import numpy as np

# 2. 创建数组
arr = np.arange(15).reshape(3, 5) # arange(15): 生成[0, 14)的整数，顺序生成数据
a = np.array([1, 2, 3])
# zeros(), ones(), empty() 创建全0，全1，随机数组；默认创建的数组类型都是float
zeros = np.zeros((3, 4))
ones = np.ones((2, 3, 4))
empty1 = np.empty((2, 3))
#arange() 创建一维数组
np_arange = np.arange(1, 20, 2, dtype = int)
# matrix创建二维矩阵
x2 = np.matrix('1,2;3,4')
x3 = np.matrix([1,2,3], [4,5,6])
# 随机数组创建
np_float = np.random.rand(3, 4) # 浮点型 [0.0, 1.0)
np_int = np.random.randint(-1, 5, size(3, 4)) # 整型
np_uniform = np.random.uniform(-1, 5, size(3, 4)) # ，3行4列，float型，均匀分布
np_randn = np.rand.rand(2, 3) # 创建2行3列，正态分布(标准差为1,均值为0)数组
# 元素类型的定义,定义数组时用dtype定义元素类型，转换数组元素类型时用astype()
np_zeros_int = np.zeros((3, 4), dtype=np.int64)
np_zeros_float = np_zeros_int.astype(np.float64)
#等比数列, 浮点型，含左也含右
np_logspace = np.logspace(0, 0, 10) # 初始点为10的0次幂，终点为10的0次幂，元素个数为10
np_logspace_2 = np.logspace(0, 9, 10, base=2)
#等差数列, 浮点型，含左也含右
np_linespace = np.linespace(0, 10 ,5)
```

### np属性值

```python
# np属性值
arr.shape # 形状
arr.ndim # 几维数组，只是维度
arr.dtype # 元素类型 type(arr):显示arr这个对象的类型
arr.itemsize # 每个元素占用的字节数
arr.size # 元素个数
```

### 列表整体函数

```python
# NumPy内置函数
np.ceil() #向上取整
np.floor() #向下取整
np.rint() #四舍五入
np.isnan() #判断是否为空
np.multiply() #元素自身相乘
np.divide() #自身相除
np.abs() #元素绝对值
np.where(condition, x, y) #三元运算符: x if condition else y
```

### 统计函数

```python
# 统计函数
np.sum(arr, axis=0) / np.mean() #求和，axis=0按列统计求和，axis=1按行统计求和
np.max() / np.min()
np.std() / np.var()
np.argmax() / np.argmin()  #最大值下标/最小值下标
np.cumsum() / np.cumprod() #累积求和/累积求差
```

### 基本函数

```python
# 比较函数
np.any(arr>0) #所有元素满足条件
np.all(arr>0) #至少有一个元素满足条件
# 去重函数
np.unique(arr) # 返回一维数组，类似set集合
#排序函数
np.sort(arr)
arr.sort()
```

## Numpy运算

### 基本运算

```python
# 加减乘除
arr_subtract = arr1 -arr2
# 乘法，对应元素相乘
np.mutiply(a, b)
# 外积
a.dot(b)
np.dot(a, b)
```

