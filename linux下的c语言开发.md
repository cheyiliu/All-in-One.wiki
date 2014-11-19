### ref 
* http://www.gnu.org/software/libc/manual/
* http://blog.csdn.net/feixiaoxing/article/details/7271937
   * see [code](https://github.com/cheyiliu/test4c)
* http://akaedu.github.io/book/

* 如何学好C语言 http://coolshell.cn/articles/4102.html

### 学习http://akaedu.github.io/book/ 记录
* 编写程序可以说就是这样一个过程：把复杂的任务分解成子任务，把子任务再分解成更简单的任务，层层分解，直到最后简单得可以用以上指令来完成。
* 程序由语句或指令组成，计算机只能执行低级语言中的指令（汇编语言的指令要先转成机器码才能执行），高级语言要执行就必须先翻译成低级语言，翻译的方法有两种－－编译和解释，虽然有这样的不便，但高级语言有一个好处是平台无关性。什么是平台？一种平台，就是一种体系结构，就是一种指令集，就是一种机器语言，这些都可看作是一一对应的，上文并没有用“一一对应”这个词，但读者应该能推理出这个结论，而高级语言和它们不是一一对应的，因此高级语言是平台无关的，概念之间像这样的数量对应关系尤其重要。
* gcc -Wall, 一个好的习惯是打开gcc的-Wall选项，也就是让gcc提示所有的警告信息，不管是严重的还是不严重的，然后把这些问题从代码中全部消灭。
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

* gcc -E/ cpp, 这里介绍一种新的语法：用#define定义一个常量。实际上编译器的工作分为两个阶段，先是预处理（Preprocess）阶段，然后才是编译阶段，用gcc的-E选项可以看到预处理之后、编译之前的程序gcc -E main.c。可见在这里预处理器做了两件事情，一是把头文件stdio.h和stdlib.h在代码中展开，二是把#define定义的标识符N替换成它的定义。此外，用cpp main.c命令也可以达到同样的效果，只做预处理而不编译，cpp表示C preprocessor。

* 写代码时应尽可能避免硬编码，这其实也是一个“提取公因式”的过程，和第 2 节 “数据抽象”讲的抽象具有相同的作用，就是避免一个地方的改动波及到大的范围。

* 