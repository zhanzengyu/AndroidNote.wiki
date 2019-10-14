方法一：
```
public boolean isMainThread() {
    return Looper.getMainLooper() == Looper.myLooper();
}
```
方法二：
```
public boolean isMainThread() {
    return Looper.getMainLooper().getThread() == Thread.currentThread();
}
```
方法三：
```
public boolean isMainThread() {
    return Looper.getMainLooper().getThread().getId() == Thread.currentThread().getId();
}
```
[参考](http://blog.csdn.net/ddddwwww2/article/details/53521831)