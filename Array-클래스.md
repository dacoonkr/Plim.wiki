## 용도
배열/리스트로 활용 가능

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

## 배열 수정할 수 있는 값 가져오기
구조
```
use arrName -> num
```

예시
```
alloc arr = Array(1, 6, 3, 4, 5);
use arr -> 1 = 2;
```

## 멤버 함수

구조
```
# Array의 길이 계산 (반환: int)
<Array 클래스>:size(void);

# Array의 크기 조절 (반환: <Array 클래스>)
<Array 클래스>:resize(Array 크기)
```

예시
```
alloc arr = Array(void):resize(100); #100개짜리 배열 생성
Pack("ConIO"):printf("%v", arr.size(void)); #결과: 100
```