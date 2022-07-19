1. 常用方式  
  通过构造方法，例如：
```
List<String> list = new ArrayList<>();
```
2. 构建不可变 List  
```
Arrays.asList("a", "b");
Collections.singletonList("a");
```
3. 快速构建可变 List  
通过 Java8 引入的 Stream 提供的方法：
```
List list = Stream.of("a", "b").collect(Collectors.toList());
```

Ref：https://www.jianshu.com/p/609e853407e8