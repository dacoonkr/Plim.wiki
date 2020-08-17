## 용도
콘솔에서의 입력, 출력을 담당

## printf(string, anytype ...)
콘솔에 값을 출력합니다. 서식을 지정할 수 있습니다.
|서식 지정자|타입|
|-|-|
|%v|int, float, string|
|%r|<Array 클래스>|
|%c|<사용자 지정 클래스>|
|%%|% 출력|

예시
```
Pack("ConIO"):printf("Hello %v %r", "World!", Array(1, 2, 3));

#결과: Hello World! [1, 2, 3]
```

## scanf(string, use anytype ...)
콘솔에서 값을 입력 받습니다. 서식을 지정할 수 있습니다.

|서식 지정자|타입|
|-|-|
|%i|int|
|%f|float|
|%s|string(공백 비포함)|

예시
```
alloc a; alloc b;
Pack("ConIO"):scanf("%i%i", use a, use b);
Pack("ConIO"):printf("%v", a + b);

#입력: 5 6
#결과: 11
```