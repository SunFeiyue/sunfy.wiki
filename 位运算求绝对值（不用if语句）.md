```java
	private int abs (int src) {
		int x = src >> 31;
		return (src^x) - x;
	}
```