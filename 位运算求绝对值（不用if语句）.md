*位运算求绝对值*
```java
	private int abs (int src) {
		int x = src >> 31;
		return (src^x) - x;
	}
```

*两个整数求平均数防止溢出。无符号右移*
```java
 (a + b) >>> 1
```