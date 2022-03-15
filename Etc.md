# - String vs StringBuffer vs StringBuilder
### - String
- String은 불변(immutable)의 속성을 갖는다.
```
String str = "hello";
str = str + "world";
```
- 기존에 "hello"값이 들어가있던 String 클래스의 참조변수 str이 "hello world"라는 값을 가지고 있는 새로운 메모리영역을 가리키게 변경되고 처음 선언했던 "hello"로 값이 할당되어 있던 메모리 영역은 Garbage로 남아있다가 GC(garbage collection)에 의해 사라지게 되는 것 입니다. 
- String 클래스는 불변하기 때문에 문자열을 수정하는 시점에 새로운 String 인스턴스가 생성된 것이다.

<img src="https://user-images.githubusercontent.com/94538575/158213435-57e77e34-9a12-4ab3-8be1-7163276ccf41.png" width="60%" height="60%">

- 위와 같이 String은 불변성을 가지기 때문에 변하지 않는 문자열을 자주 읽어들이는 경우 String을 사용해 주시면 좋은 성능을 기대할 수 있다. 
- 그러나 문자열 추가, 수정, 삭제 등의 연산이 빈번하게 발생하는 알고리즘에 String 클래스를 사용하면 힙 메모리(Heap)에 많은 임시 가비지(Garbage)가 생성되어

<br><br>

### - StringBuffer/StringBuilder
- String과는 반대로 StringBuffer/StringBuilder는 가변성 가지기 때문에 .append() .delete() 등의 API를 이용하여 동일 객체내에서 문자열을 변경하는 것이 가능하다.
- 따라서 문자열의 추가, 수정, 삭제가 빈번하게 발생할 경우라면 String클래스가 아닌 StringBuffer/StringBuilder를 사용해야 한다.
```
StringBuffer sb = new StringBuffer("hello");
sb.append("world");
```

<img src="https://user-images.githubusercontent.com/94538575/158216277-476d14f6-abcf-4a42-8ff5-0242eba46a24.png" width="60%" height="60%">

<br><br>

### - StringBuffer vs StringBuilder
- 가장 큰 차이점은 동기화의 유무로써 StringBuffer는 동기화 키워드를 지원하여 멀티쓰레드 환경에서 안전하다는 점(thread-safe) 이다.
- String도 불변성을 가지기때문에 마찬가지로 멀티쓰레드 환경에서의 안전성(thread-sage)을 가지고 있다.
- 반대로 StringBuilder는 동기화를 지원하지 않기때문에 멀티쓰레드 환경에서 사용하는 것은 적합하지 않지만 동기화를 고려하지 않는 만큼 단일쓰레드에서의 성능은 StringBuffer보다 뛰어나다.
<br>

- String :
   - 짧은 문자열을 더할 경우 
   - 문자열 연산이 적고 멀티쓰레드 환경일 경우
- StringBuffer : 
   - 스레드에 안전한 프로그램이 필요할 때나, 개발 중인 시스템의 부분이 스레드에 안전한지 모를 경우
   - 문자열 연산이 많고 멀티쓰레드 환경일 경우
- StringBuilder : 
   - 스레드에 안전한지 여부가 전혀 관계 없는 프로그램을 개발할 경우
   - 문자열 연산이 많고 단일쓰레드이거나 동기화를 고려하지 않아도 되는 경우

<br><br><br><br><br>

# - Scanner vs BufferedReader
### - Scanner 
- InputStream을 받아온다.
- InputStreamReader를 통해 StreamDecoder를 호출한다.
- 바이트 단위 데이터를 Character 단위 데이터로 변환한다.
- 이후 next(), nextInt(), nextDouble(), nextFloat() 등을 통해 값을 받는다.
   - 참고로 효율성이 떨어지는 이유는 뒤에 정규식 검사를 많이 하기 때문이다.
```
Scanner sc = new Scanner(System.in);
```
- System.in은 InputStream의 정적필드이다.
- System.in으로만 입력을 받고 처리를 안한다면 바이트 단위로 받게되어 UTF-8의 입력을 처리할 수 없다.

<br><br>

### - BufferedReader
```
BufferedReader br = new BufferedReader(new InputStreamReader(System.in));
```
- InputStreamReader를 통해 바이트 단위의 데이터를 char로 처리한다.
- buffer를 이용해서 문자를 쌓아두고 한 번에 문자열처럼 보낸다.
- br.readline() 메서드는 한줄을 통으로 String으로 받아온다.
- inputStream -> InputStreamReader -> BufferReader
- 위 과정을 통해 byte, char, String 타입으로 변환이 된다.
- 버퍼가 있는 스트림이고, 정규식 검사를 하지 않기 때문에 빠르다.
- 키보드의 입력이 있을 때마다 바로 이동시키는 것 보다는, 중간에 버퍼를 두어 한번에 묶어 보내는 것이 더 효율적이고 빠른 방법이다.

<br><br>

### - Scanner/StringBuffer
- Scanner : 키보드가 눌릴 때마다 데이터를 목적지에 이동
- StringBuffer : 버퍼에 값들을 모았다가 모인 데이터를 목적지로 이동
- Scanner가 사용하기는 더 편리하지만, 데이터 양이 많아질 겨우 StringBuffer를 사용하는 것이 효율적으로 데이터를 전달할 수 있다.


