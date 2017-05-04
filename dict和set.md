# 一、字典 dict

## 初始化
mymap = {'key1':value1,'key2':value2 ...}

## 赋值
mymap['key1']='newvalue'

## 判断key是否存在
if(mmap.get('key1') != None)

if(mmap.get('key1',-1) != -1)

## 删除key
mmap.pop('key1')

dict内部存放的顺序和key放入的顺序是没有关系的。



和list比较，dict有以下几个特点：

查找和插入的速度极快，不会随着key的增加而变慢；
需要占用大量的内存，内存浪费多。
而list相反：

查找和插入的时间随着元素的增加而增加；
占用空间小，浪费内存很少。
所以，dict是用空间来换取时间的一种方法。


# 二、set
## 定义
s =set([1,2,3])
### 1 set只有key ，没有value 
### 2 set中的key 不重复，定义相同的key会被过滤
### 3 添加 s.add(4)
### 4 删除 s.remove(4)
### 5 set支持交集(&) 并集(|)
s1 = set([1, 2, 3])
s2 = set([2, 3, 4])
s1 & s2 
{2, 3}
s1 | s2
{1, 2, 3, 4}