虽然是无线连接，但是第一次还是需要USB滴～  

1. 将手机通过USB与电脑连接。

2. 在终端输入命令：adb tcpip 5555,会看到提示restarting in TCP mode port: 5555

3. 在终端输入命令：adb shell netcfg,在显示的信息中查找wlan0所在的行，会看到一串IP值xx.xx.xx.xx。

4. 在终端输入命令：adb connect xx.xx.xx.xx:5555


**原文可以点击下面链接传送**  
[博客地址](https://nesger.github.io//posts/android-wireless)  
[简书地址](http://www.jianshu.com/p/ce92c0ee132f)
