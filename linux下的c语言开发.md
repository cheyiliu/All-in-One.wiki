### http://www.gnu.org/software/libc/manual/
### ref 
* http://www.gnu.org/software/libc/manual/
* http://blog.csdn.net/feixiaoxing/article/details/7271937
   * see [code](https://github.com/cheyiliu/test4c)
* http://akaedu.github.io/book/

* 如何学好C语言 http://coolshell.cn/articles/4102.html

### 学习http://akaedu.github.io/book/ 记录
* 虽然结构体的成员名和变量名不在同一命名空间中，但枚举的成员名却和变量名在同一命名空间中，所以会出现命名冲突。
   ```
#include <stdio.h>


enum coordinate_type { RECTANGULAR = 1, POLAR };//OK, global
int main(void)
{	//enum coordinate_type { RECTANGULAR = 1, POLAR };//f1.c:7: error: ‘RECTANGULAR’ redeclared as different kind of symbol
	int RECTANGULAR;//local
	printf("%d %d\n", RECTANGULAR, POLAR);



	return 0;
}
   ```

* 数据抽象: 这里的复数存储表示层和复数运算层称为抽象层（Abstraction Layer），从底层往上层来看，复数越来越抽象了，把所有这些层组合在一起就是一个完整的系统。组合使得系统可以任意复杂，而抽象使得系统的复杂性是可以控制的，任何改动都只局限在某一层，而不会波及整个系统。