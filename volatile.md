
# volatile in c/c++
* 用优化选项编译生成的指令明显效率更高，但使用不当会出错，为了避免编译器自作聪明，把不该优化的也优化了，程序员应该明确告诉编译器哪些内存单元的访问是不能优化的，在C语言中可以用volatile限定符修饰变量，就是告诉编译器，即使在编译时指定了优化选项，每次读这个变量仍然要老老实实从内存读取，每次写这个变量也仍然要老老实实写回内存，不能省略任何步骤。


# volatile in java
* Volatile variables
   ```
Volatile variables share the visibility features of synchronized, 
but none of the atomicity features. 
This means that threads will automatically see the most up-to-date value for volatile variables. 
They can be used to provide thread safety, 
but only in a very restricted set of cases: those that do not 
impose constraints between multiple variables 
or between a variable's current value and its future values. 
So volatile alone is not strong enough to implement a counter, a mutex, 
or any class that has invariants that relate multiple variables (such as "start <=end"). 
   ```

* sample from ref: the key for java
   ```
Listing 6. Combining volatile and synchronized to form a "cheap read-write lock"

@ThreadSafe
public class CheesyCounter {
    // Employs the cheap read-write lock trick
    // All mutative operations MUST be done with the 'this' lock held
    @GuardedBy("this") private volatile int value;

    public int getValue() { return value; }

    public synchronized int increment() {
        return value++;
    }
}
   ```


# ref
* the key for java, https://www.ibm.com/developerworks/java/library/j-jtp06197/
* http://zh.wikipedia.org/zh-cn/Volatile%E5%8F%98%E9%87%8F
* http://akaedu.github.io/book/ch19s06.html
* http://stackoverflow.com/questions/106591/do-you-ever-use-the-volatile-keyword-in-java
* 一个失败的例子(修改方法参见the key for java, Pattern #5: The cheap read-write lock trick)， http://www.cnblogs.com/aigongsi/archive/2012/04/01/2429166.html