### the site
* http://reactivex.io/
* http://reactivex.io/documentation/observable.html
* https://github.com/ReactiveX/RxJava/wiki
* https://github.com/ReactiveX/RxAndroid/wiki

### 不得不读的好文
* http://gank.io/post/560e15be2dca930e00da1083#toc_31
* https://asce1885.gitbooks.io/android-rd-senior-advanced/content/che_di_le_jie_rxjava_ff08_yi_ff09_ji_chu_zhi_shi.html

### book
* https://github.com/cheyiliu/All-in-One/blob/master/res/rxjava/RxJava.Essentials..Ivan.Morgillo.pdf

### demo
```
package rxjava.demo;

import rx.Observable;
import rx.Subscriber;
import rx.functions.Action1;
import rx.functions.Func1;
import rx.schedulers.Schedulers;

/**
 * RxJava Demo
 * 
 * @author hsy
 * @since 2015-12-15
 */

public class Main {

    /**
     * @param args
     */
    public static void main(String[] args) {
        helloWorld();
        hello("12", "56", "8", "9");
        testSchedule();
        testMap();
    }

    private static void testMap() {
        Observable.just("Hello, world!").map(new Func1<String, String>() {
            @Override
            public String call(String s) {
                return s + " -Dan";
            }
        }).subscribe(new Action1<String>() {

            @Override
            public void call(String t) {
                System.out.println(t);
            }
        });

        Observable.just("Hello, world!2").map(new Func1<String, Integer>() {
            @Override
            public Integer call(String s) {
                return s.hashCode();
            }
        }).subscribe(new Action1<Integer>() {

            @Override
            public void call(Integer t) {
                System.out.println(t.toString());
            }
        });
    }

    private static void helloWorld() {
        Observable<String> myObservable = Observable.create(new Observable.OnSubscribe<String>() {
            @Override
            public void call(Subscriber<? super String> sub) {
                sub.onNext("Hello, world!");
                sub.onCompleted();
            }
        });

        Subscriber<String> mySubscriber = new Subscriber<String>() {
            @Override
            public void onNext(String s) {
                System.out.println(s);
            }

            @Override
            public void onCompleted() {
            }

            @Override
            public void onError(Throwable e) {
            }
        };

        myObservable.subscribe(mySubscriber);
    }

    public static void testSchedule() {
        Observable.just(1, 2, 3, 5).subscribeOn(Schedulers.io()) // 指定 subscribe() 发生在 IO 线程
        .observeOn(Schedulers.immediate()) // 指定 Subscriber 的回调发生在主线程
                .subscribe(new Action1<Integer>() {
                    @Override
                    public void call(Integer number) {
                        System.out.println("number:" + number);
                    }
                });
    }

    public static void hello(String... names) {
        Observable.from(names).subscribe(new Action1<String>() {

            @Override
            public void call(String s) {
                System.out.println("Hello " + s + "!");
            }

        });
    }
}

```