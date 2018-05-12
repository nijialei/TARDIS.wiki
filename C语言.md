## 1.多维数组
* ### 一般格式 
 ### type name[size1][size2]...[sizeN];
* ### 二维数组  int a[3][4];   //表示3行4列的一个数组
![e.g.](https://www.tutorialspoint.com/cprogramming/images/two_dimensional_arrays.jpg)
 ### 二维数组行可不写，列要写
* ### 怎么访问数组中的元素
### int val = a[2][3];      //上述语句将从数组的第三行中取出第4个元素。
* ### 规范写法
### int a[3][4] = {  
 ###   {0, 1, 2, 3} ,   
 ###   {4, 5, 6, 7} ,  
###    {8, 9, 10, 11}   
### }; 

[多维数组知识](http://www.learn-c.org/en/Multidimensional_Arrays)

## 2. string
### * 用到字符数组时要包含#include<string.h>头文件
### * string.h中常用的函数：
### （1）strlen（x）；  //可得到x字符串的长度
### （2）strncmp（a，b，n）； //比较字符串a与b的前n位是否相同，相同则返回0
### strcmp（a，b）；//比较字符串a与b是否相同，相同则返回0
### （3）strncat（a,b,n）；//将字符串b中前n个字符复制到a中

## 3. for循环语句
### * 一般格式：
### for (i = 0; i < 10; i++) {
###     printf("%d\n", i);
### }
### 注意：括号内是分号而不是逗号。

## 4. while循环语句
### * 一般格式：
### while (n < 10) {
###    n++;
### }

## 5. break和continue
### * （1）braek
### 跳出循环整个循环
### * （2）continue
### 跳出此次循环，执行下一次循环
### e.g. 跳出i=1的循环，执行i=2的。
## 6. 静态函数static
### * 主函数在调用完函数后，会把内存清除，静态函数可以解决这一问题。
[Static静态函数](http://www.learn-c.org/en/Static)

     