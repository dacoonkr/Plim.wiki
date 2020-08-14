## Array클래스 생성자
구조  
```
Array(value...)
```

예시
```
alloc arr = Array(1, 2, 3, 4, 5);
```

## 배열 값 가져오기
구조
```
arrName -> num
```

예시
```
alloc arr = Array(1, 2, 3, 4, 5);
print(arr -> 2);
```

## 배열 접근
구조
```
use arrName -> num
```

예시
```
alloc arr = Array(1, 6, 3, 4, 5);
use arr -> 1 = 2;
```