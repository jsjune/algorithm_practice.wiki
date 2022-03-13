# - 래퍼 클래스 (Wrapper Class)
- 자바의 자료형은 기본 타입(primitive type)과 참조 타입(reference type)으로 나누어진다.
   - 기본 타입은 정수, 실수, 문자, 논리 리터럴을 저장하는 타입
   - 참조 타입은 배열, 열거, 클래스, 인터페이스 등 객체의 위치를 참조하는 타입

<br><br>

### - 래퍼 클래스란?
- 래퍼 클래스란 8개의 기본 타입에 해당하는 데이터를 객체로 표현하기 위해 포장해주는 클래스
- 기본 타입의 객체화를 말한다.

<br><br>

### - 래퍼 클래스 특징
- 기본 타입은 값을 갖는 객체인 포장 객체를 생성할 수 있다.
- 래퍼 클래스는 각 타입에 해당하는 데이터를 파라미터로 전달받아 해당 값을 가지는 객체로 만들어준다.
- 래퍼 클래스로 감싸고 있는 기본 타입 값은 외부에서 변경할 수 없다.
- 변경하기 위해서는 새로운 포장 객체를 만들어야 한다.

<br>

기본 타입|래퍼 클래스
---|---
byte|Byte
short|Short
int|Integer
long|Long
float|Float
double|Double
char|Character
boolean|Boolean

<br><br>

### - 래퍼 클래스 구조

<img src="https://user-images.githubusercontent.com/94538575/158049715-81832076-7e13-4d17-a848-e22e29f2cc5a.png" width="60%" height="60%">

- wrapper class들은 모두 java.lang 패키지에 포함되어 제공된다.
- Object 크래스 : 모든 wrapper class의 부모 클래스
- Number 클래스 : 내부적으로 숫자를 다루는 wrapper class들의 부모 클래스

<br><br>

### - 박싱(Boxing)과 언박싱(Unboxing)

<img src="https://user-images.githubusercontent.com/94538575/158049800-17e9dc26-092e-4acf-a3cc-b8f528b97343.png" width="50%" heigth="50%">


- 박싱 : 기본타입의 데이터 -> 래퍼 클래스의 인스턴스로 변환하는 과정
- 언박싱 : 래퍼 클래스의 인스턴스에 저장된 값 -> 기본 타입의 데이터로 꺼내는 과정
```
// 박싱
// Integer 래퍼 클래스 num에 21의 값을 저장
Integer num = new Integer(21);

// 언박싱
// 래퍼 클래스 num의 값을 꺼내 가져온다.
int n = num.intValue();
```
```
// 오토 박싱
Integer num = 21;

// 오토 언박싱
int n = num;
```